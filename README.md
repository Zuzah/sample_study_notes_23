# sample_study_notes_23
KYC/Help

# New Reports

assets/templates/Fenergo_RegCentral_APAC.xml:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<!-- Source=Target deliberately identical for now - real Target renames come later,
     once transform is actually needed (see docs/decisions.md). -->
<ExtractConfig ExtractType="CSV" DateFormat="M/d/yyyy h:mm:ss tt" MaxRetry="5">
    <RecordTemplate>
        <Column Assignment="1" Source="fid" Target="fid" DataType="String" />
        <Column Assignment="2" Source="legal_entity_name" Target="legal_entity_name" DataType="String" />
        <Column Assignment="3" Source="lei" Target="lei" DataType="String" />
        <Column Assignment="4" Source="applicable_jurisdiction" Target="applicable_jurisdiction" DataType="String" />
        <Column Assignment="5" Source="country_of_incorporation_establishment" Target="country_of_incorporation_establishment" DataType="String" />
        <Column Assignment="6" Source="principal_business_place" Target="principal_business_place" DataType="String" />
        <Column Assignment="7" Source="mas_entity_categorization" Target="mas_entity_categorization" DataType="String" />
        <Column Assignment="8" Source="specified_persons_type" Target="specified_persons_type" DataType="String" />
        <Column Assignment="9" Source="trading_capacity_specified_person" Target="trading_capacity_specified_person" DataType="String" />
        <Column Assignment="10" Source="exempt_person_status" Target="exempt_person_status" DataType="String" />
        <Column Assignment="11" Source="exempt_person_multilateral_agency_organisation_or_entity_details" Target="exempt_person_multilateral_agency_organisation_or_entity_details" DataType="String" />
        <Column Assignment="12" Source="mas_counterparty_type" Target="mas_counterparty_type" DataType="String" />
        <Column Assignment="13" Source="mas_industry_type" Target="mas_industry_type" DataType="String" />
        <Column Assignment="14" Source="mas_requirements_met" Target="mas_requirements_met" DataType="String" />
        <Column Assignment="15" Source="mas_has_the_entity_provided_consent_to_report" Target="mas_has_the_entity_provided_consent_to_report" DataType="String" />
        <Column Assignment="16" Source="mas_consent_to_report_country_details" Target="mas_consent_to_report_country_details" DataType="String" />
        <Column Assignment="17" Source="consent_to_disclosure" Target="consent_to_disclosure" DataType="String" />
        <Column Assignment="18" Source="client_consent_to_trade_reporting" Target="client_consent_to_trade_reporting" DataType="String" />
        <Column Assignment="19" Source="clearing_threshold_exceeded_sgd20billion" Target="clearing_threshold_exceeded_sgd20billion" DataType="String" />
        <Column Assignment="20" Source="asic_entity_classification" Target="asic_entity_classification" DataType="String" />
        <Column Assignment="21" Source="is_the_entity_a_phase_3_entity_who_will_use_single_sided_reporting" Target="is_the_entity_a_phase_3_entity_who_will_use_single_sided_reporting" DataType="String" />
        <Column Assignment="22" Source="clearing_entity_type" Target="clearing_entity_type" DataType="String" />
        <Column Assignment="23" Source="trading_capacity_of_reporting_counterparty" Target="trading_capacity_of_reporting_counterparty" DataType="String" />
        <Column Assignment="24" Source="asic_has_the_entity_provided_consent_to_report" Target="asic_has_the_entity_provided_consent_to_report" DataType="String" />
        <Column Assignment="25" Source="asic_consent_to_report_country_details" Target="asic_consent_to_report_country_details" DataType="String" />
        <Column Assignment="26" Source="clearing_threshold_exceeded_au100billion" Target="clearing_threshold_exceeded_au100billion" DataType="String" />
    </RecordTemplate>
</ExtractConfig>

