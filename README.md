# Fault-Tolerant Salesforce Lead Ingestion & Deduplication Pipeline

An event-driven RevOps automation built with **Make.com**, **Salesforce**, **Google Sheets**, and **Slack** that eliminates duplicate CRM lead records and guarantees **0% lead data loss** during API rate limits, record locks, or validation failures.

---

## Architecture Overview

![Make.com Salesforce Lead Deduplication Architecture](01-make-salesforce-lead-deduplication-architecture.png)

### End-to-End Pipeline Stages

1. **Real-Time Webhook Intake (`Make.com Webhooks`)**
   - Ingests inbound form submissions immediately (`Immediately as data arrives`) via a dedicated REST endpoint, eliminating polling delays and wasted operations.

2. **Defensive Payload Normalization (`Tools: Set Multiple Variables`)**
   - Sanitizes every incoming payload before touching the CRM:
     - `clean_email`: `{{lower(trim(email))}}` — prevents case-sensitivity or trailing-space misses during deduplication.
     - `clean_first_name`: `{{trim(first_name)}}` — strips stray whitespace for clean CRM and Slack formatting.
     - `clean_last_name`: `{{ifempty(last_name; "Unknown")}}` — protects Salesforce's mandatory `LastName` constraint.
     - `clean_company`: `{{ifempty(company; "Individual / Unknown")}}` — protects Salesforce's mandatory `Company` constraint.

3. **Pre-Route SOQL Deduplication (`Salesforce: Search Records`)**
   - Queries Salesforce via SOQL prior to routing while escaping apostrophes (`replace()`) to prevent malformed query syntax on names like `o'connor@domain.com`:
     ```sql
     SELECT Id, FirstName, LastName, Email, Company FROM Lead WHERE Email = '{{replace(clean_email; "'"; "\'")}}'
     ```
   - **Route 1 — New Lead (`Lead ID Does not exist`):** Creates a net-new Salesforce `Lead` record (`00Q...`), logs a `Created` audit row to Google Sheets, and alerts `#sales-inbound` in Slack.
   - **Route 2 — Duplicate Found (`Lead ID Exists`):** Routes to `Update a Record` using the matched `00Q...` Record ID, updates the existing record in place with zero duplicates, logs an `Updated` audit row to Google Sheets, and alerts `#sales-duplicates` in Slack.

4. **Dead-Letter Quarantine Queue (`0% Data Loss`)**
   - Dedicated error-handling routes attach to both Salesforce write modules to intercept `INVALID_EMAIL_ADDRESS`, `UNABLE_TO_LOCK_ROW`, `503` API timeouts, and restricted picklist mismatches.
   - Failed payloads are written immediately to an `Error_Quarantine_Log` dead-letter tab (`Timestamp`, `Email`, `Company`, `Error_Details`) and halted cleanly via Make Flow Control (`Skip`), preventing false Slack alerts while preserving every failed record for replay.

5. **Dual-Layer Observability (`Google Sheets` + `Slack`)**
   - **Salesforce** remains the single-record source of truth for active sales outreach.
   - **Google Sheets (`Master_Lead_Log`)** acts as an immutable chronological event ledger linking every `Created` and `Updated` touchpoint to its matching `00Q...` Salesforce Lead ID.

---

## Production Verification & Proof

### 1. Deduplicated Salesforce Leads List
Single-instance records maintained across repeat submissions with zero duplicate `Lead` entries:

![Salesforce Deduplicated Leads List](02-salesforce-deduplicated-leads-list.png)

### 2. Google Sheets Master Audit Ledger (`Master_Lead_Log`)
Chronological `Created` and `Updated` events sharing matching `00Q...` Salesforce Record IDs:

![Google Sheets Master Lead Audit Log](03-google-sheets-master-lead-audit-log.png)

### 3. Real-Time Slack Notifications
Channel-routed alerts distinguishing net-new inbound leads from deduplicated CRM updates:

![Slack Sales Inbound and Duplicate Alerts](04-slack-sales-inbound-duplicate-alerts.png)

### 4. Dead-Letter Quarantine Log (`Error_Quarantine_Log`)
Fault-tolerance schema capturing failed payloads and exact Salesforce API error messages:

![Google Sheets Error Quarantine Log](05-google-sheets-error-quarantine-log.png)

---

## Tech Stack
- **Orchestration & Routing:** Make.com (Custom Webhooks, Flow Control, Error Handlers)
- **CRM:** Salesforce (SOQL Querying, Lead Object Create/Update)
- **Audit & Dead-Letter Storage:** Google Sheets (`Master_Lead_Log` + `Error_Quarantine_Log`)
- **Team Alerting:** Slack
