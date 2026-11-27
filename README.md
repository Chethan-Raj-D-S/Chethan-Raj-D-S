<!-- HEADER BANNER: CENTERED & BALANCED -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,20,30&height=220&section=header&text=Chethan%20Raj%20D%20S&fontSize=42&fontAlignY=42&desc=Principal%20Solutions%20Architect%20%7C%20IIT%20Delhi%20Executive%20CTO%20Alumnus&descAlignY=62&descAlign=50" width="100%" />
</p>

<!-- DYNAMIC TYPING SVG ANIMATION (MOBILE & DESKTOP FITTED) -->
<p align="center">
  <a href="https://github.com/Chethan-Raj-D-S">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=17&duration=2800&pause=1000&color=00F5FF&center=true&vCenter=true&width=620&lines=Autonomous+Agent+Infrastructure+(FastMCP+%2B+LangGraph);pgvector+Hybrid+Search+(Sub-4ms+RRF);Stripe-Grade+Double-Entry+Ledger+(109k%2B+TPS);Incremental+CDC+Warehouse+(DuckDB+Star-Schema);Hyperledger+Fabric+Raft+Consensus+Audit" alt="Typing SVG" />
  </a>
</p>

<!-- QUICK ACTION SOCIAL & CONTACT BADGES (ENCODED & VERIFIED) -->
<p align="center">
  <a href="https://www.linkedin.com/in/chethan-raj-b511ba1b"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:chethanraj.d.s@gmail.com"><img src="https://img.shields.io/badge/Email-chethanraj.d.s%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://wa.me/917982315503"><img src="https://img.shields.io/badge/WhatsApp-%2B91_7982315503-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" /></a>
  <a href="https://github.com/Chethan-Raj-D-S?tab=repositories"><img src="https://img.shields.io/badge/Notice_Period-Immediate_0_Days-00C853?style=for-the-badge" /></a>
</p>

---

## 🏛️ Executive Architectural Summary

> **Hands-on Technical Lead & Principal Solutions Architect** bridging cutting-edge **Agentic AI Frameworks**, **High-Throughput Financial Ledgers**, and **Enterprise Data Warehouses**. Proven expertise unblocking high-velocity engineering pods, enforcing zero-trust API security, and transforming complex enterprise mandates into production-grade systems.

<div align="center">

```mermaid
flowchart LR
    A["🤖 Autonomous Agents\n(FastMCP / LangGraph)"] --> B["⚡ High-Performance Retrieval\n(pgvector HNSW + BM25 RRF)"]
    B --> C["💳 Immutable Ledgers\n(Double-Entry / 109k TPS)"]
    C --> D["📊 Analytical Warehouse\n(Watermarked CDC / DuckDB)"]
    D --> E["🛡️ Zero-Trust Governance\n(DPDP 2023 / OWASP API Top 10)"]

    style A fill:#1e1e2f,stroke:#00f5ff,stroke-width:2px,color:#fff
    style B fill:#1e1e2f,stroke:#7928ca,stroke-width:2px,color:#fff
    style C fill:#1e1e2f,stroke:#ff0080,stroke-width:2px,color:#fff
    style D fill:#1e1e2f,stroke:#00dfd8,stroke-width:2px,color:#fff
    style E fill:#1e1e2f,stroke:#ff4b4b,stroke-width:2px,color:#fff
```

</div>

---

## ⚡ Core Systems & Production Reference Architectures

<details open>
<summary><b>🤖 1. Agentic AI, FastMCP & Vector Retrieval Runtimes (Click to Expand)</b></summary>
<br>