```

assets/templates/Mifid_Onboarding.xml:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<!-- Source=Target deliberately identical for now - real Target renames come later,
     once transform is actually needed (see docs/decisions.md). -->
<ExtractConfig ExtractType="CSV" DateFormat="M/d/yyyy h:mm:ss tt" MaxRetry="5">
    <RecordTemplate>
        <Column Assignment="1" Source="Fenergo ID" Target="Fenergo ID" DataType="String" />
        <Column Assignment="2" Source="Legal Entity Type" Target="Legal Entity Type" DataType="String" />
        <Column Assignment="3" Source="Legal Entity Name" Target="Legal Entity Name" DataType="String" />
        <Column Assignment="4" Source="LEI" Target="LEI" DataType="String" />
        <Column Assignment="5" Source="Associated Asset Manager" Target="Associated Asset Manager" DataType="String" />
        <Column Assignment="6" Source="Non-GBM or Agency Indicator" Target="Non-GBM or Agency Indicator" DataType="String" />
        <Column Assignment="7" Source="Non-GBM or Agency Category" Target="Non-GBM or Agency Category" DataType="String" />
        <Column Assignment="8" Source="KYC Level" Target="KYC Level" DataType="String" />
        <Column Assignment="9" Source="Data Source" Target="Data Source" DataType="String" />
        <Column Assignment="10" Source="Match ID (Markit)" Target="Match ID (Markit)" DataType="String" />
        <Column Assignment="11" Source="ISDA Amend Data Set" Target="ISDA Amend Data Set" DataType="String" />
        <Column Assignment="12" Source="Source Data Bilaterally" Target="Source Data Bilaterally" DataType="String" />
        <Column Assignment="13" Source="MiFID II Good To Trade" Target="MiFID II Good To Trade" DataType="String" />
        <Column Assignment="14" Source="MiFID II Classification" Target="MiFID II Classification" DataType="String" />
        <Column Assignment="15" Source="MiFID II Classification Override" Target="MiFID II Classification Override" DataType="String" />
        <Column Assignment="16" Source="MiFID II Legal Entity Type" Target="MiFID II Legal Entity Type" DataType="String" />
        <Column Assignment="17" Source="Is the entity conducting Eligible Counterparty business?" Target="Is the entity conducting Eligible Counterparty business?" DataType="String" />
        <Column Assignment="18" Source="Is The Entity Regulated?" Target="Is The Entity Regulated?" DataType="String" />
        <Column Assignment="19" Source="Does the client possess sufficient knowledge and experience to be classified as a Per Se Professional client?" Target="Does the client possess sufficient knowledge and experience to be classified as a Per Se Professional client?" DataType="String" />
        <Column Assignment="20" Source="Details/Notes" Target="Details/Notes" DataType="String" />
        <Column Assignment="21" Source="Has express confirmation that the client agrees to be treated as an eligible counterparty been obtained?" Target="Has express confirmation that the client agrees to be treated as an eligible counterparty been obtained?" DataType="String" />
        <Column Assignment="22" Source="Is the Balance Sheet at least EUR 20m?" Target="Is the Balance Sheet at least EUR 20m?" DataType="String" />
        <Column Assignment="23" Source="Is the Net Turnover at least EUR 40m?" Target="Is the Net Turnover at least EUR 40m?" DataType="String" />
        <Column Assignment="24" Source="Are Own Funds at least EUR 2m?" Target="Are Own Funds at least EUR 2m?" DataType="String" />
        <Column Assignment="25" Source="Client Expertise_Experience and Knowledge" Target="Client Expertise_Experience and Knowledge" DataType="String" />
        <Column Assignment="26" Source="Capability to make investment decisions and understand risks" Target="Capability to make investment decisions and understand risks" DataType="String" />
        <Column Assignment="27" Source="Portfolio" Target="Portfolio" DataType="String" />
        <Column Assignment="28" Source="Transactions" Target="Transactions" DataType="String" />
        <Column Assignment="29" Source="Experience" Target="Experience" DataType="String" />
        <Column Assignment="30" Source="LGPS" Target="LGPS" DataType="String" />
        <Column Assignment="31" Source="Confirmation of treatment as a professional client" Target="Confirmation of treatment as a professional client" DataType="String" />
        <Column Assignment="32" Source="Protection and investor compensation warning" Target="Protection and investor compensation warning" DataType="String" />
        <Column Assignment="33" Source="Awareness of consequences" Target="Awareness of consequences" DataType="String" />
        <Column Assignment="34" Source="Country of Incorporation / Establishment" Target="Country of Incorporation / Establishment" DataType="String" />
        <Column Assignment="35" Source="Record MiFID II Consent" Target="Record MiFID II Consent" DataType="String" />
        <Column Assignment="36" Source="Consent to execution of orders outside a Regulated Market_Multilateral Trading Facility or Organised Trading Facility" Target="Consent to execution of orders outside a Regulated Market_Multilateral Trading Facility or Organised Trading Facility" DataType="String" />
        <Column Assignment="37" Source="Consent Date : execution of orders outside an RM OTF/MTF" Target="Consent Date : execution of orders outside an RM OTF/MTF" DataType="String" />
        <Column Assignment="38" Source="Consent to internally fill orders in a non-SI/OTC capacity" Target="Consent to internally fill orders in a non-SI/OTC capacity" DataType="String" />
        <Column Assignment="39" Source="Consent Date: internally fill orders in a non-SI/OTC capacity" Target="Consent Date: internally fill orders in a non-SI/OTC capacity" DataType="String" />
        <Column Assignment="40" Source="Consent to non-publication of Limit Orders" Target="Consent to non-publication of Limit Orders" DataType="String" />
        <Column Assignment="41" Source="Consent Date : non-publication of Limit Orders" Target="Consent Date : non-publication of Limit Orders" DataType="String" />
        <Column Assignment="42" Source="Consent to placement of Client Money in qualifying money market funds" Target="Consent to placement of Client Money in qualifying money market funds" DataType="String" />
        <Column Assignment="43" Source="Consent Date: placement of Client Money in qualifying money market funds" Target="Consent Date: placement of Client Money in qualifying money market funds" DataType="String" />
        <Column Assignment="44" Source="Consent to use of Custody Investments" Target="Consent to use of Custody Investments" DataType="String" />
        <Column Assignment="45" Source="Consent date: use of Custody Investments" Target="Consent date: use of Custody Investments" DataType="String" />
        <Column Assignment="46" Source="Consent to provision of information by website" Target="Consent to provision of information by website" DataType="String" />
        <Column Assignment="47" Source="Consent Date : provision of information by website" Target="Consent Date : provision of information by website" DataType="String" />
        <Column Assignment="48" Source="Nationality" Target="Nationality" DataType="String" />
        <Column Assignment="49" Source="Has a due diligence assessment of the client been conducted?" Target="Has a due diligence assessment of the client been conducted?" DataType="String" />
        <Column Assignment="50" Source="Has a proper assessment and review of suitability of the client been performed?" Target="Has a proper assessment and review of suitability of the client been performed?" DataType="String" />
        <Column Assignment="51" Source="Have pre-set trading and credit thresholds been agreed?" Target="Have pre-set trading and credit thresholds been agreed?" DataType="String" />
        <Column Assignment="52" Source="Threshold/s amount" Target="Threshold/s amount" DataType="String" />
        <Column Assignment="53" Source="Algorithms" Target="Algorithms" DataType="String" />
        <Column Assignment="54" Source="DEA Status Review Date" Target="DEA Status Review Date" DataType="DateTime" />
        <Column Assignment="55" Source="Is investment advice and/or portfolio management being provided to the client?" Target="Is investment advice and/or portfolio management being provided to the client?" DataType="String" />
        <Column Assignment="56" Source="Has the individual who is subject to the suitability assessment been established?" Target="Has the individual who is subject to the suitability assessment been established?" DataType="String" />
        <Column Assignment="57" Source="Name of Individual subject to the suitability assessment" Target="Name of Individual subject to the suitability assessment" DataType="String" />
        <Column Assignment="58" Source="Has the suitability report been issued to the client?" Target="Has the suitability report been issued to the client?" DataType="String" />
        <Column Assignment="59" Source="Suitability - Client Knowledge and Experience" Target="Suitability - Client Knowledge and Experience" DataType="String" />
        <Column Assignment="60" Source="Financial Situation Information" Target="Financial Situation Information" DataType="String" />
        <Column Assignment="61" Source="Investment Objectives Information" Target="Investment Objectives Information" DataType="String" />
        <Column Assignment="62" Source="Periodic Assessment of Suitability" Target="Periodic Assessment of Suitability" DataType="String" />
        <Column Assignment="63" Source="Next Suitability Assessment Date" Target="Next Suitability Assessment Date" DataType="DateTime" />
        <Column Assignment="64" Source="Relationship Rationale" Target="Relationship Rationale" DataType="String" />
        <Column Assignment="65" Source="Trading Frequency" Target="Trading Frequency" DataType="String" />
        <Column Assignment="66" Source="Average Trade Size" Target="Average Trade Size" DataType="String" />
        <Column Assignment="67" Source="Risk Attitude" Target="Risk Attitude" DataType="String" />
        <Column Assignment="68" Source="Contact" Target="Contact" DataType="String" />
        <Column Assignment="69" Source="Expertised Products" Target="Expertised Products" DataType="String" />
        <Column Assignment="70" Source="ConfirmIBODataRepresentsClientObjectives_ExpectedTrading" Target="ConfirmIBODataRepresentsClientObjectives_ExpectedTrading" DataType="String" />
        <Column Assignment="71" Source="Appropriateness - Client Knowledge and Experience" Target="Appropriateness - Client Knowledge and Experience" DataType="String" />
        <Column Assignment="72" Source="Next Appropriateness Assessment Date" Target="Next Appropriateness Assessment Date" DataType="DateTime" />
        <Column Assignment="73" Source="EEA Country" Target="EEA Country" DataType="String" />
        <Column Assignment="74" Source="Natural Person Identifier" Target="Natural Person Identifier" DataType="String" />
        <Column Assignment="75" Source="First Name" Target="First Name" DataType="String" />
        <Column Assignment="76" Source="Surname" Target="Surname" DataType="String" />
        <Column Assignment="77" Source="Date Of Birth" Target="Date Of Birth" DataType="DateTime" />
        <Column Assignment="78" Source="Investment Firm covered by Directive 2014/65/EU?" Target="Investment Firm covered by Directive 2014/65/EU?" DataType="String" />
        <Column Assignment="79" Source="Decision Maker Code" Target="Decision Maker Code" DataType="String" />
        <Column Assignment="80" Source="Decision Maker First Name" Target="Decision Maker First Name" DataType="String" />
        <Column Assignment="81" Source="Decision Maker Surname" Target="Decision Maker Surname" DataType="String" />
        <Column Assignment="82" Source="Decision Maker Date of Birth" Target="Decision Maker Date of Birth" DataType="DateTime" />
        <Column Assignment="83" Source="Securities Financing Transaction Indicator?" Target="Securities Financing Transaction Indicator?" DataType="String" />
        <Column Assignment="84" Source="Instrument Classification" Target="Instrument Classification" DataType="String" />
        <Column Assignment="85" Source="Does the Client have a Power of Attorney/Power of Representation?" Target="Does the Client have a Power of Attorney/Power of Representation?" DataType="String" />
        <Column Assignment="86" Source="Can Bank internally cross client's order flow?" Target="Can Bank internally cross client's order flow?" DataType="String" />
        <Column Assignment="87" Source="Can Bank use Smart Order Routing technology for client's order flow?" Target="Can Bank use Smart Order Routing technology for client's order flow?" DataType="String" />
        <Column Assignment="88" Source="Delegated Reporting Required" Target="Delegated Reporting Required" DataType="String" />
        <Column Assignment="89" Source="MiFID II BATS Assisted Reporting" Target="MiFID II BATS Assisted Reporting" DataType="String" />
        <Column Assignment="90" Source="MiFID II TradeWeb Assisted Reporting" Target="MiFID II TradeWeb Assisted Reporting" DataType="String" />
        <Column Assignment="91" Source="MiFID II Bloomberg APA Assisted Reporting" Target="MiFID II Bloomberg APA Assisted Reporting" DataType="String" />
        <Column Assignment="92" Source="Effective Date Of ATR" Target="Effective Date Of ATR" DataType="DateTime" />
        <Column Assignment="93" Source="MiFID II Eligible Flag" Target="MiFID II Eligible Flag" DataType="String" />
        <Column Assignment="94" Source="Member of the ESCB Flag" Target="Member of the ESCB Flag" DataType="String" />
        <Column Assignment="95" Source="Position Holder Category" Target="Position Holder Category" DataType="String" />
        <Column Assignment="96" Source="Completed MIFID II Task in a completed workflow" Target="Completed MIFID II Task in a completed workflow" DataType="String" />
        <Column Assignment="97" Source="MiFID_Last_Approval_Date" Target="MiFID_Last_Approval_Date" DataType="DateTime" />
        <Column Assignment="98" Source="LE_AnyCompletedMiFIDClassificationInCompletedCase" Target="LE_AnyCompletedMiFIDClassificationInCompletedCase" DataType="String" />
    </RecordTemplate>
</ExtractConfig>

```

