### Email

app/core/config.py:

```python
import os
from typing import Optional
from pathlib import Path
from urllib.parse import quote_plus
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    # --- Lifecycle Environment Mapping ---
    # Expects "DEV", "STAGE", or "PROD". Defaults safely to PROD if missing.
    ENV: str = "PROD"

    # --- App Environment Routing Mappings ---
    DATABASE_URL: str = "sqlite:///.reporting_platform.db"

    # --- Bank Enterprise Authentication Mapping (No Defaults - Safely Injected) ---
    FENERGO_BASE_URL: str
    FENERGO_TENANT_ID: str
    FENERGO_CLIENT_ID: str
    FENERGO_CLIENT_SECRET: str
    FENERGO_TOKEN_URL: str
    FENERGO_SCOPE: str

    # --- Legacy Fallback Configuration Parameters ---
    DEFAULT_DELIMITER: str = ","
    DEFAULT_DATE_FORMAT: str = "M/d/yyyy h:mm:ss tt"

    # --- Cross-Platform Path Tracking Helpers ---
    BASE_DIR: Path = Path(__file__).resolve().parent.parent.parent

    # --- Network / Overrides ---
    HTTPX_VERIFY_SSL: bool = True
    CORPORATE_HTTP_PROXY: Optional[str] = None

    # --- Polling cadence (report-status polling loop) ---
    # Deliberately separate from FENERGO_RETRY_COUNT/FENERGO_REQUEST_TIMEOUT_SECONDS below —
    # HTTP-call resilience and polling cadence are two different concerns (CLAUDE.md hard
    # rule #4). Exponential backoff starting at POLLING_INTERVAL_SECONDS, doubling each
    # attempt, capped at 8x the base (e.g. 5/10/20/40s for the 5.0 default).
    POLLING_INTERVAL_SECONDS: float = 5.0
    POLLING_MAX_ATTEMPTS: int = 30
    POLLING_TIMEOUT_MINUTES: float = 5.0

    # --- Fenergo HTTP call resilience (retry wrapper, not polling cadence) ---
    FENERGO_RETRY_COUNT: int = 3
    FENERGO_REQUEST_TIMEOUT_SECONDS: float = 30.0

    # --- Download service (presigned-URL blob download resilience) ---
    # Deliberately separate from FENERGO_RETRY_COUNT/FENERGO_REQUEST_TIMEOUT_SECONDS above —
    # these calls go to a presigned blob storage URL, not the Fenergo API, so they get their
    # own resilience config rather than borrowing fenergo_service's (CLAUDE.md hard rule #4).
    DOWNLOAD_FOLDER: str = "downloads"
    DOWNLOAD_RETRY_COUNT: int = 3
    DOWNLOAD_REQUEST_TIMEOUT_SECONDS: float = 30.0

    # --- Per-report-type output paths (docs/decisions.md 2026-08-24) ---
    # Unset locally (dev): transformed output goes to DOWNLOAD_FOLDER/<archive_path>/,
    # no Archive/Failed split. Set in K8s (the real PVC mount root, e.g. "/app/Audit"):
    # output goes to AUDIT_ROOT/Archive/<archive_path>/ on success, or
    # AUDIT_ROOT/Failed/<archive_path>/ if a file was produced but delivery failed. See
    # reporting_orchestrator.py's _resolve_output_directory().
    AUDIT_ROOT: Optional[str] = None

    # --- SFTP delivery (paramiko) ---
    # Host/auth per docs/TDD.md AD-009 and the team lead's sample script (host confirmed,
    # key-based auth implied). All Optional/no-default deliberately — the team lead hasn't
    # finalized the real remote landing-zone paths yet (see docs/decisions.md 2026-07-23
    # entry), and requiring these at import time would break every command for everyone
    # until they're set, not just SFTP delivery. DeliveryService validates them itself at
    # the point of use and raises a clear DeliveryConfigError instead.
    SFTP_HOST: Optional[str] = None
    SFTP_PORT: int = 22
    SFTP_USERNAME: Optional[str] = None
    SFTP_PRIVATE_KEY_PATH: Optional[str] = None
    SFTP_KNOWN_HOSTS_PATH: str = "known_hosts"
    # Two distinct landing zones, not one — successful deliveries and failed-pipeline
    # outputs go to different enterprise SFTP folders for easy downstream pickup vs
    # triage. Exact paths TBD from the team lead; DeliveryService.deliver() takes the
    # target directory as a parameter so callers (the future orchestrator) choose which.
    SFTP_SUCCESS_DIRECTORY: Optional[str] = None
    SFTP_ERROR_DIRECTORY: Optional[str] = None
    SFTP_RETRY_COUNT: int = 3
    SFTP_CONNECT_TIMEOUT_SECONDS: float = 30.0

    # --- SQL Server, separate fields (see resolved_database_url below) ---
    DB_SERVER: Optional[str] = None
    DB_NAME: Optional[str] = None
    DB_USER: Optional[str] = None
    DB_PASSWORD: Optional[str] = None

    # --- Submit idempotency guard ---
    SUBMIT_RETRY_STALE_AFTER_MINUTES: float = 120.0

    # --- Email notifications (SMTP) ---
    # All Optional/no-default, same reasoning as SFTP_HOST above - the real SMTP
    # relay isn't finalized yet. NotificationService validates these itself at
    # the point of use and raises NotificationConfigError instead.
    SMTP_HOST: Optional[str] = None
    SMTP_PORT: int = 587
    SMTP_USE_TLS: bool = True
    SMTP_USERNAME: Optional[str] = None
    SMTP_PASSWORD: Optional[str] = None
    EMAIL_FROM_ADDRESS: Optional[str] = None
    # Own retry/timeout pair, not shared with SFTP/download/Fenergo's (CLAUDE.md
    # hard rule #4).
    EMAIL_RETRY_COUNT: int = 3
    EMAIL_SEND_TIMEOUT_SECONDS: float = 30.0

    @property
    def is_dev(self) -> bool:
        return self.ENV.upper() == "DEV"

    @property
    def template_path(self) -> Path:
        # return self.BASE_DIR / "config" / "ExtractTemplates"
        return self.BASE_DIR / "assets" / "templates"

    @property
    def sql_query_path(self) -> Path:
        # return self.BASE_DIR / "config" / "SQLQueries"
        return self.BASE_DIR / "assets" / "queries"

    @property
    def download_path(self) -> Path:
        return self.BASE_DIR / self.DOWNLOAD_FOLDER

    @property
    def known_hosts_path(self) -> Path:
        return self.BASE_DIR / self.SFTP_KNOWN_HOSTS_PATH

    @property
    def email_template_path(self) -> Path:
        return self.BASE_DIR / "assets" / "email_templates"

    @property
    def resolved_database_url(self) -> str:
        """DATABASE_URL, unless DB_SERVER is set - then builds a mssql+pyodbc URL from
        DB_SERVER/DB_NAME/DB_USER/DB_PASSWORD instead."""
        if not self.DB_SERVER:
            if not self.is_dev:
                raise ValueError(
                    "Database target is not configured for this environment - set "
                    "DB_SERVER, DB_NAME, DB_USER, and DB_PASSWORD before running "
                    "outside local development."
                )
            return self.DATABASE_URL
        missing = [
            name
            for name, value in (
                ("DB_NAME", self.DB_NAME),
                ("DB_USER", self.DB_USER),
                ("DB_PASSWORD", self.DB_PASSWORD),
            )
            if not value
        ]
        if missing:
            raise ValueError(
                f"DB_SERVER is set but {', '.join(missing)} missing - all four DB_* "
                "fields are required together"
            )
        raw = (
            "DRIVER={ODBC Driver 18 for SQL Server};"
            f"SERVER={self.DB_SERVER};DATABASE={self.DB_NAME};"
            f"UID={self.DB_USER};PWD={self.DB_PASSWORD};TrustServerCertificate=yes;"
        )
        return f"mssql+pyodbc:///?odbc_connect={quote_plus(raw)}"

    model_config = SettingsConfigDict(
        env_file=os.path.join(Path(__file__).resolve().parent.parent.parent, ".env"),
        env_file_encoding="utf-8",
        extra="ignore",
    )


settings = Settings()

```

test_reporting_orchestrator:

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