* **[AgentMesh-MCP](https://github.com/Chethan-Raj-D-S/agentmesh-mcp)**  
  *Production-Grade Multi-Agent Runtime & Sandbox*  
  ![Tests](https://img.shields.io/badge/Tests-15%2F15%20Passed-00f5ff?style=flat-square) ![Protocol](https://img.shields.io/badge/Standard-FastMCP-blueviolet?style=flat-square)  
  Dynamic StateGraph cyclic/acyclic task execution engine with AST-filtered Python sandboxing, pgvector memory, and a 3-tier Human-in-the-Loop (HITL) safety gatekeeper.
  
* **[PgVector-HybridEngine](https://github.com/Chethan-Raj-D-S/pgvector-hybrid-engine)**  
  *Enterprise Semantic + Lexical Hybrid Search*  
  ![Latency](https://img.shields.io/badge/Query_Latency-<4ms-brightgreen?style=flat-square) ![Algorithm](https://img.shields.io/badge/Fusion-Pure_SQL_RRF-orange?style=flat-square)  
  High-scale PostgreSQL 16 retrieval fusing 384d HNSW dense vector embeddings with BM25 full-text search and Cross-Encoder neural reranking.

* **LangChain & LangGraph Conversational RAG**  
  *Context-Aware Dialogue Agent & Persistent Memory*  
  Employs `createHistoryAwareRetriever` for multi-turn query reformulation, persistent session memory via `PostgresChatMessageHistory`, and Google Gemini 2.5 embeddings.

* **JARVIS (Local-First AI OS)**  
  *Privacy-Preserving Edge Assistant*  
  Runs 100% on-device with zero cloud data egress. Features editable local vector memory, intent classification, and Kokoro/Whisper speech processing.

</details>

<details open>
<summary><b>📊 2. High-Throughput Data Infrastructure & FinTech Ledgers (Click to Expand)</b></summary>
<br>

* **[LedgerMatch-Recon](https://github.com/Chethan-Raj-D-S/ledgermatch-recon)**  
  *Double-Entry Invariant Reconciliation Engine*  
  ![Throughput](https://img.shields.io/badge/Throughput-109%2C402%20rec%2Fsec-blue?style=flat-square) ![Accuracy](https://img.shields.io/badge/Invariant-Zero--Sum-brightgreen?style=flat-square)  
  Stripe-grade immutable financial ledger enforcing `sum(debit) == sum(credit)` constraints with multi-way matching (1:1, 1:N batch, N:M FX tolerance) and SHA-256 idempotency replay protection.

* **[Airflow-WarehouseSync](https://github.com/Chethan-Raj-D-S/airflow-warehousesync)**  
  *Watermarked Incremental CDC & Columnar Star Schema*  
  ![Rollup Speedup](https://img.shields.io/badge/Speedup-20.2x%20Faster-orange?style=flat-square) ![Locking](https://img.shields.io/badge/OLTP_Contention-0%20Locks-brightgreen?style=flat-square)  
  Dual-cursor non-blocking CDC extraction into a DuckDB Star-Schema with SCD Type 2 dimension versioning and 4-phase zero-downtime expand/contract schema evolution.

* **MicroDev-Tracker (Enterprise Expense RBAC)**  
  *Multi-Tenant Capital & Disbursement Platform*  
  Full-stack Next.js 14 and Prisma ORM expense engine featuring 3-tier Role-Based Access Control (Customer, Constructor, Admin) and real-time budget burn tracking.

* **Job Intelligence Aggregator**  
  *Multi-Source Stream Ingestion Platform*  
  Automated ingestion engine orchestrating 6 upstream channels (JobSpy, Algolia API, Lever, Greenhouse, RSS) with rule-based firewall filtering.

* **Proofline Python SDK**  
  *Enterprise Typed Client Library*  
  Published distribution with dual synchronous (`ProoflineClient`) and asynchronous (`AsyncProoflineClient`) HTTP transports, exponential backoff retries, and OpenAPI strict typing.

</details>

<details open>
<summary><b>🛡️ 3. Security, Regulatory Governance & Distributed Consensus (Click to Expand)</b></summary>
<br>

* **[SecGuard-DPDP](https://github.com/Chethan-Raj-D-S/secguard-dpdp)**  
  *OWASP API Security Auditor & Statutory Privacy Vault*  
  ![Scan Speed](https://img.shields.io/badge/Scan_Speed-256_Routes_in_0.94ms-00f5ff?style=flat-square) ![Compliance](https://img.shields.io/badge/Regulatory-DPDP_2023_%2B_GDPR-blueviolet?style=flat-square)  
  Automated API security scanner for BOLA/IDOR, broken auth, and leaky models, paired with high-speed PII redaction (32k+ rec/sec) and cryptographic pseudonymization vaults.

* **Fabric-ConsensusLedger (Private Reference Architecture)**  
  *Permissioned Consortium Blockchain & Immutability Auditor*  
  Multi-organization MSP channels on Hyperledger Fabric with Raft consensus packaging, CouchDB state queries, and zero-trust block-by-block cryptographic hash link verification.

</details>

---

## 🧰 Technical Arsenal & Infrastructure Stack

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache_Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Hyperledger_Fabric-2F3134?style=for-the-badge&logo=hyperledger&logoColor=white" />
</p>

---

## 📈 Activity & Metrics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Chethan-Raj-D-S&show_icons=true&theme=radical&hide_border=true&bg_color=0D1117" width="48%" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Chethan-Raj-D-S&theme=radical&hide_border=true&background=0D1117" width="48%" />
</p>

<!-- FOOTER WAVE -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,20,30&height=100&section=footer" width="100%" />
</p>
