# Semih Işık

**AI Software Engineer & Full-Stack Systems Builder**  
Istanbul, Türkiye · [`semih.isk@outlook.com.tr`](mailto:semih.isk@outlook.com.tr) · [LinkedIn](https://www.linkedin.com/in/semihisik/)

I design and ship end-to-end production systems—taking early-stage R&D initiatives from zero to commercial SaaS across distributed backends, real-time multimodal voice/video agents, enterprise LLM & Decisions API infrastructure, and cloud/edge runtimes.

---

### Core Engineering Capabilities (By System Layer)

* **Backend, Concurrency & Distributed Systems:** **Python** (`FastAPI`, `Asyncio`, `SQLAlchemy 2.0`, `Pydantic`), **Rust** (`tokio`, `axum`, `wasm32` dual-target workspaces, `ArcSwap` hot-reload), **TypeScript / Node.js / V8 Edge**, **C# / .NET**, high-throughput asynchronous pipelines (`Celery`, `ARQ`, `Redis`), `PostgreSQL`, `SQLite / D1`.
* **Applied AI, Gateways & Agentic Systems:** Multi-provider **LLM Gateways** (fallback routing, virtual API keys, token/budget quotas, MCP/tool standardization), **Single-Pass Decisions APIs & Policy Gates** (`Cloudflare Clef-2`, `Gemini Decisions`, `OpenAI Decisions`, 3-zone selective routing, fail-closed BYOK safety), Bounded Native ReAct orchestration, Hybrid RAG (`LlamaIndex`, `Qdrant`, `Cloudflare Vectorize`), Long-Term Memory (`Mem0`), Constrained Decoding (`Instructor`, `Outlines`, strict JSON Schema), and **Agentic Context Engineering** (progressive-disclosure `AGENTS.md` budgets, on-demand skills, mechanically enforced coding harnesses).
* **Real-Time Multimodal, Voice & Telephony:** `LiveKit` (`WebRTC`), real-time streaming video avatars, Telephony / SIP voice agents, `ElevenLabs` TTS, and automated live meeting bots (Google Meet / Zoom transcription & structured evaluation).
* **LLMOps, Evaluation & FinOps:** 3-layer generative evaluation pyramids (`DeepEval` LLM-as-a-Judge, G-Eval rubrics, Faithfulness benchmarks), **statistical calibration & classification evals** (`PR-AUC`, `TPR@1%FPR`, 15-bin `ECE`, Brier/NLL, split-disciplined holdout gates), `Langfuse v4` OpenTelemetry tracing & experiments, unit-economics modeling, and production error monitoring (`Sentry`).
* **Frontend, Desktop & Cloud Infrastructure:** `Vue 3`, `React`, `Preact` (Shadow DOM micro-frontends), `Tailwind CSS`, multi-window desktop IPC (`Overwolf`), **AWS** (`ECS`, `EC2`, `Lambda`, `S3`, `ECR`), **Cloudflare Edge** (`Workers`, `Workers AI`, `AI Gateway`, `Durable Objects`, `D1`, `R2`, `Zero Trust`), `Docker`, and CI/CD pipelines.

---

### Selected Public Systems & Architecture Case Studies

> Most of my commercial work—including real-time WebRTC/SIP voice platforms, high-throughput Python/FastAPI & Celery/ARQ pipelines, commercial Rust LLM gateways, and AWS workloads—resides in private enterprise repositories. The repositories below are **selected public architecture case studies and live Rust/Edge AI systems**:

| Repository | Runtime & Architectural Focus |
| :--- | :--- |
| **[`cewjh/decision-guardrail`](https://github.com/cewjh/decision-guardrail)** · [Live](https://decision-guardrail.cewjh-i.workers.dev) | **Rust / Wasm AI Policy Gate & Calibration Engine:** Dual-target Rust workspace (`wasm32`-clean core + standalone `tokio`/`axum` Docker sidecar + Cloudflare Workers Free edge runtime on `@cf/cloudflare/clef-2`), 8 declarative policies (`6` default + `2` opt-in), 3-zone selective routing (`ALLOW`/`ESCALATE`/`BLOCK`), fail-closed BYOK memory hygiene (`Zeroizing`), `Langfuse v4` OTLP + Scores, pure-Rust calibration CLI (`Macro PR-AUC 0.867`, `ROC-AUC 0.961`, `ECE-15 0.093`, `8 ms` Wasm cold start), and Playwright E2E CI. |
| **[`cewjh/overbid`](https://github.com/cewjh/overbid)** · [Live](https://overbid.cewjh-i.workers.dev) | **Stateful Edge & Streaming AI System:** Full-stack real-time multiplayer app on Cloudflare Durable Objects (`PartyServer` + WebSocket Hibernation, SQLite single-alarm scheduler), pure-TS shared domain core, bias-mitigated 3-tier streaming LLM Judge (AI Gateway, zero-dep Langfuse OTLP, `DeepEval`), and a progressive-disclosure AI agent context harness (`AGENTS.md`, on-demand skills, mechanical guardrails). |
| **[`cewjh/commerce-copilot-architecture`](https://github.com/cewjh/commerce-copilot-architecture)** | **Cloud / Edge Multi-Tenant SaaS:** C4 architecture, 10 ADRs, 3-layer AI eval pyramid, Zero Trust FinOps control plane, Web Crypto merchant portal, and zero-dependency testable reference modules (`references/`) — covering both the horizontal e-commerce platform and its domain-calibrated **AquaBot** vertical. |
