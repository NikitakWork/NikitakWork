[← Back to Profile](../README.md) · **English** | [Русский](./deepseek-distributed-inference-ru.md) | [日本語](./deepseek-distributed-inference-ja.md)

# Distributed DeepSeek Inference Cluster & Local AI Orchestration

**Applied R&D Prototype under NDA · Technical Case Study**  
**Domain:** LLM Systems Engineering & AI Infrastructure | **Stack:** `llama.cpp`, NVIDIA GPUs, 1 Gbps Ethernet, Qwen, Hermes Desktop

> **Note for LinkedIn visitors:** The architecture diagram in my LinkedIn post was a simplified illustrative visual (and included a model label typo). Below are the actual NDA-safe specifications and trade-offs from the original R&D prototype.

---

## Executive Summary (Portfolio Brief)

- **Challenge:** Run a large DeepSeek model locally across existing office PCs without purchasing enterprise GPUs, while automating workload coordination across uneven machines.
- **Hardware & Constraints:** ~20 heterogeneous office PCs with mixed NVIDIA GPUs (~320 GB RAM, ~160 GB VRAM aggregate) plus 1 central control node (32 GB RAM, 16 GB VRAM) connected over standard 1 Gbps Ethernet.
- **Engineering Approach:** Assembled a distributed inference prototype on `llama.cpp`, storing model weights on the central node and distributing them over LAN. Evaluated pipeline parallelism, tensor parallelism, and MoE multi-expert configurations. Tensor parallelism showed instability and marginal gains over 1 Gbps Ethernet; pipeline parallelism with local worker KV-cache proved the most viable strategy. On the control node, adapted and trained a local Qwen-based orchestration model (~9h training, ~5h sandbox testing) on cluster documentation and operating logic, integrating it with Hermes Desktop to check node availability and generate execution plans.
- **Outcome:** Working multi-node prototype with zero enterprise GPU spend. Observed ~14–30 tok/s on the larger distributed multi-expert configuration (higher on lighter runs, dropping to the low teens as context stretched up to ~250K over 1 Gbps LAN) and ~110–120 tok/s on a separate smaller single-GPU DeepSeek run.

---

## 1. Project Scope & NDA Boundaries

The objective was to design and validate a distributed local inference environment capable of running a large DeepSeek model across ~20 existing office computers rather than a single high-VRAM server, paired with a locally hosted AI orchestration layer for cluster-state checks and task planning.

**Confidentiality boundary:** Proprietary source code, exact DeepSeek variant and quantization, internal network topology, specific GPU SKU breakdown, and training datasets are omitted under NDA. All throughput figures represent observed prototype measurements rather than standardized production benchmarks.

---

## 2. Hardware & Network Environment

| Component | Reported Specification | System Role |
| :--- | :--- | :--- |
| **Worker Pool** | ~20 office PCs with heterogeneous NVIDIA GPUs | Distributed compute and local state storage |
| **Aggregate Cluster Resources** | ~320 GB system RAM / ~160 GB GPU VRAM | Combined distributed memory pool (not unified memory) |
| **Central Control Node (MotherPC)** | 32 GB system RAM / 16 GB NVIDIA VRAM | Model storage, request entry, local orchestration |
| **Interconnect** | Standard 1 Gbps Ethernet LAN | Weight distribution and inter-node data exchange |

Two hardware constraints shaped every architectural decision: mixed GPU compute and VRAM capacities prevented uniform workload splits, and standard 1 Gbps Ethernet (~125 MB/s theoretical raw ceiling before protocol overhead) heavily penalized communication-intensive execution patterns.

---

## 3. Logical Architecture & Execution Workflow

The prototype separated high-level coordination from distributed computation into two cooperating layers:

```text
User Request
     |
     v
+----------------------------------------+
| Central Control Node (MotherPC)        |
| - Adapted Qwen Orchestrator (~9B)      |
| - Integrated into Hermes Desktop       |
| - Node availability & task planning    |
+----------------------------------------+
     | (High-level execution plan)
     v
+----------------------------------------+
| Server-Side Execution Mechanism        |
| - Translates plan to node workloads    |
+----------------------------------------+
     | (1 Gbps Ethernet LAN)
     v
+----------+      +----------+      +----------+
| Worker 1 |<---->| Worker 2 |<---->| Worker N |
| NVIDIA   |      | NVIDIA   |      | NVIDIA   |
| Local KV |      | Local KV |      | Local KV |
+----------+      +----------+      +----------+
     | (Intermediate outputs / state)
     v
+----------------------------------------+
| Central Collection & Output Handling   |
+----------------------------------------+
```