assets/templates/RegCentral_93_101.xml:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<!-- Source=Target deliberately identical for now - real Target renames come later,
     once transform is actually needed (see docs/decisions.md). -->
<ExtractConfig ExtractType="CSV" DateFormat="M/d/yyyy h:mm:ss tt" MaxRetry="5">
    <RecordTemplate>
        <Column Assignment="1" Source="fid" Target="fid" DataType="String" />
        <Column Assignment="2" Source="full_legal_name_of_the_named_entity" Target="full_legal_name_of_the_named_entity" DataType="String" />
        <Column Assignment="3" Source="lei_of_the_named_entity" Target="lei_of_the_named_entity" DataType="String" />
        <Column Assignment="4" Source="is_the_named_entity_an_individual" Target="is_the_named_entity_an_individual" DataType="String" />
        <Column Assignment="5" Source="is_the_named_entity_not_an_eligible_derivatives_party" Target="is_the_named_entity_not_an_eligible_derivatives_party" DataType="String" />
        <Column Assignment="6" Source="named_entity_classification_method" Target="named_entity_classification_method" DataType="String" />
        <Column Assignment="7" Source="evidenced_eligible_derivatives_party_s50_2" Target="evidenced_eligible_derivatives_party_s50_2" DataType="String" />
        <Column Assignment="8" Source="eligible_derivatives_party_representation" Target="eligible_derivatives_party_representation" DataType="String" />
        <Column Assignment="9" Source="eligible_derivatives_party_guaranteed_or_fully_supported" Target="eligible_derivatives_party_guaranteed_or_fully_supported" DataType="String" />
        <Column Assignment="10" Source="name_of_guarantor_or_full_supporter" Target="name_of_guarantor_or_full_supporter" DataType="String" />
        <Column Assignment="11" Source="eligible_derivatives_party_waiver" Target="eligible_derivatives_party_waiver" DataType="String" />
        <Column Assignment="12" Source="nature_of_named_persons_business" Target="nature_of_named_persons_business" DataType="String" />
        <Column Assignment="13" Source="commercial_risks" Target="commercial_risks" DataType="String" />
        <Column Assignment="14" Source="commercial_risks_other_risks" Target="commercial_risks_other_risks" DataType="String" />
        <Column Assignment="15" Source="foreign_liquidity_provider_exemption" Target="foreign_liquidity_provider_exemption" DataType="String" />
    </RecordTemplate>
</ExtractConfig>

```

report def

report_definitions/fenergo_regcentral_apac_report.py:

```python
REPORT_NAME = "Fenergo_RegCentral_APAC"
SQL_FILE = "Fenergo_RegCentral_APAC.sql"
TEMPLATE_FILE = "Fenergo_RegCentral_APAC.xml"
ARCHIVE_PATH = "RegCentral_APAC"
SFTP_CONNECTION = "RegCentral"

```

report_definitions/mifid_onboarding_report.py:

```python
# Distinct from "RegCentral_MiFID" (regcentral_mifid_report.py) - different query,
# different (much larger) column set. Not a replacement for it.
REPORT_NAME = "MiFID_Onboarding"
SQL_FILE = "Mifid_Onboarding.sql"
TEMPLATE_FILE = "Mifid_Onboarding.xml"
ARCHIVE_PATH = "MiFID_Onboarding"
SFTP_CONNECTION = "RegCentral"

```

report_definitions/regcentral_93_101_report.py:

```python
REPORT_NAME = "RegCentral_93_101"
SQL_FILE = "RegCentral_93_101.sql"
TEMPLATE_FILE = "RegCentral_93_101.xml"
ARCHIVE_PATH = "RegCentral_93_101"
SFTP_CONNECTION = "RegCentral"

```

report definitions changes

```python
# This already exists, 
def test_get_returns_product_report_definition():
#...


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

