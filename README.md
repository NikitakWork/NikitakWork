**English** | [Русский](./README.ru.md) | [日本語](./README.ja.md)

# Nikita — AI Systems & Rapid Prototyping Engineer

Building **local/distributed LLM infrastructure**, **private RAG pipelines**, and **offline-ready desktop/web AI tools** under strict hardware and privacy constraints.

**Available for direct contracts, rapid PoCs (3–14 days), and architecture audits · Remote worldwide**  
📩 **Contact:** [dobaboda85@gmail.com](mailto:dobaboda85@gmail.com)

---

### What I Deliver (3–14 Day Turnaround)

- **Local & Distributed LLM Deployment:** Run capable models on existing or constrained hardware instead of burning budget on cloud APIs.
- **Private Hybrid RAG & AI Pipelines:** Document search with pre-retrieval RBAC, grounded citations, abstention guards, and local models.
- **Rapid AI Prototypes & Codebase Audits:** End-to-end desktop/web MVPs (FastAPI + React/TS + Tauri 2) and stabilizing broken AI-generated prototypes.

---

### Featured Commercial Case Study (Applied R&D · NDA)

**Distributed DeepSeek Inference Cluster & Local AI Orchestration**  
`llama.cpp` · `NVIDIA GPUs` · `1 Gbps Ethernet` · `Qwen (~9B)` · `Hermes Desktop`

- **Challenge:** Run a large DeepSeek model locally across existing office PCs without purchasing enterprise GPUs, while automating workload coordination across uneven machines.
- **Constraints:** ~20 heterogeneous office PCs (~320 GB RAM, ~160 GB VRAM aggregate) + 1 central control node (32 GB RAM, 16 GB VRAM) connected over standard 1 Gbps Ethernet.
- **Approach:** Built a `llama.cpp` multi-node prototype comparing pipeline parallelism, tensor parallelism, and MoE layouts. Rejected tensor parallelism due to 1 Gbps sync stalls; selected **pipeline parallelism (~10 logical stages)** with **local worker KV-cache**. Expanded a local Qwen model (~4B → ~9B, ~9h training + ~5h sandbox validation, ~512K configured context) inside Hermes Desktop on the control node for node-availability checks and task planning.
- **Observed Prototype Results:** Working multi-node prototype with zero enterprise GPU spend; observed ~30 tok/s on the larger distributed multi-expert configuration (and ~110–120 tok/s on a separate smaller single-GPU run).
- **Full Technical Breakdown:** [Read full NDA Case Study (EN)](./case-studies/deepseek-distributed-inference-en.md) · [RU](./case-studies/deepseek-distributed-inference-ru.md) · [JA](./case-studies/deepseek-distributed-inference-ja.md)

---

### Working Engineering Systems (Live Demos)

| Project | Domain | Stack | What It Does |
| :--- | :--- | :--- | :--- |
| **[kobo-visual-inspection](https://github.com/NikitakWork/kobo-visual-inspection)** | Industrial CV | PatchCore · ONNX Runtime · FastAPI · Tauri 2 | Local visual anomaly detection returning OK/NG verdicts, anomaly scores, and defect heatmaps. |
| **[genba-local-rag](https://github.com/NikitakWork/genba-local-rag)** | Private RAG | BM25 · FAISS · Ollama · FastAPI · Tauri 2 | Local-first hybrid RAG with pre-retrieval RBAC, source citations, and abstention guard. |
| **[orchestra-llm-router](https://github.com/NikitakWork/orchestra-llm-router)** | LLM Infra | FastAPI · Ollama · React · Chart.js · Tauri 2 | Deterministic LLM router with cost/latency policies, circuit breakers, Ollama failover, and live telemetry. |
| **[hoshu-ops-console](https://github.com/NikitakWork/hoshu-ops-console)** | Industrial Ops | FastAPI · SQLite FTS5 · React · Tauri 2 | Offline-ready deterministic incident & maintenance console with prompt-injection filtering and audit logs. |

---

### Core Stack

`Python` · `FastAPI` · `TypeScript` · `React` · `Rust (Tauri 2)` · `llama.cpp` · `Ollama` · `PyTorch / ONNX Runtime` · `FAISS` · `SQLite FTS5` · `Linux`

---

### Let's Work Together

Need a working AI prototype, a private local LLM/RAG setup, or a fast audit of a broken codebase?  
Email **[dobaboda85@gmail.com](mailto:dobaboda85@gmail.com)** with a short description of your problem and constraints — I reply with a concrete technical breakdown and turnaround estimate.
