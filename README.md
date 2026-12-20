<div align="center">
  <img src="./assets/banner.svg" alt="Daniel Mazzini — Principal Solutions Architect and Senior TPM" width="100%" />
</div>

<br />

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-SolTelCo-155EEF?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.soltelco.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Daniel%20Mazzini-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/daniel-mazzini-22059734/)
[![Email](https://img.shields.io/badge/Email-soltelco%40soltelco.com-334155?style=for-the-badge&logo=gmail&logoColor=white)](mailto:soltelco@soltelco.com)
[![Location](https://img.shields.io/badge/Location-Dallas--Fort%20Worth-0F766E?style=for-the-badge&logo=googlemaps&logoColor=white)](#)

</div>

## 👋 About Me

I am a **Principal Solutions Architect and Senior Technical Program Manager** with 20+ years of experience across **cloud infrastructure, networking, security, automation, telco transformation, service portfolios, partner enablement, and applied AI**.

My work connects enterprise strategy with customer-ready execution: reference architectures, governed AI workflows, transformation roadmaps, service offerings, delivery readiness, executive governance, and measurable adoption outcomes.

I have led global programs and architecture initiatives across **Broadcom, VMware, Dell EMC, Juniper Networks, and Nokia/Ericsson**.

> **Applied AI solutions and practitioner showcases across architecture, automation, partner strategy, and TPM:** [www.soltelco.com](https://www.soltelco.com)

### 🎯 Current Focus

- 🤖 Applied AI, RAG, multi-agent systems, and governed enterprise workflows
- 🏗️ Enterprise, cloud, network, security, and telco architecture
- ⚙️ Infrastructure automation, CI/CD controls, and platform engineering
- 🤝 Partner lifecycle strategy, enablement, readiness, and growth
- 📊 Technical program management, transformation governance, and execution

---

## ⭐ Production-Grade Reference Implementation

### 🛰️ [NOC Operator Service](https://github.com/danvzla/noc-operator-service): deployed on Azure

**From prototype to production:** the AI NOC Operator rebuilt as a real backend service, with an agent, durable state, measured retrieval, CI quality gates, tracing, and cloud deployment.

<a href="https://github.com/danvzla/noc-operator-service"><img src="./assets/noc-operator-service-architecture.jpg" alt="NOC Operator Service architecture: FastAPI and LangGraph agent on Azure Container Apps, PostgreSQL with pgvector, Claude, OpenAI embeddings, Langfuse, GitHub Actions eval gate" width="100%" /></a>

| What it does | How it is built |
|---|---|
| Triages network alarms, retrieves the right runbook sections, proposes one allowlisted action **with citations** | **LangGraph** agent on **FastAPI**, **Claude Haiku** for reasoning, **OpenAI** embeddings |
| A rule-based **policy gate** (code, not the model) executes, rejects, or **pauses for human approval** | Durable pause/resume with **PostgresSaver** checkpoints; approver recorded from the token |
| Hybrid search over runbooks: Recall@5 **1.00**, Hit@1 **0.97** on a 35-question golden set | **PostgreSQL 16 + pgvector** (HNSW) + full-text, fused with **RRF** |
| Every push re-runs the golden set and **blocks the release** if quality drops | **GitHub Actions** eval gate (Recall@5 ≥ 0.95) |
| Every run traced; **≈ 4 s and ≈ $0.002 per incident** | **Langfuse** traces + per-step latency, tokens and cost |
| Live HTTPS API with token auth and platform-managed secrets | **Docker** · **Azure Container Apps** · **Azure Database for PostgreSQL** · **Azure Container Registry** |

**Focus:** `Agentic AI` `LangGraph` `RAG` `pgvector` `Evals in CI` `Observability` `Human-in-the-Loop` `Azure`

[![View Code](https://img.shields.io/badge/View-Code%20%26%20Architecture-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/danvzla/noc-operator-service)
[![Video](https://img.shields.io/badge/Watch-Explainer%20%26%20Live%20Demo-155EEF?style=flat-square&logo=github&logoColor=white)](https://github.com/danvzla/noc-operator-service#1--how-it-works-video-walkthrough-2-min)
[![Portfolio](https://img.shields.io/badge/See-Portfolio%20Card-0F766E?style=flat-square&logo=googlechrome&logoColor=white)](https://www.soltelco.com/portfolio.html#noc-operator-service)

<sub>Synthetic runbooks and alarms; remediation actions are simulated. The control flow, policy gate, approvals, evals and deployment are real.</sub>

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🛰️ [RAG-Assisted AI NOC Operator](https://danvzla.github.io/ai-noc-operator-rag/)

**Multi-Agent AIOps Workflow**

A RAG-assisted five-agent NOC operations workflow that transforms noisy network alarms into correlated incidents, governed remediation decisions, ITSM tickets, outcome tracking, post-incident learning, and shift-turnover handoff.

**Production version:** [NOC Operator Service](https://github.com/danvzla/noc-operator-service), deployed on Azure.

**Focus:** `RAG` `Multi-Agent AI` `AIOps` `ITSM` `Governance`

[![Open Project](https://img.shields.io/badge/Open-Live%20Project-155EEF?style=flat-square&logo=githubpages&logoColor=white)](https://danvzla.github.io/ai-noc-operator-rag/)

</td>
<td width="50%" valign="top">

### ⚙️ [AI-Governed Infrastructure Automation](https://danvzla.github.io/ai-governed-infrastructure-automation/)

**Cloud, Network & Platform Automation**

A six-scenario portfolio spanning SD-WAN, multi-cloud networking, OpenStack, VCF, DNS/IPAM, and network compliance, with CI/CD controls, deterministic governance, human approvals, and AI-assisted remediation.

**Focus:** `Automation` `CI/CD` `Governance` `Cloud` `Networking`

[![Open Project](https://img.shields.io/badge/Open-Live%20Project-155EEF?style=flat-square&logo=githubpages&logoColor=white)](https://danvzla.github.io/ai-governed-infrastructure-automation/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏛️ [AI Architecture Advisor](https://danvzla.github.io/ai-architecture-advisor)

**8-Agent Enterprise Architecture Workflow**

An eight-agent workflow that transforms enterprise discovery inputs into reference architectures, Architecture Decision Records, governance controls, a 30/60/90-day implementation roadmap, and a TCO/ROI/NPV business case.

**Focus:** `Enterprise Architecture` `ADRs` `Roadmaps` `FinOps` `Agents`

[![Open Project](https://img.shields.io/badge/Open-Live%20Project-155EEF?style=flat-square&logo=githubpages&logoColor=white)](https://danvzla.github.io/ai-architecture-advisor)

</td>
<td width="50%" valign="top">

### 🛡️ [AI Security Advisor](https://danvzla.github.io/ai-security-advisor/)

**Cloud & Network Security Posture Analysis**

An LLM-assisted advisory platform that evaluates cloud and network security posture, prioritizes remediation actions by risk, and generates a structured 90-day hardening roadmap.

**Focus:** `Security Architecture` `Zero Trust` `Risk` `LLM` `Governance`

[![Open Project](https://img.shields.io/badge/Open-Live%20Project-155EEF?style=flat-square&logo=githubpages&logoColor=white)](https://danvzla.github.io/ai-security-advisor/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📄 [AI SOW Orchestrator](https://danvzla.github.io/ai-sow-orchestrator/)

**Multi-Agent Statement of Work Automation**

A multi-agent workflow that converts customer discovery notes into validated, client-ready Statements of Work using specialized agents for discovery analysis, autonomous scope validation, governance, and SOW drafting.

**Focus:** `SOW Automation` `Scope Validation` `Agents` `Pre-Sales` `Delivery`

[![Open Project](https://img.shields.io/badge/Open-Live%20Project-155EEF?style=flat-square&logo=githubpages&logoColor=white)](https://danvzla.github.io/ai-sow-orchestrator/)

</td>
<td width="50%" valign="top">

### ☁️ [Private Cloud Modernization](https://danvzla.github.io/private-cloud-modernization-tpm/)

**Technical Program Delivery Portfolio**

An interactive TPM portfolio covering integrated planning, Jira execution, executive reporting, RAID and RACI governance, milestones, quality gates, stakeholder alignment, customer success, and program closure.

**Focus:** `TPM` `Jira` `RAID` `RACI` `Executive Governance`

[![Open Project](https://img.shields.io/badge/Open-Live%20Project-155EEF?style=flat-square&logo=githubpages&logoColor=white)](https://danvzla.github.io/private-cloud-modernization-tpm/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧭 [Enterprise AI Architecture-to-Production](https://danvzla.github.io/ai-architecture-to-production/)

Interactive practitioner showcase demonstrating how I lead enterprise AI initiatives across a 6-phase, 22-step lifecycle, from discovery and assessment through architecture, pilot validation, production delivery, controlled go-live, operations, and recertification, with decision gates, customer-ready templates, and 15 worked enterprise scenarios.

**Focus:** `Enterprise AI` `AI Architecture` `Governance` `Pilot Validation` `Production Delivery` `Lifecycle Management`

[![Open Project](https://img.shields.io/badge/Open-Live%20Showcase-155EEF?style=flat-square&logo=githubpages&logoColor=white)](https://danvzla.github.io/ai-architecture-to-production/)

</td>
<td width="50%" valign="top">

### 🤝 [Partner Lifecycle Studio](https://danvzla.github.io/enterprise-partner-lifecycle-studio)

**Partner Strategy, Readiness & Execution**

An interactive partner lifecycle workflow that assesses partner readiness, recommends investment or enablement actions, and generates maturity assessments, governance models, roadmaps, KPIs, operating plans, and business-case outputs.

**Focus:** `Partner Strategy` `Readiness` `Enablement` `KPI` `Business Case`

[![Open Project](https://img.shields.io/badge/Open-Live%20Project-155EEF?style=flat-square&logo=githubpages&logoColor=white)](https://danvzla.github.io/enterprise-partner-lifecycle-studio)

</td>
</tr>
</table>

---

## 🧭 Architecture & Leadership Domains

| Domain | Capabilities |
|---|---|
| **Applied AI & Agentic Systems** | RAG, multi-agent workflows, prompt engineering, governance gates, AI adoption strategy, AIOps |
| **Enterprise & Cloud Architecture** | Reference architecture, private cloud, VCF, multi-cloud, platform strategy, modernization roadmaps |
| **Networking & Security** | NSX, vDefend, zero trust, ALB/Avi, SASE, SD-WAN, network automation, security architecture |
| **Telco & CSP Transformation** | 5G/NFV, OpenStack, OSS/BSS, RAN, NOC operations, FCAPS, service assurance |
| **Automation & Platform Engineering** | Ansible, Python, APIs, CI/CD, Jenkins, Docker, testing, deterministic controls |
| **Portfolio, Partner & GTM** | Offer design, service packaging, partner enablement, delivery readiness, lifecycle strategy |
| **Technical Program Management** | Integrated plans, milestones, RAID/RACI, executive reporting, governance, KPI tracking |

---

## 🛠️ Technologies & Methods

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![OpenStack](https://img.shields.io/badge/OpenStack-ED1944?style=for-the-badge&logo=openstack&logoColor=white)
![Red Hat](https://img.shields.io/badge/Red%20Hat-EE0000?style=for-the-badge&logo=redhat&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%20%2B%20pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Anthropic](https://img.shields.io/badge/Claude-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-0A0A0A?style=for-the-badge&logoColor=white)

</div>

<div align="center">

`Enterprise Architecture` · `RAG` · `Multi-Agent Systems` · `LangGraph` · `Evals in CI` · `LLM Observability` · `AIOps` · `Zero Trust` · `SD-WAN` · `Private Cloud` · `CI/CD` · `ITSM` · `ADRs` · `SOW` · `RAID/RACI` · `Partner Enablement`

</div>

---

## 📈 Career Impact

- Standardized **90+ service variants and SKUs into 20 repeatable offerings**, reducing scoping time and improving adoption.
- Launched **25+ global networking and security service SKUs** and enabled hundreds of sellers and consultants.
- Built and scaled global telco and CSP service portfolios across **5G, NFV, SD-WAN, OpenStack, and cloud platforms**.
- Led automation programs for major carriers, including **AT&T, T-Mobile, and Verizon**.
- Established and operationalized **six global NOCs**, supporting the rollout of more than **50,000 network sites**.
- Speaker at **VMware Explore Las Vegas and Barcelona 2023**, including a Most Popular Session Award.

---

## 🌐 Explore My Work

<div align="center">

### [Visit SolTelCo →](https://www.soltelco.com)

Applied AI · Enterprise Architecture · Automation · Security · Telco · Partner Strategy · Technical Program Management

<br />

[![Portfolio](https://img.shields.io/badge/Explore-Full%20Portfolio-155EEF?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.soltelco.com)
[![LinkedIn](https://img.shields.io/badge/Connect-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/daniel-mazzini-22059734/)
[![Email](https://img.shields.io/badge/Contact-Email-334155?style=for-the-badge&logo=gmail&logoColor=white)](mailto:soltelco@soltelco.com)

</div>

---

<div align="center">
  <sub>Dallas–Fort Worth, Texas · English & Spanish · Open to architecture, applied AI, partner strategy, and senior TPM opportunities</sub>
</div>
