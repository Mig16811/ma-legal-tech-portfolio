# Legal & HR AI Quality Assurance Portfolio — Miguel Aguiar

Multilingual (**PT-PT / EN / FR**) portfolio demonstrating practical capabilities in **LLM Evaluation (RLHF)**, **Regulatory Data Curation**, **Hallucination Detection**, **Structured Document Extraction**, and **Human-in-the-Loop AI QA**.

> **Background:** Senior Lawyer (17+ years, Commercial & Corporate Law) | Former Legal & Political Adviser at the European Commission (Brussels) | HR & Legal Training Coordinator (12+ years) | Independent creator of [prova-legal.eu](https://prova-legal.eu/).

---

## Featured Prototype: `prova-legal.eu` (MA Legal Tech Suite)

An independently designed and built multilingual (**PT / EN / FR**) Retrieval-Augmented Generation (RAG) prototype created to operationalize European Union digital regulations (**GDPR, EU AI Act, NIS2, DSA, DORA, Data Act**) into structured compliance workflows.

### Technical & QA Highlights
- **6-Layer Regulatory Corpus (CELEX + YAML):** Official EU texts curated in PT, EN, and FR with hierarchical weighting metadata (Primary Law, Secondary Legislation, CJEU Jurisprudence, International Agreements, Technical Standards, and Soft Law) in `TXT` + `YAML` format.
- **RAG Stack & Local LLM Testing:** Built with Python, Streamlit, and ChromaDB (deployed on Render, Frankfurt), tested iteratively against local open-weight LLMs (**Mistral Nemo via LM Studio**).
- **Hallucination Mitigation:** Configured with `temperature = 0.0`, forced legal citation prompts, and explicit refusal fallbacks when information is absent from the indexed corpus.
- **Human-in-the-Loop Triage Modules:** Operational workflows for GDPR Art. 35 DPIA drafts, EU AI Act Annex III classification, NIS2/DORA incident triage, DSA moderation statements, and cross-border data transfer matrices.

---

## Portfolio Microprojects (AI Evaluation & Data QA)

| # | Project | Focus Area | Languages | Status |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [Legal & HR Q&A Evaluation Benchmark](./01-legal-hr-qa-benchmark) | RLHF Ground Truth & Hallucination Red Flags | PT-PT / EN | In Progress (Week 1) |
| **02** | [Legal & HR LLM Evaluation Rubric](./02-legal-ai-evaluation-rubric) | Scoring Criteria, Factuality & V-C-E Justifications | EN / PT-PT | Planned (Week 2) |
| **03** | [LLM Hallucination Audit (HR & Contracts)](./03-hr-hallucination-audit) | Comparative QA (Local Mistral vs. Commercial LLMs) | PT-PT / EN | Planned (Week 3) |
| **04** | [RAG Case Study & Contract JSON Extraction](./04-prova-legal-case-study) | Structured Clause Extraction & Grounding QA | EN / PT-PT / FR | Planned (Week 4) |

---

## Core Competencies for Remote AI Teams
- **AI Evaluation & QA:** Side-by-Side (SxS) ranking, strict rubric adherence, factual/legal verification, concise written justifications.
- **Data Curation & Structuring:** Regulatory taxonomies, YAML/JSON/CSV structuring, contract clause annotation, evaluation datasets.
- **Languages:** Portuguese (Native — European), English (C1 — Full Professional), French (B2 — Professional Working).

**Contact:** [LinkedIn](https://www.linkedin.com/in/miguel-aguiar-92606a8/) | `miguelaguiar@legal-engineer.eu` | Remote Asynchronous (EU Time Zone — WET/CET, 25h/week)
