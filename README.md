# sample_study_notes_23
KYC/Help


# EMAIL design



new assets/email_templates/default.html.j2:

```python
<html>
  <body>
    <h2>{{ report_name }} - {{ status }}</h2>
    <p>Execution ID: {{ execution_id }}</p>
    {% if output_file_path %}<p>Output: {{ output_file_path }}</p>{% endif %}
    {% if failure_stage %}<p>Failed at stage: {{ failure_stage }}</p>{% endif %}
    {% if error_message %}<p>Error: {{ error_message }}</p>{% endif %}
  </body>
</html>

```

app/services/reporting_orchestrator.py:

```python
import shutil
import uuid
from dataclasses import dataclass
from datetime import datetime, timezone
from pathlib import Path
from typing import Optional

from app.core.config import settings
from app.core.logging import log
from app.models.execution import (
    ExecutionOperationType,
    ExecutionStatus,
    FileProcessingStatus,
    FileProcessingStep,
    ReportExecution,
)
from app.services import execution_service
from app.services.delivery_service import DeliveryConfigError, DeliveryService
from app.services.download_service import DownloadService
from app.services.email_connection_service import EmailConnectionService
from app.services.fenergo_service import FenergoService
from app.services.manifest_service import ManifestService
from app.services.marker_service import MarkerService
from app.services.notification_service import NotificationContext, NotificationService
from app.services.polling_service import PollResult, poll_until_ready
from app.services.report_definition_service import (
    ReportDefinition,
    ReportDefinitionService,
)
from app.services.sftp_connection_service import SFTPConnectionService
from app.services.transform.template_reader import TemplateReader
from app.services.transform.transformation_service import TransformationService


class OrchestrationError(Exception):
    """Raised when polling finishes without reaching Completed - the failure is
    already recorded via execution_service.mark_failed before this is raised."""


@dataclass
class UtilityOperationResult:
    """Result of transform_existing_csv()/generate_marker_for_file()/
    deliver_file() (Round 2, docs/schema_alignment.md). execution_id is None
    when the caller gave no --execution-id - the operation still ran, but
    nothing was persisted to the DB: report_execution rows are only ever
    created by a real Fenergo submission now, so there's no valid parent for
    a file_processing row to attach to when the caller has no execution to
    link against."""

    execution_id: Optional[str]
    output_path: str


def _record_file_processing_safely(
    execution_id: str, processing_step: str, status: str, **kwargs
) -> None:
    """Used only by the FULL_RUN pipeline (submit_report/poll_execution/
    download_execution/transform_execution/run_report's own block), where
    execution_service.mark_*/mark_failed is already the authoritative outcome -
    this write is purely supplementary observability. A failure here must never
    retroactively flip a genuinely successful stage to FAILED (for SUBMIT
    specifically, that would risk a caller retrying into a duplicate Fenergo
    submission - docs/decisions.md 2026-08-04) or mask the real original
    exception. Contrast the utility flows (transform_existing_csv/
    generate_marker_for_file/deliver_file), which call
    execution_service.record_file_processing() directly - there, it's the sole
    authoritative record of the operation's outcome, so a write failure should
    propagate like any other real failure."""
    try:
        execution_service.record_file_processing(
            execution_id, processing_step, status, **kwargs
        )
    except Exception as exc:
        log.error(
            f"record_file_processing failed for {execution_id} "
            f"step={processing_step} status={status}: {exc}"
        )


def _validate_delivery_target(
    sftp: Optional[bool], local_destination: Optional[Path]
) -> None:
    """Not all workflows require SFTP (net new, 2026-08-13) - run_report()/
    transform_existing_csv()/generate_marker_for_file() all take an optional
    sftp flag (tri-state, same None/True/False pattern as generate_marker - None
    means "no explicit override, use the default") and an optional
    local_destination as an alternative delivery target. Explicitly requesting
    both is a usage error, not a silently-resolved precedence rule - the caller
    must pick one."""
    if local_destination is not None and sftp is True:
        raise ValueError(
            "Choose one delivery target: --sftp or --output-path, not both"
        )


def _resolve_output_directory(archive_path: str, failed: bool = False) -> Path:
    """Where a report's transformed output (and marker) actually gets written -
    net new 2026-08-24, see ReportDefinition.archive_path's docstring. Locally
    (AUDIT_ROOT unset): settings.download_path/<archive_path>/, no Archive/Failed
    split at all - `failed` has no effect. In K8s (AUDIT_ROOT set to the real PVC
    mount, e.g. "/app/Audit"): AUDIT_ROOT/Archive/<archive_path>/ on success,
    AUDIT_ROOT/Failed/<archive_path>/ once a delivery failure relocates it there."""
    if settings.AUDIT_ROOT:
        subtree = "Failed" if failed else "Archive"
        return Path(settings.AUDIT_ROOT) / subtree / archive_path
    return settings.download_path / archive_path


def _resolve_output_filename(
    report_name: str, definition: ReportDefinition, timestamp: str
) -> str:
    # output_filename_template overrides the default naming - see EDLReport.
    if definition.output_filename_template:
        return definition.output_filename_template.format(date=timestamp)
    return f"{report_name}_{timestamp}.csv"


def _move_to_failed_on_post_transform_failure(
    output_path: Path, marker_path: Optional[Path], archive_path: str, stage: str
) -> None:
    """Only when a real file was already produced and something after it failed
    (MARKER or DELIVER stage - never SUBMIT/POLL/DOWNLOAD/TRANSFORM, which have no
    file yet) - relocates it from its Archive/ location to Failed/<archive_path>
    (docs/decisions.md 2026-08-24). Best-effort: a failure here must never mask
    the real original exception, which is why callers wrap this and always
    re-raise regardless of what happens in here."""
    if stage not in ("MARKER", "DELIVER"):
        return
    try:
        failed_dir = _resolve_output_directory(archive_path, failed=True)
        failed_dir.mkdir(parents=True, exist_ok=True)
        if output_path.exists():
            shutil.move(str(output_path), str(failed_dir / output_path.name))
        if marker_path is not None and marker_path.exists():
            shutil.move(str(marker_path), str(failed_dir / marker_path.name))
    except Exception as move_exc:
        log.error(f"Failed to move output to Failed/ location: {move_exc}")


def _copy_to_local_path(local_path: Path, output_directory: Path) -> Path:
    """The --output-path alternative to SFTP delivery - a plain filesystem copy,
    deliberately not added to delivery_service.py (that module's scope is SFTP
    only, per its own docstring and CLAUDE.md's service-boundary table)."""
    output_directory = Path(output_directory)
    output_directory.mkdir(parents=True, exist_ok=True)
    destination = output_directory / local_path.name
    shutil.copy2(local_path, destination)
    return destination


class ReportingOrchestrator:
    """Sequences fenergo_service -> polling_service -> download_service ->
    transform/ -> marker_service -> delivery_service into Flow 1/2/3
    (docs/architecture.md Sec 4), tracking lifecycle via execution_service at each
    step. No business logic of its own beyond sequencing + logging - see CLAUDE.md
    service boundaries.

    Marker generation (a .mrk SHA256 checksum file alongside the transformed CSV)
    is fatal on failure, same as every other stage - a bad output file or a
    disk/permissions problem is worth surfacing loudly, not swallowing (see
    docs/decisions.md 2026-07-31). Whether a given run generates one at all is
    resolved per-call: an explicit generate_marker argument wins if given,
    otherwise the report's own ReportDefinition.generate_marker default applies
    (docs/decisions.md). When a marker is generated, both the CSV and its .mrk
    file are delivered over SFTP so a downstream consumer can verify integrity
    themselves.

    run_report() (Flow 1) creates a report_execution row via a real Fenergo
    submission - the only way one is ever created (Round 2, docs/schema_alignment.md).
    transform_existing_csv() (Flow 2), generate_marker_for_file() (Flow 3), and
    deliver_file() are "utility" operations with no Fenergo call of their own -
    each takes an optional execution_id: given, real file_processing rows are
    written under that existing execution (never mutating the execution itself);
    omitted, the operation runs untracked (log-only). See UtilityOperationResult.

    submit_report()/poll_execution()/download_execution()/transform_execution()
    are the same submit->poll->download->transform sequence broken into
    independently-callable, resumable stages - each takes/returns an existing
    execution_id and is responsible for its own mark_failed on error, so each can
    be invoked standalone (as its own Airflow task/CLI command) or chained by
    run_report() below, which now just calls them in order. This is what lets a
    retry of a failed poll/download/transform task resume the same execution_id
    instead of resubmitting to Fenergo from scratch - see docs/decisions.md
    2026-08-04 for why this only narrows, not closes, that risk.
    """

    def __init__(
        self,
        fenergo_service: Optional[FenergoService] = None,
        download_service: Optional[DownloadService] = None,
        delivery_service: Optional[DeliveryService] = None,
        template_reader=TemplateReader,
        transformation_service: Optional[TransformationService] = None,
        marker_service=MarkerService,
        manifest_service=ManifestService,
        notification_service: Optional[NotificationService] = None,
    ):
        self.fenergo_service = fenergo_service or FenergoService()
        self.download_service = download_service or DownloadService()
        self.delivery_service = delivery_service or DeliveryService()
        self.template_reader = template_reader
        self.transformation_service = transformation_service or TransformationService()
        self.marker_service = marker_service
        self.manifest_service = manifest_service
        self.notification_service = notification_service or NotificationService()

    def _generate_marker_artifact(
        self, output_path: Path, definition: ReportDefinition
    ) -> Path:
        # Dispatches on marker_type - "sha256" (default) hashes the file; any
        # other value builds a manifest instead, see manifest_service.py.
        target_path = None
        if definition.marker_filename_template:
            timestamp = self._timestamp(definition.output_timestamp_format)
            target_path = (
                output_path.parent
                / definition.marker_filename_template.format(date=timestamp)
            )
        if definition.marker_type == "fircosoft_manifest":
            return self.manifest_service.create_fircosoft_manifest_for_file(
                output_path,
                definition.manifest_source_appl,
                definition.manifest_source_file_static,
                target_path=target_path,
            )
        return self.marker_service.create_marker_for_file(
            output_path, target_path=target_path
        )

    async def submit_report(self, report_name: str) -> ReportExecution:
        """Stage 1, standalone-callable: submit report_name to Fenergo and persist
        the resulting fenergo_report_id. Does not poll/download/transform/deliver -
        see poll_execution()/download_execution()/transform_execution().

        Resumes an existing in-progress execution instead of resubmitting, if one
        exists (docs/decisions.md) - avoids duplicate Fenergo submissions on retry."""
        existing = execution_service.get_in_progress_execution(report_name)
        if existing is not None:
            log.info(
                f"submit_report: resuming in-progress execution "
                f"{existing.execution_id} for {report_name} instead of resubmitting"
            )
            return existing

        execution = execution_service.create_execution(
            report_name, operation_type=ExecutionOperationType.FULL_RUN.value
        )
        stage_started = datetime.now(timezone.utc)
        try:
            source = ReportDefinitionService.report_source(report_name)
            submit_result = await self.fenergo_service.submit(
                source=source, description=f"{report_name} orchestrated run"
            )
            updated = execution_service.mark_submitted(
                execution.execution_id, submit_result.report_id
            )
            _record_file_processing_safely(
                execution.execution_id,
                FileProcessingStep.SUBMIT.value,
                FileProcessingStatus.COMPLETED.value,
                started_utc=stage_started,
                completed_utc=datetime.now(timezone.utc),
            )
            return updated
        except Exception as exc:
            log.error(f"submit_report failed for {report_name}: {exc}")
            execution_service.mark_failed(execution.execution_id, "SUBMIT", str(exc))
            _record_file_processing_safely(
                execution.execution_id,
                FileProcessingStep.SUBMIT.value,
                FileProcessingStatus.FAILED.value,
                started_utc=stage_started,
                completed_utc=datetime.now(timezone.utc),
                error_message=str(exc),
            )
            raise

    async def poll_execution(self, execution_id: str, once: bool = False) -> PollResult:
        """Stage 2, standalone-callable: poll Fenergo for an execution
        submit_report() already created. Returns PollResult (not ReportExecution) -
        presigned_url is deliberately not persisted (ephemeral, expires), so the
        caller/Airflow must carry it forward directly to download_execution().

        once=False (default): loops internally via poll_until_ready() until
        Completed/Failed/TimedOut, same as always - can block for
        POLLING_TIMEOUT_MINUTES.

        once=True: a single check_status() call, no internal wait-loop. If still
        in progress (not Completed, not Failed), returns normally with that raw
        status - does NOT raise, does NOT mark_failed. "Not done yet" is not a
        failure and must never be written to the DB as one. This is what lets
        `poll --once` be driven as a sensor via Airflow's own task
        retries/retry_delay instead of blocking a worker slot - see
        docs/decisions.md 2026-08-04.
        """
        # get_execution() runs outside the try below deliberately - a bad/unknown
        # execution_id is a usage error that should raise LookupError directly,
        # not be caught and re-marked-failed against a row that doesn't exist.
        execution = execution_service.get_execution(execution_id)
        try:
            stage_started = datetime.now(timezone.utc)
            if not execution.fenergo_report_id:
                raise ValueError(
                    f"execution {execution_id} has no fenergo_report_id - "
                    "run submit_report()/`submit` first"
                )

            if once:
                # Counts every sensor-style poke, not just loop-mode attempts -
                # existing field, previously unused by any caller.
                execution_service.increment_poll_attempt(execution_id)
                status_result = await self.fenergo_service.check_status(
                    execution.fenergo_report_id
                )
                if status_result.status == "Completed":
                    execution_service.mark_url_received(
                        execution_id, presigned_url_expiry=status_result.expiration
                    )
                    _record_file_processing_safely(
                        execution_id,
                        FileProcessingStep.POLL.value,
                        FileProcessingStatus.COMPLETED.value,
                        started_utc=stage_started,
                        completed_utc=datetime.now(timezone.utc),
                    )
                elif status_result.status == "Failed":
                    raise OrchestrationError(
                        f"Fenergo reported Failed for execution {execution_id}"
                    )
                return PollResult(
                    status=status_result.status,
                    presigned_url=status_result.presigned_url,
                    presigned_url_expiration=status_result.expiration,
                )

            poll_result = await poll_until_ready(
                self.fenergo_service, execution.fenergo_report_id
            )
            if poll_result.status != "Completed":
                raise OrchestrationError(
                    f"Polling did not complete for execution {execution_id}: "
                    f"status={poll_result.status} error={poll_result.error}"
                )
            execution_service.mark_url_received(
                execution_id, presigned_url_expiry=poll_result.presigned_url_expiration
            )
            _record_file_processing_safely(
                execution_id,
                FileProcessingStep.POLL.value,
                FileProcessingStatus.COMPLETED.value,
                started_utc=stage_started,
                completed_utc=datetime.now(timezone.utc),
            )
            return poll_result
        except Exception as exc:
            log.error(f"poll_execution failed for {execution_id}: {exc}")
            execution_service.mark_failed(execution_id, "POLL", str(exc))
            if execution.fenergo_report_id:
                # Excludes the pre-Fenergo-call ValueError branch above - no
                # real poll was ever attempted, so no step to record.
                _record_file_processing_safely(
                    execution_id,
                    FileProcessingStep.POLL.value,
                    FileProcessingStatus.FAILED.value,
                    started_utc=stage_started,
                    completed_utc=datetime.now(timezone.utc),
                    error_message=str(exc),
                )
            raise

    async def download_execution(
        self, execution_id: str, presigned_url: str
    ) -> ReportExecution:
        """Stage 3, standalone-callable: download the CSV poll_execution() made
        ready, for an execution submit_report() already created."""
        execution = execution_service.get_execution(execution_id)
        stage_started = datetime.now(timezone.utc)
        try:
            if not execution.fenergo_report_id:
                raise ValueError(
                    f"execution {execution_id} has no fenergo_report_id - "
                    "run submit_report()/`submit` first"
                )
            download_result = await self.download_service.download(
                presigned_url=presigned_url,
                destination_filename=f"{execution.fenergo_report_id}.csv",
            )
            updated = execution_service.mark_downloaded(
                execution_id, str(download_result.local_path)
            )
            _record_file_processing_safely(
                execution_id,
                FileProcessingStep.DOWNLOAD.value,
                FileProcessingStatus.COMPLETED.value,
                started_utc=stage_started,
                completed_utc=datetime.now(timezone.utc),
                file_name=download_result.local_path.name,
                output_file_path=str(download_result.local_path),
            )
            return updated
        except Exception as exc:
            log.error(f"download_execution failed for {execution_id}: {exc}")
            execution_service.mark_failed(execution_id, "DOWNLOAD", str(exc))
            if execution.fenergo_report_id:
                _record_file_processing_safely(
                    execution_id,
                    FileProcessingStep.DOWNLOAD.value,
                    FileProcessingStatus.FAILED.value,
                    started_utc=stage_started,
                    completed_utc=datetime.now(timezone.utc),
                    error_message=str(exc),
                )
            raise

    async def transform_execution(self, execution_id: str) -> ReportExecution:
        """Stage 4, standalone-callable: transform the CSV download_execution()
        produced, against the execution's report_name's template. Persists the
        transformed output path onto the row immediately (mark_transformed(
        output_file_path=...)) rather than waiting for a final mark_completed,
        since "final" may now be a separate deliver invocation. Only ever called
        against a real FULL_RUN execution - run_report()'s chain or the
        standalone `transform` CLI stage command - transform_existing_csv()
        (Flow 2) no longer calls this method, see its own docstring."""
        execution = execution_service.get_execution(execution_id)
        stage_started = datetime.now(timezone.utc)
        try:
            if not execution.report_name:
                raise ValueError(
                    f"execution {execution_id} has no report_name - transform "
                    "needs a registered report's template"
                )
            if not execution.downloaded_file_path:
                raise ValueError(
                    f"execution {execution_id} has no downloaded_file_path - "
                    "run download_execution()/`download` first"
                )
            definition = ReportDefinitionService.get(execution.report_name)
            schema = self.template_reader.parse_template(
                ReportDefinitionService.template_file_path(execution.report_name)
            )
            output_dir = _resolve_output_directory(definition.archive_path)
            output_dir.mkdir(parents=True, exist_ok=True)
            output_path = output_dir / _resolve_output_filename(
                execution.report_name,
                definition,
                self._timestamp(definition.output_timestamp_format),
            )
            self.transformation_service.transform_file(
                input_path=Path(execution.downloaded_file_path),
                output_path=output_path,
                schema=schema,
            )
            updated = execution_service.mark_transformed(
                execution_id, output_file_path=str(output_path)
            )
            _record_file_processing_safely(
                execution_id,
                FileProcessingStep.TRANSFORM.value,
                FileProcessingStatus.COMPLETED.value,
                started_utc=stage_started,
                completed_utc=datetime.now(timezone.utc),
                file_name=output_path.name,
                output_file_path=str(output_path),
            )
            return updated
        except Exception as exc:
            log.error(f"transform_execution failed for {execution_id}: {exc}")
            execution_service.mark_failed(execution_id, "TRANSFORM", str(exc))
            _record_file_processing_safely(
                execution_id,
                FileProcessingStep.TRANSFORM.value,
                FileProcessingStatus.FAILED.value,
                started_utc=stage_started,
                completed_utc=datetime.now(timezone.utc),
                error_message=str(exc),
            )
            raise

    def deliver_file(
        self,
        local_path: Path,
        target: str = "success",
        remote_filename: Optional[str] = None,
        execution_id: Optional[str] = None,
    ) -> UtilityOperationResult:
        """Deliver an arbitrary local file over SFTP - no report or template
        involved. Promotes what poc/diagnostic_deliver.py already did manually
        into a real, tracked-when-linked production command. Tracking is opt-in
        via execution_id (Round 2, docs/schema_alignment.md) - see
        UtilityOperationResult."""
        if execution_id is not None:
            execution_service.get_execution(execution_id)  # raises if unknown
        stage_started = datetime.now(timezone.utc)
        try:
            remote_directory = self._resolve_target_directory(target)
            delivery_result = self.delivery_service.deliver(
                local_path=local_path,
                remote_directory=remote_directory,
                remote_filename=remote_filename,
            )
            if execution_id is not None:
                execution_service.record_file_processing(
                    execution_id,
                    FileProcessingStep.DELIVER.value,
                    FileProcessingStatus.COMPLETED.value,
                    started_utc=stage_started,
                    completed_utc=datetime.now(timezone.utc),
                    file_name=local_path.name,
                    output_file_path=delivery_result.remote_path,
                )
            else:
                log.info(
                    f"deliver_file completed untracked (no execution_id): {local_path}"
                )
            return UtilityOperationResult(
                execution_id=execution_id, output_path=delivery_result.remote_path
            )
        except Exception as exc:
            log.error(f"deliver_file failed for {local_path}: {exc}")
            if execution_id is not None:
                execution_service.record_file_processing(
                    execution_id,
                    FileProcessingStep.DELIVER.value,
                    FileProcessingStatus.FAILED.value,
                    started_utc=stage_started,
                    completed_utc=datetime.now(timezone.utc),
                    error_message=str(exc),
                )
            raise

    @staticmethod
    def _resolve_target_directory(target: str) -> str:
        if target == "success":
            directory = settings.SFTP_SUCCESS_DIRECTORY
            setting_name = "SFTP_SUCCESS_DIRECTORY"
        elif target == "error":
            directory = settings.SFTP_ERROR_DIRECTORY
            setting_name = "SFTP_ERROR_DIRECTORY"
        else:
            raise ValueError(
                f"Unknown delivery target {target!r} - use 'success' or 'error'"
            )
        if not directory:
            raise DeliveryConfigError(
                f"{setting_name} must be set to deliver to {target!r}"
            )
        return directory

    def _resolve_delivery(
        self,
        local_path: Path,
        sftp: Optional[bool],
        local_destination: Optional[Path],
        sftp_connection_name: Optional[str] = None,
        is_marker: bool = False,
    ) -> Optional[str]:
        """The single decision point for where an artifact (transformed CSV,
        marker file) ends up - net new 2026-08-13, since not all workflows
        require SFTP. Returns the resulting location (SFTP remote path or local
        copy destination) for file_processing tracking, or None if delivery was
        skipped entirely (sftp=False, no local_destination given) - callers
        should treat None as "nothing happened, don't record a DELIVER step."
        _validate_delivery_target() must already have been called by this
        point - this method doesn't re-check the both-given usage error.

        sftp_connection_name (net new 2026-08-24, from ReportDefinition.
        sftp_connection): when set, resolves that named connection
        (sftp_connection_service.py) and delivers to *its* remote_folder -
        replacing the legacy global SFTP_SUCCESS_DIRECTORY for that call
        entirely, not falling back to it. None (the default - used by
        generate_marker_for_file(), which has no report/connection context)
        keeps the exact legacy single-connection behavior unchanged.

        is_marker (net new 2026-10-27, see docs/decisions.md): True when
        local_path is the marker artifact (not the primary output). A
        connection's optional marker_remote_folder - e.g. SFTP_EDL's - lets the
        marker land in a different remote folder than the primary output;
        omitted (every connection before EDL), the marker follows the same
        remote_folder as the output, unchanged from before this flag existed."""
        if local_destination is not None:
            return str(_copy_to_local_path(local_path, local_destination))
        if sftp is False:
            return None

        if sftp_connection_name:
            connection = SFTPConnectionService.get(sftp_connection_name)
            remote_directory = (
                connection.marker_remote_folder
                if is_marker and connection.marker_remote_folder
                else connection.remote_folder
            )
        else:
            connection = None
            if not settings.SFTP_SUCCESS_DIRECTORY:
                raise DeliveryConfigError(
                    "SFTP_SUCCESS_DIRECTORY must be set to deliver via SFTP - "
                    "or pass --output-path to copy locally, or --no-sftp to skip "
                    "delivery entirely"
                )
            remote_directory = settings.SFTP_SUCCESS_DIRECTORY

        delivery_result = self.delivery_service.deliver(
            local_path=local_path,
            remote_directory=remote_directory,
            connection=connection,
        )
        return delivery_result.remote_path

    def _deliver_to_all_connections(
        self,
        local_path: Path,
        sftp: Optional[bool],
        local_destination: Optional[Path],
        definition: ReportDefinition,
        is_marker: bool,
        execution_id: Optional[str],
        safe: bool = True,
    ) -> Optional[str]:
        """Primary connection failing fails the run; an additional connection
        failing is logged + recorded FAILED but does not. `safe` picks the
        recording helper, per caller's style."""
        if local_destination is not None or sftp is False:
            connection_names = (None,)
        elif definition.sftp_connection:
            connection_names = (
                definition.sftp_connection,
                *definition.additional_sftp_connections,
            )
        else:
            connection_names = (None,)
        record = (
            _record_file_processing_safely
            if safe
            else execution_service.record_file_processing
        )
        primary_location = None
        for index, connection_name in enumerate(connection_names):
            stage_started = datetime.now(timezone.utc)
            try:
                location = self._resolve_delivery(
                    local_path, sftp, local_destination, connection_name, is_marker
                )
            except Exception as exc:
                if index == 0:
                    raise
                log.error(
                    f"Additional SFTP connection '{connection_name}' delivery "
                    f"failed for {local_path.name}: {exc}"
                )
                if execution_id is not None:
                    record(
                        execution_id,
                        FileProcessingStep.DELIVER.value,
                        FileProcessingStatus.FAILED.value,
                        started_utc=stage_started,
                        completed_utc=datetime.now(timezone.utc),
                        file_name=local_path.name,
                        error_message=str(exc),
                    )
                continue
            if index == 0:
                primary_location = location
            if location is None or execution_id is None:
                continue
            record(
                execution_id,
                FileProcessingStep.DELIVER.value,
                FileProcessingStatus.COMPLETED.value,
                started_utc=stage_started,
                completed_utc=datetime.now(timezone.utc),
                file_name=local_path.name,
                output_file_path=location,
            )
        return primary_location

    def _send_report_notification(
        self,
        definition: Optional[ReportDefinition],
        send_email: Optional[bool],
        execution: ReportExecution,
    ) -> None:
        """Best-effort, never fatal - same catch/log/continue precedent as
        _deliver_to_all_connections' additional connections. send_email=False
        suppresses unconditionally; None/True sends iff email_connection is set."""
        if send_email is False or definition is None or not definition.email_connection:
            return
        try:
            recipients = EmailConnectionService.get(
                definition.email_connection
            ).recipients
            context = NotificationContext(
                report_name=execution.report_name,
                status=execution.status,
                execution_id=execution.execution_id,
                output_file_path=execution.output_file_path,
                failure_stage=execution.failure_stage,
                error_message=execution.error_message,
            )
            self.notification_service.send(
                context, recipients, definition.email_template
            )
        except Exception as exc:
            log.error(
                f"Notification send failed for {execution.report_name} "
                f"(execution {execution.execution_id}): {exc}"
            )

    async def run_report(
        self,
        report_name: str,
        generate_marker: Optional[bool] = None,
        sftp: Optional[bool] = None,
        local_destination: Optional[Path] = None,
        track: bool = True,
        send_email: Optional[bool] = None,
    ) -> ReportExecution:
        """sftp/local_destination (net new, 2026-08-13): not all workflows
        require SFTP delivery. sftp=None/True (default): deliver via the
        configured SFTP landing zone, same as always. sftp=False with no
        local_destination: skip delivery entirely - the row stays at
        TRANSFORMED, mark_completed() is never called, since nothing was
        actually delivered anywhere. local_destination given: copy the
        output (and marker, if generated) there instead of SFTP -
        mark_completed() IS still called in this case (a real delivery
        happened, just not via SFTP) - see _resolve_delivery().

        track=False (2026-09-16): same real pipeline, no execution_service
        calls at all - for Airflow smoke-testing without writing rows. No
        idempotency guard in this mode - never enable retries on it.

        send_email (net new, 2026-11-29): independent of track - None/True
        follows the report's own EMAIL_CONNECTION config, False (--no-email)
        suppresses it for this run even if configured. See
        _send_report_notification()."""
        _validate_delivery_target(sftp, local_destination)
        if not track:
            return await self._run_report_untracked(
                report_name, generate_marker, sftp, local_destination, send_email
            )
        execution = await self.submit_report(report_name)
        poll_result = await self.poll_execution(execution.execution_id)
        execution = await self.download_execution(
            execution.execution_id, poll_result.presigned_url
        )
        execution = await self.transform_execution(execution.execution_id)

        definition = ReportDefinitionService.get(report_name)
        effective_generate_marker = (
            generate_marker
            if generate_marker is not None
            else definition.generate_marker
        )
        output_path = Path(execution.output_file_path)

        stage = "MARKER"
        stage_started = datetime.now(timezone.utc)
        try:
            marker_path = None
            if effective_generate_marker:
                marker_path = self._generate_marker_artifact(output_path, definition)
                _record_file_processing_safely(
                    execution.execution_id,
                    FileProcessingStep.MARKER.value,
                    FileProcessingStatus.COMPLETED.value,
                    started_utc=stage_started,
                    completed_utc=datetime.now(timezone.utc),
                    file_name=output_path.name,
                    output_file_path=str(marker_path),
                    checksum_value=(
                        marker_path.read_text().strip()
                        if definition.marker_type == "sha256"
                        else None
                    ),
                )

            stage = "DELIVER"
            stage_started = datetime.now(timezone.utc)
            delivered_location = self._deliver_to_all_connections(
                output_path,
                sftp,
                local_destination,
                definition,
                is_marker=False,
                execution_id=execution.execution_id,
            )
            if marker_path is not None:
                stage_started = datetime.now(timezone.utc)
                self._deliver_to_all_connections(
                    marker_path,
                    sftp,
                    local_destination,
                    definition,
                    is_marker=True,
                    execution_id=execution.execution_id,
                )

            if delivered_location is None:
                # Delivery skipped entirely (sftp=False, no local_destination) -
                # `execution` already reflects TRANSFORMED from the chained
                # transform_execution() call above, nothing more to persist.
                self._send_report_notification(definition, send_email, execution)
                return execution
            completed_execution = execution_service.mark_completed(
                execution.execution_id, str(output_path)
            )
            self._send_report_notification(definition, send_email, completed_execution)
            return completed_execution

        except Exception as exc:
            log.error(f"Orchestration failed for {report_name} at stage={stage}: {exc}")
            failed_execution = execution_service.mark_failed(
                execution.execution_id, stage, str(exc)
            )
            _move_to_failed_on_post_transform_failure(
                output_path, marker_path, definition.archive_path, stage
            )
            _record_file_processing_safely(
                execution.execution_id,
                stage,
                FileProcessingStatus.FAILED.value,
                started_utc=stage_started,
                completed_utc=datetime.now(timezone.utc),
                error_message=str(exc),
            )
            self._send_report_notification(definition, send_email, failed_execution)
            raise

    async def _run_report_untracked(
        self,
        report_name: str,
        generate_marker: Optional[bool],
        sftp: Optional[bool],
        local_destination: Optional[Path],
        send_email: Optional[bool] = None,
    ) -> ReportExecution:
        """track=False path - doesn't call submit_report()/poll_execution()/
        download_execution()/transform_execution(), since those read/write a
        persisted execution_id. State is carried via a local, never-persisted
        ReportExecution instead, so the return contract matches the tracked
        path."""
        execution = ReportExecution(
            execution_id=str(uuid.uuid4()),
            report_name=report_name,
            status=ExecutionStatus.CREATED.value,
        )
        stage = "SUBMIT"
        definition = None
        output_path = None
        marker_path = None
        try:
            source = ReportDefinitionService.report_source(report_name)
            submit_result = await self.fenergo_service.submit(
                source=source,
                description=f"{report_name} orchestrated run (untracked)",
            )
            execution.fenergo_report_id = submit_result.report_id
            execution.status = ExecutionStatus.REQUEST_SUBMITTED.value

            stage = "POLL"
            poll_result = await poll_until_ready(
                self.fenergo_service, submit_result.report_id
            )
            if poll_result.status != "Completed":
                raise OrchestrationError(
                    f"Polling did not complete for {report_name} (untracked): "
                    f"status={poll_result.status} error={poll_result.error}"
                )
            execution.status = ExecutionStatus.REPORT_READY.value

            stage = "DOWNLOAD"
            download_result = await self.download_service.download(
                presigned_url=poll_result.presigned_url,
                destination_filename=f"{submit_result.report_id}.csv",
            )
            execution.downloaded_file_path = str(download_result.local_path)
            execution.status = ExecutionStatus.DOWNLOADED.value

            stage = "TRANSFORM"
            definition = ReportDefinitionService.get(report_name)
            schema = self.template_reader.parse_template(
                ReportDefinitionService.template_file_path(report_name)
            )
            output_dir = _resolve_output_directory(definition.archive_path)
            output_dir.mkdir(parents=True, exist_ok=True)
            output_path = output_dir / _resolve_output_filename(
                report_name,
                definition,
                self._timestamp(definition.output_timestamp_format),
            )
            self.transformation_service.transform_file(
                input_path=Path(execution.downloaded_file_path),
                output_path=output_path,
                schema=schema,
            )
            execution.output_file_path = str(output_path)
            execution.status = ExecutionStatus.TRANSFORMED.value

            effective_generate_marker = (
                generate_marker
                if generate_marker is not None
                else definition.generate_marker
            )

            stage = "MARKER"
            if effective_generate_marker:
                marker_path = self._generate_marker_artifact(output_path, definition)

            stage = "DELIVER"
            delivered_location = self._deliver_to_all_connections(
                output_path,
                sftp,
                local_destination,
                definition,
                is_marker=False,
                execution_id=None,
            )
            if marker_path is not None:
                self._deliver_to_all_connections(
                    marker_path,
                    sftp,
                    local_destination,
                    definition,
                    is_marker=True,
                    execution_id=None,
                )

            if delivered_location is not None:
                execution.status = ExecutionStatus.SFTP_COMPLETED.value
            log.info(f"run_report completed untracked (--no-track): {report_name}")
            self._send_report_notification(definition, send_email, execution)
            return execution

        except Exception as exc:
            log.error(
                f"Untracked orchestration failed for {report_name} "
                f"at stage={stage}: {exc}"
            )
            execution.status = ExecutionStatus.FAILED.value
            execution.failure_stage = stage
            execution.error_message = str(exc)
            if definition is not None:
                _move_to_failed_on_post_transform_failure(
                    output_path, marker_path, definition.archive_path, stage
                )
            self._send_report_notification(definition, send_email, execution)
            raise

    async def transform_existing_csv(
        self,
        report_name: str,
        input_csv_path: Path,
        generate_marker: Optional[bool] = None,
        execution_id: Optional[str] = None,
        sftp: Optional[bool] = None,
        local_destination: Optional[Path] = None,
    ) -> UtilityOperationResult:
        """Flow 2 (docs/architecture.md Sec 4): transform an already-downloaded
        CSV against report_name's template, without submitting to or polling
        Fenergo. Tracking is opt-in via execution_id (Round 2,
        docs/schema_alignment.md): given, must reference an existing execution
        for this same report_name (a prior FULL_RUN) - writes real
        file_processing rows under it, but deliberately never calls
        transform_execution()/mutates that execution's own report_execution row
        (re-processing is a file-level event, not a change to the original run's
        outcome). Omitted: untracked, log-only - see UtilityOperationResult.

        sftp/local_destination (net new, 2026-08-13): not all workflows
        require SFTP - see run_report()'s docstring for the full sftp=None/
        True/False + local_destination decision matrix, same here."""
        _validate_delivery_target(sftp, local_destination)
        if execution_id is not None:
            execution = execution_service.get_execution(execution_id)
            if execution.report_name != report_name:
                raise ValueError(
                    f"execution {execution_id} belongs to report "
                    f"'{execution.report_name}', not '{report_name}'"
                )

        stage = "TRANSFORM"
        stage_started = datetime.now(timezone.utc)
        # Predefined here (not just inside the try below) so the except block can
        # safely reference them for Failed/-routing even if an exception happens
        # before they'd otherwise be assigned - only actually used when
        # definition is not None (stage reached MARKER/DELIVER for real).
        definition = None
        output_path = None
        marker_path = None
        try:
            definition = ReportDefinitionService.get(report_name)
            effective_generate_marker = (
                generate_marker
                if generate_marker is not None
                else definition.generate_marker
            )

            schema = self.template_reader.parse_template(
                ReportDefinitionService.template_file_path(report_name)
            )
            output_dir = _resolve_output_directory(definition.archive_path)
            output_dir.mkdir(parents=True, exist_ok=True)
            output_path = output_dir / _resolve_output_filename(
                report_name,
                definition,
                self._timestamp(definition.output_timestamp_format),
            )
            self.transformation_service.transform_file(
                input_path=Path(input_csv_path),
                output_path=output_path,
                schema=schema,
            )
            if execution_id is not None:
                execution_service.record_file_processing(
                    execution_id,
                    FileProcessingStep.TRANSFORM.value,
                    FileProcessingStatus.COMPLETED.value,
                    started_utc=stage_started,
                    file_name=output_path.name,
                    output_file_path=str(output_path),
                )

            stage = "MARKER"
            stage_started = datetime.now(timezone.utc)
            marker_path = None
            if effective_generate_marker:
                marker_path = self._generate_marker_artifact(output_path, definition)
                if execution_id is not None:
                    execution_service.record_file_processing(
                        execution_id,
                        FileProcessingStep.MARKER.value,
                        FileProcessingStatus.COMPLETED.value,
                        started_utc=stage_started,
                        file_name=marker_path.name,
                        output_file_path=str(marker_path),
                        checksum_value=(
                            marker_path.read_text().strip()
                            if definition.marker_type == "sha256"
                            else None
                        ),
                    )

            stage = "DELIVER"
            stage_started = datetime.now(timezone.utc)
            self._deliver_to_all_connections(
                output_path,
                sftp,
                local_destination,
                definition,
                is_marker=False,
                execution_id=execution_id,
                safe=False,
            )
            if marker_path is not None:
                stage_started = datetime.now(timezone.utc)
                self._deliver_to_all_connections(
                    marker_path,
                    sftp,
                    local_destination,
                    definition,
                    is_marker=True,
                    execution_id=execution_id,
                    safe=False,
                )

            if execution_id is None:
                log.info(
                    f"transform_existing_csv completed untracked (no execution_id): "
                    f"{input_csv_path}"
                )
            return UtilityOperationResult(
                execution_id=execution_id, output_path=str(output_path)
            )

        except Exception as exc:
            log.error(
                f"Transform-only orchestration failed for {report_name} "
                f"at stage={stage}: {exc}"
            )
            if definition is not None:
                _move_to_failed_on_post_transform_failure(
                    output_path, marker_path, definition.archive_path, stage
                )
            if execution_id is not None:
                execution_service.record_file_processing(
                    execution_id,
                    stage,
                    FileProcessingStatus.FAILED.value,
                    started_utc=stage_started,
                    error_message=str(exc),
                )
            raise

    def generate_marker_for_file(
        self,
        file_path: Path,
        execution_id: Optional[str] = None,
        sftp: Optional[bool] = None,
        local_destination: Optional[Path] = None,
    ) -> UtilityOperationResult:
        """Flow 3 (docs/architecture.md Sec 4): generate and deliver a .mrk
        checksum for an arbitrary file - no report or template involved.
        Tracking is opt-in via execution_id (Round 2, docs/schema_alignment.md) -
        see deliver_file()'s docstring for the same linked/untracked split.

        sftp/local_destination (net new, 2026-08-13): not all workflows
        require SFTP - see run_report()'s docstring for the full sftp=None/
        True/False + local_destination decision matrix, same here. Unlike
        run_report()/transform_existing_csv(), there's no "stays at TRANSFORMED"
        terminal-status concern here - this flow never creates/mutates a
        ReportExecution row regardless of delivery outcome."""
        _validate_delivery_target(sftp, local_destination)
        if execution_id is not None:
            execution_service.get_execution(execution_id)  # raises if unknown
        stage = "MARKER"
        stage_started = datetime.now(timezone.utc)
        try:
            marker_path = self.marker_service.create_marker_for_file(file_path)
            if execution_id is not None:
                execution_service.record_file_processing(
                    execution_id,
                    FileProcessingStep.MARKER.value,
                    FileProcessingStatus.COMPLETED.value,
                    started_utc=stage_started,
                    file_name=marker_path.name,
                    output_file_path=str(marker_path),
                    checksum_value=marker_path.read_text().strip(),
                )

            stage = "DELIVER"
            stage_started = datetime.now(timezone.utc)
            delivered_location = self._resolve_delivery(
                marker_path, sftp, local_destination, is_marker=True
            )
            if execution_id is not None and delivered_location is not None:
                execution_service.record_file_processing(
                    execution_id,
                    FileProcessingStep.DELIVER.value,
                    FileProcessingStatus.COMPLETED.value,
                    started_utc=stage_started,
                    file_name=marker_path.name,
                    output_file_path=delivered_location,
                )
            if execution_id is None:
                log.info(
                    f"generate_marker_for_file completed untracked "
                    f"(no execution_id): {file_path}"
                )
            return UtilityOperationResult(
                execution_id=execution_id, output_path=str(marker_path)
            )

        except Exception as exc:
            log.error(f"Marker-only orchestration failed at stage={stage}: {exc}")
            if execution_id is not None:
                execution_service.record_file_processing(
                    execution_id,
                    stage,
                    FileProcessingStatus.FAILED.value,
                    started_utc=stage_started,
                    error_message=str(exc),
                )
            raise

    @staticmethod
    def _timestamp(fmt: Optional[str] = None) -> str:
        """Default YYYYMMDD (date-only, see docs/decisions.md 2026-09-01) - same
        day runs overwrite unless `fmt` overrides it via
        ReportDefinition.output_timestamp_format."""
        return datetime.now(timezone.utc).strftime(fmt or "%Y%m%d")

```