```

# App Sec Stuff

## Scope determination: **Out of Scope** (today)

Walking the flowchart against the actual codebase:

| Question | Answer | Why |
|---|---|---|
| BNS Developed App? | **Yes** | In-house Python app, we own the source |
| Mobile App? | **No** | N/A |
| Web App? (website / web service / web API / microservices) | **No** | It's a CLI batch tool (`python -m app.cli run-report ...`) run as a Kubernetes **Job** (run-to-completion), not a **Service**. Confirmed: no FastAPI/Flask/any web framework anywhere in `requirements.txt` or the code, no `ports:` in `docker-compose.yml`, no `Service`/ports in the k8s manifests. There's no listening socket anywhere in this app. |

## SAST workflow: not currently applicable

This diagram is different in kind from the first one — it's not a scoping gate (no "BNS app / mobile / web app" diamonds), it's the **sign-off procedure** that runs *after* an app has already been determined to need SAST. It picks up at "commit code" and assumes scanning is already mandatory for you.

Applicability therefore inherits from the first workflow's result, not from anything new in this diagram: since fenergo-platform came out **Not in Scope** (no web-app component), and that first page explicitly ties "SAST, SCA, DAST, and MAST ... for every Production Release" to the in-scope determination, this sign-off flow isn't currently triggered for your production releases.

Worth noting for the call, since it's good context either way:

- **How it works once it does apply** (e.g. if/when the inbound Fenergo listener ships and flips you to in-scope): pipeline or local SAST run on commit → Critical/High findings get reviewed → evidence collected and sent to Global IS&C/AppSec → they validate for false positives → conditional sign-off goes through JIRA if requested → AppSec registers the SAST assessment in JIRA and generates the formal sign-off → sent back to the dev team. That's a real CI/CD integration point you don't have today (no pipeline SAST tooling currently wired in, since there's never been a trigger to need one).
- This is also a second, independent confirmation of the "not in scope" conclusion — it reinforces what to say on the call rather than changing it.

I've saved the app's AppSec-relevant profile (architecture, data sensitivity, network posture, the inbound-listener caveat) plus both confirmed determinations to memory, so I can run the remaining 3+ workflows against the same facts without re-deriving them each time — just send the next image.


## DAST workflow: not applicable

DAST tools work by dynamically attacking a *running, reachable* application over HTTP — it's a black-box scan against a live web interface. This flow's own branches assume that's true (routes through "Does local IS&C have WIS [Web Interface Scanner]?", "Request web scan") — there's no path in this diagram for an app with no web interface to scan at all.

Fenergo-platform has nothing to point a DAST scanner at: no listening port, no web interface, no HTTP endpoint — it's a CLI batch job that runs to completion and exits. Consistent with the first workflow's "Web App? No" answer, DAST is **not applicable** today, for the same underlying reason (no web surface), not a new reason.

Same caveat as before: if the planned inbound Fenergo notification listener ever gets built, that endpoint would become exactly the kind of live web target this DAST flow is designed to scan.

I've updated the saved profile with this third confirmed workflow — send the next one whenever ready.

## Summary

Since **Web App = No**, per the diagram's own wiring you go straight to **Not in Scope** — the Critical-Information-Asset / Internet-Facing / Public-Cloud checks only fire *after* a "Web App? Yes", and the written standard at the bottom of the page confirms this explicitly ("All **web applications** that are... CIA / Internet Facing / Public Cloud... All mobile applications" — nothing about plain batch/CLI apps regardless of data sensitivity).

Also note the page's own line: *"should the team determine the application is not in scope, please engage Security Enablement and Application Security"* — so this isn't self-certify-and-done; you'll need to formally log the determination with them, which lines up with why you have this call.

---

## Call notes

**What the app does (one line):** Submits a SQL query to Fenergo's Advanced Reporting API, polls until ready, downloads the CSV, remaps columns via an XML template, generates a checksum/manifest, delivers both files over SFTP, optionally emails a completion notice. Runs on a schedule/on-demand as a Kubernetes Job, then exits — it never stays running.

**What's exposed / network posture — all outbound, nothing inbound:**
- Fenergo Advanced Reporting API — outbound HTTPS only (we call them, OAuth client-credentials)
- SFTP delivery to several named downstream destinations (RegCentral, ClientCentralData, TMX, etc.) — outbound only, paramiko with `RejectPolicy` + a pinned `known_hosts` file (no auto-trust-on-first-use)
- SMTP for completion emails — outbound only
- SQL Server (bank-operated) — only for this app's own internal run-tracking (did report X run, when, success/failure); never business/report data
- **No listening ports, no web server, no public endpoint today.**

**Data handled:** client/entity onboarding and relationship data pulled from Fenergo (legal entity names, counterparty relationships) for regulatory/compliance reports (EDL/Fircosoft sanctions-screening feed, GTT onboarding-status feeds for China/Singapore/Product, CCD). One report's own manifest metadata explicitly tags its security classification as `"cpi"` — worth naming that to AppSec as acknowledgment the data itself is sensitive even though the app isn't web-facing.

**Deployment:** Rancher-managed Kubernetes cluster (internal, not a public cloud provider), SQL Server for persistence (also internal/bank-operated) — so "Public Cloud?" is a No today regardless of the Web App gate.

**Anything of security concern I noticed (worth mentioning proactively, nothing blocking):**
- All secrets (Fenergo client secret, SFTP keys, SMTP/DB passwords) come from env vars / Vault at runtime — none committed to the repo.
- SFTP host-key verification is strict (`RejectPolicy`, pinned `known_hosts`) — good control, worth naming as a positive.
- `HTTPX_VERIFY_SSL` and `SMTP_USE_TLS` both default to `True`.
- One thing you may get asked about: the SQL Server ODBC connection string sets `TrustServerCertificate=yes`, which skips server-certificate validation on that one connection. It's inside the internal network, but it's the one TLS-verification exception in the codebase — have an answer ready for why (likely just "self-signed internal cert, no public CA chain to validate against") in case they probe it.
- The planned inbound listener (above) is the one item that will need its own AppSec review when built — flag it now as "coming," not hide it.

# EMAIL design

```env
# --- Email notifications (SMTP) - net new 2026-11-29, see docs/decisions.md ---
# All TBD - real corporate SMTP relay details not yet confirmed.
# SMTP_HOST=smtp.example.bns
# SMTP_PORT=587
# SMTP_USE_TLS=true
# SMTP_USERNAME=TBD
# SMTP_PASSWORD=TBD
# EMAIL_FROM_ADDRESS=fenergo-reporting@bns.com
# EMAIL_RETRY_COUNT=3
# EMAIL_SEND_TIMEOUT_SECONDS=30

# "AllDownstream" email connection (net new 2026-11-29) - registered, not yet wired
# to any report. One address or many both go in the same comma-separated var.
# EMAIL_ALLDOWNSTREAM_RECIPIENTS=ops-team@bns.com,data-team@bns.com
```

requirements.txt:

```txt
httpx==0.27.0
pandas==2.2.1
pydantic-settings==2.2.1
loguru==0.7.2
sqlalchemy>=2.0
alembic>=1.13
tenacity>=8.2
paramiko>=3.4
typer>=0.12
psycopg2-binary>=2.9
pyodbc>=5.1
jinja2>=3.1

```

app/cli.py:

```python
import asyncio
from pathlib import Path
from typing import Optional

import typer
from sqlalchemy.exc import SQLAlchemyError

from app.services.reporting_orchestrator import (
    ReportingOrchestrator,
    UtilityOperationResult,
)

app = typer.Typer(help="Fenergo downstream reporting integration CLI")


def _format_cli_error(exc: Exception) -> str:
    """Hide raw driver/table-level detail (e.g. "(sqlite3.OperationalError) no
    such table: ...") behind one generic message - every backend's DBAPI
    errors surface through SQLAlchemyError. Non-DB exceptions pass through
    unchanged."""
    if isinstance(exc, SQLAlchemyError):
        return (
            "Database is unavailable or not yet provisioned for this "
            "environment - contact the platform team."
        )
    return str(exc)


def _print_utility_result(result: UtilityOperationResult) -> None:
    """Shared print for transform-report/create-marker/deliver - the tracked
    (execution_id given) vs. untracked split is the whole point of the
    --execution-id flag, so make it visible in the CLI output too."""
    if result.execution_id:
        typer.secho(
            f"COMPLETED - execution_id={result.execution_id} "
            f"output={result.output_path}",
            fg=typer.colors.GREEN,
        )
    else:
        typer.secho(
            f"COMPLETED (untracked, no --execution-id given) - "
            f"output={result.output_path}",
            fg=typer.colors.GREEN,
        )