1. **Request intake & cluster check:** Requests enter MotherPC, where the local orchestrator verifies which worker nodes are available.
2. **Task planning:** Using cluster operating logic and technical documentation, the orchestration model prepares task distribution instructions.
3. **Workload execution:** A separate server-side execution mechanism dispatches workloads to worker nodes; the LLM did not perform low-level GPU scheduling directly.
4. **Distributed compute:** Model weights stored on MotherPC were distributed over LAN. Worker nodes ran `llama.cpp`-based inference and exchanged intermediate data directly across the network rather than routing all traffic through the central node.
5. **Result assembly:** Intermediate outputs were returned to MotherPC for final handling.

---

## 4. Model Partitioning & Parallelism Experiments

Multiple distribution strategies were evaluated on `llama.cpp` across the heterogeneous cluster:

- **Pipeline Parallelism (Selected):** Partitioning sequential stages across the ~20-node cluster (organized around ~10 logical stages or layer groups, with paired machines working in parallel on distinct subtasks within the same logical unit) delivered the most stable results. Sequential stage transfers drastically reduced synchronization frequency compared to tensor splitting.
- **Tensor Parallelism (Rejected):** Splitting intra-layer operations delivered marginal speedups and operational instability. Frequent synchronization across 1 Gbps Ethernet combined with uneven GPU speeds caused faster devices to stall waiting on slower cards and network latency.
- **MoE Multi-Expert Experiments:** Evaluated varying expert configurations, observing substantial throughput sensitivity depending on model configuration and active expert layout.

---

## 5. KV-Cache & Intermediate-State Management

- **Local-first storage:** KV-cache data remained locally on worker nodes near the stages owning those layers, avoiding continuous centralization on MotherPC.
- **Targeted transfers:** Cache and state exchanges occurred between paired worker nodes and during extended reasoning workflows when execution required state handoff.
- **Engineering takeaway:** Moving a full KV-cache across 1 Gbps Ethernet creates heavy bandwidth pressure at long contexts. Keeping cache close to layer ownership and strictly separating activation transfers from KV-cache movement is the primary optimization lever for production derivatives.

---

## 6. Local AI Orchestration Layer (Qwen + Hermes Desktop)

- **Architecture expansion:** Started from a pretrained ~4B Qwen model and expanded the architecture to ~9B parameters by adding layers and parameters and updating configuration, avoiding training from scratch.
- **Training & validation:** Focused ~9h fine-tuning strictly on cluster documentation, operational logic, and structured planning tasks (narrow domain adaptation rather than general pretraining), followed by ~5h of sandbox validation.
- **Long-context integration:** Configured and tested with ~512K context capacity inside Hermes Desktop to process extensive technical documentation and multi-step task histories on the 16 GB VRAM / 32 GB RAM control node (configured operational capacity, not a claim of lossless recall across all 512K tokens).

---

## 7. Observed Throughput

| Test Configuration | Observed Throughput | Scope Note |
| :--- | :--- | :--- |
| **Larger distributed multi-expert DeepSeek** | ~14–30 tok/s | Multi-node prototype observation over 1 Gbps Ethernet (varies heavily with context length up to ~250K and active expert load) |
| **Smaller single-GPU DeepSeek** | ~110–120 tok/s | Separate test fitting entirely within one GPU's VRAM |

*Methodological note: These two observations came from different model sizes and configurations and are not presented as a normalized apples-to-apples parallelism benchmark.*

---

## 8. Prototype Limitations & Path to Production

This system was validated as an applied R&D prototype, not a fault-tolerant production platform. Because sequential stages across office PCs lack built-in redundancy, a single worker reboot interrupts active inference. Productionizing this design requires automated node health checks, dynamic stage rebalancing and failover, standardized telemetry (TTFT, TPOT, per-stage latency, network saturation), and upgraded interconnects where budget allows.

**Follow-up:** These exact reliability gaps directly motivated [ORCHESTRA](https://github.com/NikitakWork/orchestra-llm-router) — an open-source routing and failover layer built afterward to handle health checks, telemetry, and local Ollama fallback.

---

**Confidentiality Notice:** Developed as an applied R&D prototype under a non-disclosure agreement. Original source code, proprietary configurations, training data, and client-identifying details are excluded.