## Tests

tests/services/test_email_connection_service.py:


```python
import pytest

from app.services.email_connection_service import EmailConnectionService
from app.services.notification_service import NotificationConfigError


def test_get_raises_for_unknown_connection_name():
    with pytest.raises(KeyError):
        EmailConnectionService.get("DoesNotExist")


def test_all_downstream_connection_is_registered():
    assert "AllDownstream" in EmailConnectionService._registry


def test_get_parses_comma_separated_recipients_into_list(monkeypatch):
    monkeypatch.setenv("EMAIL_ALLDOWNSTREAM_RECIPIENTS", "a@x.com,b@x.com")

    result = EmailConnectionService.get("AllDownstream")

    assert result.connection_name == "AllDownstream"
    assert result.recipients == ["a@x.com", "b@x.com"]


def test_get_parses_single_recipient_into_one_item_list(monkeypatch):
    monkeypatch.setenv("EMAIL_ALLDOWNSTREAM_RECIPIENTS", "a@x.com")

    assert EmailConnectionService.get("AllDownstream").recipients == ["a@x.com"]


def test_get_strips_whitespace_around_each_recipient(monkeypatch):
    monkeypatch.setenv("EMAIL_ALLDOWNSTREAM_RECIPIENTS", " a@x.com , b@x.com ")

    assert EmailConnectionService.get("AllDownstream").recipients == [
        "a@x.com",
        "b@x.com",
    ]


def test_get_raises_notification_config_error_when_recipients_env_var_missing(
    monkeypatch,
):
    monkeypatch.delenv("EMAIL_ALLDOWNSTREAM_RECIPIENTS", raising=False)

    with pytest.raises(NotificationConfigError):
        EmailConnectionService.get("AllDownstream")


def test_get_raises_notification_config_error_when_recipients_env_var_is_blank(
    monkeypatch,
):
    monkeypatch.setenv("EMAIL_ALLDOWNSTREAM_RECIPIENTS", " , ")

    with pytest.raises(NotificationConfigError):
        EmailConnectionService.get("AllDownstream")

```