@app.callback()
def main():
    """Fenergo downstream reporting integration CLI.

    Kept as an explicit no-op callback (rather than a single bare command) so
    Typer keeps subcommand routing even as more commands are added -
    docs/roadmap.md Days 21-23: run-report (Flow 1), transform-report (Flow 2),
    create-marker (Flow 3), plus submit/poll/download/transform/deliver - the
    same Flow 1 sequence broken into independently-callable, resumable stages
    (each takes/hands off a small execution_id/presigned_url, not full file
    paths) for Airflow (or manual) composability. See README.md "Running things".
    """


_SFTP_HELP = (
    "Deliver via the configured SFTP landing zone. Defaults to on. Use "
    "--no-sftp with no --output-path to skip delivery entirely (the run "
    "stays at its last real status, nothing is delivered anywhere)."
)
_OUTPUT_PATH_HELP = (
    "Copy the output (and marker, if generated) to this local directory "
    "instead of SFTP. Mutually exclusive with --sftp."
)
_TRACK_HELP = (
    "Persist execution/file_processing rows to the database (default). "
    "--no-track runs the same real pipeline with no DB writes at all - for "
    "Airflow smoke-testing only. Never enable retries with --no-track."
)
_EMAIL_HELP = (
    "Send a success/failure notification email per the report's EMAIL_CONNECTION "
    "config. Defaults to the report's own setting, independent of --track; "
    "--no-email suppresses it for this run only, even if configured."
)


@app.command("run-report")
def run_report(
    report_name: str = typer.Argument(
        ..., help="Registered report name, e.g. ChinaGTTReport"
    ),
    generate_marker: Optional[bool] = typer.Option(
        None,
        "--generate-marker/--no-generate-marker",
        help="Override the report's default marker-generation behavior for this run.",
    ),
    sftp: Optional[bool] = typer.Option(None, "--sftp/--no-sftp", help=_SFTP_HELP),
    output_path: Optional[Path] = typer.Option(
        None, "--output-path", help=_OUTPUT_PATH_HELP
    ),
    track: bool = typer.Option(True, "--track/--no-track", help=_TRACK_HELP),
    email: Optional[bool] = typer.Option(None, "--email/--no-email", help=_EMAIL_HELP),
):
    """Run Flow 1 end-to-end: submit -> poll -> download -> transform -> deliver."""
    orchestrator = ReportingOrchestrator()
    try:
        execution = asyncio.run(
            orchestrator.run_report(
                report_name,
                generate_marker=generate_marker,
                sftp=sftp,
                local_destination=output_path,
                track=track,
                send_email=email,
            )
        )
    except Exception as exc:
        typer.secho(f"FAILED: {_format_cli_error(exc)}", fg=typer.colors.RED)
        raise typer.Exit(code=1)

    if track:
        typer.secho(
            f"{execution.status} - execution_id={execution.execution_id} "
            f"output={execution.output_file_path}",
            fg=typer.colors.GREEN,
        )
    else:
        typer.secho(
            f"{execution.status} (untracked) - output={execution.output_file_path}",
            fg=typer.colors.GREEN,
        )


@app.command("transform-report")
def transform_report(
    report_name: str = typer.Argument(
        ..., help="Registered report name, e.g. ChinaGTTReport"
    ),
    input_csv_path: Path = typer.Argument(
        ..., help="Existing CSV file to transform - no Fenergo submission/polling"
    ),
    generate_marker: Optional[bool] = typer.Option(
        None,
        "--generate-marker/--no-generate-marker",
        help="Override the report's default marker-generation behavior for this run.",
    ),
    execution_id: Optional[str] = typer.Option(
        None,
        "--execution-id",
        help=(
            "Existing execution_id (a prior run-report/submit for this same "
            "report) to attach real file_processing tracking to. Omit to run "
            "untracked (no DB row written)."
        ),
    ),
    sftp: Optional[bool] = typer.Option(None, "--sftp/--no-sftp", help=_SFTP_HELP),
    output_path: Optional[Path] = typer.Option(
        None, "--output-path", help=_OUTPUT_PATH_HELP
    ),
):
    """Run Flow 2: transform an existing CSV against report_name's template,
    then deliver - no submit/poll/download."""
    orchestrator = ReportingOrchestrator()
    try:
        result = asyncio.run(
            orchestrator.transform_existing_csv(
                report_name,
                input_csv_path,
                generate_marker=generate_marker,
                execution_id=execution_id,
                sftp=sftp,
                local_destination=output_path,
            )
        )
    except Exception as exc:
        typer.secho(f"FAILED: {_format_cli_error(exc)}", fg=typer.colors.RED)
        raise typer.Exit(code=1)

    _print_utility_result(result)


@app.command("create-marker")
def create_marker(
    file_path: Path = typer.Argument(
        ..., help="Existing file to checksum and deliver - no report involved"
    ),
    execution_id: Optional[str] = typer.Option(
        None,
        "--execution-id",
        help=(
            "Existing execution_id to attach real file_processing tracking to. "
            "Omit to run untracked (no DB row written)."
        ),
    ),
    sftp: Optional[bool] = typer.Option(None, "--sftp/--no-sftp", help=_SFTP_HELP),
    output_path: Optional[Path] = typer.Option(
        None, "--output-path", help=_OUTPUT_PATH_HELP
    ),
):
    """Run Flow 3: generate a .mrk SHA256 checksum for an arbitrary file and
    deliver it - no report, no template."""
    orchestrator = ReportingOrchestrator()
    try:
        result = orchestrator.generate_marker_for_file(
            file_path,
            execution_id=execution_id,
            sftp=sftp,
            local_destination=output_path,
        )
    except Exception as exc:
        typer.secho(f"FAILED: {_format_cli_error(exc)}", fg=typer.colors.RED)
        raise typer.Exit(code=1)

    _print_utility_result(result)


@app.command("submit")
def submit(
    report_name: str = typer.Argument(
        ..., help="Registered report name, e.g. ChinaGTTReport"
    ),
):
    """Stage 1/4: submit report_name to Fenergo. Prints execution_id - pass it to
    `poll` next. Does not poll/download/transform/deliver."""
    orchestrator = ReportingOrchestrator()
    try:
        execution = asyncio.run(orchestrator.submit_report(report_name))
    except Exception as exc:
        typer.secho(f"FAILED: {_format_cli_error(exc)}", fg=typer.colors.RED)
        raise typer.Exit(code=1)

    typer.secho(
        f"COMPLETED - execution_id={execution.execution_id} "
        f"fenergo_report_id={execution.fenergo_report_id}",
        fg=typer.colors.GREEN,
    )


