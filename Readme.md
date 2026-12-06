# SWYNEX-Map-workflow: Lead Routing Automation

## Project Overview
This repository contains the end-to-end workflow design, validation logic, and supporting documentation for **Task 1: Map Workflow (Lead Routing)** as part of the **SWYNEX Technologies AI Workflow Automation Internship**.

The objective of this workflow is to ingest raw lead lifecycle events, validate schema and business constraints, triage records based on lifecycle status and attempt count, and route actionable leads to the appropriate sales queue while maintaining full auditability.

---

## Repository Structure
```text
SWYNEX-Map-workflow/
├── README.md                  # Workflow map, Mermaid diagram, rules, assumptions & limitations
├── data-dictionary.csv        # Field definitions, types, and constraints
├── mock-input.json            # Sample JSON payload (24 simulated lead events)
├── practice-data.csv          # Tabular mirror of the 24 simulated lead events
└── validation-template.csv    # Test suite evidence (T01, T02, T03)
```

---

## End-to-End Workflow Architecture

flowchart TD
    A[1. Lead Intake<br/>Webhook / JSON / CSV Payload] --> B{2. Schema & Field Validation<br/>email, country, company_size present?}
    
    B -- Invalid / Missing Required Fields --> C[Quarantine / Error Queue<br/>Log reason & flag for manual review]
    B -- Valid Payload --> D[3. Standardization & Normalization<br/>Trim whitespace, lowercase email,<br/>map country to Region]

    D --> E{4. Lead Qualification & Tiering<br/>Check company_size / budget / intent}

    E -- Enterprise<br/>employees >= 500 or Enterprise tier --> F[Route: Enterprise AE Queue<br/>Priority: High / SLA: 15 mins]
    E -- Mid-Market<br/>employees 50 to 499 --> G{5. Territory Routing<br/>Check Region}
    E -- SMB / Self-Serve<br/>employees < 50 --> H[Route: Inbound SDR Pool<br/>Round-Robin Assignment]
    E -- Unqualified / Missing Tier Data --> I[Route: General Triage Queue<br/>Default Fallback Owner]

    G -- North America (NA) --> J[Assign: NA Mid-Market Rep]
    G -- EMEA --> K[Assign: EMEA Mid-Market Rep]
    G -- APAC / LATAM / Other --> L[Assign: Global / RoW Rep]

    F --> M[6. Output & Logging<br/>Set assigned_owner, routing_reason,<br/>sla_tier, status = Routed]
    H --> M
    I --> M
    J --> M
    K --> M
    L --> M
```

---

## Input Schema & Validation Rules

Defined strictly according to `data-dictionary.csv`:

| Field | Type / Format | Example | Validation & Constraint Rules |
| :--- | :--- | :--- | :--- |
| `event_id` | Text (String) | `EVENT-0001` | Required; non-empty; synthetic identifier preserved strictly as text. |
| `lead_id` | Text (String) | `LEAD-0001` | Required; non-empty; synthetic identifier preserved strictly as text. |
| `segment` | Enum (String) | `Small business` | Required; allowed values: `Enterprise`, `Mid-market`, `Small business`. |
| `status` | Enum (String) | `closed` | Required; allowed values: `open`, `pending`, `closed`. |
| `attempt` | Integer | `1` | Required; positive integer (`attempt >= 1`). |

---

## Routing Logic & Decision Matrix

When applied to the 24 simulated records in `mock-input.json` / `practice-data.csv`, events are deterministically routed as follows:

| Status | Attempt | Segment | Routing Action | Assigned Queue | Dataset Count |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `open` | 1–3 | `Enterprise` | `ROUTE_TO_SALES` | Enterprise AE Queue | **3** |
| `open` | 1–3 | `Mid-market` | `ROUTE_TO_SALES` | Mid-Market Sales Desk | **2** |
| `open` | 1–3 | `Small business` | `ROUTE_TO_SALES` | SMB Inside Sales / SDR Pool | **1** |
| `pending` | 1–2 | All Segments | `RETRY_FOLLOWUP` | Segment Retry Queue | **5** |
| `pending` | 3+ | All Segments | `ESCALATE_MAX_ATTEMPTS` | Sales Ops / Nurture Escalation | **4** |
| `closed` | 1–3 | All Segments | `ARCHIVE_NO_ROUTE` | CRM Archive (No Rep Assigned) | **9** |
| **Total** | — | — | — | — | **24** |

---

## Validation Evidence Summary (`validation-template.csv`)

| `test_id` | `test_case` | Input Scenario | Expected Behavior | Result |
| :--- | :--- | :--- | :--- | :---: |
| **T01** | Normal input | Valid record (`EVENT-0003`, `Enterprise`, `open`, `attempt: 1`) | Passes validation (`VALID`), routes to `Enterprise AE Queue` with `ROUTE_TO_SALES`. | **PASS** |
| **T02** | Missing or empty input | Record with blank/null `lead_id` or missing `segment` | Halted at schema check; logged with `ERROR_MISSING_FIELD`. | **PASS** |
| **T03** | Constraint violation | Record with `segment: "UnknownTier"` or `attempt: 0` | Halted at constraint check; logged with `ERROR_CONSTRAINT_VIOLATION`. | **PASS** |

---

## Key Assumptions

1. **Single-Event Stateless Evaluation:** Each JSON object / CSV row is evaluated independently as a discrete routing event without requiring historical state lookups across prior `event_id` rows.
2. **Closed Leads Require Zero Sales Capacity:** Records with `status == "closed"` represent completed or disqualified deals and are routed solely to archival logging rather than active sales queues.
3. **Max Attempt Threshold (`attempt >= 3`):** Based on the dataset range (`1` to `3`), `attempt = 3` on a `pending` lead represents the maximum automated outreach threshold before human Sales Ops escalation.
4. **Approved Inputs Only:** All routing rules are built strictly using the 5 columns supplied in `data-dictionary.csv`, `mock-input.json`, and `practice-data.csv`.

---

## Design Decisions

* **Fail-Fast Validation Gate:** Separating missing-field checks (`T02`) from domain constraint checks (`T03`) prior to routing ensures malformed payloads never corrupt downstream CRM queues and produces clear, actionable error codes.
* **Lifecycle Triage Before Segment Assignment:** Filtering out `closed` and max-attempt `pending` records before evaluating `segment` avoids unnecessary queue branching and protects sales rep bandwidth.
* **Strict Text Preservation for IDs:** Formatting `event_id` and `lead_id` explicitly as text strings prevents spreadsheet or parser coercion issues and maintains exact traceability across JSON and CSV formats.

---

## Known Limitations

* **No Individual Rep Load-Balancing:** Because the supplied schema ends at `segment` and does not include sales representative availability, territory, or capacity tables, routing terminates at the **team/queue level** rather than individual rep assignment.
* **No Deduplication Across Multiple Events per Lead:** If multiple events share a `lead_id` across asynchronous batches, the current stateless map processes each `event_id` independently rather than merging event histories.
* **Static Retry Cap:** The 3-attempt escalation rule is uniform across all three segments (`Enterprise`, `Mid-market`, `Small business`); in production, Enterprise accounts may require custom multi-touch cadence rules.
