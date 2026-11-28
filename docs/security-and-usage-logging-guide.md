# How MERIT Logs Usage to Detect Abuse, Hacking Attempts, and Security Breaches

> **Interactive Diagram:** Open [MERIT Security & Usage Logging Pipeline](security-logging_dataflow.html) (generated with Archify) to explore the end-to-end flow of events, storage tiers, automated detectors, and alert consumers with direct links to source code.

---

## Executive Summary

MERIT handles sensitive public health records—names, dates of birth, addresses, and laboratory exposure results. Because of that, MERIT does not rely on a single generic "log file." Instead, it uses a **layered, privacy-first security logging system** designed to answer four critical questions whenever something suspicious happens:

1. **Who did it?** (The user account, active administrator during "View As", client IP address, and browser/client fingerprint.)
2. **What did they touch or try to touch?** (Which specific records were viewed, searched, changed, exported, or blocked.)
3. **Is this normal human work or an attack?** (11 automated behavioral rules run every 15 minutes to spot scraping, snooping, stolen sessions, brute-force attacks, and insider abuse.)
4. **Can we trust the logs themselves?** (The core audit log sits in a cryptographically chained, append-only **SQL Server Ledger** that rejects edits and deletes—and a background worker verifies its mathematical integrity against external write-once backups every day.)

Equally important is **what MERIT deliberately refuses to log permanently**: patient names, dates of birth, raw search text, passwords, and session secrets are kept *out* of the permanent audit ledger so that the security logs themselves never become a secondary data breach.

---

## Part 1: The Big Picture — Five Stages of MERIT's Logging Pipeline

Think of MERIT's logging system like a bank vault's security operation: there are cameras at the front door, badge readers on every room, a tamper-proof ledger book, an automated alarm team watching for unusual behavior, and a shredding schedule for temporary visitor notes.

```mermaid
flowchart LR
    subgraph S1["1. Capture (Web, API, SQL)"]
        A1["Auth & Rate Guard<br/>Sign-in, MFA, 401/403/404/429"]
        A2["App & Search Audit<br/>Views, Edits, Exports, Searches"]
        A3["UI Navigation Filter<br/>Allowlisted Screen Visits"]
        A4["SQL Triggers & Procs<br/>DDL Changes & Execution Log"]
    end

    subgraph S2["2. Storage Tiers (SQL Server)"]
        B1["logs.auditEvent<br/>Append-Only Ledger (Permanent)"]
        B2["logs.signInEvent<br/>Auth Trail (365d Scrub)"]
        B3["Purgeable Sidecars<br/>Search, Records, Diffs, Visits"]
        B4["Operational Logs<br/>Temporal DDL + ExecutionLog"]
    end

    subgraph S3["3. Automated Detection (Worker)"]
        C1["SecurityFindingScanner<br/>11 Rules Every 15 Min"]
        C2["AuditLedgerVerifier<br/>WORM Digest Check Daily"]
        C3["OperationalIntegrityMonitor<br/>DDL & Error Spike Check"]
        C4["Retention Purgers<br/>Daily Scrub & Soft-Delete"]
    end

    subgraph S4["4. Response & Review"]
        D1["logs.securityFinding<br/>Deduplicated Triage Queue"]
        D2["HTTPS Webhook Outbox<br/>SIEM / Pager Alerts"]
        D3["Security Officer UI<br/>Scoped Dashboards & Activity"]
        D4["Structured Log Export<br/>Pseudonymized JSONL / CSV"]
    end

    A1 --> B2
    A1 --> B1
    A2 --> B1
    A2 --> B3
    A3 --> B3
    A4 --> B4

    B1 --> C1
    B2 --> C1
    B3 --> C1
    B1 --> C2
    B3 --> C4
    B4 --> C3

    C1 --> D1
    C2 --> D1
    D1 --> D2
    D1 --> D3
    C3 --> D3
    B1 --> D4
    B2 --> D4
    B3 --> D4
```

### The Glue That Connects Everything: Correlation Keys

A common weakness in many applications is having separate logs that cannot be tied together during an incident. MERIT solves this by stamping every related log entry with shared, **non-secret** correlation keys:

