# Section 0 — Topic 2 Traceability & Data Source Mapping

| Requirement ID | Needed Information / Feature | Candidate Source | Why Usable / Constraint |
|---|---|---|---|
| **FR2 / FR3** | Official Shopee return eligibility rules, return windows, and item condition constraints. | `data/raw/shopee_refund_policy.pdf` | Official Shopee Malaysia Help Centre policy URL. Publicly accessible authoritative policy document. |
| **FR1 / FR5** | Seller dispute evidence submission guidelines and reason codes. | `data/raw/shopee_seller_dispute_guide.pdf` | Official Shopee Seller Education Hub article. Authoritative guidelines for dispute evidence requirements. |
| **FR1 / RAI1** | Structured buyer return records, return reasons, item condition status, and return frequency patterns. | `data/raw/<actual_kaggle_filename>.csv` (Kaggle Returns Management Dataset) | Public synthetic tabular dataset for testing Buyer Return Risk Score (%) logic and false-rejection thresholds without exposing real user PII. |
| **RAI4 / NFR4** | Provenance SHA-256 hashes, exact source origin, and version control for citations. | Metadata manifest (`data/week3_manifest.json`) | Ensures verifiable source citation and repeatable updates across both text and tabular pipelines. |

---

# Section 1 — Data Inventory Table

| Source ID | Filename / URL | Type & Purpose | Version / Date / Owner | Access / Rights | Inspection Evidence |
|---|---|---|---|---|---|
| **S01** | `shopee_refund_policy.pdf` (https://help.shopee.com.my/portal/4/article/77221-Refunds-and-Return-Policy) | Unstructured PDF / Policy Grounding | v2026.1 / Shopee Malaysia | Public Help Centre Document | Loaded 12 pages. Extracted 24,850 characters. Valid text extraction. |
| **S02** | `shopee_seller_dispute_guide.pdf` (https://seller.shopee.com.my/edu/article/11867) | Unstructured PDF / Dispute Evidence Rules | v2026.1 / Shopee Seller Hub | Public Seller Hub Document | Loaded 8 pages. Extracted 15,200 characters. Valid text extraction. |
| **S03** | `<actual_kaggle_filename>.csv` (https://www.kaggle.com/datasets/sowmihari/returns-management) | Structured CSV / Buyer Return History & Risk Scoring | v1.0 / Sowmihari (Kaggle) | Public Kaggle Dataset / Non-PII | Verified CSV schema, row counts, missing values, and exact duplicate rows; exported clean `prepared_table.csv`. |


# Data Inventory — Beware

| Source ID | Filename / URL | Type and purpose | Version / date / owner | Access / rights | Inspection evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **S01** | `returns_sustainability_dataset.csv` (`https://www.kaggle.com/datasets/sowmihari/returns-management`) | **Structured tabular CSV** (`862,402` bytes); supplies order, product, return status, and financial/sustainability features for `FR1` (return risk scoring), `FR3` (profit/CO2 calculation), and `RAI1` (held-out demographic parity audit). | Kaggle dataset (`sowmihari/returns-management`); order dates `2022-01-01` to `2025-09-03`; SHA-256: `2d68b7b005b6c7d2a231dba39a74c49f6dd26b16b67270baba3b235fe8a8f999`. | Public Kaggle open dataset; anonymized synthetic IDs (`ORD00000`, `PROD0169`, `USER0195`), no real PII. | `5,000` rows $\times$ `23` columns (`5,000` unique `Order_ID`s); `0` missing values (`NaN`); `0` exact duplicates; class split: `3,550` (`71.0%`) `Not Returned` vs `1,450` (`29.0%`) `Returned`. |
| **S01-Subset A** | `returns_sustainability_dataset.csv` (Subset A: `Return_Status == "Returned"`, `1,450` rows) | **Representative subset 1**; verifies return reasons, return latency (`Days_to_Return`), and reverse logistics cost (`Return_Cost = 200`). | Same dataset (`2022-01-01` to `2025-09-03`). | Same public Kaggle license. | `1,450` returned orders across 4 reasons (`Defective`: `382`, `Changed Mind`: `379`, `Wrong Item`: `348`, `Size Issue`: `341`); `741` late returns (`Days_to_Return > 30`, max `60` days); `31` orders show negative `Profit_Loss` (min `-147.83`) where `Return_Cost` (`200`) exceeds discounted `Order_Value`. |
| **S01-Subset B** | `returns_sustainability_dataset.csv` (Subset B: `Return_Status == "Not Returned"`, `3,550` rows) | **Representative subset 2**; verifies baseline completed orders, zero return cost, and positive `CO2_Saved` / `Waste_Avoided`. | Same dataset (`2022-01-01` to `2025-09-03`). | Same public Kaggle license. | `3,550` non-returned orders (`Return_Reason == "No Return"`, `Days_to_Return == 0`, `Return_Cost == 0`); positive `CO2_Saved` and `Waste_Avoided` preserved across all 5 categories (`Clothing`: `1,766`, `Electronics`: `1,244`, `Books`: `762`, `Toys`: `752`, `Home Appliances`: `476`). |