tests/services/test_notification_service.py:

```python
import smtplib

import pytest

from app.core.config import settings
from app.services.notification_service import (
    NotificationConfigError,
    NotificationContext,
    NotificationError,
    NotificationService,
)


class FakeSMTP:
    def __init__(self, fail_times=0, fail_exc=OSError):
        self.sendmail_calls = []
        self.started_tls = False
        self.login_calls = []
        self.quit_calls = 0
        self._fail_times = fail_times
        self._fail_exc = fail_exc

    def starttls(self):
        self.started_tls = True

    def login(self, username, password):
        self.login_calls.append((username, password))

    def sendmail(self, from_addr, to_addrs, msg):
        if len(self.sendmail_calls) < self._fail_times:
            self.sendmail_calls.append((from_addr, to_addrs, msg))
            raise self._fail_exc("simulated transient failure")
        self.sendmail_calls.append((from_addr, to_addrs, msg))

    def quit(self):
        self.quit_calls += 1


@pytest.fixture(autouse=True)
def _email_settings(monkeypatch):
    monkeypatch.setattr(settings, "SMTP_HOST", "smtp.test")
    monkeypatch.setattr(settings, "EMAIL_FROM_ADDRESS", "reporting@test")
    monkeypatch.setattr(settings, "SMTP_USERNAME", None)
    monkeypatch.setattr(settings, "SMTP_PASSWORD", None)
    monkeypatch.setattr(settings, "SMTP_USE_TLS", False)
    monkeypatch.setattr(settings, "EMAIL_RETRY_COUNT", 3)


def _context(**overrides):
    defaults = dict(
        report_name="ChinaGTTReport",
        status="SFTP_COMPLETED",
        execution_id="exec-1",
        output_file_path="./remote/output.csv",
        failure_stage=None,
        error_message=None,
    )
    defaults.update(overrides)
    return NotificationContext(**defaults)


_RECIPIENTS = ["a@x.com", "b@x.com"]


def test_send_renders_default_template_and_calls_sendmail_with_recipients():
    fake_smtp = FakeSMTP()
    service = NotificationService(smtp_client_factory=lambda: fake_smtp)

    service.send(_context(), _RECIPIENTS)

    assert len(fake_smtp.sendmail_calls) == 1
    from_addr, to_addrs, msg = fake_smtp.sendmail_calls[0]
    assert from_addr == "reporting@test"
    assert to_addrs == _RECIPIENTS
    assert "ChinaGTTReport" in msg
    assert "SFTP_COMPLETED" in msg
    assert "exec-1" in msg


def test_send_uses_report_specific_template_override_when_given(tmp_path, monkeypatch):
    template_dir = tmp_path / "assets" / "email_templates"
    template_dir.mkdir(parents=True)
    monkeypatch.setattr(settings, "BASE_DIR", tmp_path)
    (template_dir / "custom.html.j2").write_text("CUSTOM {{ report_name }}")
    fake_smtp = FakeSMTP()
    service = NotificationService(smtp_client_factory=lambda: fake_smtp)

    service.send(_context(), _RECIPIENTS, "custom.html.j2")

    _, _, msg = fake_smtp.sendmail_calls[0]
    assert "CUSTOM ChinaGTTReport" in msg


def test_send_builds_subject_including_report_name_and_status():
    fake_smtp = FakeSMTP()
    service = NotificationService(smtp_client_factory=lambda: fake_smtp)

    service.send(_context(), _RECIPIENTS)

    _, _, msg = fake_smtp.sendmail_calls[0]
    assert "Subject:" in msg
    assert "ChinaGTTReport" in msg.split("Subject:")[1].split("\n")[0]


def test_send_raises_notification_config_error_when_smtp_host_missing(monkeypatch):
    monkeypatch.setattr(settings, "SMTP_HOST", None)
    service = NotificationService(smtp_client_factory=lambda: FakeSMTP())

    with pytest.raises(NotificationConfigError):
        service.send(_context(), _RECIPIENTS)


def test_send_retries_transient_smtp_failures_up_to_email_retry_count():
    fake_smtp = FakeSMTP(fail_times=2, fail_exc=OSError)
    service = NotificationService(smtp_client_factory=lambda: fake_smtp)

    service.send(_context(), _RECIPIENTS)

    assert len(fake_smtp.sendmail_calls) == 3


def test_send_raises_notification_error_after_exhausting_retries(monkeypatch):
    monkeypatch.setattr(settings, "EMAIL_RETRY_COUNT", 3)
    fake_smtp = FakeSMTP(fail_times=99, fail_exc=smtplib.SMTPException)
    service = NotificationService(smtp_client_factory=lambda: fake_smtp)

    with pytest.raises(NotificationError):
        service.send(_context(), _RECIPIENTS)

    assert len(fake_smtp.sendmail_calls) == 3


def test_send_does_not_retry_smtp_authentication_error():
    fake_smtp = FakeSMTP(fail_times=99)
    fake_smtp._fail_exc = lambda *_: smtplib.SMTPAuthenticationError(535, b"bad creds")
    service = NotificationService(smtp_client_factory=lambda: fake_smtp)

    with pytest.raises(NotificationError):
        service.send(_context(), _RECIPIENTS)

    assert len(fake_smtp.sendmail_calls) == 1

```

tests/services/test_report_definition_service.py:

```python
import pytest

from app.core.config import Settings, settings
from app.services.email_connection_service import EmailConnectionService
from app.services.fenergo_service import ReportSource
from app.services.report_definition_service import (
    ReportDefinition,
    ReportDefinitionService,
)
from app.services.sftp_connection_service import SFTPConnectionService


def test_get_returns_known_report_definition():
    definition = ReportDefinitionService.get("CANDERReport")
    assert definition == ReportDefinition(
        sql_file="CanadianDerivatives_OnboardingStatus_YYYYMMDD.sql",
        template_file="CanadianDerivatives_OnboardingStatus.xml",
        archive_path="GTT/Cander",
        sftp_connection="RegCentral",
    )
    assert definition.generate_marker is True


def test_generate_marker_defaults_to_true_when_omitted():
    definition = ReportDefinition(
        template_file="x.xml", sql_file="x.sql", archive_path="Test/Path"
    )
    assert definition.generate_marker is True


def test_generate_marker_can_be_explicitly_disabled():
    definition = ReportDefinition(
        template_file="x.xml",
        sql_file="x.sql",
        archive_path="Test/Path",
        generate_marker=False,
    )
    assert definition.generate_marker is False


def test_get_raises_for_unknown_report_name():
    with pytest.raises(KeyError):
        ReportDefinitionService.get("DoesNotExist")


def test_get_returns_china_gtt_report_definition():
    definition = ReportDefinitionService.get("ChinaGTTReport")
    assert definition == ReportDefinition(
        sql_file="China_OnboardingStatus_YYYYMMDD.sql",
        template_file="China_OnboardingStatus.xml",
        archive_path="GTT/China",
        sftp_connection="ClientCentralData",
    )


def test_get_returns_product_report_definition():
    definition = ReportDefinitionService.get("ProductReport")
    assert definition == ReportDefinition(
        sql_file="Product_OnboardingStatus_YYYYMMDD.sql",
        template_file="Product_OnboardingStatus.xml",
        archive_path="GTT/Product",
        sftp_connection="RegCentral",
    )


def test_get_returns_uk_product_report_definition():
    definition = ReportDefinitionService.get("UKProductReport")
    assert definition == ReportDefinition(
        sql_file="UK_Product_OnboardingStatus_YYYYMMDD.sql",
        template_file="UK_Product_OnboardingStatus.xml",
        archive_path="GTT/UKProduct",
        sftp_connection="RegCentral",
    )


def test_get_returns_fenergo_regcentral_apac_report_definition():
    definition = ReportDefinitionService.get("Fenergo_RegCentral_APAC")
    assert definition == ReportDefinition(
        sql_file="Fenergo_RegCentral_APAC.sql",
        template_file="Fenergo_RegCentral_APAC.xml",
        archive_path="RegCentral_APAC",
        sftp_connection="RegCentral",
    )


def test_get_returns_mifid_onboarding_report_definition():
    definition = ReportDefinitionService.get("MiFID_Onboarding")
    assert definition == ReportDefinition(
        sql_file="Mifid_Onboarding.sql",
        template_file="Mifid_Onboarding.xml",
        archive_path="MiFID_Onboarding",
        sftp_connection="RegCentral",
    )


def test_get_returns_regcentral_93_101_report_definition():
    definition = ReportDefinitionService.get("RegCentral_93_101")
    assert definition == ReportDefinition(
        sql_file="RegCentral_93_101.sql",
        template_file="RegCentral_93_101.xml",
        archive_path="RegCentral_93_101",
        sftp_connection="RegCentral",
    )


def test_archive_path_is_required():
    with pytest.raises(TypeError):
        ReportDefinition(template_file="x.xml", sql_file="x.sql")


def test_sftp_connection_defaults_to_none_when_omitted():
    definition = ReportDefinition(
        template_file="x.xml", sql_file="x.sql", archive_path="Test/Path"
    )
    assert definition.sftp_connection is None


def test_sql_and_template_file_paths_resolve_under_settings_paths():
    sql_path = ReportDefinitionService.sql_file_path("CANDERReport")
    template_path = ReportDefinitionService.template_file_path("CANDERReport")

    assert sql_path.name == "CanadianDerivatives_OnboardingStatus_YYYYMMDD.sql"
    assert sql_path.parent == settings.sql_query_path
    assert template_path.name == "CanadianDerivatives_OnboardingStatus.xml"
    assert template_path.parent == settings.template_path


def test_extract_templates_removed_from_settings():
    """Hard rule (CLAUDE.md #5): the registry belongs in report_definitions/ files,
    not hardcoded inside Settings. Settings is for env/secrets only."""
    assert "EXTRACT_TEMPLATES" not in Settings.model_fields


def test_report_definition_rejects_both_sql_file_and_saved_query_id():
    with pytest.raises(ValueError):
        ReportDefinition(
            template_file="x.xml",
            sql_file="x.sql",
            saved_query_id="abc-123",
            archive_path="Test/Path",
        )


def test_report_definition_rejects_neither_sql_file_nor_saved_query_id():
    with pytest.raises(ValueError):
        ReportDefinition(template_file="x.xml", archive_path="Test/Path")


def test_report_source_reads_sql_file_text_for_sql_file_based_report():
    source = ReportDefinitionService.report_source("ChinaGTTReport")

    assert source == ReportSource(
        sql_query=ReportDefinitionService.sql_file_path("ChinaGTTReport").read_text()
    )


def test_report_source_wraps_saved_query_id_for_saved_query_based_report(monkeypatch):
    saved_query_definition = ReportDefinition(
        template_file="China_GTT_Report_ExtractTemplate.xml",
        saved_query_id="saved-query-abc-123",
        archive_path="GTT/China",
    )
    monkeypatch.setitem(
        ReportDefinitionService._registry,
        "SavedQueryTestReport",
        saved_query_definition,
    )

    source = ReportDefinitionService.report_source("SavedQueryTestReport")

    assert source == ReportSource(saved_query_id="saved-query-abc-123")


def test_marker_type_defaults_to_sha256_when_omitted():
    definition = ReportDefinition(
        template_file="x.xml", sql_file="x.sql", archive_path="Test/Path"
    )
    assert definition.marker_type == "sha256"
    assert definition.output_filename_template is None


def test_marker_type_can_be_set_to_fircosoft_manifest():
    definition = ReportDefinition(
        template_file="x.xml",
        sql_file="x.sql",
        archive_path="Test/Path",
        marker_type="fircosoft_manifest",
        output_filename_template="Fircosoft_Fcore_EDL_Data_{date}.csv",
        manifest_source_appl={"providingParty": "gbm"},
        manifest_source_file_static={
            "fileExtension": "csv",
            "recordCount": "",
            "dataFileURI": "",
        },
    )
    assert definition.marker_type == "fircosoft_manifest"
    assert definition.output_filename_template == "Fircosoft_Fcore_EDL_Data_{date}.csv"


def test_non_sha256_marker_type_requires_manifest_fields():
    with pytest.raises(ValueError):
        ReportDefinition(
            template_file="x.xml",
            sql_file="x.sql",
            archive_path="Test/Path",
            marker_type="fircosoft_manifest",
        )


def test_non_sha256_marker_type_requires_record_count_and_data_file_uri_placeholders():
    """recordCount/dataFileURI must be pre-declared keys in
    manifest_source_file_static (any value) so manifest_service.py can update
    them in place and preserve whatever position they're declared at."""
    with pytest.raises(ValueError):
        ReportDefinition(
            template_file="x.xml",
            sql_file="x.sql",
            archive_path="Test/Path",
            marker_type="fircosoft_manifest",
            manifest_source_appl={"providingParty": "gbm"},
            manifest_source_file_static={"fileExtension": "csv"},
        )


def test_get_returns_edl_report_definition():
    definition = ReportDefinitionService.get("EDLReport")
    assert definition.archive_path == "EDL"
    assert definition.sftp_connection == "EDL"
    assert definition.marker_type == "fircosoft_manifest"
    assert definition.output_filename_template == "Fircosoft_Fcore_EDL_Data_{date}.csv"
    assert (
        definition.marker_filename_template == "Fircosoft_Fcore_EDL_Marker_{date}.mrk"
    )
    assert definition.manifest_source_appl["appAcronym"] == "b8fb"
    assert definition.manifest_source_file_static["fileExtension"] == "csv"


def test_get_returns_ccd_report_definition_with_new_filename_convention():
    """2026-11-10: CCD's query was reworked to 200 columns and its output filename
    moved off the default {report_name}_{date}.csv convention - see
    docs/decisions.md and docs/roadmap.md. Source files were also renamed to match
    (CCD.sql/CCD.xml -> Fenergo_CCD.sql/Fenergo_CCD.xml)."""
    definition = ReportDefinitionService.get("CCD")
    assert definition.sql_file == "Fenergo_CCD.sql"
    assert definition.template_file == "Fenergo_CCD.xml"
    assert definition.archive_path == "CCD"
    assert definition.output_filename_template == "Fenergo_CCD_{date}.csv"
    assert definition.marker_filename_template is None
    assert definition.output_timestamp_format is None


def test_get_returns_ccd_delta_report_definition():
    """CCD_Delta is the same report/query/template as CCD, independently
    schedulable (its own REPORT_NAME), but needs minute-level granularity in its
    output filename since it runs twice a day - see docs/decisions.md 2026-11-10.
    Scheduling the twice-daily Mon-Fri cadence itself is external (Airflow/K8s
    CronJob), not something this registry entry or the CLI enforces.

    sftp_connection deliberately does NOT match CCD's own - CCD's primary moved to
    DUCO (CCD now its additional connection), but CCD_Delta still goes to CCD only."""
    ccd = ReportDefinitionService.get("CCD")
    delta = ReportDefinitionService.get("CCD_Delta")
    assert delta.sql_file == ccd.sql_file
    assert delta.template_file == ccd.template_file
    assert delta.archive_path == ccd.archive_path
    assert delta.sftp_connection == "CCD"
    assert delta.output_filename_template == "Fenergo_CCD_{date}.csv"
    assert delta.output_timestamp_format == "%Y%m%d%H%M"
    # CCD_Delta goes to CCD only, not CCD's additional DUCO destination.
    assert delta.additional_sftp_connections == ()


def test_get_returns_ccd_report_definition_delivers_to_duco_and_ccd():
    """CCD's primary connection is DUCO, with CCD itself as the additional
    connection - so a DUCO delivery failure fails the run, a CCD delivery failure
    is logged but does not (see reporting_orchestrator.py's
    _deliver_to_all_connections() primary-vs-additional semantics)."""
    definition = ReportDefinitionService.get("CCD")
    assert definition.sftp_connection == "DUCO"
    assert definition.additional_sftp_connections == ("CCD",)


# Reports whose SFTP destination isn't finalized yet (may end up on RegCentral,
# ClientCentralData, or a not-yet-registered connection). Pin everything stable,
# but only require sftp_connection to be unset or a registered connection.
@pytest.mark.parametrize(
    "report_name, sql_file, template_file, archive_path",
    [
        ("CCD_Email", "CCD_Email.sql", "CCD_Email.xml", "EmailFenergoCCD"),
        (
            "Fenergo_RegCentral_EUEMIRExtract",
            "Fenergo_RegCentral_EUEMIRExtract.sql",
            "Fenergo_RegCentral_EUEMIRExtract.xml",
            "RegCentral_EUEMIRTracker",
        ),
        (
            "Fenergo_RegCentral_UKEMIRExtract",
            "Fenergo_RegCentral_UKEMIRExtract.sql",
            "Fenergo_RegCentral_UKEMIRExtract.xml",
            "RegCentral_UKEMIRTracker",
        ),
        (
            "Fenergo_RegCentral",
            "Fenergo_RegCentral.sql",
            "Fenergo_RegCentral.xml",
            "RegCentral",
        ),
        (
            "RegCentral_MiFID",
            "RegCentral_MiFID.sql",
            "RegCentral_MiFID.xml",
            "RegCentral_MiFID",
        ),
    ],
)
def test_get_returns_report_definition_with_pending_sftp_connection(
    report_name, sql_file, template_file, archive_path
):
    definition = ReportDefinitionService.get(report_name)
    assert definition.sql_file == sql_file
    assert definition.template_file == template_file
    assert definition.archive_path == archive_path
    assert definition.saved_query_id is None
    assert definition.generate_marker is True
    assert definition.marker_type == "sha256"
    assert (
        definition.sftp_connection is None
        or definition.sftp_connection in SFTPConnectionService._registry
    )


@pytest.mark.parametrize("report_name", sorted(ReportDefinitionService._registry))
def test_every_report_sftp_connection_is_unset_or_registered(report_name):
    """Catches a typo'd/unregistered SFTP_CONNECTION in any report_definitions/
    file - unset is allowed (falls back to the legacy global SFTP_* settings)."""
    connection = ReportDefinitionService.get(report_name).sftp_connection
    assert connection is None or connection in SFTPConnectionService._registry


@pytest.mark.parametrize("report_name", sorted(ReportDefinitionService._registry))
def test_every_report_additional_sftp_connections_are_registered(report_name):
    """Catches a typo'd/unregistered ADDITIONAL_SFTP_CONNECTIONS entry (e.g.
    CCD's DUCO destination) the same way the primary connection is checked."""
    for connection in ReportDefinitionService.get(
        report_name
    ).additional_sftp_connections:
        assert connection in SFTPConnectionService._registry


@pytest.mark.parametrize("report_name", sorted(ReportDefinitionService._registry))
def test_every_report_email_connection_is_none_or_registered(report_name):
    """Mirrors the SFTP registration checks above, for the new email feature."""
    connection = ReportDefinitionService.get(report_name).email_connection
    assert connection is None or connection in EmailConnectionService._registry


@pytest.mark.parametrize("report_name", sorted(ReportDefinitionService._registry))
def test_every_report_email_connection_and_template_default_to_none(report_name):
    """No real report has opted into email yet this session - purely additive
    scaffolding, zero behavior change for any current report."""
    definition = ReportDefinitionService.get(report_name)
    assert definition.email_connection is None
    assert definition.email_template is None


def test_sql_file_path_raises_clearly_for_saved_query_based_report(monkeypatch):
    saved_query_definition = ReportDefinition(
        template_file="China_GTT_Report_ExtractTemplate.xml",
        saved_query_id="saved-query-abc-123",
        archive_path="GTT/China",
    )
    monkeypatch.setitem(
        ReportDefinitionService._registry,
        "SavedQueryTestReport",
        saved_query_definition,
    )

    with pytest.raises(ValueError):
        ReportDefinitionService.sql_file_path("SavedQueryTestReport")


```

tests/test_cli.py:

