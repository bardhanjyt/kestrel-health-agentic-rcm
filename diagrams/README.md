# Kestrel Health — Companion Architecture Diagrams
## Principal AI Architecture Case Study
### Detailed Diagram Explanations

These diagrams accompany the Kestrel Health monograph and follow the dense, color-coded, icon-rich enterprise architecture standard. Each includes a bottom LEGEND row. All metrics and mechanisms are drawn exclusively from confirmed outcomes in the monograph (Feb 2024 – Sep 2024, 18-member programme, 420,000+ transactions).

---

## 01. Enterprise System Context & 5-Tier Platform Topology (C4 Level 1–2)
**Maps to Chapters 2 & 5**

Establishes the system boundary and internal platform shape of Kestrel Health as a multi-agent workflow and governed execution platform on AWS.

**External Systems**:
- 6+ external EHR / PM / clearinghouse systems of record
- 12+ asymmetric partner payer portals

**5 Tiers**:
- T1 Ingestion & Sandboxing: multi-protocol connectors, Firecracker MicroVM portal runners, AWS Textract / Docling
- T2 Experience & API: Quick Review interactive workbench, FastAPI, SPIFFE/SPIRE mTLS
- T3 Orchestration: Temporal durable outer loop, bounded LangGraph StateGraph subgraphs (≤6 tool calls), signed A2A
- T4 Intelligence: Amazon Bedrock (PrivateLink), vLLM/SGLang Tier-S escape hatch, LightGBM/XGBoost, XGrammar/Outlines
- T5 Data & Retrieval: Amazon RDS PostgreSQL 16+ (RLS + CMKs), Amazon MSK, Qdrant / OpenSearch, S3 Object Lock WORM

**Cross-cutting Planes**: Security/Governance and Observability/FinOps.

**Legend** distinguishes primary transaction flow, portal interaction, and governance attestation. Confirmed scale: 420,000+ high-value transactions (~$185M annualized value).

---

## 02. AWS Cloud AI & Network Isolation Architecture
**Maps to Chapters 5.2 & 10**

Details the zero-trust network and compute isolation topology.

**Components**:
- Multi-AZ VPC with Amazon EKS workloads enforcing SPIFFE/SPIRE mTLS and RFC 8693 OAuth scoped JWTs
- AWS PrivateLink endpoints into Amazon Bedrock (zero public internet traversal)
- Isolated Firecracker MicroVM runner pools for hostile/asymmetric partner portal automation
- Per-tenant AWS KMS CMKs
- Amazon RDS PostgreSQL 16+ with RLS
- Amazon S3 Object Lock (WORM) hash-chained audit logs (HIPAA 45 CFR §164.312)

**Legend** maps VPC boundaries, PrivateLink, MicroVM isolation, and encryption controls.

---

## 03. Temporal + Bounded LangGraph Dual-Runtime Control Flow
**Maps to Chapters 6 & 6.1**

Traces a governed appeal packet end-to-end across the dual-runtime orchestration.

**Sequence**:
1. Denied transaction ingests via Amazon MSK
2. LightGBM/XGBoost computes 1–100 Kestrel Score for prioritization
3. Temporal starts crash-resilient outer workflow and invokes bounded LangGraph StateGraph specialist subgraphs (≤6 tool calls) reading via five SHA-256-pinned read-only MCP servers
4. Model emits CFG grammar-constrained JSON; deterministic byte-offset/SHA-256 citation verifier (99.6% grounding)
5. Stage-1 OPA/Rego (~250 ms gate) enforces payer rules
6. Tier-0/1/2 human sign-off via Temporal signals → governed submission

**Legend** distinguishes Temporal durable outer loop, bounded LangGraph activities, MCP contracts, and policy gate.

---

## 04. Monotonic workflow_epoch Concurrency Fencing & Ack Reconciliation State Machine
**Maps to Chapters 7 & 11**

Illustrates the remediation that eliminated platform-induced duplicate submissions.

**States**:
- PENDING → DISPATCHED → ACK_WAIT → ACCEPTED / REJECTED
- Monotonic workflow_epoch token rejects stale Temporal worker commits at the fenced outbox
- Asynchronous acknowledgement reconciliation verifies prior submission status before any retry
- Idempotent clearinghouse/portal dispatch

**Confirmed outcome**: Duplicate submissions reduced 97% (3.4% → <0.1%) with zero policy breaches.

**Legend** color-codes states, epoch fence, and reconciliation path.

---

## 05. Bitemporal Hybrid RAG & Deterministic Citation Grounding Pipeline
**Maps to Chapters 7 & 8**

Guarantees immediate policy currency and auditable grounding.

**Pipeline**:
- AWS Textract / Docling structured document extraction
- Bitemporal payer-policy indexing (effective_date vs. ingested_at) in sharded Qdrant / Amazon OpenSearch + PostgreSQL 16+ RLS
- Structured decoding via XGrammar / Outlines (CFG grammar-constrained JSON)
- Deterministic byte-offset / SHA-256 span verifier achieving 99.6% verified citation grounding

**Legend** maps ingestion, bitemporal index, and verification stages.

---

## 06. MLOps, LLMOps & Adversarial Evaluation Gate Pipeline
**Maps to Chapter 8**

Code-enforced evaluation discipline.

**Components**:
- Tenant-calibrated LightGBM / XGBoost propensity & survival models (1–100 Kestrel Score) with monotonic timely-filing decay validation
- SME-adjudicated golden set (n ≥ 1,000, κ ≥ 0.85 inter-annotator agreement)
- Promptfoo / DeepEval offline adversarial & counterfactual replay CI gates
- Deterministic span verification (99.6%)

**Legend** distinguishes model training, golden-set calibration, and release gates.

---

## 07. EV-Gated Inference Routing & FinOps Waterfall
**Maps to Chapter 9**

Workload isolation and expected-value routing that drove unit-cost reduction.

**Levers**:
- Expected-Value (EV) gated Amazon Bedrock routing using Kestrel Score (skips frontier LLMs on low-EV claims)
- Prompt-prefix KV-caching
- vLLM / SGLang Tier-S self-hosted escape hatch for high-volume narrow tasks
- Interactive Quick Review pools strictly isolated from overnight batch sweeps

**Confirmed outcome**: Inference unit cost reduced 46% ($0.68 → $0.37/packet).

**Legend** maps EV gating, caching, and escape-hatch paths.

---

## 08. Two-Stage Write-Authority & OWASP LLM Defense-in-Depth Boundary
**Maps to Chapter 10**

Prevents unauthorized submissions and prompt-injection blast radius.

**Defense Layers**:
1. Firecracker MicroVM hardware-virtualized isolation for untrusted portal runners
2. Zero-write MCP + SHA-256 pinning (five build-time pinned servers; zero external write keys on LangGraph)
3. CFG grammar-constrained JSON (XGrammar/Outlines)
4. Stage-1 OPA/Rego gate (~250 ms, calibrated on n ≥ 1,000 golden set)
5. SPIFFE/SPIRE mTLS, RFC 8693 OAuth, PostgreSQL RLS & per-tenant KMS CMKs
6. S3 Object Lock WORM hash-chained audit logs

**Legend** maps each layer to the attack vector it neutralizes.

---

*All diagrams are grounded exclusively in confirmed outcomes and architectural decisions from the Kestrel Health monograph.*
