# André Yvan Kanmegne Tabouguie

**Platform & full-stack engineer** — I design, build and *operate* complete systems end-to-end:
**Kubernetes platform (GitOps) → backend services (Java · Go · Python) → AI → frontend.**

🇫🇷 Français · 🇬🇧 English · 🇩🇪 Deutsch   ·   ✉️ kanmegnea@gmail.com   ·   📍 France · remote (EU)

---

## 🎯 What I'm looking for

Engineering roles where I own a system end-to-end. Four tracks I can step into, each backed by work you can read:

| Track | What I bring | Proof |
|---|---|---|
| **Platform / DevOps / SRE** | GitOps delivery, progressive rollout, supply-chain security, observability, disaster recovery | [minicloud-gitops](https://github.com/KanmegneTabouguie/minicloud-gitops) · [minicloud-backstage](https://github.com/KanmegneTabouguie/minicloud-backstage) |
| **Backend & software architecture** (Java · Spring) | Modular monolith, DDD, event-driven, strangler migration of a legacy SOAP core | [ktayl-core](https://github.com/KanmegneTabouguie/ktayl-core) · [ktayl-claims](https://github.com/KanmegneTabouguie/ktayl-claims) |
| **AI / LLMOps** | Agentic + RAG product with human-in-the-loop, multi-provider gateway, tracing & cost governance | [Retrieva](https://github.com/retrieva-app/retrieva) · [minicloud-litellm-custom](https://github.com/KanmegneTabouguie/minicloud-litellm-custom) |
| **Full-stack** (TypeScript · Next.js / Angular) | Typed APIs + modern SPA, auth, accessibility | [Retrieva](https://github.com/retrieva-app/retrieva) · [ktayl-claims](https://github.com/KanmegneTabouguie/ktayl-claims) · [ktayl-underwriting](https://github.com/KanmegneTabouguie/ktayl-underwriting) |

## What I do

For about a year I built and operated **ktayl-solution**, a *synthetic enterprise insurer* used as an
engineering laboratory: a **6-node Kubernetes platform** with full **GitOps** delivery, real business
applications (Java · Go · Python), an AI platform, security hardening and a rehearsed disaster-recovery
drill. It is a lab — synthetic data, no real customers — so the value is the **engineering proof**: the
architecture, the delivery pipeline, the reliability and the DR I can show and defend, not a tool count.

Out of it grew **Retrieva**, a real **DORA third-party-ICT compliance product** (AI-native, human-in-the-loop)
— also the flagship I defend for the **RNCP39583** certification.

## 🚩 Flagship projects

| Project | What it is | Stack |
|---|---|---|
| [**minicloud-gitops**](https://github.com/KanmegneTabouguie/minicloud-gitops) | Production-grade **GitOps platform** — ArgoCD app-of-apps + **Kargo** progressive delivery + supply-chain security (cosign/SBOM/Trivy) + Vault/ESO + a rehearsed **DR** drill | Kubernetes · Helm · ArgoCD · Kargo · Cilium · Vault |
| [**Retrieva**](https://github.com/retrieva-app/retrieva) | **AI-native DORA compliance** product — third-party-ICT risk with human-in-the-loop; agentic assessment + RAG ([backend](https://github.com/retrieva-app/retrieva-backend) · [assessment crew](https://github.com/retrieva-app/retrieva-assessment-crew)) | Next.js · Express/TS · Postgres · Qdrant · LLM / RAG · CrewAI |
| [**ktayl-core**](https://github.com/KanmegneTabouguie/ktayl-core) | Insurance-LOB **modular monolith** — billing, sanctions screening, submission, finance-close | Java 21 · Spring Boot · **Spring Modulith** |
| [**ktayl-claims**](https://github.com/KanmegneTabouguie/ktayl-claims) | Claims capability built as the **ACL / strangler** over a legacy SOAP core — four-eyes financial controls, event-driven read-model | Java · Spring · Angular · NATS JetStream |
| [**minicloud-litellm-custom**](https://github.com/KanmegneTabouguie/minicloud-litellm-custom) | Enterprise **AI gateway** — ~8 LLM providers unified, PII/DLP guardrails, per-department budgets + **Langfuse** tracing | Python · LiteLLM · Langfuse |
| [**minicloud-backstage**](https://github.com/KanmegneTabouguie/minicloud-backstage) | Internal **developer platform** — Authentik-group RBAC + self-service golden-path scaffolders (DB, app-bundle, Kargo) | Backstage · TypeScript · Authentik |

> More on this account: [**ktayl-underwriting**](https://github.com/KanmegneTabouguie/ktayl-underwriting)
> (FastAPI + Next.js pricing engine) · [**ktayl-iam**](https://github.com/KanmegneTabouguie/ktayl-iam)
> (IAM/IGA — the platform's RBAC source of truth) · [**ktayl-data-platform**](https://github.com/KanmegneTabouguie/ktayl-data-platform)
> (data engineering — dlt → S3 lake → DuckDB/dbt → CNPG → Cube → Metabase, Dagster-orchestrated).
>
> **Infra-as-code behind the platform:** [**minicloud-ansible**](https://github.com/KanmegneTabouguie/minicloud-ansible)
> (bare-metal node bootstrap + Day-2 rolling upgrades) · [**minicloud-opentofu**](https://github.com/KanmegneTabouguie/minicloud-opentofu)
> (MAAS infrastructure-as-code).
>
> **RAG pipeline behind the AI platform** (ingestion → gateway → UI → eval): [**minicloud-markitdown-proxy**](https://github.com/KanmegneTabouguie/minicloud-markitdown-proxy)
> (doc conversion — Docling/MarkItDown) → [**minicloud-rag-ingest**](https://github.com/KanmegneTabouguie/minicloud-rag-ingest)
> (chunk → embed → pgvector) → [**minicloud-litellm-custom**](https://github.com/KanmegneTabouguie/minicloud-litellm-custom)
> (LLM gateway) → [**minicloud-open-webui**](https://github.com/KanmegneTabouguie/minicloud-open-webui)
> (chat UI) → [**minicloud-rag-eval**](https://github.com/KanmegneTabouguie/minicloud-rag-eval) (RAGAS/Langfuse quality eval).
>
> **Agentic AI** (OpenAI-compatible, structured citations · step streaming · resilient tools · Langfuse · RAGAS eval):
> [**minicloud-agent**](https://github.com/KanmegneTabouguie/minicloud-agent) (LangGraph ReAct) ·
> [**minicloud-crew-agent**](https://github.com/KanmegneTabouguie/minicloud-crew-agent) (CrewAI multi-agent, compliance-validated).

## 🧰 Stack

**Platform / DevOps / SRE** — Kubernetes (k3s) · GitOps (ArgoCD, Kargo) · Helm · Cilium · Vault + External Secrets · OpenTofu/Terraform · Ansible · cosign / SBOM / Trivy · Prometheus · Grafana · Loki · Tempo

**Backend** — Java (Spring Boot / Spring Modulith) · Go · Python (FastAPI) · Node / TypeScript (Express, NestJS)

**AI** — LangGraph · CrewAI · RAG (Qdrant) · LLMOps (Langfuse, LiteLLM gateway) · prompt management

**Frontend** — Next.js · React · Angular · TypeScript · Tailwind

## 📊 GitHub

![Stats](https://github-readme-stats.vercel.app/api?username=KanmegneTabouguie&theme=default&hide_border=true&include_all_commits=true&count_private=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=KanmegneTabouguie&theme=default&hide_border=true&include_all_commits=true&count_private=true&layout=compact)

---

<sub><i>ktayl-solution is a fictional insurer used as an enterprise-architecture and engineering laboratory. No real customer data or production insurance operations are involved — synthetic data, simulated users, load tests and controlled failure scenarios reproduce realistic enterprise operating conditions. The claim is engineering proof, not commercial traction.</i></sub>
