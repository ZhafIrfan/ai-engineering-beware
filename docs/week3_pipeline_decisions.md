# V1 Data Pipeline Decisions & Stage Contracts — Beware

## 1. Requirement-to-Data & Pathway Traceability
- **Linked Topic 2 Requirements:** `FR1` (Non-demographic return risk scoring), `FR3` (Deterministic `Profit_Loss`, `CO2_Saved`, and `Waste_Avoided` calculation), `NFR1` (`< 3.0 s` latency), `NFR2` (`100%` SHA-256 reproducibility and arithmetic exactness), and `RAI1` (Demographic fairness parity `<= 5%` gap).
- **Selected Source:** `data/raw/returns_sustainability_dataset.csv` (`5,000` rows, `23` columns).
- **Selected Pathway:** **Pathway B (CSV / Tabular)** (`Cell 5B` and `Cell 8B`), matching the structured tabular format of order transactions and sustainability metrics.

## 2. Part B Preparation Comparison & Configuration (Step B3)

| Approach A (Raw Input) | Approach B (Prepared Configuration) | Observed Evidence | Selected Approach & Trade-Off |
| :--- | :--- | :--- | :--- |
| Unmodified raw CSV (`5,000` rows $\times$ `23` columns) without duplicate enforcement or whitespace trimming. | `REMOVE_DUPLICATES = True` and `TRIM_TEXT = True` (strip whitespace across all `11` string/object columns), while preserving all `23` columns, `31` negative `Profit_Loss` edge cases, and `741` late returns (`> 30` days). | Prepared output retains `5,000` rows $\times$ `23` columns (`0` exact duplicates removed); `0` missing values before and after; all `11` string columns (`Order_ID`, `Product_ID`, `User_ID`, `Order_Date`, `Product_Category`, `Shipping_Method`, `Payment_Method`, `User_Gender`, `User_Location`, `Return_Status`, `Return_Reason`) standardized without whitespace noise. | **Selected Approach B** (`remove_duplicates=True; trim_text=True`).<br>• **Benefit:** Guarantees clean categorical values and deterministic schema integrity (`NFR2`) without label leakage.<br>• **Accepted Limitation:** Demographic columns (`User_Age`, `User_Gender`, `User_Location`) remain in `prepared_table.csv` so downstream parity audits (`RAI1`) can evaluate held-out groups; downstream model training code must explicitly drop them (`FR1`). |

## 3. Architecture & Ingestion Rationale
- **ETL vs ELT Decision:** **ETL (Extract $\rightarrow$ Transform $\rightarrow$ Load)** is selected because the source is a compact `862 KB` CSV (`5,000` rows) where cleaning and schema checks execute in `< 1 second` in Python before saving `prepared_table.csv`.
- **Batch vs Streaming Rationale:** **Batch ingestion** is selected for V1 because `returns_sustainability_dataset.csv` is a static historical snapshot (`2022-01-01` to `2025-09-03`) used for offline pipeline validation and baseline model development.
- **Output Locations & Provenance Caveat:**
  - Part B prepared output: `data/processed/prepared_table.csv`
  - Part B lineage manifest: `data/week3_manifest.json`
  - Part C pipeline output & run manifest: `data/pipeline_v1/tabular/prepared_table.csv` and `data/pipeline_v1/tabular/pipeline_manifest.json`
  - **Provenance Caveat:** `Return_Cost = 200` is a simulated flat penalty in the synthetic Kaggle dataset, yielding `31` negative `Profit_Loss` records; these rows are retained as realistic low-value return edge cases rather than deleted.

## 4. Pipeline Stage Contracts & Failure Responses (Step C3)

| Stage | Contract / Evidence | Failure Response |
| :--- | :--- | :--- |
| **Ingest** | `data/raw/returns_sustainability_dataset.csv` exists, is readable, and matches expected SHA-256 fingerprint. | Raise `FileNotFoundError` and stop execution immediately if the source file is missing or unreadable. |
| **Inspect** | Dataset is non-empty (`5,000` rows $\times$ `23` columns) with required target (`Return_Status`) and feature columns present. | Raise `ValueError` and stop pipeline if the DataFrame is empty or required columns are missing. |
| **Prepare / Transform** | `drop_duplicates()` and `.str.strip()` execute cleanly across string columns without altering target labels or dropping valid edge cases. | Halt execution and report transformation error if the prepared DataFrame is empty. |
| **Validate Output** | `prepared_table.csv` exists on disk, size `> 0` bytes, exported row count (`5,000`) and column list (`23`) match prepared DataFrame, and `Cell 9` rerun SHA-256 fingerprints match 100%. | Raise `AssertionError` / `ValueError` if output file is missing, empty, or fails `Cell 9` repeatability checks. |
| **Record Lineage** | Source path, SHA-256 hash, processing settings, and output path are written to `week3_manifest.json` and `pipeline_manifest.json`. | Block pipeline completion if manifest file is missing, empty, or shows a SHA-256 checksum mismatch. |