@app.command("poll")
def poll(
    execution_id: str = typer.Argument(..., help="execution_id printed by `submit`"),
    once: bool = typer.Option(
        False,
        "--once",
        help=(
            "Single status check, no internal wait-loop - exits non-zero "
            "(PENDING, not FAILED) if not yet Completed, so a plain Airflow "
            "BashOperator(retries=N, retry_delay=...) can drive this as a "
            "sensor instead of blocking a worker for the full poll timeout."
        ),
    ),
):
    """Stage 2/4: poll Fenergo for an execution `submit` already created. Prints
    presigned_url - not persisted, pass it to `download` next."""
    orchestrator = ReportingOrchestrator()
    try:
        poll_result = asyncio.run(orchestrator.poll_execution(execution_id, once=once))
    except Exception as exc:
        typer.secho(f"FAILED: {_format_cli_error(exc)}", fg=typer.colors.RED)
        raise typer.Exit(code=1)

    if once and poll_result.status != "Completed":
        typer.secho(
            f"PENDING - execution_id={execution_id} status={poll_result.status}",
            fg=typer.colors.YELLOW,
        )
        raise typer.Exit(code=1)

    typer.secho(
        f"COMPLETED - execution_id={execution_id} "
        f"presigned_url={poll_result.presigned_url}",
        fg=typer.colors.GREEN,
    )


@app.command("download")
def download(
    execution_id: str = typer.Argument(..., help="execution_id printed by `submit`"),
    presigned_url: str = typer.Argument(..., help="presigned_url printed by `poll`"),
):
    """Stage 3/4: download the CSV `poll` made ready. Prints downloaded_file_path -
    pass execution_id to `transform` next (no need to pass the path itself)."""
    orchestrator = ReportingOrchestrator()
    try:
        execution = asyncio.run(
            orchestrator.download_execution(execution_id, presigned_url)
        )
    except Exception as exc:
        typer.secho(f"FAILED: {_format_cli_error(exc)}", fg=typer.colors.RED)
        raise typer.Exit(code=1)

    typer.secho(
        f"COMPLETED - execution_id={execution.execution_id} "
        f"downloaded_file_path={execution.downloaded_file_path}",
        fg=typer.colors.GREEN,
    )


@app.command("transform")
def transform(
    execution_id: str = typer.Argument(..., help="execution_id printed by `submit`"),
):
    """Stage 4/4: transform the CSV `download` produced, against the execution's
    report's template. Prints output - pass it to `create-marker`/`deliver` next."""
    orchestrator = ReportingOrchestrator()
    try:
        execution = asyncio.run(orchestrator.transform_execution(execution_id))
    except Exception as exc:
        typer.secho(f"FAILED: {_format_cli_error(exc)}", fg=typer.colors.RED)
        raise typer.Exit(code=1)

    typer.secho(
        f"COMPLETED - execution_id={execution.execution_id} "
        f"output={execution.output_file_path}",
        fg=typer.colors.GREEN,
    )


@app.command("deliver")
def deliver(
    file_path: Path = typer.Argument(..., help="Existing local file to deliver"),
    target: str = typer.Option(
        "success",
        "--target",
        help="Which configured landing zone to deliver to.",
        case_sensitive=False,
    ),
    remote_filename: Optional[str] = typer.Option(
        None, "--remote-filename", help="Override the remote filename."
    ),
    execution_id: Optional[str] = typer.Option(
        None,
        "--execution-id",
        help=(
            "Existing execution_id to attach real file_processing tracking to. "
            "Omit to run untracked (no DB row written)."
        ),
    ),
):
    """Deliver an arbitrary local file over SFTP - no report, template, or prior
    stage involved. The production equivalent of poc/diagnostic_deliver.py."""
    orchestrator = ReportingOrchestrator()
    try:
        result = orchestrator.deliver_file(
            file_path,
            target=target,
            remote_filename=remote_filename,
            execution_id=execution_id,
        )
    except Exception as exc:
        typer.secho(f"FAILED: {_format_cli_error(exc)}", fg=typer.colors.RED)
        raise typer.Exit(code=1)

    _print_utility_result(result)


if __name__ == "__main__":
    app()

```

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

new app/services/email_connection_service.py:

```python
import os

from app.services.notification_service import (
    EmailConnectionSettings,
    NotificationConfigError,
)
from email_connections import all_downstream


class EmailConnectionService:
    """Owns the connection-name -> recipient-list registry, mirroring
    SFTPConnectionService: connection NAMES are a small registry of files under
    email_connections/ (structural, safe to commit) - the actual addresses are
    resolved from real environment variables at the point of use.

    Env var naming convention, mirroring SFTP's: EMAIL_<NAME_UPPER>_RECIPIENTS,
    a comma-separated string - one address or many both go through the same
    parsing, stripped of surrounding whitespace."""

    _registry: set[str] = {module.CONNECTION_NAME for module in (all_downstream,)}

    @classmethod
    def get(cls, connection_name: str) -> EmailConnectionSettings:
        if connection_name not in cls._registry:
            raise KeyError(f"No email connection registered for '{connection_name}'")

        env_var = f"EMAIL_{connection_name.upper()}_RECIPIENTS"
        raw = os.environ.get(env_var)
        recipients = [addr.strip() for addr in (raw or "").split(",") if addr.strip()]
        if not recipients:
            raise NotificationConfigError(
                f"{env_var} must be set to use email connection '{connection_name}'"
            )

        return EmailConnectionSettings(
            connection_name=connection_name, recipients=recipients
        )

```

new email_connections/__init__.py:

```python
```

email_connections/all_downstream.py:

```python
CONNECTION_NAME = "AllDownstream"
```

new app/services/notification_service.py:

```python
import smtplib
from dataclasses import dataclass
from email.message import EmailMessage
from typing import Callable, Optional, Protocol

from jinja2 import Environment, FileSystemLoader, select_autoescape
from tenacity import Retrying, retry_if_exception, stop_after_attempt, wait_exponential

from app.core.config import settings
from app.core.logging import log


class NotificationConfigError(Exception):
    """Raised when required email settings (SMTP host/from-address/recipients)
    are missing - a configuration problem, not a transient send failure."""


class NotificationError(Exception):
    """Raised when an SMTP send fails after exhausting retries, or hits a
    non-retryable error (e.g. bad credentials)."""


@dataclass
class EmailConnectionSettings:
    connection_name: str
    recipients: list[str]


@dataclass
class NotificationContext:
    report_name: str
    status: str
    execution_id: str
    output_file_path: Optional[str] = None
    failure_stage: Optional[str] = None
    error_message: Optional[str] = None


class SMTPClientLike(Protocol):
    def starttls(self) -> object: ...
    def login(self, username: str, password: str) -> object: ...
    def sendmail(self, from_addr: str, to_addrs: list[str], msg: str) -> object: ...
    def quit(self) -> object: ...


def _is_retryable_smtp_error(exc: BaseException) -> bool:
    if isinstance(exc, smtplib.SMTPAuthenticationError):
        return False
    return isinstance(exc, (smtplib.SMTPException, OSError))


