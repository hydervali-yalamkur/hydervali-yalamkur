<div align="center">

<a href="https://hydervali-yalamkur.vercel.app">
  <img src="./banner.svg" width="100%" alt="Hydervali Yalamkur — Full-Stack, Cloud & AI/ML Software Engineer" />
</a>

<br />

<p>
  <a href="https://hydervali-yalamkur.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-hyderbuilds.tech-1D4ED8?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio hyderbuilds.tech" />
  </a>
  <a href="https://www.linkedin.com/in/hydervaliyalamkur/">
    <img src="https://img.shields.io/badge/LinkedIn-hydervaliyalamkur-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:hydervali05@gmail.com">
    <img src="https://img.shields.io/badge/Email-hydervali05%40gmail.com-0F172A?style=flat-square&logo=gmail&logoColor=38BDF8" alt="Email" />
  </a>
</p>

<sub>M.S. CS @ Georgia State University (<b>4.20 / 4.30 GPA</b>) · Atlanta, GA · <b>Open to Relocate Anywhere in the USA</b></sub>

</div>

---

### 💡 Engineering Focus

I build **low-latency systems, cloud-native platforms, and production AI infrastructure**—bridging systems programming (`Rust`, `C++`, `Python`) with full-stack product delivery (`TypeScript`, `React/Next.js`, `FastAPI`, `AWS/K8s`).

- 🏢 **Experience:** Engineering roles across **AWS**, **EchoStar (DISH)**, **SES**, **Deloitte India (US Offices)**, **KPMG**, **Myelin Foundry**, and **Georgia State University**.
- 🎯 **Full-Time Roles:** Targeting **Software Engineer (Full-Stack / Backend / Cloud / AI-ML / FDE)** across the US.
- 🌐 **Interactive Portfolio & Ask Hyder AI:** **[hyderbuilds.tech ↗](https://hydervali-yalamkur.vercel.app)**

---

### 🚀 Selected Systems — Click to Inspect Code

- 🦀 **[`chronobox`](https://github.com/hydervali-yalamkur/chronobox)** — 5-crate **Rust (Ed. 2024)** workspace for parallel AI coding agents using APFS `clonefile(2)` CoW branching, BLAKE3 Snapshot DAGs (`O(1)` rollback), Wasmtime v51 WASI fuel-capped sandboxing, and JSON-RPC 2.0 MCP. **Benchmark:** forks 5 isolated branches (1k files) in **41.49 ms** (~11x faster than `git worktree`).  
  ↳ [Architecture Docs](https://github.com/hydervali-yalamkur/chronobox/blob/main/docs/architecture.md) · [IEEE Paper](https://github.com/hydervali-yalamkur/chronobox/blob/main/paper/ChronoBox_IEEE_Paper.pdf)

- ⚡ **Production AI Infrastructure Suite** — End-to-end systems shipped with design docs, evals, demo GIFs, and IEEE papers:
  - **[`relayllm-gateway`](https://github.com/hydervali-yalamkur/relayllm-gateway)** — FastAPI multi-provider LLM proxy with atomic Redis token-bucket rate limits, per-team USD budgets, circuit-breaker failover, and Prometheus/Grafana.
  - **[`hybridrag-engine`](https://github.com/hydervali-yalamkur/hybridrag-engine)** — Dense (`pgvector`/`Qdrant`) + Okapi `BM25` + Reciprocal Rank Fusion + Cross-Encoder reranking with grounded citations and `Ragas` evals.
  - **[`agentmesh-workflows`](https://github.com/hydervali-yalamkur/agentmesh-workflows)** — Durable LangGraph-style multi-agent orchestrator with PostgreSQL checkpoints, Celery/Redis queues, Chroma memory, and HITL approval gates.

- 🧠 **Browser-Local Edge AI** — **[`neurokin`](https://github.com/hydervali-yalamkur/neurokin)** (React/TS + MediaPipe `HolisticLandmarker` in a GPU Web Worker: **30 fps**, **27 ms** latency, One-Euro filter, 4–12 Hz FFT) & **[`vagalis`](https://github.com/hydervali-yalamkur/vagalis)** (**224.5 KB** INT8 ONNX model in WASM SIMD with zero raw biometric egress).

- 🛡️ **Autonomous Verification & Governance** — **[`Reasoning-System`](https://github.com/hydervali-yalamkur/Reasoning-System)** (`★ 1 · ⑂ 2` · Tree-sitter AST + Neo4j + MCP + Claude API) & **[`verifabric`](https://github.com/hydervali-yalamkur/verifabric)** (Batfish formally verified digital twin: **2.77s** recovery, **0%** loops, [IEEE Paper](https://github.com/hydervali-yalamkur/verifabric/blob/main/VeriFabric_IEEE_Paper.pdf)).

---

### 🧩 Upstream Open Source PRs

- **[`anthropics/anthropic-sdk-python#2174`](https://github.com/anthropics/anthropic-sdk-python/pull/2174)** *(Issue `#2154`)* — Optional `tool_dispatch_hook` exposing `tool_use.caller` & `container.id` (`+762 / -41`).
- **[`open-telemetry/opentelemetry-python#6108`](https://github.com/open-telemetry/opentelemetry-python/pull/6108)** *(Issue `#5890`)* — `MetricReader` self-observability, `error.type` emission & counter fix (`424` pytest passing, `ruff` & `pyright` clean).
- **[`open-telemetry/opentelemetry-python-contrib#5520`](https://github.com/open-telemetry/opentelemetry-python-contrib/pull/5520)** *(Issue `#5510`)* — Standalone `create_aiohttp_middleware()` initialization + 4 integration tests.

---

### 🛠️ Core Tech Stack

<div align="center">
  <a href="https://hydervali-yalamkur.vercel.app">
    <img src="https://skillicons.dev/icons?i=python,ts,rust,cpp,java,go,react,nextjs,tailwind,fastapi,django,nodejs,postgres,redis,docker,kubernetes,terraform,aws,gcp,pytorch,threejs,swift,linux,githubactions&perline=12" alt="Tech Stack" />
  </a>
</div>

<br />

- ⚙️ **Systems & Backend:** `Python` · `Rust (Ed. 2024)` · `C++17/20` · `TypeScript` · `Java` · `Go` · `FastAPI` · `Django` · `PostgreSQL` · `Redis` · `Wasmtime/WASI` · `gRPC`
- 🎨 **Frontend & Edge:** `React 19` · `Next.js` · `Tailwind CSS` · `Three.js / WebGL` · `WebGPU` · `GPU Web Workers` · `Swift / iOS` · `Flutter`
- ☁️ **Cloud & Observability:** `AWS` · `GCP` · `Kubernetes` · `Docker` · `Terraform` · `GitOps (ArgoCD)` · `OpenTelemetry` · `Prometheus/Grafana` · `Kafka` · `eBPF`
- 🤖 **AI / ML & GPU:** `PyTorch` · `CUDA / GPU Compute` · `Hybrid RAG (BM25 + RRF)` · `LangGraph & MCP` · `pgvector / Qdrant` · `Ragas` · `ONNX / INT8` · `TensorRT`

---

<div align="center">
  <a href="https://hydervali-yalamkur.vercel.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-view.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./profile-3d-contrib/profile-season.svg" />
      <img alt="3D Isometric Contribution Skyline" src="./profile-3d-contrib/profile-night-view.svg" width="100%" />
    </picture>
  </a>
</div>
