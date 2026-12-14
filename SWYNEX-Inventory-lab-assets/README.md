# SWYNEX Security Analyst Internship — Task 01: Lab Asset Inventory

## 1. Overview
This repository contains a simulated security audit and asset inventory exercise completed in a local sandbox environment. Using the supplied fictional security event dataset (`practice-data.csv`), schema definitions (`data-dictionary.csv`), and test framework (`validation-template.csv`), all observed lab assets were consolidated into a structured Asset Register and verified against data integrity rules.

---

## 2. Repository Structure
```text
SWYNEX-Inventory-lab-assets/
├── input/
│   ├── practice-data.csv        # Original unmodified 24-row fictional event log
│   ├── data-dictionary.csv      # Field definitions and allowed values
│   └── validation-template.csv  # Supplied validation test template
├── output/
│   └── asset-register.csv       # Cleaned, deduplicated lab asset register mapped to owners
├── evidence/
│   ├── validation-results.csv   # Completed T01–T03 validation outcomes
│   ├── t01-normal.png           # Visual verification of normal input mapping & asset counts
│   ├── t02-missing.png          # Visual verification of missing/empty value check
│   └── t03-constraint.png       # Visual verification of constraint & enum validation check
└── README.md                    # Documentation, workflow, assumptions, and limitations
```

---

## 3. Inputs & Synthetic Data
* **Primary Input:** `input/practice-data.csv` (24 fictional security event rows across `EVENT-0001` to `EVENT-0024`).
* **Reference Schema:** `input/data-dictionary.csv` (defines `event_id`, `asset`, `service`, `severity`, `event_type`, and `decision`).
* **Validation Baseline:** `input/validation-template.csv` (defines test IDs `T01`, `T02`, and `T03`).
* **Synthetic Additions:** No synthetic rows were mixed into `output/asset-register.csv` so the register strictly reflects the supplied fictional assets (`LAB-01`, `LAB-02`, `LAB-03`). Synthetic edge-case values (a blank field and an out-of-range severity value) were tested separately during `T02` and `T03` validation checks.

---

## 4. Original-to-Output Workflow
1. **Workspace Isolation:** Created a dedicated local project directory and placed all supplied CSVs into `input/` without modifying the original files.
2. **Schema & Data Inspection:** Verified `practice-data.csv` against `data-dictionary.csv`. Confirmed 24 rows, 6 columns, 0 null cells, and 0 duplicate `event_id` records.
3. **Asset Aggregation & Ownership Mapping:**
   * Extracted the 3 unique fictional assets: `LAB-01` (8 events), `LAB-02` (10 events), and `LAB-03` (6 events).
   * Summarized observed services, high-severity event counts, and pending `review` decisions per asset.
   * Assigned fictional lab owner teams (`Lab Operations Team A/B/C (Fictional)`) to establish clear asset accountability.
4. **Validation & Evidence Capture:** Executed test cases `T01`, `T02`, and `T03` from `validation-template.csv`, recorded outcomes in `evidence/validation-results.csv`, and captured supporting visual verification tables in `evidence/`.
5. **Sanitization Review:** Confirmed zero real-world IP addresses, production hostnames, credentials, or personal identifiable information (PII) exist in any repository file.

---

## 5. Assumptions
* **Fictional Owner Assignment:** Because `practice-data.csv` logs asset activity without an explicit `owner` column, placeholder fictional owners (`Lab Operations Team A/B/C (Fictional)`) were mapped to each asset to satisfy asset-to-owner inventory requirements.
* **Event-to-Asset Rollup:** Multiple `event_id` rows referencing the same `asset` identifier represent activity on a single logical lab system rather than separate physical/virtual machines.
* **Active Status:** All 3 lab assets are marked `Active` because each recorded recent operational events (`Installation`, `Consultation`, or `Repair`) in the supplied log.

---

## 6. Validation Cases Summary
Full machine-readable results are stored in `evidence/validation-results.csv`.

| Test ID | Test Case | Expected Result | Observed Result | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T01** | Normal input | All 24 valid rows group cleanly into 3 unique fictional assets (`LAB-01`, `LAB-02`, `LAB-03`) with assigned owners and accurate counts. | 24 rows processed; 3 unique assets mapped (`8 + 10 + 6 = 24` events) with 0 errors. | **PASS** | `output/asset-register.csv`, `evidence/t01-normal.png` |
| **T02** | Missing or empty input | Any blank cells or missing owner mappings are flagged rather than silently ignored. | `practice-data.csv` had 0 null cells; synthetic blank-field test confirmed missing inputs are caught. | **PASS** | `evidence/t02-missing.png` |
| **T03** | Constraint violation | Duplicate `event_id`s or invalid values outside `data-dictionary.csv` enums are detected and rejected. | 0 duplicate IDs or invalid enums in `practice-data.csv`; synthetic invalid-severity test confirmed rejection. | **PASS** | `evidence/t03-constraint.png` |

---

## 7. Setup & Reproducibility
* **Environment:** Windows 11 local workspace, spreadsheet editor (Excel / LibreOffice Calc), and plain-text Markdown/CSV editor.
* **How to Reproduce:**
  1. Open `input/practice-data.csv` and verify all 24 `event_id` entries match the field rules in `input/data-dictionary.csv`.
  2. Group rows by the `asset` column (`LAB-01`, `LAB-02`, `LAB-03`) and count total rows, rows where `severity == "high"`, and rows where `decision == "review"`.
  3. Map each unique asset to its designated fictional owner and export the summary table to `output/asset-register.csv`.
  4. Verify row counts, check for empty cells (`T02`), and validate allowed categorical values (`T03`) against `data-dictionary.csv`.

---

## 8. Limitations
* **Static Point-in-Time Snapshot:** Analysis is limited to 24 static log entries in `practice-data.csv` rather than live network discovery, endpoint agents, or CMDB telemetry.
* **Simulated Ownership:** Owner mappings are fictional placeholders created for lab inventory completeness and do not reflect live organizational directory data.
* **Limited Asset Metadata:** The supplied dataset does not include IP addresses, MAC addresses, operating system versions, or physical/virtual host locations.