class NotificationService:
    """Sends a report-run notification email over SMTP (stdlib smtplib), with a
    Jinja2-rendered body. Does NOT decide whether to send - see
    reporting_orchestrator.py's _send_report_notification() for that."""

    def __init__(
        self, smtp_client_factory: Optional[Callable[[], SMTPClientLike]] = None
    ):
        self._test_client_factory = smtp_client_factory

    def _require_setting(self, name: str) -> str:
        value = getattr(settings, name)
        if not value:
            raise NotificationConfigError(
                f"{name} must be set to send email notifications"
            )
        return value

    def send(
        self,
        context: NotificationContext,
        recipients: list[str],
        template_filename: Optional[str] = None,
    ) -> None:
        """recipients: already resolved (see email_connection_service.py) -
        this service doesn't know about named connections, same split as
        DeliveryService.deliver()'s pre-resolved `connection` argument."""
        from_address = self._require_setting("EMAIL_FROM_ADDRESS")
        self._require_setting("SMTP_HOST")

        body_html = self._render_body(context, template_filename)
        message = self._build_message(context, from_address, recipients, body_html)
        self._send_via_smtp(message, recipients)
        log.info(f"Notification sent for {context.report_name} to {recipients}")

    def _render_body(
        self, context: NotificationContext, template_filename: Optional[str]
    ) -> str:
        env = Environment(
            loader=FileSystemLoader(str(settings.email_template_path)),
            autoescape=select_autoescape(["html"]),
        )
        template = env.get_template(template_filename or "default.html.j2")
        return template.render(
            report_name=context.report_name,
            status=context.status,
            execution_id=context.execution_id,
            output_file_path=context.output_file_path,
            failure_stage=context.failure_stage,
            error_message=context.error_message,
        )

    @staticmethod
    def _build_message(
        context: NotificationContext,
        from_address: str,
        recipients: list[str],
        body_html: str,
    ) -> EmailMessage:
        message = EmailMessage()
        message["Subject"] = f"[{context.status}] {context.report_name} report run"
        message["From"] = from_address
        message["To"] = ", ".join(recipients)
        message.set_content(body_html, subtype="html")
        return message

    def _send_via_smtp(self, message: EmailMessage, recipients: list[str]) -> None:
        try:
            for attempt in Retrying(
                retry=retry_if_exception(_is_retryable_smtp_error),
                stop=stop_after_attempt(settings.EMAIL_RETRY_COUNT),
                wait=wait_exponential(multiplier=1, min=1, max=10),
                reraise=True,
            ):
                with attempt:
                    self._attempt_send(message, recipients)
        except smtplib.SMTPAuthenticationError as exc:
            raise NotificationError(f"SMTP authentication failed: {exc}") from exc
        except (smtplib.SMTPException, OSError) as exc:
            raise NotificationError(
                f"Email send failed after {settings.EMAIL_RETRY_COUNT} attempt(s): {exc}"
            ) from exc

    def _attempt_send(self, message: EmailMessage, recipients: list[str]) -> None:
        if self._test_client_factory is not None:
            client = self._test_client_factory()
        else:
            client = smtplib.SMTP(
                settings.SMTP_HOST,
                settings.SMTP_PORT,
                timeout=settings.EMAIL_SEND_TIMEOUT_SECONDS,
            )
        try:
            if settings.SMTP_USE_TLS:
                client.starttls()
            if settings.SMTP_USERNAME:
                client.login(settings.SMTP_USERNAME, settings.SMTP_PASSWORD)
            client.sendmail(message["From"], recipients, message.as_string())
        finally:
            client.quit()

```

app/services/report_definition_service.py:

```python
from dataclasses import dataclass
from pathlib import Path
from typing import Optional

from app.core.config import settings
from app.services.fenergo_service import ReportSource
from report_definitions import (
    cander_report,
    ccd_delta_report,
    ccd_email_report,
    ccd_report,
    china_gtt_report,
    edl_report,
    fenergo_regcentral_apac_report,
    fenergo_regcentral_euemirextract_report,
    fenergo_regcentral_report,
    fenergo_regcentral_ukemirextract_report,
    mifid_onboarding_report,
    product_report,
    regcentral_93_101_report,
    regcentral_mifid_report,
    singapore_report,
    uk_product_report,
)


@dataclass
class ReportDefinition:
    """Exactly one of sql_file or saved_query_id must be set, never both, never
    neither - mirrors ReportSource's exclusivity rule in fenergo_service.py.

    archive_path (required, e.g. "GTT/China"): where this report's output lives,
    relative to the Archive/Failed root - see reporting_orchestrator.py's
    _resolve_output_directory(). Locally that's settings.download_path/archive_path
    directly (no Archive/Failed split); once settings.AUDIT_ROOT is set (K8s), it
    becomes AUDIT_ROOT/Archive/archive_path on success or AUDIT_ROOT/Failed/
    archive_path if delivery fails after a file was produced (docs/decisions.md
    2026-08-24). Required, not defaulted - every real report needs a real answer
    here, not a silent fallback that could be wrong.

    sftp_connection (optional, e.g. "ClientCentralData"): which named SFTP
    connection (app/services/sftp_connection_service.py) this report delivers to.
    None means "use the legacy single global SFTP_* settings" - see
    delivery_service.py.

    additional_sftp_connections (optional, e.g. ("DUCO",)): extra named
    connections that get the same artifact after sftp_connection's primary
    delivery - e.g. CCD delivering to both CCD and DUCO. Empty (default) keeps
    the single-connection behavior unchanged.

    marker_type ("sha256" default): sidecar-file strategy, see
    reporting_orchestrator.py's _generate_marker_artifact(). Non-"sha256"
    requires both manifest_* fields set.

    output_filename_template (optional): overrides the default
    "{report_name}_{date}.csv" output filename, see _resolve_output_filename().

    marker_filename_template (optional, e.g. EDL's "..._Marker_{date}.csv"):
    a full override for the marker/manifest artifact's filename, used as-is -
    no ".mrk" appended. None (default): marker keeps the legacy
    <output filename>.mrk convention, see _generate_marker_artifact().

    output_timestamp_format (optional, e.g. "%Y%m%d%H%M"): overrides the strftime
    format for that template's "{date}" - default stays "%Y%m%d" (see
    _timestamp()).

    email_connection (optional, e.g. "AllDownstream"): which named email
    connection (app/services/email_connection_service.py) this report notifies
    on run completion. None (default): this report sends no email.

    email_template (optional, e.g. "my_report.html.j2"): filename inside
    assets/email_templates/ to use instead of the shared default.html.j2."""

    template_file: str
    archive_path: str
    sql_file: Optional[str] = None
    saved_query_id: Optional[str] = None
    generate_marker: bool = True
    sftp_connection: Optional[str] = None
    additional_sftp_connections: tuple[str, ...] = ()
    marker_type: str = "sha256"
    output_filename_template: Optional[str] = None
    marker_filename_template: Optional[str] = None
    output_timestamp_format: Optional[str] = None
    email_connection: Optional[str] = None
    email_template: Optional[str] = None
    manifest_source_appl: Optional[dict] = None
    manifest_source_file_static: Optional[dict] = None

    def __post_init__(self):
        if bool(self.sql_file) == bool(self.saved_query_id):
            raise ValueError("Exactly one of sql_file or saved_query_id must be set")
        if self.marker_type != "sha256":
            if not (self.manifest_source_appl and self.manifest_source_file_static):
                raise ValueError(
                    f"marker_type={self.marker_type!r} requires manifest_source_appl "
                    "and manifest_source_file_static to both be set"
                )
            # Pre-declared (any value) so manifest_service.py can update them in
            # place and preserve whichever position they're declared at.
            missing = {
                "recordCount",
                "dataFileURI",
            } - self.manifest_source_file_static.keys()
            if missing:
                raise ValueError(
                    f"manifest_source_file_static is missing {sorted(missing)}"
                )


