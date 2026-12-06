# Evaluation Criteria — Beware

| Objective / Requirement ID | Evaluation Criterion | Capability Bucket | Measurement Method | Metric | Threshold | User / Business Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **O1 / O3 / FR1** | Return Risk Classification Quality | Domain-specific capability | Evaluate trained classifier on a stratified 20% test split (`1,000` orders) against a majority-class dummy baseline (`71.0%` Not Returned). | ROC-AUC; F1-Score | `ROC-AUC >= 0.75`; `F1 >= 0.70` | Operations managers can identify high-risk orders before dispatch. |
| **O2 / O3 / FR2 / RAI2** | Policy Eligibility Accuracy & Citation Grounding | Instruction-following capability | Test 30 return scenarios (valid, late `>30d`, and `Changed Mind >14d`) and verify retrieved chunk citations. | Policy accuracy; Citation presence & match rate | `>= 85%` accuracy; `100%` citations; `>= 95%` match | Support agents verify return rules quickly with auditable source citations. |
| **O1 / O3 / FR3 / NFR2** | Financial & Sustainability Formula Exactness | Domain-specific capability | Check `Profit_Loss`, `CO2_Saved`, and `Waste_Avoided` outputs against exact formulas across all `5,000` orders. | Formula exactness rate | `100%` (`0` errors) | Sellers and analysts get reliable profit and carbon-savings figures without LLM math errors. |
| **O3 / RAI1** | Demographic Risk Score Parity | Domain-specific capability | Compare mean predicted Return Risk Score across held-out `User_Gender` and `User_Age` groups. | Max absolute parity gap | `<= 5 percentage points` | Prevents unfair risk scoring across customer demographics. |
| **O3 / NFR1** | End-to-End Evaluation Latency | Cost and latency | Measure wall-clock evaluation time per order across 100 test queries. | p90 latency | `< 3,000 ms` (`< 3.0 s`) | Keeps daily return triage fast and responsive. |

## Reflection (Part B)
- **Most Important Evaluation Criterion:** **Policy Eligibility Accuracy & Citation Grounding (`FR2 / RAI2`)** together with **Formula Exactness (`FR3`)** is most critical because operations teams will only trust and adopt the tool if every eligibility decision is backed by a verifiable policy citation and exact profit/loss figures.
