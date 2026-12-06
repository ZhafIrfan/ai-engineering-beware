# Requirements Specification — Beware
Version: 1.0

## Section 0 — Project Framing & Application Scope Checkpoint

| Framing Element | Project Specification |
| :--- | :--- |
| **Problem Evidence** | 1. **Kaggle E-Commerce Returns & Sustainability Dataset (`sowmihari/returns-management`, 5,000 orders):** Shows a `29.0%` return rate (`1,450` returned orders), with loss-making returns where reverse logistics cost (`200` units) exceeds discounted order value and `741` late returns (`> 30` days).<br>2. **Retail Reverse Logistics Benchmarks:** High return rates reduce merchant margins and generate avoidable carbon emissions (`CO2`) and packaging/product waste. |
| **Existing Approaches** | 1. **Basic RMA Forms:** Check order dates only, with no return risk scoring or CO2/profit impact visibility.<br>2. **Standalone Return Risk Models:** Predict return probability from order tables but cannot verify policy PDFs or cite eligibility rules.<br>3. **Generic LLM Support Bots:** Answer policy questions fluently but risk hallucinating return rules and miscalculating financial numbers. |
| **Project / Engineering Gap** | Existing tools isolate return risk prediction, financial/CO2 calculation, and policy verification—leaving sellers without a single, auditable prototype that combines calibrated risk scoring, exact financial/eco math, and citation-grounded policy checks without demographic bias. |
| **Objective 01** | **To design** a clean 3-tier V1 conceptual architecture for **Beware** separating probabilistic AI modules (risk scoring and policy retrieval) from deterministic profit/CO2 math. |
| **Objective 02** | **To develop** a reproducible 1-semester V1 prototype using the 5,000-row returns dataset and `return_policy_guidelines.pdf` with demographic feature exclusion and source citations. |
| **Objective 03** | **To evaluate** the V1 prototype against measurable thresholds for classification quality (`ROC-AUC >= 0.75`), exact arithmetic (`100%`), citation grounding (`100%`), latency (`< 3.0 s`), and demographic parity (`<= 5%` gap). |
| **Intended Users** | E-commerce operations managers, customer support agents, and sustainability analysts. |
| **Supported Tasks** | 1. Score order return likelihood (`Return Risk Score %`).<br>2. Verify `Return_Reason` and `Days_to_Return` against return policy rules with chunk citations.<br>3. Calculate exact `Profit_Loss`, `CO2_Saved`, and `Waste_Avoided`. |
| **Information / Knowledge Domain** | E-commerce order records, reverse logistics sustainability metrics, and standard e-commerce return policy guidelines. |
| **Operating Context** | Internal seller operations web interface and batch evaluation workflow in Python / Google Colab. |
| **Important Constraints** | Uses a synthetic 5,000-row dataset (`Return_Cost = 200` simulated baseline) and must be built and evaluated within a single 1-semester timeline using open-source Python tools. |
| **Explicit Out-of-Scope Tasks** | Automated payment gateway refunds, live ERP integration, real-time streaming ingestion, and legal/tax advisory. |
| **Evaluation Focus** | Whether the V1 system predicts return risk without demographic bias, computes exact profit/CO2 values, and grounds `100%` of policy decisions in retrieved document chunks. |

---

## Section 1 — Functional Requirements (FR)

| # | Requirement — The system SHALL | Scope Boundary — SHALL NOT (where relevant) |
| :--- | :--- | :--- |
| **FR1** | Predict an order's `Return Risk Score (%)` using non-demographic order and product features (`Product_Category`, `Product_Price`, `Order_Quantity`, `Discount_Applied`, `Shipping_Method`, `Payment_Method`). | **SHALL NOT** use `User_Age`, `User_Gender`, or `User_Location` as model input features. |
| **FR2** | Retrieve relevant clauses from indexed policy guidelines (`return_policy_guidelines.pdf`) to verify whether `Return_Reason` and `Days_to_Return` meet return eligibility rules, attaching source citations. | **SHALL NOT** invent return windows or policy exceptions not supported by the indexed policy document. |
| **FR3** | Deterministically compute net `Profit_Loss` (`Order_Value - Return_Cost`) and environmental savings (`CO2_Saved`, `Waste_Avoided`) and display them alongside the risk score and policy decision. | **SHALL NOT** use a generative language model to estimate financial or sustainability numbers. |

---

## Section 2 — Non-Functional Requirements (NFR)

| # | Quality Attribute | Requirement | Measurement Method | Metric | Threshold |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **NFR1** | **Performance (Latency)** | The system shall return the combined risk score, policy decision, and profit/CO2 summary within interactive response limits. | Measure end-to-end execution latency across 100 test orders. | p90 response latency | `< 3,000 ms` (`< 3.0 s`) |
| **NFR2** | **Reproducibility & Correctness** | Pipeline preprocessing shall produce identical SHA-256 checksums across runs, and financial/eco formulas shall execute with zero arithmetic drift. | Run the repeatability smoke check (`Cell 9`) and formula assertions across all 5,000 rows. | Checksum match rate; Formula exactness rate | `100%` match; `100%` exactness |

---

## Section 3 — Responsible AI Requirements (RAI)

| # | Responsible AI Risk | Requirement | Measurement Method | Metric | Threshold |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RAI1** | **Fairness & Demographic Bias** | Return risk scores shall not discriminate across customer demographic groups (`User_Gender`, `User_Age`). | Exclude demographics from training inputs and compare stratified mean risk scores on held-out demographic cohorts. | Maximum absolute risk-score parity gap | `<= 5 percentage points` |
| **RAI2** | **Transparency & Source Grounding** | Every policy eligibility decision shall cite the exact retrieved document chunk and flag insufficient evidence or late returns (`> 30` days) for human review. | Audit all policy-grounded evaluation outputs for citation presence and source-chunk match. | Citation presence rate; Source match rate | `100%` presence; `>= 95%` match |

## Reflection (Part A)
- **Most Difficult RAI Requirement to Enforce Technically:** **RAI1 (Fairness & Demographic Bias)** is the hardest to enforce because even after dropping `User_Age`, `User_Gender`, and `User_Location` from training features, proxy correlations can still appear through `Product_Category` or `Payment_Method`, requiring post-training stratified parity audits.
