# André Yvan Kanmegne Tabouguie

**Platform & full-stack engineer** — I design, build and *operate* complete systems end-to-end:
**Kubernetes platform (GitOps) → backend services (Java · Go · Python) → AI → frontend.**

🇫🇷 Français · 🇬🇧 English · 🇩🇪 Deutsch   ·   ✉️ kanmegnea@gmail.com

---

## What I do

For about a year I built and operated **ktayl-solution**, a *synthetic enterprise insurer* used as an
engineering laboratory: a **6-node Kubernetes platform** with full **GitOps** delivery, real business
applications (Java · Go · Python), an AI platform, security hardening and disaster recovery. It is a
lab — synthetic data, no real customers — so the value is the **engineering proof**: the architecture,
the delivery pipeline, the reliability and the DR I can show and defend, not a tool count.

> Preparing the **RNCP39583** certification — its flagship deliverable is **Retrieva**, a DORA
> third-party-ICT compliance product that runs on the platform.

## 🚩 Flagship projects

| Project | What it is | Stack |
|---|---|---|
| [**minicloud-gitops**](https://github.com/KanmegneTabouguie/minicloud-gitops) | Production-grade **GitOps platform** — ArgoCD app-of-apps + **Kargo** progressive delivery + supply-chain security (cosign/SBOM) + Vault/ESO + a rehearsed **DR** drill | Kubernetes · Helm · ArgoCD · Kargo · Cilium · Vault |
| [**Retrieva**](https://github.com/andrelair-platform/retrieva) | **AI-native DORA compliance** product — third-party-ICT risk with human-in-the-loop | Next.js · Express/TS · Postgres · LLM / RAG |
| [**ktayl-core**](https://github.com/andrelair-platform/ktayl-core) | Insurance-LOB **modular monolith** — billing, sanctions screening, submission, finance-close | Java 21 · Spring Boot · **Spring Modulith** |
| [**AI platform & agents**](https://github.com/andrelair-platform/minicloud-agent) | Research agents + RAG + **LLMOps** (tracing, prompt management, cost) | Python · LangGraph · CrewAI · Qdrant · Langfuse |

> The full platform, business services and documentation live in the public
> **[andrelair-platform](https://github.com/orgs/andrelair-platform/repositories)** org and the
> **[platform docs site](https://andrelair-platform.github.io/minicloud-platform-docs/)**.

## 🧰 Stack

**Platform / DevOps / SRE** — Kubernetes (k3s) · GitOps (ArgoCD, Kargo) · Helm · Cilium · Vault + External Secrets · OpenTofu/Terraform · Ansible · cosign / SBOM / Trivy · Prometheus · Grafana · Loki · Tempo

**Backend** — Java (Spring Boot / Spring Modulith) · Go · Python (FastAPI) · Node / TypeScript (Express, NestJS)

**AI** — LangGraph · CrewAI · RAG (Qdrant) · LLMOps (Langfuse, LiteLLM gateway) · prompt management

**Frontend** — Next.js · React · TypeScript · Tailwind

## 📊 GitHub

![Stats](https://github-readme-stats.vercel.app/api?username=KanmegneTabouguie&theme=default&hide_border=true&include_all_commits=true&count_private=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=KanmegneTabouguie&theme=default&hide_border=true&include_all_commits=true&count_private=true&layout=compact)

---

<sub><i>ktayl-solution is a fictional insurer used as an enterprise-architecture and engineering laboratory. No real customer data or production insurance operations are involved — synthetic data, simulated users, load tests and controlled failure scenarios reproduce realistic enterprise operating conditions. The claim is engineering proof, not commercial traction.</i></sub>
