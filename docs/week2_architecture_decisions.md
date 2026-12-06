# Architecture Decision Record (ADR)

### Decision 1: Include Document Retrieval (RAG Knowledge Access Component)
* **Requirement / Constraint:** FR3 / RAI4 (Answers must be grounded in official Shopee documents with exact citations).
* **Alternatives Considered:** 
  1. Base LLM internal knowledge only
  2. Hardcoded rule-based decision trees
  3. Dynamic Knowledge Access Component (RAG)
* **Selected Option:** Dynamic Knowledge Access Component (RAG).
* **Trade-off Accepted:** Adds system complexity and index management overhead, but guarantees accurate grounding and eliminates hallucinated policies.

### Decision 2: Include Background Scope & Safety Control
* **Requirement / Constraint:** RAI2 / RAI3 (Out-of-scope queries must be refused; PII must be protected).
* **Alternatives Considered:** 
  1. System prompt instructions only
  2. Explicit Scope / Safety Control Component
* **Selected Option:** Explicit Scope / Safety Control Component.
* **Trade-off Accepted:** Small latency penalty for pre-screening inputs, but prevents out-of-scope legal advice and protects user privacy.

---

# Initial Requirements Traceability Matrix

| Objective | Requirement | Evaluation Criterion | Architecture Element | Later Evidence |
|---|---|---|---|---|
| **O1** | **FR2** | Policy Decision Accuracy | Shopee Policy Knowledge Base | Test set evaluation matching claim conditions to policy clauses. |
| **O2** | **FR1 / RAI4** | Risk Score Calibration & Citations | AI Evaluation Assistant Engine | Risk score accuracy report and citation verification logs. |
| **O3** | **NFR1 / RAI2** | Response Latency & Safety Refusal | Scope / Safety Control & Pipeline | Latency benchmark logs (< 3s) and out-of-scope test suite results. |

---

# V1 Architecture Needs, Decisions & Traceability — Beware

## 1. Architecture Needs Derived from Requirements (Step C2)

| Requirement ID | What Does the Requirement Need? | Architecture Response (Layered V1 Component) |
| :--- | :--- | :--- |
| **FR1** | Predict calibrated return probability from non-demographic order/product features. | **Return Risk Scoring Service** (Layer 2) reading non-demographic features from the **Structured Order & Returns Store** (Layer 3). |
| **FR2 / RAI2** | Verify return claims against policy rules and attach source chunk citations. | **Policy Retrieval & Grounding Service** (Layer 2) querying the indexed **Policy Knowledge Base** (Layer 3). |
| **FR3 / NFR2** | Compute `Profit_Loss`, `CO2_Saved`, and `Waste_Avoided` with `100%` arithmetic exactness. | **Deterministic Financial & Eco Engine** (Layer 2) isolated from generative text generation. |
| **RAI1** | Exclude demographics from model inputs while auditing parity (`<= 5%` gap). | **Input Privacy Filter** strips demographics before scoring; **Fairness & Lineage Audit Gate** checks held-out slices. |
| **NFR1 / NFR2** | Fast response (`< 3.0 s`) and reproducible SHA-256 data lineage. | Lightweight modular Layer 2 services backed by **Lineage & Audit Logs** in Layer 3. |

## 2. Architecture Decision Record (ADR) (Step C4)

| Decision | Requirement / Constraint | Alternatives Considered | Selected Option | Trade-Off Accepted |
| :--- | :--- | :--- | :--- | :--- |
| **1. Hybrid AI + Deterministic Calculation** | `FR1`, `FR2`, `FR3`, `NFR2` | Single LLM prompt for everything; Pure rule-based system | **3-Module Processing Layer** (ML Risk Classifier + RAG Policy Verifier + Deterministic Math Engine) | Slightly more orchestration across three modules, accepted for `100%` arithmetic accuracy and grounded citations. |
| **2. Pre-Model Demographic Filtering with Held-Out Audit** | `RAI1` (`<= 5%` parity gap) | Train on all 23 columns; Delete demographics completely from disk | **Strip demographics before ML scoring, retain in Layer 3 store for parity checks** | Minor potential drop in raw predictive accuracy, accepted to prevent demographic bias while keeping auditability. |

## 3. Initial Requirements Traceability Matrix (Step C4)

| Objective | Requirement | Evaluation Criterion | Architecture Element (V1) | Later Evidence (Weeks 3–5) |
| :--- | :--- | :--- | :--- | :--- |
| **Objective 01** | `FR2`, `RAI2` | Policy Accuracy (`>= 85%`) & Citation Grounding (`100%`) | Layer 2 **Policy Retrieval & Grounding** + Layer 3 **Policy Knowledge Base (`S02`)** | `prepared_text.jsonl` lineage (`Week 3`) + 30-query RAG evaluation (`Topic 5`). |
| **Objective 02** | `RAI1`, `NFR2` | Demographic Parity (`<= 5%`) & SHA-256 Reproducibility (`100%`) | Layer 2 **Input Privacy Filter** & **Fairness Gate** + Layer 3 **Audit Logs** | `Cell 9` repeatability smoke check (`Week 3`) + stratified parity audit (`Topic 4/5`). |
| **Objective 03** | `FR1`, `FR3`, `NFR1` | `ROC-AUC >= 0.75`, `F1 >= 0.70`, `100%` formula exactness, `< 3.0 s` latency | Layer 2 **Return Risk Scoring** + **Deterministic Financial/Eco Engine** | Held-out test metrics, formula assertions, and latency benchmark (`Topic 5`). |
