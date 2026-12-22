<img src="ascii-profile.svg" alt="Monis Malik" width="700"/>

# Hi, I'm Monis Malik

**AI / GenAI Engineer · Dubai, UAE** — I build LLM agents and explainable decision systems for real businesses, and I implement the research papers behind them from scratch.

**Open to AI / GenAI Engineer roles — UAE or remote.**

[![Email](https://img.shields.io/badge/Email-malikk.monis%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:malikk.monis@gmail.com)

---

## Featured

| Project | Why it's worth a look |
|---|---|
| **[topology-bench](https://github.com/MONISMALIK1/topology-bench)** | Does wiring agents together actually beat one agent, once you count the cost? Runs the same tasks through four setups (single agent, pipeline, orchestrator, debate) on one model and reports success rate, cost per correct answer and time. A paired exact test against the single agent shows whether a "better" setup really is, and the cost cap stops every setup on the same tasks. **58 offline tests, Python stdlib only, MIT-licensed.** |
| **[data-refinery](https://github.com/MONISMALIK1/data-refinery)** | LangGraph pipeline that turns messy mixed-format files into governed, PII-safe, AI-ready datasets — DuckDB warehouse, lineage, quarantine. **34 offline tests + CI, MIT-licensed.** |
| **[agentic-support-desk](https://github.com/MONISMALIK1/agentic-support-desk)** | Bilingual (Arabic/English) support-ticket triage split across four scoped agents — language, classification, response, escalation — each with a visible reasoning trace, so a support lead can see *why* a ticket was auto-answered or escalated. **Zero-dependency: Python stdlib only, MIT-licensed.** |
| **[aml-risk-agent-bedrock](https://github.com/MONISMALIK1/aml-risk-agent-bedrock)** | Explainable transaction-risk and AML-flagging agent on AWS Bedrock: every flag names the rule that fired, the amounts and thresholds involved, and a SAR-ready narrative an analyst can file. Deterministic rules score; the LLM only writes the explanation. **37 tests + CI.** |
| **[quant-agent](https://github.com/MONISMALIK1/quant-agent)** | Adaptive, self-supervising paper-trading crypto system with a 9-layer risk pipeline. **81 tests + walk-forward backtest** — and honest in the README about what isn't yet statistically significant. |
| **[langgraph-fraud-detection](https://github.com/MONISMALIK1/langgraph-fraud-detection)** | Tiered fraud-detection agent: rule engine, anomaly scoring, and a Claude analyst for gray-zone transactions. |
| **[axxion-aios-orchestrator](https://github.com/MONISMALIK1/axxion-aios-orchestrator)** | Reference implementation of an agentic claims operating system — scoped agents, grounded verification, risk-tiered human gate, hash-chained audit trail. |
| **[ai-dungeon-game](https://github.com/MONISMALIK1/ai-dungeon-game)** | A text adventure with no hand-written branching logic — every turn, [TypeSafe AI's Jev](https://typesafe.ai) model returns typed, calibrated decisions (`choice`/`score`/`noul` — never prose) that deterministically drive HP, inventory, and a room-gated win condition. **[Decision-making + real run results documented.](https://github.com/MONISMALIK1/ai-dungeon-game/blob/main/DECISION_MAKING.md)** |
| **[jev-crypto-advisor](https://github.com/MONISMALIK1/jev-crypto-advisor)** *(private — happy to share access)* | Same decision model applied to real stakes: pulls live crypto market data, then Jev returns a calibrated buy/sell/hold probability, a conviction score, and a volatility-adjusted position size — never a generated justification, never a placed trade. **11 hermetic tests, MIT-licensed.** |

---

## Recent work (private)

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

---

## AI prototypes for real UAE companies

I research a company's real, evidenced problem — then build a working prototype slice of the solution:

| Project | What it does |
|---|---|
| [careem-support-resolver](https://github.com/MONISMALIK1/careem-support-resolver) | AI agent that resolves Careem's #1 customer complaint (failed support) in seconds — grounded in policy + order facts, with safety guardrails. Backed by [analysis of 400 real reviews](https://github.com/MONISMALIK1/careem-feedback-analysis) |
| [tabby-settlement-reconciler](https://github.com/MONISMALIK1/tabby-settlement-reconciler) | Diffs a merchant ledger against Tabby's BNPL settlement report — catches missing payouts and fee discrepancies, ranked by money at risk |
| [klaim-denial-shield](https://github.com/MONISMALIK1/klaim-denial-shield) | Explainable pre-submission claim denial-risk scorer + grounded appeal agent for UAE health insurance (DHA/DOH rejection codes) |
| [vehicle-claims-demo](https://github.com/MONISMALIK1/vehicle-claims-demo) | ClearPath Claims — full-stack demo of connected UAE motor insurance claims and underwriting pipelines sharing one knowledge base: agent clusters, red-team verification, risk-tiered human gate, hash-chained audit log |
| [alaan-expense-agent](https://github.com/MONISMALIK1/alaan-expense-agent) | Explainable, FTA-defensible expense auto-decision engine |
| [mamo-fairhold](https://github.com/MONISMALIK1/mamo-fairhold) | Stress-tested rolling-reserve & hold engine for a payment facilitator |
| [ziina-fairhold](https://github.com/MONISMALIK1/ziina-fairhold) | Bounded, dated holds instead of full-account freezes for a licensed UAE payment company — holds the computed exposure, not 32x the dispute |
| [keyper-tenant-risk](https://github.com/MONISMALIK1/keyper-tenant-risk) | Explainable tenant default-risk underwriting for rent-now-pay-later |
| [lune-transaction-enricher](https://github.com/MONISMALIK1/lune-transaction-enricher) | Turns messy bank descriptors into structured merchant + category data |
| [axxion-repair-audit](https://github.com/MONISMALIK1/axxion-repair-audit) | Explainable pre-payout repair-estimate leakage scorer for UAE motor claims |
| [ammar](https://github.com/MONISMALIK1/ammar) | Tower maintenance dispatch: triages the ticket queue, matches technicians, and reopens any drafted closure that cites a record it wasn't given. 34 tests, hermetic CI. |
| [axxion-aios-orchestrator](https://github.com/MONISMALIK1/axxion-aios-orchestrator) | Runnable reference implementation of an agentic claims operating system — intake, routing, scoped agents, grounded verification, risk-tiered human gate, hash-chained audit trail |
| [uae-startup-solutions](https://github.com/MONISMALIK1/uae-startup-solutions) | Ten researched problems across UAE startups (Stake, Huspy, Bayzat, Sarwa, Mal, and more) each solved with a compact explainable engine — CBUAE mortgage pre-underwriting, AAOIFI Shariah screening, grounded claims agents |
| [motor-issuance-two-minute-bind](https://github.com/MONISMALIK1/motor-issuance-two-minute-bind) | Agent-assisted motor-insurance application flow: a clickable eight-screen prototype and a timeline putting a bound policy at ~1:14, with an honest P50/P90 account of where UAE PASS and 3DS blow the budget |
| [property-finder-trust-score](https://github.com/MONISMALIK1/property-finder-trust-score) | Explainable Listing Trust Score for Dubai real estate — perceptual-hash duplicate detection, bait-price outlier tests, CLIP photo-description mismatch; ships as CLI, API, and dashboard |

> Note: these are independent, unaffiliated concept prototypes — not official products of the companies named, and built only on public information.

## AI safety and governance layers

[ai-employee-guard](https://github.com/MONISMALIK1/ai-employee-guard) — a safety layer for AI agents given real authority: only asserts facts on record, only executes allowlisted actions, and hands off to a human when nothing on file resolves the request. Full audit trail. · [shariah-guard](https://github.com/MONISMALIK1/shariah-guard) — a compliance layer for AI-native financial products: grounds every Shariah-relevant AI output and escalates to a human board instead of improvising

## Production agent pipelines (LangGraph)

[langgraph-fraud-detection](https://github.com/MONISMALIK1/langgraph-fraud-detection) — tiered fraud-detection agent: rule engine, anomaly scoring, and a Claude analyst for gray-zone transactions · [data-refinery](https://github.com/MONISMALIK1/data-refinery) — turns messy mixed-format files into governed, PII-safe, AI-ready datasets, with a DuckDB warehouse, local vector index, quarantine, and lineage · [extended-stay-booking-agent](https://github.com/MONISMALIK1/extended-stay-booking-agent) — conversational booking for 30-365 night furnished stays, built two-brain so the LLM handles the conversation and never touches a price

## Research papers, implemented from scratch (zero dependencies)

**RAG:** [rag](https://github.com/MONISMALIK1/rag) (Lewis et al., 2020) · [self_rag](https://github.com/MONISMALIK1/self_rag) · [corrective_rag](https://github.com/MONISMALIK1/corrective_rag) · [hyde](https://github.com/MONISMALIK1/hyde) — also [rag-langchain-demo](https://github.com/MONISMALIK1/rag-langchain-demo), the same pattern built on LangChain + Claude

**Agents & reasoning:** [react_agent](https://github.com/MONISMALIK1/react_agent) · [reflexion](https://github.com/MONISMALIK1/reflexion) · [rewoo](https://github.com/MONISMALIK1/rewoo) · [pal](https://github.com/MONISMALIK1/pal) · [self_consistency](https://github.com/MONISMALIK1/self_consistency) · [chain_of_verification](https://github.com/MONISMALIK1/chain_of_verification) · [mixture_of_agents](https://github.com/MONISMALIK1/mixture_of_agents) · [dev_team](https://github.com/MONISMALIK1/dev_team) (multi-agent SWE team)

**Algorithms:** [hyperloglog](https://github.com/MONISMALIK1/hyperloglog) (Flajolet et al., 2007) · [minhash_lsh](https://github.com/MONISMALIK1/minhash_lsh) (MinHash + LSH banding)

## Developer tools for LLM systems

[prompt-guard](https://github.com/MONISMALIK1/prompt-guard) — prompt-injection detection · [agent-watchdog](https://github.com/MONISMALIK1/agent-watchdog) — loop detector + cost kill switch for agents · [prompt-sentinel](https://github.com/MONISMALIK1/prompt-sentinel) — git-native prompt regression testing · [migration-guard](https://github.com/MONISMALIK1/migration-guard) · [stripe-reconciler](https://github.com/MONISMALIK1/stripe-reconciler) · [api-breakcheck](https://github.com/MONISMALIK1/api-breakcheck) · [env-sentinel](https://github.com/MONISMALIK1/env-sentinel) · [prompt-forge](https://github.com/MONISMALIK1/prompt-forge) — expands a rough task description into a senior-engineer-quality prompt · [taskforge](https://github.com/MONISMALIK1/taskforge) — agent backend that executes a plain-English task with real tools (HTTP, file I/O, shell); FastAPI + Docker

## Low-resource NLP

[Kashmiri-tts-model](https://github.com/MONISMALIK1/Kashmiri-tts-model) — text-to-speech for Kashmiri, a low-resource language

## Computer vision

[bioscan-ar](https://github.com/MONISMALIK1/bioscan-ar) — real-time anatomical AR mirror: webcam pose tracking drives a procedural render of a full skeleton, organs with a beating heart on a real cardiac cycle, and the arterial/venous trees down to peripheral branches

---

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