```python
from dataclasses import dataclass
from typing import Optional

import sqlalchemy.exc
from typer.testing import CliRunner

from app.services.polling_service import PollResult
from app.services.reporting_orchestrator import UtilityOperationResult
from app.cli import _format_cli_error, app

runner = CliRunner()


@dataclass
class FakeExecution:
    execution_id: str
    output_file_path: Optional[str] = None
    fenergo_report_id: Optional[str] = None
    downloaded_file_path: Optional[str] = None
    status: str = "SFTP_COMPLETED"


def test_run_report_success_prints_completed_and_exits_zero(monkeypatch):
    async def fake_run_report(
        self,
        report_name,
        generate_marker=None,
        sftp=None,
        local_destination=None,
        track=True,
        send_email=None,
    ):
        assert report_name == "ChinaGTTReport"
        return FakeExecution(
            execution_id="exec-1", output_file_path="downloads/out.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.run_report", fake_run_report, raising=True
    )

    result = runner.invoke(app, ["run-report", "ChinaGTTReport"])

    assert result.exit_code == 0
    assert "SFTP_COMPLETED" in result.stdout
    assert "exec-1" in result.stdout
    assert "downloads/out.csv" in result.stdout


def test_run_report_no_track_threads_flag_and_omits_execution_id(monkeypatch):
    calls = []

    async def fake_run_report(
        self,
        report_name,
        generate_marker=None,
        sftp=None,
        local_destination=None,
        track=True,
        send_email=None,
    ):
        calls.append(track)
        return FakeExecution(
            execution_id="exec-untracked-1", output_file_path="downloads/out.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.run_report", fake_run_report, raising=True
    )

    result = runner.invoke(app, ["run-report", "ChinaGTTReport", "--no-track"])

    assert result.exit_code == 0
    assert calls == [False]
    assert "untracked" in result.stdout
    assert "exec-untracked-1" not in result.stdout


def test_run_report_prints_transformed_status_when_delivery_skipped(monkeypatch):
    async def fake_run_report(
        self,
        report_name,
        generate_marker=None,
        sftp=None,
        local_destination=None,
        track=True,
        send_email=None,
    ):
        assert sftp is False
        return FakeExecution(
            execution_id="exec-1",
            output_file_path="downloads/out.csv",
            status="TRANSFORMED",
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.run_report", fake_run_report, raising=True
    )

    result = runner.invoke(app, ["run-report", "ChinaGTTReport", "--no-sftp"])

    assert result.exit_code == 0
    assert "TRANSFORMED" in result.stdout
    assert "SFTP_COMPLETED" not in result.stdout


def test_run_report_threads_output_path_option(monkeypatch, tmp_path):
    calls = []

    async def fake_run_report(
        self,
        report_name,
        generate_marker=None,
        sftp=None,
        local_destination=None,
        track=True,
        send_email=None,
    ):
        calls.append((sftp, local_destination))
        return FakeExecution(
            execution_id="exec-1", output_file_path="downloads/out.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.run_report", fake_run_report, raising=True
    )

    result = runner.invoke(
        app,
        ["run-report", "ChinaGTTReport", "--output-path", str(tmp_path / "out")],
    )

    assert result.exit_code == 0
    assert calls == [(None, tmp_path / "out")]


def test_run_report_no_email_flag_threads_send_email_false(monkeypatch):
    calls = []

    async def fake_run_report(
        self,
        report_name,
        generate_marker=None,
        sftp=None,
        local_destination=None,
        track=True,
        send_email=None,
    ):
        calls.append(send_email)
        return FakeExecution(
            execution_id="exec-1", output_file_path="downloads/out.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.run_report", fake_run_report, raising=True
    )

    result = runner.invoke(app, ["run-report", "ChinaGTTReport", "--no-email"])

    assert result.exit_code == 0
    assert calls == [False]


def test_run_report_email_flag_omitted_passes_none(monkeypatch):
    calls = []

    async def fake_run_report(
        self,
        report_name,
        generate_marker=None,
        sftp=None,
        local_destination=None,
        track=True,
        send_email=None,
    ):
        calls.append(send_email)
        return FakeExecution(
            execution_id="exec-1", output_file_path="downloads/out.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.run_report", fake_run_report, raising=True
    )

    result = runner.invoke(app, ["run-report", "ChinaGTTReport"])

    assert result.exit_code == 0
    assert calls == [None]


def test_run_report_failure_prints_failed_and_exits_nonzero(monkeypatch):
    async def fake_run_report(
        self,
        report_name,
        generate_marker=None,
        sftp=None,
        local_destination=None,
        track=True,
        send_email=None,
    ):
        raise RuntimeError("simulated pipeline failure")

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.run_report", fake_run_report, raising=True
    )

    result = runner.invoke(app, ["run-report", "ChinaGTTReport"])

    assert result.exit_code == 1
    assert "FAILED" in result.stdout
    assert "simulated pipeline failure" in result.stdout


def test_run_report_threads_no_generate_marker_flag_into_orchestrator_call(monkeypatch):
    calls = []

    async def fake_run_report(
        self,
        report_name,
        generate_marker=None,
        sftp=None,
        local_destination=None,
        track=True,
        send_email=None,
    ):
        calls.append((report_name, generate_marker))
        return FakeExecution(
            execution_id="exec-1", output_file_path="downloads/out.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.run_report", fake_run_report, raising=True
    )

    result = runner.invoke(
        app, ["run-report", "ChinaGTTReport", "--no-generate-marker"]
    )

    assert result.exit_code == 0
    assert calls == [("ChinaGTTReport", False)]


def test_run_report_generate_marker_flag_defaults_to_none_when_omitted(monkeypatch):
    calls = []

    async def fake_run_report(
        self,
        report_name,
        generate_marker=None,
        sftp=None,
        local_destination=None,
        track=True,
        send_email=None,
    ):
        calls.append((report_name, generate_marker))
        return FakeExecution(
            execution_id="exec-1", output_file_path="downloads/out.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.run_report", fake_run_report, raising=True
    )

    result = runner.invoke(app, ["run-report", "ChinaGTTReport"])

    assert result.exit_code == 0
    assert calls == [("ChinaGTTReport", None)]


def test_transform_report_success_prints_completed_and_exits_zero(
    monkeypatch, tmp_path
):
    input_csv = tmp_path / "existing.csv"
    input_csv.write_text("a,b\n1,2\n")

    async def fake_transform_existing_csv(
        self,
        report_name,
        input_csv_path,
        generate_marker=None,
        execution_id=None,
        sftp=None,
        local_destination=None,
    ):
        assert report_name == "ChinaGTTReport"
        assert input_csv_path == input_csv
        return UtilityOperationResult(
            execution_id="exec-2", output_path="downloads/transformed.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.transform_existing_csv",
        fake_transform_existing_csv,
        raising=True,
    )

    result = runner.invoke(app, ["transform-report", "ChinaGTTReport", str(input_csv)])

    assert result.exit_code == 0
    assert "COMPLETED" in result.stdout
    assert "exec-2" in result.stdout


def test_transform_report_threads_execution_id_option(monkeypatch, tmp_path):
    input_csv = tmp_path / "existing.csv"
    input_csv.write_text("a,b\n1,2\n")
    calls = []

    async def fake_transform_existing_csv(
        self,
        report_name,
        input_csv_path,
        generate_marker=None,
        execution_id=None,
        sftp=None,
        local_destination=None,
    ):
        calls.append(execution_id)
        return UtilityOperationResult(
            execution_id=execution_id, output_path="downloads/transformed.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.transform_existing_csv",
        fake_transform_existing_csv,
        raising=True,
    )

    result = runner.invoke(
        app,
        [
            "transform-report",
            "ChinaGTTReport",
            str(input_csv),
            "--execution-id",
            "exec-9",
        ],
    )

    assert result.exit_code == 0
    assert calls == ["exec-9"]
    assert "exec-9" in result.stdout


def test_transform_report_threads_sftp_and_output_path_options(monkeypatch, tmp_path):
    input_csv = tmp_path / "existing.csv"
    input_csv.write_text("a,b\n1,2\n")
    calls = []

    async def fake_transform_existing_csv(
        self,
        report_name,
        input_csv_path,
        generate_marker=None,
        execution_id=None,
        sftp=None,
        local_destination=None,
    ):
        calls.append((sftp, local_destination))
        return UtilityOperationResult(
            execution_id=None, output_path="downloads/transformed.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.transform_existing_csv",
        fake_transform_existing_csv,
        raising=True,
    )

    result = runner.invoke(
        app,
        [
            "transform-report",
            "ChinaGTTReport",
            str(input_csv),
            "--no-sftp",
            "--output-path",
            str(tmp_path / "out"),
        ],
    )

    assert result.exit_code == 0
    assert calls == [(False, tmp_path / "out")]


def test_transform_report_without_execution_id_prints_untracked(monkeypatch, tmp_path):
    input_csv = tmp_path / "existing.csv"
    input_csv.write_text("a,b\n1,2\n")

    async def fake_transform_existing_csv(
        self,
        report_name,
        input_csv_path,
        generate_marker=None,
        execution_id=None,
        sftp=None,
        local_destination=None,
    ):
        return UtilityOperationResult(
            execution_id=None, output_path="downloads/transformed.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.transform_existing_csv",
        fake_transform_existing_csv,
        raising=True,
    )

    result = runner.invoke(app, ["transform-report", "ChinaGTTReport", str(input_csv)])

    assert result.exit_code == 0
    assert "untracked" in result.stdout


def test_transform_report_failure_prints_failed_and_exits_nonzero(
    monkeypatch, tmp_path
):
    input_csv = tmp_path / "existing.csv"
    input_csv.write_text("a,b\n1,2\n")

    async def fake_transform_existing_csv(
        self,
        report_name,
        input_csv_path,
        generate_marker=None,
        execution_id=None,
        sftp=None,
        local_destination=None,
    ):
        raise RuntimeError("simulated transform failure")

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.transform_existing_csv",
        fake_transform_existing_csv,
        raising=True,
    )

    result = runner.invoke(app, ["transform-report", "ChinaGTTReport", str(input_csv)])

    assert result.exit_code == 1
    assert "FAILED" in result.stdout
    assert "simulated transform failure" in result.stdout


def test_create_marker_success_prints_completed_and_exits_zero(monkeypatch, tmp_path):
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")

    def fake_generate_marker_for_file(
        self, file_path, execution_id=None, sftp=None, local_destination=None
    ):
        assert file_path == source_file
        return UtilityOperationResult(
            execution_id="exec-3", output_path=f"{source_file}.mrk"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.generate_marker_for_file",
        fake_generate_marker_for_file,
        raising=True,
    )

    result = runner.invoke(app, ["create-marker", str(source_file)])

    assert result.exit_code == 0
    assert "COMPLETED" in result.stdout
    assert "exec-3" in result.stdout


def test_create_marker_threads_sftp_and_output_path_options(monkeypatch, tmp_path):
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")
    calls = []

    def fake_generate_marker_for_file(
        self, file_path, execution_id=None, sftp=None, local_destination=None
    ):
        calls.append((sftp, local_destination))
        return UtilityOperationResult(
            execution_id=None, output_path=f"{source_file}.mrk"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.generate_marker_for_file",
        fake_generate_marker_for_file,
        raising=True,
    )

    result = runner.invoke(
        app,
        [
            "create-marker",
            str(source_file),
            "--no-sftp",
            "--output-path",
            str(tmp_path / "out"),
        ],
    )

    assert result.exit_code == 0
    assert calls == [(False, tmp_path / "out")]


def test_create_marker_failure_prints_failed_and_exits_nonzero(monkeypatch, tmp_path):
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")

    def fake_generate_marker_for_file(
        self, file_path, execution_id=None, sftp=None, local_destination=None
    ):
        raise RuntimeError("simulated marker failure")

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.generate_marker_for_file",
        fake_generate_marker_for_file,
        raising=True,
    )

    result = runner.invoke(app, ["create-marker", str(source_file)])

    assert result.exit_code == 1
    assert "FAILED" in result.stdout
    assert "simulated marker failure" in result.stdout


def test_submit_success_prints_execution_id_and_fenergo_report_id(monkeypatch):
    async def fake_submit_report(self, report_name):
        assert report_name == "ChinaGTTReport"
        return FakeExecution(execution_id="exec-4", fenergo_report_id="FEN-999")

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.submit_report", fake_submit_report, raising=True
    )

    result = runner.invoke(app, ["submit", "ChinaGTTReport"])

    assert result.exit_code == 0
    assert "exec-4" in result.stdout
    assert "FEN-999" in result.stdout


def test_submit_failure_prints_failed_and_exits_nonzero(monkeypatch):
    async def fake_submit_report(self, report_name):
        raise RuntimeError("simulated submit failure")

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.submit_report", fake_submit_report, raising=True
    )

    result = runner.invoke(app, ["submit", "ChinaGTTReport"])

    assert result.exit_code == 1
    assert "FAILED" in result.stdout
    assert "simulated submit failure" in result.stdout


def test_poll_success_prints_presigned_url(monkeypatch):
    async def fake_poll_execution(self, execution_id, once=False):
        assert execution_id == "exec-4"
        return PollResult(
            status="Completed", presigned_url="https://example.test/x.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.poll_execution",
        fake_poll_execution,
        raising=True,
    )

    result = runner.invoke(app, ["poll", "exec-4"])

    assert result.exit_code == 0
    assert "https://example.test/x.csv" in result.stdout


def test_poll_failure_prints_failed_and_exits_nonzero(monkeypatch):
    async def fake_poll_execution(self, execution_id, once=False):
        raise RuntimeError("simulated poll failure")

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.poll_execution",
        fake_poll_execution,
        raising=True,
    )

    result = runner.invoke(app, ["poll", "exec-4"])

    assert result.exit_code == 1
    assert "FAILED" in result.stdout
    assert "simulated poll failure" in result.stdout


def test_poll_once_flag_threads_through_to_orchestrator(monkeypatch):
    calls = []

    async def fake_poll_execution(self, execution_id, once=False):
        calls.append((execution_id, once))
        return PollResult(
            status="Completed", presigned_url="https://example.test/x.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.poll_execution",
        fake_poll_execution,
        raising=True,
    )

    result = runner.invoke(app, ["poll", "exec-4", "--once"])

    assert result.exit_code == 0
    assert calls == [("exec-4", True)]


def test_poll_once_pending_status_prints_pending_and_exits_nonzero_not_failed(
    monkeypatch,
):
    async def fake_poll_execution(self, execution_id, once=False):
        return PollResult(status="Pending")

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.poll_execution",
        fake_poll_execution,
        raising=True,
    )

    result = runner.invoke(app, ["poll", "exec-4", "--once"])

    assert result.exit_code == 1
    assert "PENDING" in result.stdout
    assert "FAILED" not in result.stdout
    assert "status=Pending" in result.stdout


def test_poll_once_completed_exits_zero(monkeypatch):
    async def fake_poll_execution(self, execution_id, once=False):
        return PollResult(
            status="Completed", presigned_url="https://example.test/x.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.poll_execution",
        fake_poll_execution,
        raising=True,
    )

    result = runner.invoke(app, ["poll", "exec-4", "--once"])

    assert result.exit_code == 0
    assert "COMPLETED" in result.stdout
    assert "https://example.test/x.csv" in result.stdout


def test_download_success_prints_downloaded_file_path(monkeypatch):
    async def fake_download_execution(self, execution_id, presigned_url):
        assert execution_id == "exec-4"
        assert presigned_url == "https://example.test/x.csv"
        return FakeExecution(
            execution_id="exec-4", downloaded_file_path="downloads/x.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.download_execution",
        fake_download_execution,
        raising=True,
    )

    result = runner.invoke(app, ["download", "exec-4", "https://example.test/x.csv"])

    assert result.exit_code == 0
    assert "downloads/x.csv" in result.stdout


def test_download_failure_prints_failed_and_exits_nonzero(monkeypatch):
    async def fake_download_execution(self, execution_id, presigned_url):
        raise RuntimeError("simulated download failure")

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.download_execution",
        fake_download_execution,
        raising=True,
    )

    result = runner.invoke(app, ["download", "exec-4", "https://example.test/x.csv"])

    assert result.exit_code == 1
    assert "FAILED" in result.stdout
    assert "simulated download failure" in result.stdout


def test_transform_success_prints_output(monkeypatch):
    async def fake_transform_execution(self, execution_id):
        assert execution_id == "exec-4"
        return FakeExecution(
            execution_id="exec-4", output_file_path="downloads/out.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.transform_execution",
        fake_transform_execution,
        raising=True,
    )

    result = runner.invoke(app, ["transform", "exec-4"])

    assert result.exit_code == 0
    assert "downloads/out.csv" in result.stdout


def test_transform_failure_prints_failed_and_exits_nonzero(monkeypatch):
    async def fake_transform_execution(self, execution_id):
        raise RuntimeError("simulated transform failure")

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.transform_execution",
        fake_transform_execution,
        raising=True,
    )

    result = runner.invoke(app, ["transform", "exec-4"])

    assert result.exit_code == 1
    assert "FAILED" in result.stdout
    assert "simulated transform failure" in result.stdout


def test_deliver_success_prints_remote_path(monkeypatch, tmp_path):
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")

    def fake_deliver_file(
        self, local_path, target="success", remote_filename=None, execution_id=None
    ):
        assert local_path == source_file
        assert target == "success"
        assert remote_filename is None
        return UtilityOperationResult(
            execution_id="exec-5", output_path="success/arbitrary.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.deliver_file", fake_deliver_file, raising=True
    )

    result = runner.invoke(app, ["deliver", str(source_file)])

    assert result.exit_code == 0
    assert "success/arbitrary.csv" in result.stdout


def test_deliver_threads_target_and_remote_filename_options(monkeypatch, tmp_path):
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")
    calls = []

    def fake_deliver_file(
        self, local_path, target="success", remote_filename=None, execution_id=None
    ):
        calls.append((local_path, target, remote_filename))
        return UtilityOperationResult(
            execution_id="exec-5", output_path="error/renamed.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.deliver_file", fake_deliver_file, raising=True
    )

    result = runner.invoke(
        app,
        [
            "deliver",
            str(source_file),
            "--target",
            "error",
            "--remote-filename",
            "renamed.csv",
        ],
    )

    assert result.exit_code == 0
    assert calls == [(source_file, "error", "renamed.csv")]


def test_deliver_failure_prints_failed_and_exits_nonzero(monkeypatch, tmp_path):
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")

    def fake_deliver_file(
        self, local_path, target="success", remote_filename=None, execution_id=None
    ):
        raise RuntimeError("simulated deliver failure")

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.deliver_file", fake_deliver_file, raising=True
    )

    result = runner.invoke(app, ["deliver", str(source_file)])

    assert result.exit_code == 1
    assert "FAILED" in result.stdout
    assert "simulated deliver failure" in result.stdout


def test_deliver_threads_execution_id_option(monkeypatch, tmp_path):
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")
    calls = []

    def fake_deliver_file(
        self, local_path, target="success", remote_filename=None, execution_id=None
    ):
        calls.append(execution_id)
        return UtilityOperationResult(
            execution_id=execution_id, output_path="success/arbitrary.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.deliver_file", fake_deliver_file, raising=True
    )

    result = runner.invoke(
        app, ["deliver", str(source_file), "--execution-id", "exec-9"]
    )

    assert result.exit_code == 0
    assert calls == ["exec-9"]
    assert "exec-9" in result.stdout


def test_deliver_without_execution_id_prints_untracked(monkeypatch, tmp_path):
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")

    def fake_deliver_file(
        self, local_path, target="success", remote_filename=None, execution_id=None
    ):
        return UtilityOperationResult(
            execution_id=None, output_path="success/arbitrary.csv"
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.deliver_file", fake_deliver_file, raising=True
    )

    result = runner.invoke(app, ["deliver", str(source_file)])

    assert result.exit_code == 0
    assert "untracked" in result.stdout


def test_format_cli_error_hides_raw_sqlalchemy_error_text():
    exc = sqlalchemy.exc.OperationalError(
        "SELECT 1", {}, Exception("no such table: report_execution")
    )

    message = _format_cli_error(exc)

    assert "sqlite" not in message.lower()
    assert "no such table" not in message.lower()
    assert "database" in message.lower()


def test_format_cli_error_preserves_non_database_errors():
    assert _format_cli_error(ValueError("something else failed")) == (
        "something else failed"
    )


def test_run_report_hides_database_error_details(monkeypatch):
    async def fake_run_report(
        self,
        report_name,
        generate_marker=None,
        sftp=None,
        local_destination=None,
        track=True,
        send_email=None,
    ):
        raise sqlalchemy.exc.OperationalError(
            "SELECT 1", {}, Exception("no such table: report_execution")
        )

    monkeypatch.setattr(
        "app.cli.ReportingOrchestrator.run_report", fake_run_report, raising=True
    )

    result = runner.invoke(app, ["run-report", "ChinaGTTReport"])

    assert result.exit_code == 1
    assert "FAILED" in result.stdout
    assert "sqlite" not in result.stdout.lower()
    assert "no such table" not in result.stdout.lower()

```

tests/services/test_reporting_orchestrator.py:

