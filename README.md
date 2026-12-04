# Kestrel Health — Multi-Agent Workflow Orchestration & Governed Execution Platform

![Cloud](https://img.shields.io/static/v1?label=Cloud&message=Amazon+Web+Services+%28AWS%29&color=FF9900&style=flat-square)
![Role](https://img.shields.io/static/v1?label=Role&message=Principal+AI+Architect&color=0F5257&style=flat-square)
![Duration](https://img.shields.io/static/v1?label=Duration&message=8+Months+%28Feb+2024+-+Sep+2024%29&color=1e293b&style=flat-square)
![Team](https://img.shields.io/static/v1?label=Programme&message=18+Members+%7C+4+Workstreams&color=475569&style=flat-square)
![Impact](https://img.shields.io/static/v1?label=Duplicates&message=-97%25+%7C+99.6%25+Span+Grounding&color=16a34a&style=flat-square)

> **Anonymization & Confidentiality Notice:** *Kestrel Health* is an anonymized codename for an enterprise revenue-cycle and denial-recovery platform on AWS. All metrics reflect verified programme outcomes across 420,000+ transactions (`~$185M` annualized); illustrative snippets contain zero proprietary client code, credentials, or PHI.

---

## Executive Overview

Architected a multi-agent workflow orchestration and deterministic execution platform on **Amazon Web Services (AWS)** unifying **9 operational modules** and **12 workflow stages** across **6+ external systems** and **12+ asymmetric partner portals**—processing **420,000+ high-value transactions (`~$185M` annualized value)** with **zero policy breaches**.

- **Full Architecture Monograph (9-Page PDF):** [`docs/Kestrel_Health_Principal_AI_Architect.pdf`](docs/Kestrel_Health_Principal_AI_Architect.pdf)
- **Companion Diagrams Index:** [`diagrams/README.md`](diagrams/README.md)

---

## Confirmed Production Outcomes

| Metric | Baseline → Production Result | Architectural Driver |
|---|---|---|
| **First-Pass Success Rate** | **51.2% → 62.2%** (**+21.4%**) | `1–100 Kestrel Score` prioritisation + bitemporal hybrid RAG + `99.6%` span grounding |
| **Appeal Turnaround Time** | **19.5 → 4.2 days** (**2.6×** throughput) | Automated multi-agent drafting + isolated interactive Quick Review pool |
| **60–90 Day Aging Backlog** | **-58%** | Monotonic timely-filing decay in LightGBM/XGBoost survival models + durable Temporal execution |
| **Duplicate Submissions** | **3.4% → <0.1%** (**-97%**, zero policy breaches) | Temporal-fenced transactional outbox + monotonic `workflow_epoch` tokens + ack reconciliation |
| **Verified Citation Grounding** | **99.6%** | Deterministic byte-offset/SHA-256 span verification over bitemporal Qdrant/OpenSearch |
| **Inference Unit Cost** | **$0.68 → $0.37/packet** (**-46%**) | EV-gated Amazon Bedrock routing + prompt-prefix KV-caching + `vLLM`/`SGLang` Tier-S escape hatch |

---

## High-Level Architecture (Dual-Runtime Orchestration & Fenced Execution)

```mermaid
flowchart TB
    subgraph Intake["Ingestion & Predictive Prioritisation"]
        MSK["Amazon MSK (Kafka) + AWS Textract / Docling"]
        SCORE["LightGBM / XGBoost Propensity & Survival<br/>(1-100 Kestrel Score)"]
    end

    subgraph Runtime["Dual-Runtime Multi-Agent Plane (Amazon EKS + SPIFFE/mTLS)"]
        TMP["Temporal Durable Outer Loop<br/>(Multi-Day Lifecycle, Timers & HITL Signals)"]
        LG["Bounded LangGraph StateGraph (<=6 Tool Calls)<br/>Zero External Write Keys + XGrammar CFG JSON"]
        MCP["5 SHA-256-Pinned Read-Only MCP Servers (RFC 8693 OAuth)<br/>& Signed A2A Agent Cards"]
        INF["EV-Gated Amazon Bedrock (PrivateLink + KV-Cache)<br/>+ vLLM / SGLang Tier-S Escape Hatch"]
    end

    subgraph Governance["Two-Stage Write Authority & Fenced Outbox"]
        SPAN["Deterministic Byte-Offset / SHA-256 Span Verifier (99.6%)"]
        OPA["Stage-1 OPA/Rego Gate (~250 ms)<br/>Calibrated on SME Golden Set (n>=1,000, k>=0.85)"]
        OUT["Temporal-Fenced Outbox in RDS PostgreSQL 16+ (RLS + CMKs)<br/>Monotonic workflow_epoch + Async Ack Reconciliation"]
    end

    subgraph Isolation["Hardware-Isolated Execution & Audit"]
        FC["Firecracker MicroVM Partner Portal Runners (12+ Portals)"]
        RAG["Bitemporal Hybrid RAG (Sharded Qdrant / Amazon OpenSearch)"]
        WORM["Amazon S3 Object Lock (HIPAA WORM) + OTel GenAI -> ClickHouse/Langfuse"]
    end

    MSK --> SCORE --> TMP --> LG
    LG <--> MCP
    MCP --> RAG
    LG --> INF --> SPAN --> OPA --> TMP --> OUT --> FC
    OUT -.-> WORM
```

---

## 4-Phase Delivery Timeline (Feb 2024 – Sep 2024)

1. **Phase 1 — Connectivity, Sandboxing & Bitemporal Foundations *(Feb – Mar 2024)*:** Multi-protocol ingestion on Amazon EKS, Firecracker MicroVM portal runners, Amazon RDS PostgreSQL 16+ (RLS + per-tenant KMS CMKs), bitemporal policy indexing, sharded Qdrant / Amazon OpenSearch hybrid retrieval.
2. **Phase 2 — Predictive Prioritisation & Policy Core *(Apr – May 2024)*:** Tenant-calibrated LightGBM/XGBoost propensity & survival models (`1–100 Kestrel Score`), Stage-1 OPA/Rego deterministic policy core calibrated on SME-adjudicated golden set (`n ≥ 1,000`, `κ ≥ 0.85`).
3. **Phase 3 — Multi-Agent & MCP/A2A Rollout *(Jun – Jul 2024)*:** Temporal durable outer loop, bounded LangGraph `StateGraph` subgraphs (`≤6` tool calls), five SHA-256-pinned MCP servers (RFC 8693 OAuth), signed A2A Agent Cards, deterministic byte-offset/SHA-256 span verification (`99.6%`).
4. **Phase 4 — Concurrency Fencing, Cutover & FinOps *(Aug – Sep 2024)*:** Temporal-fenced transactional outbox with monotonic `workflow_epoch` tokens & acknowledgement reconciliation (`3.4% → <0.1%`), Tier-0/1/2 human sign-off via Temporal signals, OTel GenAI → ClickHouse + Langfuse EV-gated routing/KV-caching (`$0.68 → $0.37/packet`), closed-loop A2A rule feedback.

---

## Key Architecture Decisions & Trade-Offs

- **Two-Stage Write-Authority Boundary:** Stripped all external write keys from LangGraph/MCP tools, accepting `~250 ms` Stage-1 OPA/Rego gate overhead to eliminate unauthorized submissions and policy breaches.
- **Temporal Outer Loop + Bounded LangGraph (`≤6` Calls) + Async A2A:** Preserved crash-resilient multi-day coder approvals without duplicating external sends.
- **Monotonic `workflow_epoch` Fenced Outbox + Ack Reconciliation:** Remediated a post-go-live retry race condition, cutting platform-induced duplicates by **97%** (`3.4% → <0.1%`).
- **Firecracker MicroVM Portal Isolation:** Contained untrusted third-party portal payloads at kernel level on Amazon EKS.

---

## Core Tech Stack

| Layer | Technologies |
|---|---|
| **AI, ML & Serving** | Amazon Bedrock (PrivateLink), `vLLM` / `SGLang`, `XGrammar` / `Outlines`, LightGBM / XGBoost, AWS Textract / Docling |
| **Orchestration & Protocols** | Python, FastAPI, Temporal, LangGraph (`StateGraph`), SHA-256-Pinned MCP, A2A, OPA/Rego |
| **Data, Retrieval & Audit** | Amazon RDS PostgreSQL 16+ (RLS), Amazon MSK, Qdrant / Amazon OpenSearch, Amazon S3 Object Lock (WORM) |
| **Compute, Security & SRE** | Amazon EKS, Firecracker MicroVMs, AWS KMS, SPIFFE/SPIRE, Docker, Terraform, OTel GenAI, ClickHouse, CloudWatch, Langfuse, Promptfoo / DeepEval |

---

## Programme Leadership & Team Topology (18 Members, 4 Workstreams)

- **Role:** Principal AI Architect owning TOGAF ADM target AWS architecture, Zachman checks, C4 views, AWS Well-Architected reviews, ADRs, and release-blocking evaluation gates across four workstreams.
- **Workstreams:** *Connectivity & Data · ML & Policy Core · Multi-Agent & Protocol Runtime · Platform & Compliance Governance* (1 Principal AI Architect, 2 Tech Leads, 3 AI/Agent, 2 ML, 2 Data, 3 Backend/Integration, 2 Platform/SRE, 1 Security/Compliance, 1 QA/Eval, 1 Engineering Manager).

---

## Repository Structure

```text
kestrel-health-agentic-rcm/
├── README.md
├── LICENSE
├── SECURITY.md
├── .gitignore
├── .gitattributes
├── docs/
│   └── Kestrel_Health_Principal_AI_Architect.pdf
└── diagrams/
    └── README.md   # Companion architecture diagrams index (8 diagrams)
```

---

## Author

**Jyotirmoy Bardhan** — Principal AI Architect