class ReportDefinitionService:
    """Owns the report-name -> {sql_file | saved_query_id, template_file} registry."""

    _registry: dict[str, ReportDefinition] = {
        module.REPORT_NAME: ReportDefinition(
            template_file=module.TEMPLATE_FILE,
            archive_path=module.ARCHIVE_PATH,
            sql_file=getattr(module, "SQL_FILE", None),
            saved_query_id=getattr(module, "SAVED_QUERY_ID", None),
            generate_marker=getattr(module, "GENERATE_MARKER", True),
            sftp_connection=getattr(module, "SFTP_CONNECTION", None),
            additional_sftp_connections=tuple(
                getattr(module, "ADDITIONAL_SFTP_CONNECTIONS", ())
            ),
            marker_type=getattr(module, "MARKER_TYPE", "sha256"),
            output_filename_template=getattr(module, "OUTPUT_FILENAME_TEMPLATE", None),
            marker_filename_template=getattr(module, "MARKER_FILENAME_TEMPLATE", None),
            output_timestamp_format=getattr(module, "OUTPUT_TIMESTAMP_FORMAT", None),
            email_connection=getattr(module, "EMAIL_CONNECTION", None),
            email_template=getattr(module, "EMAIL_TEMPLATE", None),
            manifest_source_appl=getattr(module, "MANIFEST_SOURCE_APPL", None),
            manifest_source_file_static=getattr(
                module, "MANIFEST_SOURCE_FILE_STATIC", None
            ),
        )
        for module in (
            cander_report,
            ccd_delta_report,
            ccd_email_report,
            ccd_report,
            china_gtt_report,
            edl_report,
            fenergo_regcentral_apac_report,
            fenergo_regcentral_euemirextract_report,
            fenergo_regcentral_report,
            fenergo_regcentral_ukemirextract_report,
            mifid_onboarding_report,
            product_report,
            regcentral_93_101_report,
            regcentral_mifid_report,
            singapore_report,
            uk_product_report,
        )
    }

    @classmethod
    def get(cls, report_name: str) -> ReportDefinition:
        try:
            return cls._registry[report_name]
        except KeyError:
            raise KeyError(
                f"No report definition registered for '{report_name}'"
            ) from None

    @classmethod
    def sql_file_path(cls, report_name: str) -> Path:
        definition = cls.get(report_name)
        if definition.sql_file is None:
            raise ValueError(
                f"Report '{report_name}' is saved-query-based (no local .sql file) - "
                f"use report_source() instead of sql_file_path()"
            )
        return settings.sql_query_path / definition.sql_file

    @classmethod
    def template_file_path(cls, report_name: str) -> Path:
        return settings.template_path / cls.get(report_name).template_file

    @classmethod
    def report_source(cls, report_name: str) -> ReportSource:
        """Builds the correct ReportSource for a report - reads the .sql file text
        for sql_file-based definitions, or wraps saved_query_id directly. Callers
        never need to branch on which variant a report definition uses."""
        definition = cls.get(report_name)
        if definition.sql_file is not None:
            return ReportSource(sql_query=cls.sql_file_path(report_name).read_text())
        return ReportSource(saved_query_id=definition.saved_query_id)

```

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
    assert definition.sftp_connection == "RegCentral"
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
    CronJob), not something this registry entry or the CLI enforces."""
    ccd = ReportDefinitionService.get("CCD")
    delta = ReportDefinitionService.get("CCD_Delta")
    assert delta.sql_file == ccd.sql_file
    assert delta.template_file == ccd.template_file
    assert delta.archive_path == ccd.archive_path
    assert delta.sftp_connection == ccd.sftp_connection
    assert delta.output_filename_template == "Fenergo_CCD_{date}.csv"
    assert delta.output_timestamp_format == "%Y%m%d%H%M"
    # CCD_Delta goes to CCD only, not CCD's additional DUCO destination.
    assert delta.additional_sftp_connections == ()


def test_get_returns_ccd_report_definition_delivers_to_ccd_and_duco():
    definition = ReportDefinitionService.get("CCD")
    assert definition.sftp_connection == "CCD"
    assert definition.additional_sftp_connections == ("DUCO",)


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
```


# Prompt: TMX service scoping interview

Paste everything below into your AI chat of choice to scope the new "TMX service" for
this reporting platform (fenergo-platform).

---

You are helping a developer scope a new "TMX service" for an existing Python reporting
platform. Interview them using the questions below - ask a few at a time, not all at
once - using their answers plus the background facts here to reason about the right
design. When the interview is done, produce one markdown document (see "What to produce
at the end") - that document is the deliverable. It goes to two audiences: the project
owner deciding if the plan makes sense, and later a coding AI that will use it to
actually build the service - so it must be precise and unambiguous, not just a summary.

## Background: how this platform's reports already work

Every existing report runs through one pipeline: submit a SQL query to an external
reporting system (Fenergo) -> poll until it's ready -> download the resulting CSV ->
remap its columns through an XML template -> generate a checksum/manifest file ->
deliver both files over SFTP -> optionally send a completion email. A report is just one
small config file (which SQL file, which XML template, which SFTP destination) - the
rest of the pipeline is generic and reused by every report. It's run via
`python -m app.cli run-report <ReportName>` (flags exist for skipping the DB-write audit
trail, skipping the email, or copying output locally instead of SFTP).

An SFTP destination named "TMX" is already registered in the codebase, not yet used by
any report. Its configured host contains "ClientIDMapping" - a hint (not a confirmed
fact) that TMX's output may be a client-ID-mapping extract for a trading venue.

Separately: nothing in this platform queries a database for report *content* today - the
only existing database use is this app's own internal run-tracking (which report ran,
when, success/failure), never business data. A new "query the DB, use the result"
requirement is genuinely new ground here.

## Questions to ask the developer

**Is TMX just another report, or something different?**
1. Does TMX follow the same shape as every other report (a SQL query sent to the external
   reporting system, a CSV comes back, columns get remapped, result delivered over SFTP)?
   Or does it skip/replace any of those steps?
2. Do they picture running it as `python -m app.cli run-report TMXReport` (reusing the
   existing command, like every other report), or do they want a separate `tmx` command?
   If separate, why - what would it need to do differently?

**The database lookup**
3. Which database does the lookup query hit - this platform's own database, or some other
   system/database?
4. Roughly how many rows does that query return - a small reference/lookup table (hundreds
   to low thousands of rows), or a large result set?
5. Is the lookup result used *before* the external report is requested (to parametrize or
   filter that request), or *after* the data comes back (to enrich/translate it)?
6. Is this lookup a one-time-per-run thing, or does it need to be cached/reused across
   multiple runs?

**Delivery and notification**
7. Confirm the SFTP destination/credentials for TMX are available or still pending.
8. Should a TMX run send a completion email? If yes, to whom?

## What to produce at the end

A markdown document that a coding AI could implement directly from, with no further
back-and-forth needed for anything answered below. Structure it as:

- **Confirmed by developer** - a plain, literal statement for each question above (not
  paraphrased into vague prose) - e.g. "Lookup table: ~2,000 rows, this platform's own
  database" rather than "the database is relatively small."
- **AI notes** - your recommended design given those answers, stated as concrete,
  buildable decisions, not general advice - e.g. name the exact new file(s) you'd add,
  the exact new config field(s) and their defaults, whether the lookup should be a
  simple in-memory dictionary vs. something that streams results in batches (and why,
  given the row-count answer), and exactly where the lookup step sits relative to the
  existing submit/poll/download/transform/deliver sequence. Mark each AI note as a
  suggestion the developer can agree with or override - don't present it as already
  decided.
- Anything still genuinely unanswered: say so explicitly as an open item, don't guess a
  default silently.

Keep it tight - no restating the questions, no filler paragraphs, just the two sections
above.