```python
import dataclasses
import hashlib
import json
from datetime import datetime, timezone
from pathlib import Path

import pytest

from app.core.config import settings
from app.core.logging import log
from app.models.execution import ExecutionStatus
from app.services import execution_service
from app.services.delivery_service import (
    DeliveryConfigError,
    DeliveryError,
    DeliveryResult,
)
from app.services.download_service import DownloadResult
from app.services.fenergo_service import StatusResult, SubmitResult
from app.services.notification_service import NotificationError
from app.services.report_definition_service import (
    ReportDefinition,
    ReportDefinitionService,
)
from app.services.reporting_orchestrator import (
    OrchestrationError,
    ReportingOrchestrator,
    UtilityOperationResult,
)
from app.services.sftp_connection_service import SFTPConnectionService

CHINA_GTT_CSV = (
    "Fenergo ID,Client Name,LEI,Global Risk Rating,Scheduled Review Date,"
    "China Risk Rating,China Risk Rating (Override),China Next Review Date,"
    "China Next Review Date (Override),China Comments,Country of Incorporation,"
    "Product Category,Product Type,Booking Entity,Arranging Entity,Product ID\n"
    "1,Acme Corp,LEI123,High,2026-01-01,Medium,,2026-06-01,,,China,FamilyA,"
    "TypeA,EntityA,EntityB,PROD-1\n"
)


class FakeFenergoService:
    def __init__(
        self, status="Completed", presigned_url="https://example.test/report.csv"
    ):
        self.status = status
        self.presigned_url = presigned_url
        self.submit_calls = []

    async def submit(self, source, description):
        self.submit_calls.append((source, description))
        return SubmitResult(report_id="FEN-123")

    async def check_status(self, report_id):
        return StatusResult(status=self.status, presigned_url=self.presigned_url)


class FakeDownloadService:
    def __init__(self, csv_content=CHINA_GTT_CSV):
        self._csv_content = csv_content
        self.download_calls = []

    async def download(self, presigned_url, destination_filename):
        self.download_calls.append((presigned_url, destination_filename))
        path = settings.download_path / destination_filename
        path.parent.mkdir(parents=True, exist_ok=True)
        path.write_text(self._csv_content)
        return DownloadResult(local_path=path, size_bytes=len(self._csv_content))


class FailingDownloadService:
    async def download(self, presigned_url, destination_filename):
        raise RuntimeError("simulated download failure")


class FakeDeliveryService:
    def __init__(self, fail: bool = False, fail_for_directory: str = None):
        self.deliver_calls = []
        self._fail = fail
        self._fail_for_directory = fail_for_directory

    def deliver(
        self, local_path, remote_directory, remote_filename=None, connection=None
    ):
        self.deliver_calls.append((local_path, remote_directory, connection))
        if self._fail or remote_directory == self._fail_for_directory:
            raise DeliveryError("simulated delivery failure")
        return DeliveryResult(
            remote_path=f"{remote_directory}/{local_path.name}",
            size_bytes=local_path.stat().st_size,
            delivered_at=datetime.now(timezone.utc),
        )


class FakeNotificationService:
    def __init__(self, fail: bool = False):
        self.send_calls = []
        self._fail = fail

    def send(self, context, recipients, template_filename=None):
        self.send_calls.append((context, recipients, template_filename))
        if self._fail:
            raise NotificationError("simulated notification failure")


def _sftp_env_prefix(report_name: str = "ChinaGTTReport") -> str:
    """SFTP_<NAME>_ prefix for whatever connection report_name currently
    declares - asserts it's a registered connection rather than assuming one."""
    connection_name = ReportDefinitionService.get(report_name).sftp_connection
    assert connection_name in SFTPConnectionService._registry
    return f"SFTP_{connection_name.upper()}_"


@pytest.fixture(autouse=True)
def _isolated_download_folder(tmp_path, monkeypatch):
    monkeypatch.setattr(settings, "DOWNLOAD_FOLDER", str(tmp_path / "downloads"))
    monkeypatch.setattr(settings, "SFTP_SUCCESS_DIRECTORY", "success")
    monkeypatch.setattr(settings, "AUDIT_ROOT", None)
    prefix = _sftp_env_prefix()
    monkeypatch.setenv(prefix + "HOST", "test-host")
    monkeypatch.setenv(prefix + "USERNAME", "test-user")
    monkeypatch.setenv(prefix + "PRIVATE_KEY_PATH", "/test/key")
    monkeypatch.setenv(prefix + "REMOTE_FOLDER", "./ChinaGTTReportTest")
    monkeypatch.delenv(prefix + "MARKER_REMOTE_FOLDER", raising=False)


def _seed_full_run_execution(report_name="ChinaGTTReport", downloaded_file_path=None):
    """Seeds a real FULL_RUN execution the way submit->download would leave it -
    the shape every linked utility-flow test needs to attach to."""
    execution = execution_service.create_execution(report_name)
    execution_service.mark_submitted(execution.execution_id, "FEN-123")
    if downloaded_file_path is not None:
        execution_service.mark_downloaded(
            execution.execution_id, str(downloaded_file_path)
        )
    return execution


async def test_run_report_full_success_sequences_all_steps_and_completes(db):
    fenergo = FakeFenergoService()
    download = FakeDownloadService()
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=fenergo, download_service=download, delivery_service=delivery
    )

    execution = await orchestrator.run_report("ChinaGTTReport")

    assert execution.status == ExecutionStatus.SFTP_COMPLETED.value
    assert execution.fenergo_report_id == "FEN-123"
    assert execution.output_file_path is not None

    output_path = Path(execution.output_file_path)
    assert output_path.exists()
    content = output_path.read_text()
    assert "Fenergo ID" in content
    assert "TypeA" in content

    marker_path = output_path.with_suffix(output_path.suffix + ".mrk")
    assert marker_path.exists()

    assert (
        marker_path.read_text().strip()
        == hashlib.sha256(output_path.read_bytes()).hexdigest()
    )

    assert len(delivery.deliver_calls) == 2
    delivered_paths = {call[0] for call in delivery.deliver_calls}
    assert delivered_paths == {output_path, marker_path}
    # Delivery goes to the report's own connection remote_folder, not the
    # legacy global SFTP_SUCCESS_DIRECTORY.
    assert all(call[1] == "./ChinaGTTReportTest" for call in delivery.deliver_calls)
    assert all(
        call[2] is not None and call[2].host == "test-host"
        for call in delivery.deliver_calls
    )


async def test_run_report_uses_fircosoft_manifest_and_output_filename_template_when_configured(
    db, monkeypatch
):
    """A report whose registry entry opts into marker_type="fircosoft_manifest"
    gets a structured JSON manifest instead of a SHA256 checksum, and its output
    filename follows output_filename_template instead of the usual
    {report_name}_{date}.csv convention - the EDLReport shape, exercised here
    against ChinaGTTReport's already-real template/SQL for test isolation."""
    manifest_definition = dataclasses.replace(
        ReportDefinitionService.get("ChinaGTTReport"),
        marker_type="fircosoft_manifest",
        output_filename_template="Fircosoft_Fcore_EDL_Data_{date}.csv",
        manifest_source_appl={"providingParty": "gbm", "appAcronym": "b8fb"},
        manifest_source_file_static={
            "ingestMetadata": "Fircosoft_EDL_Metadata_V8.xml",
            "recordCount": "",
            "fileExtension": "csv",
            "dataFileURI": "",
        },
    )
    monkeypatch.setitem(
        ReportDefinitionService._registry, "ChinaGTTReport", manifest_definition
    )

    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
    )

    execution = await orchestrator.run_report("ChinaGTTReport")

    output_path = Path(execution.output_file_path)
    today = datetime.now(timezone.utc).strftime("%Y%m%d")
    assert output_path.name == f"Fircosoft_Fcore_EDL_Data_{today}.csv"

    marker_path = output_path.with_suffix(output_path.suffix + ".mrk")
    assert marker_path.exists()
    manifest = json.loads(marker_path.read_text())
    assert manifest["specVersion"] == "2.0"
    assert manifest["sourceAppl"]["appAcronym"] == "b8fb"
    assert manifest["sourceFiles"][0]["dataFileURI"] == output_path.name
    assert (
        manifest["sourceFiles"][0]["recordCount"] == "1"
    )  # CHINA_GTT_CSV has 1 data row


async def test_run_report_uses_marker_filename_template_when_configured(
    db, monkeypatch
):
    """EDL's shape: marker_filename_template gives the marker its own full
    filename (e.g. "..._Marker_{date}.csv") instead of <output>.mrk."""
    manifest_definition = dataclasses.replace(
        ReportDefinitionService.get("ChinaGTTReport"),
        marker_type="fircosoft_manifest",
        output_filename_template="Fircosoft_Fcore_EDL_Data_{date}.csv",
        marker_filename_template="Fircosoft_Fcore_EDL_Marker_{date}.csv",
        manifest_source_appl={"providingParty": "gbm", "appAcronym": "b8fb"},
        manifest_source_file_static={
            "ingestMetadata": "Fircosoft_EDL_Metadata_V8.xml",
            "recordCount": "",
            "fileExtension": "csv",
            "dataFileURI": "",
        },
    )
    monkeypatch.setitem(
        ReportDefinitionService._registry, "ChinaGTTReport", manifest_definition
    )

    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
    )

    execution = await orchestrator.run_report("ChinaGTTReport")

    output_path = Path(execution.output_file_path)
    today = datetime.now(timezone.utc).strftime("%Y%m%d")
    marker_path = output_path.parent / f"Fircosoft_Fcore_EDL_Marker_{today}.csv"
    assert marker_path.exists()
    assert not Path(str(output_path) + ".mrk").exists()
    manifest = json.loads(marker_path.read_text())
    assert manifest["sourceFiles"][0]["dataFileURI"] == output_path.name


async def test_run_report_uses_minute_granular_timestamp_when_output_timestamp_format_set(
    db, monkeypatch
):
    """CCD_Delta's shape (docs/decisions.md 2026-11-10): a report definition can
    opt into a finer-grained output_timestamp_format (e.g. "%Y%m%d%H%M") instead
    of _timestamp()'s shared default ("%Y%m%d", deliberately date-only since
    2026-09-01 - see that method's docstring). Exercised against ChinaGTTReport's
    already-real template/SQL for test isolation, same pattern as the Fircosoft
    test above."""
    delta_definition = dataclasses.replace(
        ReportDefinitionService.get("ChinaGTTReport"),
        output_filename_template="Fenergo_CCD_{date}.csv",
        output_timestamp_format="%Y%m%d%H%M",
    )
    monkeypatch.setitem(
        ReportDefinitionService._registry, "ChinaGTTReport", delta_definition
    )

    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
    )

    before = datetime.now(timezone.utc).strftime("%Y%m%d%H%M")
    execution = await orchestrator.run_report("ChinaGTTReport")
    after = datetime.now(timezone.utc).strftime("%Y%m%d%H%M")

    output_path = Path(execution.output_file_path)
    assert output_path.name in (
        f"Fenergo_CCD_{before}.csv",
        f"Fenergo_CCD_{after}.csv",
    )


async def test_run_report_delivers_marker_to_its_own_remote_folder_when_configured(
    db, monkeypatch
):
    """A connection's marker_remote_folder (net new - see SFTP_EDL) lets the
    marker artifact land in a different remote folder than the primary output.
    Exercised here against ChinaGTTReport's connection for isolation, since
    EDLReport's own real SQL/wiring isn't this test's concern."""
    monkeypatch.setenv(
        _sftp_env_prefix() + "MARKER_REMOTE_FOLDER",
        "./ChinaGTTReportTest/marker",
    )
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=delivery,
    )

    await orchestrator.run_report("ChinaGTTReport")

    assert len(delivery.deliver_calls) == 2
    directories = {call[1] for call in delivery.deliver_calls}
    assert directories == {
        "./ChinaGTTReportTest",
        "./ChinaGTTReportTest/marker",
    }


def _set_duco_env(monkeypatch):
    monkeypatch.setenv("SFTP_DUCO_HOST", "duco-host")
    monkeypatch.setenv("SFTP_DUCO_USERNAME", "duco-user")
    monkeypatch.setenv("SFTP_DUCO_PRIVATE_KEY_PATH", "/test/duco-key")
    monkeypatch.setenv("SFTP_DUCO_REMOTE_FOLDER", "./DucoTest")
    monkeypatch.delenv("SFTP_DUCO_MARKER_REMOTE_FOLDER", raising=False)


async def test_run_report_delivers_output_and_marker_to_additional_sftp_connection(
    db, monkeypatch
):
    """CCD's shape (CCD + DUCO): additional_sftp_connections fans a report's
    output and marker out to every extra connection, each getting its own
    DELIVER file_processing row, not just the primary."""
    _set_duco_env(monkeypatch)
    definition = dataclasses.replace(
        ReportDefinitionService.get("ChinaGTTReport"),
        additional_sftp_connections=("DUCO",),
    )
    monkeypatch.setitem(ReportDefinitionService._registry, "ChinaGTTReport", definition)
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=delivery,
    )

    execution = await orchestrator.run_report("ChinaGTTReport")

    assert len(delivery.deliver_calls) == 4
    directories = {call[1] for call in delivery.deliver_calls}
    assert directories == {"./ChinaGTTReportTest", "./DucoTest"}

    records = execution_service.list_file_processing(execution.execution_id)
    deliver_records = [r for r in records if r.processing_step == "DELIVER"]
    assert len(deliver_records) == 4
    output_name = Path(execution.output_file_path).name
    assert {r.output_file_path for r in deliver_records} == {
        f"./ChinaGTTReportTest/{output_name}",
        f"./DucoTest/{output_name}",
        f"./ChinaGTTReportTest/{output_name}.mrk",
        f"./DucoTest/{output_name}.mrk",
    }


async def test_run_report_fails_whole_run_when_primary_sftp_connection_delivery_fails(
    db, monkeypatch
):
    """Fail-fast still applies to the primary (CCD) connection - only an
    additional connection's failure is tolerated (see the test below)."""
    _set_duco_env(monkeypatch)
    definition = dataclasses.replace(
        ReportDefinitionService.get("ChinaGTTReport"),
        additional_sftp_connections=("DUCO",),
    )
    monkeypatch.setitem(ReportDefinitionService._registry, "ChinaGTTReport", definition)
    delivery = FakeDeliveryService(fail_for_directory="./ChinaGTTReportTest")
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=delivery,
    )

    with pytest.raises(DeliveryError):
        await orchestrator.run_report("ChinaGTTReport")

    execution = _all_executions()[-1]
    assert execution.status == ExecutionStatus.FAILED.value
    assert execution.failure_stage == "DELIVER"


async def test_run_report_succeeds_when_additional_sftp_connection_delivery_fails(
    db, monkeypatch
):
    """An additional (DUCO) connection failing is logged and recorded FAILED,
    but doesn't fail the run - the primary (CCD) destination already succeeded
    and that's enough."""
    _set_duco_env(monkeypatch)
    definition = dataclasses.replace(
        ReportDefinitionService.get("ChinaGTTReport"),
        additional_sftp_connections=("DUCO",),
    )
    monkeypatch.setitem(ReportDefinitionService._registry, "ChinaGTTReport", definition)
    delivery = FakeDeliveryService(fail_for_directory="./DucoTest")
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=delivery,
    )

    execution = await orchestrator.run_report("ChinaGTTReport")

    assert execution.status == ExecutionStatus.SFTP_COMPLETED.value
    output_name = Path(execution.output_file_path).name

    records = execution_service.list_file_processing(execution.execution_id)
    deliver_records = [r for r in records if r.processing_step == "DELIVER"]
    completed = [r for r in deliver_records if r.status == "COMPLETED"]
    failed = [r for r in deliver_records if r.status == "FAILED"]
    assert len(completed) == 2  # CCD output + CCD marker
    assert len(failed) == 2  # DUCO output + DUCO marker
    assert {r.output_file_path for r in completed} == {
        f"./ChinaGTTReportTest/{output_name}",
        f"./ChinaGTTReportTest/{output_name}.mrk",
    }
    assert all(r.error_message for r in failed)


async def test_run_report_untracked_delivers_to_additional_sftp_connection_without_db_rows(
    monkeypatch,
):
    """track=False still fans out to every additional connection, but (like
    the primary) writes zero execution_service rows for any of them."""
    _set_duco_env(monkeypatch)
    definition = dataclasses.replace(
        ReportDefinitionService.get("ChinaGTTReport"),
        additional_sftp_connections=("DUCO",),
    )
    monkeypatch.setitem(ReportDefinitionService._registry, "ChinaGTTReport", definition)

    def _fail(*args, **kwargs):
        raise AssertionError("execution_service must not be called when track=False")

    for name in ("create_execution", "record_file_processing"):
        monkeypatch.setattr(execution_service, name, _fail)

    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=delivery,
    )

    execution = await orchestrator.run_report("ChinaGTTReport", track=False)

    assert execution.status == ExecutionStatus.SFTP_COMPLETED.value
    assert len(delivery.deliver_calls) == 4
    directories = {call[1] for call in delivery.deliver_calls}
    assert directories == {"./ChinaGTTReportTest", "./DucoTest"}


def _configured_email_definition(monkeypatch):
    monkeypatch.setenv("EMAIL_ALLDOWNSTREAM_RECIPIENTS", "ops@test,data@test")
    definition = dataclasses.replace(
        ReportDefinitionService.get("ChinaGTTReport"),
        email_connection="AllDownstream",
    )
    monkeypatch.setitem(ReportDefinitionService._registry, "ChinaGTTReport", definition)


async def test_run_report_sends_email_on_success_when_email_connection_configured(
    db, monkeypatch
):
    _configured_email_definition(monkeypatch)
    notification = FakeNotificationService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
        notification_service=notification,
    )

    execution = await orchestrator.run_report("ChinaGTTReport")

    assert len(notification.send_calls) == 1
    context, recipients, template_filename = notification.send_calls[0]
    assert context.status == ExecutionStatus.SFTP_COMPLETED.value
    assert context.report_name == "ChinaGTTReport"
    assert context.execution_id == execution.execution_id
    assert recipients == ["ops@test", "data@test"]
    assert template_filename is None


async def test_run_report_sends_no_email_when_email_connection_not_configured(
    db, monkeypatch
):
    notification = FakeNotificationService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
        notification_service=notification,
    )

    await orchestrator.run_report("ChinaGTTReport")

    assert notification.send_calls == []


async def test_no_email_flag_suppresses_email_even_when_configured(db, monkeypatch):
    _configured_email_definition(monkeypatch)
    notification = FakeNotificationService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
        notification_service=notification,
    )

    await orchestrator.run_report("ChinaGTTReport", send_email=False)

    assert notification.send_calls == []


async def test_run_report_sends_failure_email_when_delivery_fails(db, monkeypatch):
    _configured_email_definition(monkeypatch)
    notification = FakeNotificationService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(fail=True),
        notification_service=notification,
    )

    with pytest.raises(DeliveryError):
        await orchestrator.run_report("ChinaGTTReport")

    assert len(notification.send_calls) == 1
    context, _, _ = notification.send_calls[0]
    assert context.status == ExecutionStatus.FAILED.value
    assert context.failure_stage == "DELIVER"
    assert context.error_message


async def test_email_send_failure_is_best_effort_and_does_not_fail_the_run(
    db, monkeypatch
):
    _configured_email_definition(monkeypatch)
    notification = FakeNotificationService(fail=True)
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
        notification_service=notification,
    )

    execution = await orchestrator.run_report("ChinaGTTReport")

    assert execution.status == ExecutionStatus.SFTP_COMPLETED.value
    assert len(notification.send_calls) == 1


async def test_run_report_untracked_sends_email_on_success(monkeypatch):
    _configured_email_definition(monkeypatch)
    notification = FakeNotificationService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
        notification_service=notification,
    )

    execution = await orchestrator.run_report("ChinaGTTReport", track=False)

    assert execution.status == ExecutionStatus.SFTP_COMPLETED.value
    assert len(notification.send_calls) == 1
    assert notification.send_calls[0][0].status == ExecutionStatus.SFTP_COMPLETED.value


async def test_run_report_untracked_sends_failure_email(monkeypatch):
    _configured_email_definition(monkeypatch)
    notification = FakeNotificationService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(fail=True),
        notification_service=notification,
    )

    with pytest.raises(DeliveryError):
        await orchestrator.run_report("ChinaGTTReport", track=False)

    assert len(notification.send_calls) == 1
    context = notification.send_calls[0][0]
    assert context.status == ExecutionStatus.FAILED.value
    assert context.failure_stage == "DELIVER"


async def test_run_report_untracked_never_touches_execution_service(monkeypatch):
    """track=False (2026-09-16, Airflow smoke-testing): the real pipeline runs
    end-to-end - submit, poll, download, transform, marker, deliver - but not
    one execution_service call happens. Every function on the module is
    patched to raise if called at all, so any accidental DB touch fails this
    test loudly rather than silently succeeding against leftover DB state."""

    def _fail(*args, **kwargs):
        raise AssertionError("execution_service must not be called when track=False")

    for name in (
        "create_execution",
        "get_in_progress_execution",
        "mark_submitted",
        "mark_url_received",
        "mark_downloaded",
        "mark_transformed",
        "mark_completed",
        "mark_failed",
        "record_file_processing",
        "get_execution",
    ):
        monkeypatch.setattr(execution_service, name, _fail)

    fenergo = FakeFenergoService()
    download = FakeDownloadService()
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=fenergo, download_service=download, delivery_service=delivery
    )

    execution = await orchestrator.run_report("ChinaGTTReport", track=False)

    assert execution.status == ExecutionStatus.SFTP_COMPLETED.value
    assert execution.fenergo_report_id == "FEN-123"
    assert execution.execution_id is not None
    assert Path(execution.output_file_path).exists()
    marker_path = Path(execution.output_file_path).with_suffix(".csv.mrk")
    assert marker_path.exists()
    assert len(delivery.deliver_calls) == 2


async def test_run_report_untracked_logs_completion(monkeypatch):
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
    )

    logged_messages = []
    sink_id = log.add(
        lambda message: logged_messages.append(message.record["message"]),
        level="INFO",
    )
    try:
        await orchestrator.run_report("ChinaGTTReport", track=False)
    finally:
        log.remove(sink_id)

    assert any(
        "run_report completed untracked" in msg and "ChinaGTTReport" in msg
        for msg in logged_messages
    )


async def test_run_report_untracked_failure_reraises_without_touching_db(monkeypatch):
    def _fail(*args, **kwargs):
        raise AssertionError("execution_service must not be called when track=False")

    for name in (
        "create_execution",
        "get_in_progress_execution",
        "mark_submitted",
        "mark_failed",
    ):
        monkeypatch.setattr(execution_service, name, _fail)

    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FailingDownloadService(),
        delivery_service=FakeDeliveryService(),
    )

    with pytest.raises(RuntimeError, match="simulated download failure"):
        await orchestrator.run_report("ChinaGTTReport", track=False)


async def test_run_report_output_lands_under_reports_archive_path_locally(db):
    """No AUDIT_ROOT set: settings.download_path/<archive_path>/, no Archive/Failed
    split - matches the user's own description of local behavior."""
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
    )

    execution = await orchestrator.run_report("ChinaGTTReport")

    output_path = Path(execution.output_file_path)
    assert output_path.parent == settings.download_path / "GTT" / "China"


async def test_run_report_output_lands_under_audit_root_archive_when_set(
    db, monkeypatch, tmp_path
):
    audit_root = tmp_path / "Audit"
    monkeypatch.setattr(settings, "AUDIT_ROOT", str(audit_root))
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
    )

    execution = await orchestrator.run_report("ChinaGTTReport")

    output_path = Path(execution.output_file_path)
    assert output_path.parent == audit_root / "Archive" / "GTT" / "China"


async def test_run_report_moves_output_to_failed_when_delivery_fails_and_audit_root_set(
    db, monkeypatch, tmp_path
):
    audit_root = tmp_path / "Audit"
    monkeypatch.setattr(settings, "AUDIT_ROOT", str(audit_root))
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(fail=True),
    )

    with pytest.raises(DeliveryError):
        await orchestrator.run_report("ChinaGTTReport")

    archive_dir = audit_root / "Archive" / "GTT" / "China"
    failed_dir = audit_root / "Failed" / "GTT" / "China"
    assert list(archive_dir.glob("*.csv")) == []
    failed_files = list(failed_dir.glob("*.csv"))
    assert len(failed_files) == 1
    assert "Fenergo ID" in failed_files[0].read_text()


async def test_run_report_leaves_output_in_place_when_delivery_fails_and_no_audit_root(
    db,
):
    """Locally (no AUDIT_ROOT), Archive/Failed are the same directory - moving is a
    harmless no-op, not an error."""
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(fail=True),
    )

    with pytest.raises(DeliveryError):
        await orchestrator.run_report("ChinaGTTReport")

    output_dir = settings.download_path / "GTT" / "China"
    files = list(output_dir.glob("*.csv"))
    assert len(files) == 1
    assert "Fenergo ID" in files[0].read_text()


async def test_run_report_full_success_records_seven_file_processing_rows_one_per_artifact(
    db,
):
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
    )

    execution = await orchestrator.run_report("ChinaGTTReport")

    records = execution_service.list_file_processing(execution.execution_id)
    steps = [r.processing_step for r in records]
    assert steps == [
        "SUBMIT",
        "POLL",
        "DOWNLOAD",
        "TRANSFORM",
        "MARKER",
        "DELIVER",
        "DELIVER",
    ]
    assert all(r.status == "COMPLETED" for r in records)

    marker_record = records[4]
    output_path = Path(execution.output_file_path)
    marker_path = output_path.with_suffix(output_path.suffix + ".mrk")
    assert marker_record.checksum_value == marker_path.read_text().strip()

    deliver_file_names = {
        r.file_name for r in records if r.processing_step == "DELIVER"
    }
    assert deliver_file_names == {output_path.name, marker_path.name}


async def test_run_report_skips_marker_records_five_file_processing_rows(
    db, monkeypatch
):
    definition = ReportDefinitionService.get("ChinaGTTReport")
    monkeypatch.setitem(
        ReportDefinitionService._registry,
        "ChinaGTTReport",
        dataclasses.replace(definition, generate_marker=False),
    )
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
    )

    execution = await orchestrator.run_report("ChinaGTTReport")

    records = execution_service.list_file_processing(execution.execution_id)
    assert [r.processing_step for r in records] == [
        "SUBMIT",
        "POLL",
        "DOWNLOAD",
        "TRANSFORM",
        "DELIVER",
    ]
    assert all(r.status == "COMPLETED" for r in records)


async def test_run_report_marks_failed_when_polling_reports_failed(db):
    fenergo = FakeFenergoService(status="Failed")
    orchestrator = ReportingOrchestrator(
        fenergo_service=fenergo,
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
    )

    with pytest.raises(OrchestrationError):
        await orchestrator.run_report("ChinaGTTReport")

    executions = [e for e in _all_executions() if e.report_name == "ChinaGTTReport"]
    execution = executions[-1]
    assert execution.status == ExecutionStatus.FAILED.value
    assert execution.failure_stage == "POLL"


async def test_run_report_marks_failed_when_download_raises(db):
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FailingDownloadService(),
        delivery_service=FakeDeliveryService(),
    )

    with pytest.raises(RuntimeError):
        await orchestrator.run_report("ChinaGTTReport")

    execution = _all_executions()[-1]
    assert execution.status == ExecutionStatus.FAILED.value
    assert execution.failure_stage == "DOWNLOAD"
    assert "simulated download failure" in execution.error_message

    records = execution_service.list_file_processing(execution.execution_id)
    assert [r.processing_step for r in records] == ["SUBMIT", "POLL", "DOWNLOAD"]
    assert records[-1].status == "FAILED"


async def test_run_report_marks_failed_when_marker_generation_raises(db):
    class FailingMarkerService:
        @staticmethod
        def create_marker_for_file(path, target_path=None):
            raise OSError("simulated marker generation failure")

    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=delivery,
        marker_service=FailingMarkerService,
    )

    with pytest.raises(OSError):
        await orchestrator.run_report("ChinaGTTReport")

    assert delivery.deliver_calls == []
    execution = _all_executions()[-1]
    assert execution.status == ExecutionStatus.FAILED.value
    assert execution.failure_stage == "MARKER"

    records = execution_service.list_file_processing(execution.execution_id)
    assert [r.processing_step for r in records] == [
        "SUBMIT",
        "POLL",
        "DOWNLOAD",
        "TRANSFORM",
        "MARKER",
    ]
    assert records[-1].status == "FAILED"
    assert "simulated marker generation failure" in records[-1].error_message


async def test_run_report_raises_delivery_config_error_when_success_directory_unset(
    db, monkeypatch
):
    # The connection's own required env var is what needs to be missing to
    # reproduce this config error, whichever connection the report uses.
    monkeypatch.delenv(_sftp_env_prefix() + "HOST", raising=False)
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=delivery,
    )

    with pytest.raises(DeliveryConfigError):
        await orchestrator.run_report("ChinaGTTReport")

    assert delivery.deliver_calls == []
    execution = _all_executions()[-1]
    assert execution.status == ExecutionStatus.FAILED.value
    assert execution.failure_stage == "DELIVER"

    records = execution_service.list_file_processing(execution.execution_id)
    assert [r.processing_step for r in records] == [
        "SUBMIT",
        "POLL",
        "DOWNLOAD",
        "TRANSFORM",
        "MARKER",
        "DELIVER",
    ]
    assert [r.status for r in records] == [
        "COMPLETED",
        "COMPLETED",
        "COMPLETED",
        "COMPLETED",
        "COMPLETED",
        "FAILED",
    ]


async def test_run_report_explicit_true_override_forces_marker_over_false_default(
    db, monkeypatch
):
    definition = ReportDefinitionService.get("ChinaGTTReport")
    monkeypatch.setitem(
        ReportDefinitionService._registry,
        "ChinaGTTReport",
        dataclasses.replace(definition, generate_marker=False),
    )
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=delivery,
    )

    execution = await orchestrator.run_report("ChinaGTTReport", generate_marker=True)

    output_path = Path(execution.output_file_path)
    marker_path = output_path.with_suffix(output_path.suffix + ".mrk")
    assert marker_path.exists()
    assert len(delivery.deliver_calls) == 2


async def test_run_report_explicit_false_override_suppresses_marker_over_true_default(
    db,
):
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=delivery,
    )

    execution = await orchestrator.run_report("ChinaGTTReport", generate_marker=False)

    output_path = Path(execution.output_file_path)
    marker_path = output_path.with_suffix(output_path.suffix + ".mrk")
    assert not marker_path.exists()
    assert len(delivery.deliver_calls) == 1


async def test_run_report_no_sftp_no_output_path_skips_delivery_stays_transformed(db):
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=delivery,
    )

    execution = await orchestrator.run_report("ChinaGTTReport", sftp=False)

    assert execution.status == ExecutionStatus.TRANSFORMED.value
    assert delivery.deliver_calls == []
    records = execution_service.list_file_processing(execution.execution_id)
    assert [r.processing_step for r in records] == [
        "SUBMIT",
        "POLL",
        "DOWNLOAD",
        "TRANSFORM",
        "MARKER",
    ]


async def test_run_report_output_path_copies_locally_and_completes(db, tmp_path):
    destination = tmp_path / "local_drop"
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
    )

    execution = await orchestrator.run_report(
        "ChinaGTTReport", local_destination=destination
    )

    assert execution.status == ExecutionStatus.SFTP_COMPLETED.value
    output_path = Path(execution.output_file_path)
    marker_path = output_path.with_suffix(output_path.suffix + ".mrk")
    assert (destination / output_path.name).exists()
    assert (destination / marker_path.name).exists()
    assert (destination / output_path.name).read_bytes() == output_path.read_bytes()

    records = execution_service.list_file_processing(execution.execution_id)
    deliver_records = [r for r in records if r.processing_step == "DELIVER"]
    assert len(deliver_records) == 2
    assert {r.output_file_path for r in deliver_records} == {
        str(destination / output_path.name),
        str(destination / marker_path.name),
    }


async def test_run_report_sftp_true_and_output_path_together_raises(db, tmp_path):
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
    )

    with pytest.raises(ValueError):
        await orchestrator.run_report(
            "ChinaGTTReport", sftp=True, local_destination=tmp_path / "out"
        )


async def test_submit_report_success_creates_and_marks_submitted(db):
    orchestrator = ReportingOrchestrator(fenergo_service=FakeFenergoService())

    execution = await orchestrator.submit_report("ChinaGTTReport")

    assert execution.status == ExecutionStatus.REQUEST_SUBMITTED.value
    assert execution.report_name == "ChinaGTTReport"
    assert execution.fenergo_report_id == "FEN-123"

    records = execution_service.list_file_processing(execution.execution_id)
    assert len(records) == 1
    assert records[0].processing_step == "SUBMIT"
    assert records[0].status == "COMPLETED"


async def test_submit_report_resumes_in_progress_execution_instead_of_resubmitting(db):
    fenergo = FakeFenergoService()
    orchestrator = ReportingOrchestrator(fenergo_service=fenergo)
    first = await orchestrator.submit_report("ChinaGTTReport")

    second = await orchestrator.submit_report("ChinaGTTReport")

    assert second.execution_id == first.execution_id
    assert len(fenergo.submit_calls) == 1


async def test_submit_report_submits_fresh_when_prior_execution_is_terminal(db):
    fenergo = FakeFenergoService()
    orchestrator = ReportingOrchestrator(fenergo_service=fenergo)
    first = await orchestrator.submit_report("ChinaGTTReport")
    execution_service.mark_completed(first.execution_id, "/tmp/out.csv")

    second = await orchestrator.submit_report("ChinaGTTReport")

    assert second.execution_id != first.execution_id
    assert len(fenergo.submit_calls) == 2


async def test_submit_report_marks_failed_when_fenergo_raises(db):
    class FailingFenergoService:
        async def submit(self, source, description):
            raise RuntimeError("simulated submit failure")

    orchestrator = ReportingOrchestrator(fenergo_service=FailingFenergoService())

    with pytest.raises(RuntimeError):
        await orchestrator.submit_report("ChinaGTTReport")

    execution = _all_executions()[-1]
    assert execution.status == ExecutionStatus.FAILED.value
    assert execution.failure_stage == "SUBMIT"

    records = execution_service.list_file_processing(execution.execution_id)
    assert len(records) == 1
    assert records[0].processing_step == "SUBMIT"
    assert records[0].status == "FAILED"


async def test_poll_execution_success_returns_presigned_url_and_marks_url_received(db):
    created = execution_service.create_execution("ChinaGTTReport")
    execution_service.mark_submitted(created.execution_id, "FEN-123")
    orchestrator = ReportingOrchestrator(fenergo_service=FakeFenergoService())

    poll_result = await orchestrator.poll_execution(created.execution_id)

    assert poll_result.status == "Completed"
    assert poll_result.presigned_url == "https://example.test/report.csv"
    updated = execution_service.get_execution(created.execution_id)
    assert updated.status == ExecutionStatus.REPORT_READY.value

    records = execution_service.list_file_processing(created.execution_id)
    assert len(records) == 1
    assert records[0].processing_step == "POLL"
    assert records[0].status == "COMPLETED"


async def test_poll_execution_marks_failed_when_status_is_failed(db):
    created = execution_service.create_execution("ChinaGTTReport")
    execution_service.mark_submitted(created.execution_id, "FEN-123")
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(status="Failed")
    )

    with pytest.raises(OrchestrationError):
        await orchestrator.poll_execution(created.execution_id)

    updated = execution_service.get_execution(created.execution_id)
    assert updated.status == ExecutionStatus.FAILED.value
    assert updated.failure_stage == "POLL"

    records = execution_service.list_file_processing(created.execution_id)
    assert len(records) == 1
    assert records[0].processing_step == "POLL"
    assert records[0].status == "FAILED"


async def test_poll_execution_raises_lookuperror_directly_for_unknown_execution_id(db):
    orchestrator = ReportingOrchestrator(fenergo_service=FakeFenergoService())

    with pytest.raises(LookupError):
        await orchestrator.poll_execution("does-not-exist")


async def test_poll_execution_once_true_completes_immediately_without_looping(db):
    created = execution_service.create_execution("ChinaGTTReport")
    execution_service.mark_submitted(created.execution_id, "FEN-123")
    orchestrator = ReportingOrchestrator(fenergo_service=FakeFenergoService())

    poll_result = await orchestrator.poll_execution(created.execution_id, once=True)

    assert poll_result.status == "Completed"
    assert poll_result.presigned_url == "https://example.test/report.csv"
    updated = execution_service.get_execution(created.execution_id)
    assert updated.status == ExecutionStatus.REPORT_READY.value
    assert updated.poll_attempts == 1

    records = execution_service.list_file_processing(created.execution_id)
    assert len(records) == 1
    assert records[0].processing_step == "POLL"


async def test_poll_execution_once_true_marks_failed_when_status_is_failed(db):
    created = execution_service.create_execution("ChinaGTTReport")
    execution_service.mark_submitted(created.execution_id, "FEN-123")
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(status="Failed")
    )

    with pytest.raises(OrchestrationError):
        await orchestrator.poll_execution(created.execution_id, once=True)

    updated = execution_service.get_execution(created.execution_id)
    assert updated.status == ExecutionStatus.FAILED.value
    assert updated.failure_stage == "POLL"

    records = execution_service.list_file_processing(created.execution_id)
    assert len(records) == 1
    assert records[0].status == "FAILED"


async def test_poll_execution_once_true_returns_pending_without_raising_or_marking_failed(
    db,
):
    created = execution_service.create_execution("ChinaGTTReport")
    execution_service.mark_submitted(created.execution_id, "FEN-123")
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(status="Pending")
    )

    poll_result = await orchestrator.poll_execution(created.execution_id, once=True)

    assert poll_result.status == "Pending"
    updated = execution_service.get_execution(created.execution_id)
    # increment_poll_attempt() sets status=POLLING as a side effect - correct,
    # not FAILED, which is the actual thing being asserted here.
    assert updated.status == ExecutionStatus.POLLING.value
    assert updated.failure_stage is None
    assert updated.poll_attempts == 1

    # "still pending" writes no file_processing row at all - not an event worth
    # recording, same treatment as "not a failure".
    assert execution_service.list_file_processing(created.execution_id) == []


async def test_poll_execution_once_true_increments_poll_attempts_across_calls(db):
    created = execution_service.create_execution("ChinaGTTReport")
    execution_service.mark_submitted(created.execution_id, "FEN-123")
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(status="Pending")
    )

    await orchestrator.poll_execution(created.execution_id, once=True)
    await orchestrator.poll_execution(created.execution_id, once=True)

    updated = execution_service.get_execution(created.execution_id)
    assert updated.poll_attempts == 2


async def test_poll_execution_marks_failed_when_no_fenergo_report_id(db):
    created = execution_service.create_execution("ChinaGTTReport")
    orchestrator = ReportingOrchestrator(fenergo_service=FakeFenergoService())

    with pytest.raises(ValueError):
        await orchestrator.poll_execution(created.execution_id)

    updated = execution_service.get_execution(created.execution_id)
    assert updated.status == ExecutionStatus.FAILED.value
    assert updated.failure_stage == "POLL"


def test_poll_execution_no_fenergo_report_id_does_not_record_file_processing(db):
    import asyncio

    created = execution_service.create_execution("ChinaGTTReport")
    orchestrator = ReportingOrchestrator(fenergo_service=FakeFenergoService())

    with pytest.raises(ValueError):
        asyncio.run(orchestrator.poll_execution(created.execution_id))

    assert execution_service.list_file_processing(created.execution_id) == []


async def test_download_execution_success(db):
    created = execution_service.create_execution("ChinaGTTReport")
    execution_service.mark_submitted(created.execution_id, "FEN-123")
    download = FakeDownloadService()
    orchestrator = ReportingOrchestrator(download_service=download)

    execution = await orchestrator.download_execution(
        created.execution_id, "https://example.test/report.csv"
    )

    assert execution.status == ExecutionStatus.DOWNLOADED.value
    assert execution.downloaded_file_path is not None
    assert download.download_calls == [
        ("https://example.test/report.csv", "FEN-123.csv")
    ]

    records = execution_service.list_file_processing(created.execution_id)
    assert len(records) == 1
    assert records[0].processing_step == "DOWNLOAD"
    assert records[0].status == "COMPLETED"


async def test_download_execution_marks_failed_when_download_raises(db):
    created = execution_service.create_execution("ChinaGTTReport")
    execution_service.mark_submitted(created.execution_id, "FEN-123")
    orchestrator = ReportingOrchestrator(download_service=FailingDownloadService())

    with pytest.raises(RuntimeError):
        await orchestrator.download_execution(created.execution_id, "https://x/y.csv")

    updated = execution_service.get_execution(created.execution_id)
    assert updated.status == ExecutionStatus.FAILED.value
    assert updated.failure_stage == "DOWNLOAD"

    records = execution_service.list_file_processing(created.execution_id)
    assert len(records) == 1
    assert records[0].status == "FAILED"


async def test_download_execution_no_fenergo_report_id_does_not_record_file_processing(
    db,
):
    created = execution_service.create_execution("ChinaGTTReport")
    orchestrator = ReportingOrchestrator(download_service=FakeDownloadService())

    with pytest.raises(ValueError):
        await orchestrator.download_execution(created.execution_id, "https://x/y.csv")

    assert execution_service.list_file_processing(created.execution_id) == []


async def test_transform_execution_success(db, tmp_path):
    input_path = tmp_path / "existing.csv"
    input_path.write_text(CHINA_GTT_CSV)
    created = execution_service.create_execution("ChinaGTTReport")
    execution_service.mark_downloaded(created.execution_id, str(input_path))
    orchestrator = ReportingOrchestrator()

    execution = await orchestrator.transform_execution(created.execution_id)

    assert execution.status == ExecutionStatus.TRANSFORMED.value
    output_path = Path(execution.output_file_path)
    assert output_path.exists()
    assert "Fenergo ID" in output_path.read_text()

    records = execution_service.list_file_processing(created.execution_id)
    assert len(records) == 1
    assert records[0].processing_step == "TRANSFORM"
    assert records[0].status == "COMPLETED"
    assert records[0].output_file_path == str(output_path)


async def test_transform_execution_marks_failed_when_no_downloaded_file_path(db):
    created = execution_service.create_execution("ChinaGTTReport")
    orchestrator = ReportingOrchestrator()

    with pytest.raises(ValueError):
        await orchestrator.transform_execution(created.execution_id)

    updated = execution_service.get_execution(created.execution_id)
    assert updated.status == ExecutionStatus.FAILED.value
    assert updated.failure_stage == "TRANSFORM"

    records = execution_service.list_file_processing(created.execution_id)
    assert len(records) == 1
    assert records[0].status == "FAILED"


# --- Utility flows: deliver_file (Flow: raw SFTP delivery, no report) ---


def test_deliver_file_unlinked_returns_untracked_result_and_writes_no_db_rows(
    db, tmp_path
):
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(delivery_service=delivery)

    result = orchestrator.deliver_file(source_file)

    assert isinstance(result, UtilityOperationResult)
    assert result.execution_id is None
    assert result.output_path == "success/arbitrary.csv"
    assert len(delivery.deliver_calls) == 1
    assert _all_executions() == []


def test_deliver_file_linked_writes_deliver_file_processing_row(db, tmp_path):
    execution = _seed_full_run_execution()
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(delivery_service=delivery)

    result = orchestrator.deliver_file(source_file, execution_id=execution.execution_id)

    assert result.execution_id == execution.execution_id
    assert result.output_path == "success/arbitrary.csv"
    records = execution_service.list_file_processing(execution.execution_id)
    assert len(records) == 1
    assert records[0].processing_step == "DELIVER"
    assert records[0].status == "COMPLETED"
    assert records[0].file_name == "arbitrary.csv"
    # The linked execution's own report_execution row is untouched.
    unchanged = execution_service.get_execution(execution.execution_id)
    assert unchanged.status == ExecutionStatus.REQUEST_SUBMITTED.value


def test_deliver_file_to_error_target(db, tmp_path, monkeypatch):
    monkeypatch.setattr(settings, "SFTP_ERROR_DIRECTORY", "error")
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(delivery_service=delivery)

    orchestrator.deliver_file(source_file, target="error")

    assert delivery.deliver_calls[0][1] == "error"


def test_deliver_file_linked_marks_failed_file_processing_on_error(
    db, tmp_path, monkeypatch
):
    execution = _seed_full_run_execution()
    monkeypatch.setattr(settings, "SFTP_ERROR_DIRECTORY", None)
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")
    orchestrator = ReportingOrchestrator(delivery_service=FakeDeliveryService())

    with pytest.raises(DeliveryConfigError):
        orchestrator.deliver_file(
            source_file, target="error", execution_id=execution.execution_id
        )

    records = execution_service.list_file_processing(execution.execution_id)
    assert len(records) == 1
    assert records[0].processing_step == "DELIVER"
    assert records[0].status == "FAILED"


def test_deliver_file_unlinked_writes_no_db_rows_on_error(db, tmp_path, monkeypatch):
    monkeypatch.setattr(settings, "SFTP_ERROR_DIRECTORY", None)
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")
    orchestrator = ReportingOrchestrator(delivery_service=FakeDeliveryService())

    with pytest.raises(DeliveryConfigError):
        orchestrator.deliver_file(source_file, target="error")

    assert _all_executions() == []


def test_deliver_file_raises_for_unknown_target(db, tmp_path):
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")
    orchestrator = ReportingOrchestrator(delivery_service=FakeDeliveryService())

    with pytest.raises(ValueError):
        orchestrator.deliver_file(source_file, target="nonsense")


def test_deliver_file_raises_lookuperror_for_unknown_execution_id(db, tmp_path):
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("a,b\n1,2\n")
    orchestrator = ReportingOrchestrator(delivery_service=FakeDeliveryService())

    with pytest.raises(LookupError):
        orchestrator.deliver_file(source_file, execution_id="does-not-exist")


# --- Utility flows: generate_marker_for_file (Flow 3) ---


def test_generate_marker_for_file_unlinked_returns_untracked_result_and_writes_no_db_rows(
    db, tmp_path
):
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("some,content\n1,2\n")
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(delivery_service=delivery)

    result = orchestrator.generate_marker_for_file(source_file)

    assert isinstance(result, UtilityOperationResult)
    assert result.execution_id is None
    marker_path = source_file.with_suffix(source_file.suffix + ".mrk")
    assert result.output_path == str(marker_path)
    assert (
        marker_path.read_text().strip()
        == hashlib.sha256(source_file.read_bytes()).hexdigest()
    )
    assert len(delivery.deliver_calls) == 1
    assert _all_executions() == []


def test_generate_marker_for_file_linked_writes_marker_and_deliver_file_processing_rows(
    db, tmp_path
):
    execution = _seed_full_run_execution()
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("some,content\n1,2\n")
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(delivery_service=delivery)

    result = orchestrator.generate_marker_for_file(
        source_file, execution_id=execution.execution_id
    )

    assert result.execution_id == execution.execution_id
    records = execution_service.list_file_processing(execution.execution_id)
    assert [r.processing_step for r in records] == ["MARKER", "DELIVER"]
    assert all(r.status == "COMPLETED" for r in records)
    marker_path = source_file.with_suffix(source_file.suffix + ".mrk")
    assert records[0].checksum_value == marker_path.read_text().strip()


def test_generate_marker_for_file_no_sftp_no_output_path_skips_delivery(db, tmp_path):
    execution = _seed_full_run_execution()
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("some,content\n1,2\n")
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(delivery_service=delivery)

    result = orchestrator.generate_marker_for_file(
        source_file, execution_id=execution.execution_id, sftp=False
    )

    assert delivery.deliver_calls == []
    records = execution_service.list_file_processing(execution.execution_id)
    assert [r.processing_step for r in records] == ["MARKER"]
    marker_path = source_file.with_suffix(source_file.suffix + ".mrk")
    assert result.output_path == str(marker_path)


def test_generate_marker_for_file_output_path_copies_locally(db, tmp_path):
    execution = _seed_full_run_execution()
    destination = tmp_path / "local_drop"
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("some,content\n1,2\n")
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(delivery_service=delivery)

    orchestrator.generate_marker_for_file(
        source_file, execution_id=execution.execution_id, local_destination=destination
    )

    assert delivery.deliver_calls == []
    marker_path = source_file.with_suffix(source_file.suffix + ".mrk")
    assert (destination / marker_path.name).exists()
    records = execution_service.list_file_processing(execution.execution_id)
    deliver_record = next(r for r in records if r.processing_step == "DELIVER")
    assert deliver_record.output_file_path == str(destination / marker_path.name)


def test_generate_marker_for_file_sftp_true_and_output_path_together_raises(
    db, tmp_path
):
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("some,content\n1,2\n")
    orchestrator = ReportingOrchestrator(delivery_service=FakeDeliveryService())

    with pytest.raises(ValueError):
        orchestrator.generate_marker_for_file(
            source_file, sftp=True, local_destination=tmp_path / "out"
        )


def test_generate_marker_for_file_linked_writes_failed_file_processing_row_on_error(
    db, tmp_path, monkeypatch
):
    execution = _seed_full_run_execution()
    monkeypatch.setattr(settings, "SFTP_SUCCESS_DIRECTORY", None)
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("some,content\n1,2\n")
    orchestrator = ReportingOrchestrator(delivery_service=FakeDeliveryService())

    with pytest.raises(DeliveryConfigError):
        orchestrator.generate_marker_for_file(
            source_file, execution_id=execution.execution_id
        )

    records = execution_service.list_file_processing(execution.execution_id)
    assert [r.processing_step for r in records] == ["MARKER", "DELIVER"]
    assert [r.status for r in records] == ["COMPLETED", "FAILED"]


def test_generate_marker_for_file_unlinked_writes_no_db_rows_on_error(
    db, tmp_path, monkeypatch
):
    monkeypatch.setattr(settings, "SFTP_SUCCESS_DIRECTORY", None)
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("some,content\n1,2\n")
    orchestrator = ReportingOrchestrator(delivery_service=FakeDeliveryService())

    with pytest.raises(DeliveryConfigError):
        orchestrator.generate_marker_for_file(source_file)

    assert _all_executions() == []


def test_generate_marker_for_file_raises_lookuperror_for_unknown_execution_id(
    db, tmp_path
):
    source_file = tmp_path / "arbitrary.csv"
    source_file.write_text("some,content\n1,2\n")
    orchestrator = ReportingOrchestrator(delivery_service=FakeDeliveryService())

    with pytest.raises(LookupError):
        orchestrator.generate_marker_for_file(
            source_file, execution_id="does-not-exist"
        )


# --- Utility flows: transform_existing_csv (Flow 2) ---


async def test_transform_existing_csv_unlinked_returns_untracked_result_and_writes_no_db_rows(
    db, tmp_path
):
    input_path = tmp_path / "existing.csv"
    input_path.write_text(CHINA_GTT_CSV)
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(delivery_service=delivery)

    result = await orchestrator.transform_existing_csv("ChinaGTTReport", input_path)

    assert isinstance(result, UtilityOperationResult)
    assert result.execution_id is None
    output_path = Path(result.output_path)
    assert output_path.exists()
    assert "Fenergo ID" in output_path.read_text()
    marker_path = output_path.with_suffix(output_path.suffix + ".mrk")
    assert marker_path.exists()
    assert len(delivery.deliver_calls) == 2
    assert _all_executions() == []


async def test_transform_existing_csv_unlinked_respects_generate_marker_override_false(
    db, tmp_path
):
    input_path = tmp_path / "existing.csv"
    input_path.write_text(CHINA_GTT_CSV)
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(delivery_service=delivery)

    result = await orchestrator.transform_existing_csv(
        "ChinaGTTReport", input_path, generate_marker=False
    )

    output_path = Path(result.output_path)
    marker_path = output_path.with_suffix(output_path.suffix + ".mrk")
    assert not marker_path.exists()
    assert len(delivery.deliver_calls) == 1


async def test_transform_existing_csv_unlinked_marker_file_missing_input_raises(
    db, tmp_path
):
    orchestrator = ReportingOrchestrator(delivery_service=FakeDeliveryService())

    with pytest.raises(FileNotFoundError):
        await orchestrator.transform_existing_csv(
            "ChinaGTTReport", tmp_path / "does-not-exist.csv"
        )

    assert _all_executions() == []


async def test_transform_existing_csv_linked_writes_file_processing_rows(db, tmp_path):
    execution = _seed_full_run_execution(report_name="ChinaGTTReport")
    input_path = tmp_path / "existing.csv"
    input_path.write_text(CHINA_GTT_CSV)
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(delivery_service=delivery)

    result = await orchestrator.transform_existing_csv(
        "ChinaGTTReport", input_path, execution_id=execution.execution_id
    )

    assert result.execution_id == execution.execution_id
    records = execution_service.list_file_processing(execution.execution_id)
    assert [r.processing_step for r in records] == [
        "TRANSFORM",
        "MARKER",
        "DELIVER",
        "DELIVER",
    ]
    assert all(r.status == "COMPLETED" for r in records)
    # The linked execution's own report_execution row is untouched - re-processing
    # is a file-level event, not a change to the original run's outcome.
    unchanged = execution_service.get_execution(execution.execution_id)
    assert unchanged.status == ExecutionStatus.REQUEST_SUBMITTED.value
    assert unchanged.output_file_path is None


async def test_transform_existing_csv_no_sftp_no_output_path_skips_delivery(
    db, tmp_path
):
    execution = _seed_full_run_execution(report_name="ChinaGTTReport")
    input_path = tmp_path / "existing.csv"
    input_path.write_text(CHINA_GTT_CSV)
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(delivery_service=delivery)

    await orchestrator.transform_existing_csv(
        "ChinaGTTReport", input_path, execution_id=execution.execution_id, sftp=False
    )

    assert delivery.deliver_calls == []
    records = execution_service.list_file_processing(execution.execution_id)
    assert [r.processing_step for r in records] == ["TRANSFORM", "MARKER"]


async def test_transform_existing_csv_output_path_copies_locally(db, tmp_path):
    execution = _seed_full_run_execution(report_name="ChinaGTTReport")
    destination = tmp_path / "local_drop"
    input_path = tmp_path / "existing.csv"
    input_path.write_text(CHINA_GTT_CSV)
    delivery = FakeDeliveryService()
    orchestrator = ReportingOrchestrator(delivery_service=delivery)

    result = await orchestrator.transform_existing_csv(
        "ChinaGTTReport",
        input_path,
        execution_id=execution.execution_id,
        local_destination=destination,
    )

    assert delivery.deliver_calls == []
    output_path = Path(result.output_path)
    marker_path = output_path.with_suffix(output_path.suffix + ".mrk")
    assert (destination / output_path.name).exists()
    assert (destination / marker_path.name).exists()
    records = execution_service.list_file_processing(execution.execution_id)
    deliver_records = [r for r in records if r.processing_step == "DELIVER"]
    assert len(deliver_records) == 2


async def test_transform_existing_csv_sftp_true_and_output_path_together_raises(
    db, tmp_path
):
    input_path = tmp_path / "existing.csv"
    input_path.write_text(CHINA_GTT_CSV)
    orchestrator = ReportingOrchestrator(delivery_service=FakeDeliveryService())

    with pytest.raises(ValueError):
        await orchestrator.transform_existing_csv(
            "ChinaGTTReport", input_path, sftp=True, local_destination=tmp_path / "out"
        )


async def test_transform_existing_csv_linked_raises_on_report_name_mismatch(
    db, tmp_path
):
    execution = _seed_full_run_execution(report_name="CANDERReport")
    input_path = tmp_path / "existing.csv"
    input_path.write_text(CHINA_GTT_CSV)
    orchestrator = ReportingOrchestrator(delivery_service=FakeDeliveryService())

    with pytest.raises(ValueError):
        await orchestrator.transform_existing_csv(
            "ChinaGTTReport", input_path, execution_id=execution.execution_id
        )

    assert execution_service.list_file_processing(execution.execution_id) == []


async def test_transform_existing_csv_linked_writes_failed_file_processing_row_on_error(
    db, tmp_path
):
    execution = _seed_full_run_execution(report_name="ChinaGTTReport")
    orchestrator = ReportingOrchestrator(delivery_service=FakeDeliveryService())

    with pytest.raises(FileNotFoundError):
        await orchestrator.transform_existing_csv(
            "ChinaGTTReport",
            tmp_path / "does-not-exist.csv",
            execution_id=execution.execution_id,
        )

    records = execution_service.list_file_processing(execution.execution_id)
    assert len(records) == 1
    assert records[0].processing_step == "TRANSFORM"
    assert records[0].status == "FAILED"


async def test_transform_existing_csv_raises_lookuperror_for_unknown_execution_id(
    db, tmp_path
):
    input_path = tmp_path / "existing.csv"
    input_path.write_text(CHINA_GTT_CSV)
    orchestrator = ReportingOrchestrator(delivery_service=FakeDeliveryService())

    with pytest.raises(LookupError):
        await orchestrator.transform_existing_csv(
            "ChinaGTTReport", input_path, execution_id="does-not-exist"
        )


def test_timestamp_is_date_only_no_time_component():
    """2026-09-01: output/marker filenames switched to a date-only YYYYMMDD stamp,
    matching the finalized reports' naming standard - see docs/decisions.md."""
    value = ReportingOrchestrator._timestamp()
    assert len(value) == 8
    assert value.isdigit()
    assert datetime.strptime(value, "%Y%m%d")


async def test_output_filename_uses_date_only_timestamp(db):
    orchestrator = ReportingOrchestrator(
        fenergo_service=FakeFenergoService(),
        download_service=FakeDownloadService(),
        delivery_service=FakeDeliveryService(),
    )

    execution = await orchestrator.run_report("ChinaGTTReport")

    output_path = Path(execution.output_file_path)
    today = datetime.now(timezone.utc).strftime("%Y%m%d")
    assert output_path.name == f"ChinaGTTReport_{today}.csv"


def _all_executions():
    return execution_service.list_executions()

```