- **`sessionReference`**: A unique, non-secret ID for a user's logical sign-in session. Importantly, MERIT **never** logs the secret `scopeKey` cookie that enforces database Row-Level Security—even if someone reads the logs, they cannot hijack a session from them.
- **`traceId`**: The W3C distributed trace ID for a single web request. It links an HTTP warning in the application log, a sign-in event, and a database audit row to the exact same request.
- **`attemptId`**: Ties a password attempt to its subsequent MFA step (authenticator code, recovery code, or email code) so investigators can trace an entire login attempt end to end.
- **`userAgentHash`**: A keyed 64-bit HMAC-SHA256 hash of the browser/client User-Agent string, stored in the permanent ledger instead of the raw string so MERIT can detect mid-session client switches without bloating or exposing raw headers.

---

## Part 2: Why MERIT Splits Logs Into Separate Storage Tiers

You might wonder: *why have seven different log tables instead of just one?*

The answer is **the tension between tamper-proof security and privacy/retention laws**:
- A **security audit ledger** must be permanent and impossible to alter—even by a rogue database administrator.
- **Privacy and records-retention rules** require scrubbing personal workforce metadata, raw search strings (which might contain a patient's name), and before/after record snapshots after a defined period (typically 90–365 days).

If you put patient data or search text into an immutable ledger, you can never legally scrub it. MERIT resolves this cleanly by separating **permanent facts** from **purgeable details**:

| Table / Stream | What It Stores | Contains Patient Data / PII? | Tamper Protection | Retention Policy |
| :--- | :--- | :--- | :--- | :--- |
| **`logs.auditEvent`** | Every view, create, update, soft-delete, merge, export, permission denial, authenticated 404, and account-security event. Includes `viewKind` (`direct` vs. `incidental`) and safe `filterJson`. | **Never.** Only IDs, counts, timestamps, action codes, tenant IDs, IP, and `userAgentHash`. | **SQL Server `APPEND_ONLY` Ledger** (cryptographic hash chain; `UPDATE`/`DELETE` rejected by engine). | **Permanent** (never purged). |
| **`logs.signInEvent`** | Full authentication lifecycle: password pass/fail, unknown usernames, lockouts, MFA pass/fail, rate-limit refusals, password resets, admin unlocks, and "View As" starts/ends. | Workforce IP, User-Agent, and unknown usernames (**never plaintext**: HMAC-hashed + encrypted). | Write-only via stored procedures; database forbids hard `DELETE`. | **365 days** default (min 30d), then personal fields scrubbed & soft-deleted daily. |
| **`logs.auditEventRecord`** | Manifest of exact record IDs returned by list views, exports, or batch actions, linked to `auditEventId`. | **No** (IDs and entity types only). | Soft-delete only; EXECUTE-only access. | **365 days** default, then `entityId` scrubbed to zero GUID & soft-deleted. |
| **`logs.auditEventChange`** | Before-and-after JSON snapshots (`beforeJson` / `afterJson`) when records are modified. | **Yes** (clinical field snapshots). Viewing requires *both* audit permission *and* clinical read permission. | Kept outside the ledger specifically so it can be scrubbed; soft-delete only. | **365 days** default, then JSON snapshots nulled & soft-deleted. |
| **`logs.searchLog`** | What users searched for, result count, search source, and whether a match existed outside their jurisdiction (`existsElsewhere`). | **Yes** (raw `searchText` may contain patient names). Viewing raw text requires `security.investigate`. | Kept outside the ledger; soft-delete only. | **90 days** default, then `searchText` scrubbed & soft-deleted. |
| **`logs.screenVisit`** | First-party navigation metadata (which allowlisted screens a user visited, predecessor chain, focused duration capped at 30 min). | Workforce context only (**never** URLs, query strings, patient IDs, or IPs). | Separate from security ledger; not a substitute for security audit. | **90 days** default, then stripped to coarse root/screen/day & soft-deleted. |
| **`logsData.DdlChange`** & **`logs.ExecutionLog`** | Every database schema change (with prior and new SQL definitions) and every stored-procedure execution/error. | **No** (identifiers and counts only). | `DdlChange` is a **system-versioned temporal table**—its history table must stay empty; any row there proves tampering. | `DdlChange`: permanent. `ExecutionLog`: **90 days** default (hard-deleted in batches). |

---

## Part 3: How MERIT Identifies Abuse, Hacking Attempts, and Security Breaches

MERIT catches threats at **four different stages of an attack**: at the front door (perimeter), during active browsing/API use (behavioral analytics), inside the database (integrity & schema monitoring), and during post-incident investigation.

### 1. Front-Door Defense: Brute Force, Credential Stuffing, and Password Spraying

When an attacker tries to break into accounts, MERIT combines **active rate limiting** with **pattern detection**:

- **Sliding-Window Rate Limits (`SignInRateLimits`)**:
  - Password sign-in attempts: **30/min per client IP** (respecting trusted `X-Forwarded-For` proxies).
  - MFA & enrollment code attempts: **30/min per client IP** (counted separately).
  - Email one-time code sends: **10/min per client IP** (plus per-account caps in the database).
  - Authenticated high-value endpoints (API, search, exports): **600/min per user**.
  - Account lockout still triggers after **5 consecutive wrong passwords**, independent of IP rate limits.
  - Every sign-in rate-limit refusal is recorded in `logs.signInEvent` (`rateLimited`) and emits a structured HTTP 429 warning via `SecurityTelemetryMiddleware`.
- **Sign-In Activity Threat Reports (`/admin/sign-in-activity`)** automatically highlight:
  - **Password Spraying**: One IP address trying **5 or more** different accounts or usernames.
  - **Credential Stuffing**: One account targeted from **3 or more** different IP addresses.
  - **Break-In After Failures**: A successful sign-in preceded by **3 or more** failures within the previous hour.
- **Protecting Accidental Passwords Typed in the Username Box**:
  - Attackers probe nonexistent usernames—but legitimate users sometimes accidentally type their password into the username field.
  - MERIT **never** stores or logs unknown usernames in plain text. Instead, it stores:
    1. An **HMAC-SHA256 hash** (`attemptedNameHash`) so security reviewers can group repeated guesses and search for a specific name without decrypting anything.
    2. An **encrypted copy** (`attemptedNameProtected`, via ASP.NET Core Data Protection) that can only be revealed by a platform investigator holding `security.investigate` **after completing an MFA step-up challenge**—and every reveal is itself recorded in the permanent audit ledger.

### 2. Automated Behavioral Anomaly Detection: The 11 Background Rules

A dedicated background service (`SecurityFindingScanner`) runs `logs.uspRunSecurityFindingScan` **every 15 minutes** (scanning a rolling 24-hour window by default). It evaluates **11 distinct rules** designed to catch both external hackers and malicious insiders:

| # | Rule Code | What Attack / Abuse It Catches | Default Trigger & Logic | Severity |
| :-: | :--- | :--- | :--- | :--- |
| **1** | `bulkViewVelocity` | **Insider snooping or data scraping** (opening dozens of patient records rapidly). | **50+** distinct records viewed by one user in one session within 24h (escalates to `high` at 2× threshold). | Medium / High |
| **2** | `bulkExportSpike` | **Data exfiltration** (mass downloading reports, CSVs, or logs). | **5+** exports or **500+** exported rows by one user in 24h (escalates to `high` at 2×). | Medium / High |
| **3** | `probingDeniedOrOutsideScope` | **Privilege escalation or IDOR probing** (guessing record URLs from another county or restricted screens). | **10+** combined `permissionDenied` (HTTP 403), authenticated `notFound` (HTTP 404), or `personOutsideScope` events in 24h. | Medium / High |
| **4** | `searchVelocitySpike` | **Fishing / reconnaissance** (rapidly searching names or DOBs to find a specific person, including VIP snooping). | **40+** searches in 24h (also tracks how many returned zero results). | Medium / High |
| **5** | `midSessionIpDrift` | **Session hijacking / stolen cookie** used from a different network. | Same `sessionReference` appears from **2+ distinct network prefixes** (IPv4 `/24` or IPv6 `/48`) in 24h (`high` at 3+). | Medium / High |
| **6** | `midSessionUserAgentDrift` | **Session hijacking** where a stolen cookie is replayed from a different browser or script. | Same `sessionReference` exhibits **2+ distinct `userAgentHash` values** in 24h (`high` at 3+). | Medium / High |
| **7** | `automatedUserAgent` | **Bots, scrapers, or headless attack tools** signing in. | Sign-in `userAgent` matches `curl/`, `python-requests`, `HeadlessChrome`, `Playwright`, `Selenium`, `Scrapy`, `wget`, or `Go-http-client`. | Medium |
| **8** | `privilegedActionBurst` | **Compromised admin account or rogue admin** rapidly changing access or rules. | **5+** privileged actions (`grant`, `revoke`, `deactivate`, `mfaResetByAdmin`, `passwordSetByAdmin`, or modifying roles/thresholds/settings) in 24h. | **High** |
| **9** | `mfaOrResetAbuse` | **MFA fatigue / account takeover** via repeated code failures, email-code spam, or password-reset abuse. | **5+** combined `mfaFailed`, `emailCodeSent`, `emailCodeRefused`, `passwordResetRequested`, or `recoveryCodeUsed` events in 24h. | **High** |
| **10** | `distributedLowAndSlowFailures` | **Botnet / distributed credential stuffing** specifically paced to stay under per-IP rate limits. | **10+** sign-in failures spread across **4+ distinct IP addresses** in 24h. | Medium |
| **11** | `apiOnlyNoScreenVisits` | **Headless API scraping or stolen session replay** bypassing the normal web interface. | **25+** data reads/lists/exports in a single session with **zero** recorded `logs.screenVisit` UI page loads. | Medium |

**Smart Alert Hygiene (Preventing Alert Fatigue):**
- Each finding gets a deterministic **SHA-256 fingerprint** combining rule, root tenant, user/session/day, and owning tenant, so repeated 15-minute scans do not flood the queue with duplicates.
- If an active threat worsens (for example, `bulkViewVelocity` climbs from `medium` to `high`), MERIT **automatically escalates the severity** and reopens a previously `resolved` finding so escalating attacks are never silently ignored.
- Findings respect **multi-tenant boundaries**: a county Security Officer only sees findings that belong purely to their county; cross-county or platform-wide anomalies stay at the state/platform level.

### 3. Real-Time HTTP Telemetry & Automatic Exception Auditing

In parallel with explicit service-level auditing, MERIT captures web probing, CSRF attempts, and access violations **centrally** so individual developers cannot accidentally forget to log them:

- **HTTP Telemetry (`SecurityTelemetryMiddleware` & `AntiforgeryTelemetryFilter`)** inspects every HTTP response and emits structured, **zero-PHI** warning logs for:
  - **401 Unauthorized** & **403 Forbidden** (including browser 302 redirects to access-denied pages)
  - **404 Not Found** on application routes (ignoring static assets like `.css`/`.js`/`.png` to avoid noise)
  - **405 Method Not Allowed** & **422 Validation Errors**
  - **429 Too Many Requests** (rate-limit hits)
  - **Antiforgery (CSRF) token validation failures**

  Each warning logs the normalized route template (never query strings or form bodies), HTTP method, status, user ID, IP address, sanitized User-Agent, `traceId`, and elapsed time.
- **Centralized Exception Auditing (`MeritExceptionFilter`)**:
  - Code-graph analysis (`graphify`, with SQL AST extraction) shows two complementary audit hubs:
    - In the application tier, `AuditService` has **54 direct connections** across every clinical, administrative, and export service—including `MeritExceptionFilter`.
    - In the database tier, `logs.auditEvent` has **89 direct SQL connections**—meaning core clinical, authentication, and configuration stored procedures (`dbo.uspSaveLabResult`, `dbo.uspOpenExposureCase`, `dbo.uspTransferExposureCase`, `auth.uspSaveUserAssignment`, `auth.uspResetUserMfa`, `config.uspPublishWorkflowDefinition`, etc.) write to the immutable audit ledger **inside the same database transaction** as the data change. A mutation cannot commit without its audit record.
  - Whenever an authenticated request throws `PermissionDeniedException` (403) or `NotFoundException` (404), `MeritExceptionFilter` automatically writes a `permissionDenied` or `notFound` event into `logs.auditEvent` using the entity type and ID extracted from the route. This guarantees complete, consistent input for Rule 3 (`probingDeniedOrOutsideScope`) across every screen and API endpoint.
  - Even for unexpected crashes (HTTP 500), `MeritExceptionFilter` deliberately logs **only the exception type, `traceId`, and stack trace—never `Exception.Message`**—because raw database or runtime exception messages can quote sensitive patient values.

### 4. Detecting Insider Tampering & Database-Level Breaches

What if an attacker gains direct database credentials and tries to cover their tracks or alter the schema?

1. **Cryptographic Ledger Verification (`AuditLedgerVerifier`)**:
   - `logs.auditEvent` is a SQL Server `APPEND_ONLY` Ledger table. SQL Server cryptographically hashes every transaction block.
   - Every 24 hours, `AuditLedgerVerifier` verifies the database ledger against **externally anchored digests** (either SQL Server automatic digest storage or a pre-provisioned **write-once WORM directory**).
   - It checks up to the 3 most recent archived digest files, detects if the WORM mount disappears, detects if a digest file is malformed, and **detects if the archive shrank across restarts** (an attacker deleting old digest files).
   - Any failure writes a failed `logs.ledgerVerificationRun` record and raises a **`critical` security finding** (`ledgerVerificationFailed`).
2. **DDL Schema Tampering & Error Spikes (`OperationalIntegrityMonitor`)**:
   - Every 15 minutes, the worker runs `logs.uspDdlAuditVerify` and checks `logs.ExecutionLog`.
   - Because `logsData.DdlChange` is an append-only system-versioned temporal table, its history table (`history.DdlChange`) must always be empty. If anyone edits or deletes a DDL audit row—or disables the `record_db_changes` trigger—the integrity check immediately flags it.
   - Sudden spikes in stored-procedure failures (default: **25+ failures in 15 minutes**) trigger operational alerts, catching broken code, SQL-level probing, or denial-of-service pressure.
3. **Least-Privilege Database Access**:
   - The web app (`meritWeb`) and worker (`meritWorker`) logins hold **EXECUTE-only** permissions on stored procedures—never direct `SELECT`, `INSERT`, `UPDATE`, or `DELETE` on tables. Only the worker can run retention purgers or security scans.

### 5. Alert Delivery, Separation of Duties, and Safe Investigation

- **Guaranteed Outbound Alerts (`SecurityAlertWebhookNotifier` + `LedgerAlertOutboxWorker`)**:
  - High and critical findings can be pushed to an external SIEM, Slack/Teams bridge, or incident-response webhook over **HTTPS only** (`SecurityAlerts:WebhookUrl`) with a 3-attempt bounded retry (`0s`, `+1s`, `+3s`) and an idempotency header (`X-MERIT-Delivery-Key`).
  - Critical ledger-verification failures use a **durable SQL outbox pattern** with atomic row leasing (`UPDLOCK, READPAST, ROWLOCK`) and exponential backoff, managed by an independent worker (`LedgerAlertOutboxWorker`) so a temporary webhook outage can never lose a tamper alert.
- **Dedicated Security Officer Role (Separation of Duties)**:
  - MERIT ships with a read-only **Security Officer** role (`audit.view`, `usage.view`, `security.review`) that can inspect alerts, sign-in activity, audit logs, and user behavior summaries—**without** being able to alter user accounts or read patient clinical records.
  - Viewing clinical before/after snapshots (`logs.auditEventChange`) explicitly requires **both** audit permission *and* clinical read permission.
  - Every security review and log export is **itself audited**—and `StructuredLogExportService` logs a `"started"` audit event *before* streaming the first byte (plus `"completed"` or `"interrupted"` in a `finally` block), so a malicious reviewer cannot cancel a download mid-stream to hide what they extracted.
- **AI-Safe & SIEM-Ready Pseudonymized Exports (`/admin/log-export`)**:
  - Reviewers can stream unified, cursor-paged **JSONL (NDJSON)** or **lossless CSV** across all four streams (`audit`, `signin`, `usage`, `search`) with **keyed pseudonymization enabled by default**.
  - `LogPseudonymizer` replaces user IDs with deterministic pseudonyms (`usr_<16-hex>`), masks IPs to network prefixes plus a keyed hash (`192.168.1.0/24|ip_<12-hex>`), and strips names, usernames, and raw filter/search text. Because the pseudonymization is deterministic within an export, an external SIEM or AI analyst can still correlate every action by the same attacker without seeing any real identities or PHI.

---

## Part 4: How to Adapt This Logging Architecture to Other Applications

MERIT's security logging design is not tied to healthcare or .NET/SQL Server. Its core patterns—**tiered storage, correlation IDs, behavioral rules, tamper-evidence, and privacy-preserving exports**—can be adapted to virtually any web application, SaaS platform, financial system, or internal enterprise tool.

### Core Architectural Principles to Carry Over

1. **Separate immutable facts from purgeable details.**
   Never put PII, payment data, raw search queries, or free-text form fields into your permanent audit log. Store IDs, action codes, counts, timestamps, and correlation keys permanently; store sensitive payloads (like before/after diffs or search strings) in separate tables with automated retention scrubbing.
2. **Design for correlation from day one.**
   Generate a non-secret `session_ref` at login and propagate a request `trace_id` (W3C Trace Context) across your web middleware, application services, and database writes. Never log session cookies, JWTs, API keys, or passwords.
3. **Never log unknown usernames in plain text.**
   Users constantly mistype passwords into the username field. Hash unknown usernames with a server-side HMAC key (for grouping/counting) and—only if your threat model truly needs plaintext inspection—encrypt them separately behind an MFA-gated reveal workflow.
4. **Log at the authorization boundary, not just the UI.**
   Record views, exports, permission denials (`403`), and authenticated `404`s on the server where data is actually fetched or blocked. Keep UI click/navigation analytics strictly separate from security auditing.
5. **Audit the auditors.**
   Log every time someone views a security dashboard, reveals a protected value, or exports logs—and record the export *before* streaming the response bytes.

---

### Mapping MERIT's Components to Other Tech Stacks

| MERIT Component | PostgreSQL / Node.js / Python / Go Equivalent | Cloud-Native (AWS / Azure / GCP) Equivalent |
| :--- | :--- | :--- |
| **`logs.auditEvent`** (SQL Server Append-Only Ledger) | Append-only Postgres table (revoke `UPDATE`/`DELETE` from app role) + periodic SHA-256 hash chaining or `immudb`. | **AWS QLDB / S3 Object Lock (WORM)**, **Azure SQL Ledger**, or **GCP Cloud Audit Logs** with locked retention buckets. |
| **`AuditLedgerVerifier`** (WORM digest check) | Cron/worker job that hashes daily log batches and writes signed digests to an external S3 Object Lock / WORM bucket, verifying prior digests on every run. | CloudTrail log file integrity validation or Lambda/Function verifying daily Merkle/SHA-256 roots in a separate security account. |
| **`SecurityTelemetryMiddleware`** (401/403/404/429 + CSRF) | Express/Fastify/FastAPI/Gin/Spring middleware inspecting response status codes and emitting structured JSON logs with `trace_id` and normalized route templates. | API Gateway / WAF access logs + OpenTelemetry collector filtering security status codes. |
| **`logs.signInEvent`** + `SignInRateLimits` | Redis sliding-window rate limiter + dedicated `auth_events` table recording login steps, MFA methods, lockouts, and HMAC-hashed unknown usernames. | Cognito / Auth0 / Entra ID sign-in logs streamed into a central security store + WAF rate-based rules. |
| **`SecurityFindingScanner`** (11 SQL rules every 15m) | Scheduled worker (Celery, BullMQ, Hangfire, CronJob) running SQL queries against log tables and upserting deduplicated alerts by SHA-256 fingerprint. | SIEM scheduled detection rules (Splunk, Microsoft Sentinel, Datadog Cloud SIEM, Elastic Security, Sigma rules). |
| **`LedgerAlertOutboxWorker`** (Leased webhook outbox) | Database outbox table using `SELECT ... FOR UPDATE SKIP LOCKED` with bounded retries and exponential backoff to push HTTPS webhooks. | EventBridge / Pub/Sub / SQS dead-letter queues delivering to PagerDuty, Opsgenie, Slack, or SIEM webhooks. |
| **`StructuredLogExportService`** (Pseudonymized JSONL) | Streaming endpoint using cursor pagination (`WHERE (ts, id) > (:ts, :id)`) and per-export HMAC-SHA256 pseudonymization of user IDs and IP addresses. | Serverless export job writing pseudonymized NDJSON to a short-lived signed URL or security lake. |

---

### Step-by-Step Guide: How to Implement This in Your Own Application

#### Step 1: Establish Correlation & Request Context (Week 1)
- Add a non-secret `session_ref` (UUID) to your server-side session record at authentication time.
- Add request middleware that captures:
  - `trace_id` (W3C `traceparent` or generated UUID),
  - `client_ip` (configured with explicit trusted proxy IPs so attackers cannot spoof `X-Forwarded-For`),
  - normalized `route_template` (e.g., `/orders/{id}`, never `/orders/123?ssn=...`),
  - `user_agent_hash` (keyed HMAC-SHA256 truncated to 16 hex chars).
- Add response telemetry middleware that logs every `401`, `403`, non-static `404`, `405`, `422`, `429`, and CSRF failure as structured JSON.

#### Step 2: Create the Two-Tier Storage Schema (Week 1–2)
Create a minimal, permanent **`audit_event`** table and separate purgeable tables:

```sql
-- 1. Permanent, append-only security audit log (NO PII / NO search text)
CREATE TABLE audit_event (
    audit_event_id    BIGSERIAL PRIMARY KEY,
    event_utc         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    actor_user_id     UUID NULL,
    tenant_id         UUID NULL,
    event_action      VARCHAR(40) NOT NULL,  -- view, create, update, delete, export, permissionDenied, notFound, ...
    entity_type       VARCHAR(40) NOT NULL,
    entity_id         UUID NULL,
    record_count      INT NULL,
    session_ref       UUID NULL,
    trace_id          VARCHAR(64) NULL,
    client_ip         VARCHAR(45) NULL,
    user_agent_hash   CHAR(16) NULL,
    filter_json       JSONB NULL             -- allowlisted codes/IDs/dates ONLY
);

-- 2. Dedicated, purgeable authentication log
CREATE TABLE sign_in_event (
    sign_in_event_id       UUID PRIMARY KEY,
    event_utc              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    event_type             VARCHAR(40) NOT NULL, -- passwordFailed, mfaFailed, rateLimited, accountLocked, ...
    user_id                UUID NULL,
    attempted_name_hash    BYTEA NULL,           -- HMAC-SHA256(key, lower(trim(name)))
    client_ip              VARCHAR(45) NULL,
    user_agent             VARCHAR(400) NULL,
    session_ref            UUID NULL,
    attempt_id             UUID NULL,
    trace_id               VARCHAR(64) NULL
);

-- 3. Deduplicated automated security findings + webhook outbox
CREATE TABLE security_finding (
    finding_id             UUID PRIMARY KEY,
    tenant_id              UUID NOT NULL,
    user_id                UUID NULL,
    session_ref            UUID NULL,
    rule_code              VARCHAR(50) NOT NULL,
    severity               VARCHAR(15) NOT NULL, -- low, medium, high, critical
    status                 VARCHAR(20) NOT NULL DEFAULT 'open',
    title                  TEXT NOT NULL,
    detail_json            JSONB NULL,
    fingerprint            CHAR(64) NOT NULL UNIQUE, -- SHA-256 deduplication key
    detected_utc           TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    webhook_delivered_utc  TIMESTAMPTZ NULL,
    webhook_lease_until    TIMESTAMPTZ NULL,
    webhook_attempts       INT NOT NULL DEFAULT 0
);
```

- Enforce **least privilege** on database roles: the web app gets `INSERT` (and scoped `SELECT` for admin screens) on `audit_event`, **never** `UPDATE` or `DELETE`.
- Put sensitive search text, before/after row diffs, and UI navigation metrics in separate tables with a daily retention job that scrubs sensitive columns after 90–365 days.

#### Step 3: Instrument Authentication & High-Value Actions (Week 2)
- Wire your auth layer to emit `sign_in_event` rows for every step (password check, MFA check, lockout, rate-limit refusal, password reset, session revocation, admin impersonation).
- Wrap your data-access/service layer so every record view, list, export, mutation, and permission denial writes an `audit_event` row (for writes, inside the same database transaction as the change so a mutation can never happen without an audit trail).
- Configure per-IP sliding-window rate limits for login/MFA/reset endpoints and per-user limits for high-value APIs.

#### Step 4: Deploy Automated Behavioral Detection & Alerting (Week 3)
Start with a background job running every 15 minutes that evaluates the **highest-signal rules first**, then expand to the full catalog:

1. **Tier 1 (Immediate High-Value Rules):**
   - `bulkExportSpike` (data exfiltration)
   - `probingDeniedOrOutsideScope` (403 + authenticated 404 probing)
   - `privilegedActionBurst` (admin role/permission changes)
   - `mfaOrResetAbuse` (account takeover attempts)
   - `distributedLowAndSlowFailures` (multi-IP credential stuffing)
2. **Tier 2 (Session Hijacking & Scraping Rules):**
   - `midSessionIpDrift` (IPv4 `/24` or IPv6 `/48` prefix changes within one `session_ref`)
   - `midSessionUserAgentDrift` (`user_agent_hash` changes within one `session_ref`)
   - `bulkViewVelocity` (rapid distinct record reads)
   - `apiOnlyNoScreenVisits` (heavy API reads with zero UI visits, if you track lightweight screen visits)
   - `automatedUserAgent` (known headless/scripting clients on human-only login endpoints)
3. **Deduplication & Escalation:**
   - Compute `fingerprint = SHA256(rule_code + tenant_id + actor_or_session + day_bucket)` so repeated runs do not create duplicate alerts.
   - If severity increases on an existing finding, update it and reopen it if it was `resolved`.
4. **Reliable Webhook Delivery:**
   - Use a leased outbox worker (`FOR UPDATE SKIP LOCKED` or `UPDLOCK, READPAST`) with HTTPS-only URLs, bounded retries, and a delivery idempotency header.

#### Step 5: Add Tamper-Evidence, Separation of Duties, and Safe Exports (Week 4)
- **External Integrity Anchor**: If your database supports native ledgers (SQL Server Ledger, Azure SQL Ledger), enable `APPEND_ONLY` and schedule daily verification against an external WORM store (e.g., S3 Object Lock). Otherwise, compute a daily cryptographic hash chain over `audit_event` batches and ship the signed digest to a separate AWS/Azure/GCP security account that your application engineers cannot modify.
- **Read-Only Security Role**: Create a dedicated `Security Officer` role that can review alerts, audit logs, and user behavior summaries without having access to modify accounts or view sensitive business/customer payloads.
- **Pseudonymized Streaming Export**: Add a cursor-paged JSONL/CSV export that replaces user IDs and IPs with deterministic per-export HMAC pseudonyms by default—allowing security teams to safely feed logs into external SIEMs or AI triage assistants without leaking PII.

---

### Common Pitfalls to Avoid (Lessons Built Into MERIT)

- **Trusting `X-Forwarded-For` blindly:** Without an explicit allowlist of reverse-proxy IPs, attackers can forge `X-Forwarded-For` headers to bypass per-IP rate limits and poison IP-based anomaly detection.
- **Using ephemeral HMAC keys in production:** Fail fast at application startup if your `NameHashKey` or `UserAgentHashKey` is missing outside development—otherwise hashes will not match across server restarts or load-balanced nodes.
- **Letting logging failures crash legitimate traffic (or letting audit failures go silent):** Sign-in telemetry and UI navigation metrics should fail open (log an internal warning without blocking users), whereas core business-mutation audits should commit inside the same transaction as the data change.
- **Logging raw exception messages in production:** Database errors (like unique constraint violations) often echo sensitive field values inside `Exception.Message`. Log the exception class, stack trace, and `trace_id` instead—and use a global exception filter to automatically audit every authenticated `403` and `404` so probing detection never relies on per-controller boilerplate.
- **Unbounded log exports:** Always use cursor-based pagination (never `OFFSET/FETCH` or loading everything into memory) and cap export date windows (e.g., 31 days per download) while auditing both the start and completion/interruption of every download.
