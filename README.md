<img src="ascii-profile.svg" alt="Monis Malik" width="700"/>

# Hi, I'm Monis Malik

**AI / GenAI Engineer · Dubai, UAE** — I build LLM agents and decision systems that show their evidence, and I rebuild the underlying methods from scratch to understand them.

**Open to AI / GenAI Engineer roles — UAE or remote.**

[![Email](https://img.shields.io/badge/Email-malikk.monis%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:malikk.monis@gmail.com)

---

## Featured

| Project | What it is |
|---|---|
| **[transformer-rs](https://github.com/MONISMALIK1/transformer-rs)** | An LLM inference engine in Rust with hand-written math and no ML framework. It runs Qwen2.5-7B from a 4-bit GGUF file: parser, dequantization, tokenizer, attention, KV cache and sampling. Decodes at about 4 s per token on an 8 GB M1; a logit-level check against llama.cpp is still to do. |
| **[topology-bench](https://github.com/MONISMALIK1/topology-bench)** | Does wiring agents together beat one agent, once you count the cost? Runs the same tasks through a single agent, a pipeline, an orchestrator and a debate, then compares success rate, cost and time with paired exact tests. 65 offline tests and CI. |
| **[fincakg-lite](https://github.com/MONISMALIK1/fincakg-lite)** | A re-implementation of a financial causality knowledge-graph paper (Xu & Ichise, JSAI 2024), extended with edge-level scoring. In a pilot on 33 hand-labelled sentences, adding the ontology raised recall from 55% to 86% while precision fell from 76% to 70%. |
| **[uae-agentic-systems](https://github.com/MONISMALIK1/uae-agentic-systems)** | Agents for UAE operational problems such as construction permits, traffic-fine attribution, Emiratisation targets and district-cooling bills. Plain Python computes every figure; a gate checks the model's draft against that evidence. Uses synthetic data. |
| **[data-refinery](https://github.com/MONISMALIK1/data-refinery)** | A LangGraph pipeline that turns mixed CSVs, PDFs and emails into typed DuckDB tables and a searchable index, with personal data redacted and uncertain files held for review. 34 offline tests and CI. |

## Open-source contributions

- **SurfSense** (merged): [send no citation rules when retrieval finds nothing](https://github.com/MODSetter/SurfSense/pull/2028)
- **TruLens** (in review): [instruction-retention metric for conversations](https://github.com/truera/trulens/pull/2924)

## Finance, insurance and property

Prototypes built on public information and demo data. They are independent work, not products of any company named in them.

- [aml-risk-agent-bedrock](https://github.com/MONISMALIK1/aml-risk-agent-bedrock): flags risky transactions with fixed rules, then uses Claude on AWS Bedrock to write the explanation
- [langgraph-fraud-detection](https://github.com/MONISMALIK1/langgraph-fraud-detection): rules and anomaly scoring first, with a Claude analyst only for unclear cases
- [vehicle-claims-demo](https://github.com/MONISMALIK1/vehicle-claims-demo): full-stack demo of UAE motor claims and underwriting, with human approval by risk level
- [klaim-denial-shield](https://github.com/MONISMALIK1/klaim-denial-shield): checks UAE health claims for likely denial reasons before submission
- [tabby-settlement-reconciler](https://github.com/MONISMALIK1/tabby-settlement-reconciler): finds missing payouts, wrong fees and duplicate settlements in BNPL reports
- [property-finder-trust-score](https://github.com/MONISMALIK1/property-finder-trust-score): flags duplicate-photo and bait-price property listings
- [extended-stay-booking-agent](https://github.com/MONISMALIK1/extended-stay-booking-agent): LangGraph booking chat where plain Python computes every price
- [shariah-guard](https://github.com/MONISMALIK1/shariah-guard): grounds Shariah-related AI answers in sources and escalates to a human board
- [quant-agent](https://github.com/MONISMALIK1/quant-agent): paper-trading research system; its README reports that the edge is not yet statistically significant

## Developer tools

- [prompt-guard](https://github.com/MONISMALIK1/prompt-guard): detects prompt-injection attempts before they reach a model
- [agent-watchdog](https://github.com/MONISMALIK1/agent-watchdog): stops agents that loop or exceed a budget
- [ai-employee-guard](https://github.com/MONISMALIK1/ai-employee-guard): limits agents to recorded facts and approved actions
- [migration-guard](https://github.com/MONISMALIK1/migration-guard): catches dangerous database migrations in CI
- [stripe-reconciler](https://github.com/MONISMALIK1/stripe-reconciler): compares Stripe charges with your database

## Papers and algorithms from scratch

- **Retrieval:** [rag](https://github.com/MONISMALIK1/rag) (Lewis et al., 2020) · [self_rag](https://github.com/MONISMALIK1/self_rag) (Asai et al., 2023)
- **Reasoning:** [test_time_compute](https://github.com/MONISMALIK1/test_time_compute) (Snell et al., 2024)
- **Algorithms:** [hyperloglog](https://github.com/MONISMALIK1/hyperloglog) (Flajolet et al., 2007) · [minhash_lsh](https://github.com/MONISMALIK1/minhash_lsh) (Broder, 1997; Indyk & Motwani, 1998)

## Also working on

- [habitat](https://github.com/MONISMALIK1/habitat): a controller that adjusts bedroom climate and light, then verifies the room got there
- [oncotype-deesc](https://github.com/MONISMALIK1/oncotype-deesc): research prototype for breast-cancer chemotherapy decisions that abstains outside validated groups; not for clinical use
- **Kashmiri-tts-model** (currently private): text-to-speech for Kashmiri, a low-resource language

## Private work

<details>
<summary>Ten more projects, available to walk through on request</summary>

These are private while in active client conversations — happy to walk through the code or share access. Email **malikk.monis@gmail.com** for details.

- **sanad** — Claim denial and pre-auth triage for UAE healthcare providers: eligibility, denial classification, and SLA clocks computed in Python, with a gate that holds any appeal citing a clinical code the chart doesn't document.
- **guardrail-mcp** — Pre-production guardrails exposed to AI agents over the Model Context Protocol. Zero dependencies, 53 tests.
- **mindgraph** — Local-first knowledge graph with evidence-backed retrieval, a browser UI, and agent memory interfaces.
- **bayan** — Customs declaration reconciliation for the UAE trade corridor: cross-document checks, duty recomputation, and demurrage accrual, with a gate that holds any amendment citing a document not in the pack.
- **yaqeen** — AML alert triage for transaction-monitoring queues: scores every pattern in plain Python, escalates any recommendation that cites a record it wasn't given.
- **salonflow** — WhatsApp-based salon front desk: instant invoicing and appointment booking, runs in mock mode with no API keys needed.
- **rasid** — UAE Emiratisation quota tracker: reads an HR roster export, computes every expiring date/amount in plain Python, and holds any drafted message that states a figure it wasn't given.
- **majlis** — Bilingual (Arabic/English/Arabizi) support triage for UAE queues — redacts personal data before any model call and never auto-answers a regulator escalation.
- **vouch** — Answers security questionnaires from what you can actually prove — adversarial drafting with a deterministic guard against over-claiming.

Also private: **jev-crypto-advisor** — Turns live crypto market data into typed buy/sell/hold probabilities and a position size. Never places a trade.

</details>

---

![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?logo=anthropic&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?logo=duckdb&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

---
