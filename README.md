# sample_study_notes_23
KYC/Help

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
