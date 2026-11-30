# Naresh Thakur

**Applied AI Architect · Engineering Leader · Think Like a CTO**

I design and ship AI systems that run in production at enterprise scale —  
multi-agent orchestration, RAG pipelines with evaluation loops, and LLM observability infrastructure.  
Not pilots. Not POCs. Systems that NASDAQ-listed companies depend on.

> *"Think like a CTO. Build like an engineer."*

---

## 🧠 What I Work On

17 years in production software. The last several at the intersection of enterprise engineering and applied AI.

My work covers the full stack from architecture to deployment:

- **Agentic systems** — multi-agent coordination, state machines, tool execution, failure recovery across distributed workflows
- **RAG infrastructure** — retrieval pipeline design, chunking strategies, re-ranking, hybrid search, context grounding
- **LLM evaluation** — traces, scorer libraries, curated datasets, CI quality gates that block deploys on regression
- **AI ROI instrumentation** — measuring whether AI actually moves engineering delivery metrics, not just whether people use the tools

The hard part isn't the demo. It's making the system reliable, measurable, and defensible under production load.

```
Most teams ship an AI feature.
Few teams know if it's working three months later.
Evaluation and observability aren't afterthoughts — they're the architecture.
```

---

## 🛠️ Stack

### 🤖 Agentic AI & Orchestration

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![AutoGen](https://img.shields.io/badge/AutoGen-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Semantic Kernel](https://img.shields.io/badge/Semantic_Kernel-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=anthropic&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-FF6B6B?style=for-the-badge&logoColor=white)

Multi-agent coordination, tool calling, human-in-the-loop checkpoints, long-running workflow state management.  
Frameworks are the easy part — the hard part is failure recovery and knowing when an agent loop should stop.

### 🔍 RAG & Document Intelligence

![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)
![Cloudflare Vectorize](https://img.shields.io/badge/Cloudflare_Vectorize-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Azure Content Understanding](https://img.shields.io/badge/Azure_Content_Understanding-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)

Semantic search, BM25 hybrid retrieval, cross-encoder re-ranking, semantic chunking, hallucination reduction.  
Azure Content Understanding for multimodal document ingestion — PDFs, tables, scanned documents, mixed-format corpora.

### 🧠 LLM Platforms & Infrastructure

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic_Claude-CC785C?style=for-the-badge&logoColor=white)
![AWS Bedrock](https://img.shields.io/badge/AWS_Bedrock-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Azure AI Foundry](https://img.shields.io/badge/Azure_AI_Foundry-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Vertex AI](https://img.shields.io/badge/Vertex_AI-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)

Azure AI Foundry for model management, fine-tuning pipelines, and enterprise-grade deployment at scale.

### 📊 Evaluation & Observability

![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Phoenix](https://img.shields.io/badge/Arize_Phoenix-6236FF?style=for-the-badge&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white)

Trace collection, scorer libraries (LLM-as-judge + deterministic), dataset curation, regression detection.  
If your AI system doesn't have a quality gate in CI, you're shipping blind.

### ☁️ Infra & MLOps

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

### 💻 Languages & Frameworks

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)

---

## 🏗️ How I Think About AI System Architecture

```
                    ┌──────────────────────┐
                    │      User Intent     │
                    └──────────┬───────────┘
                               ↓
                    ┌──────────────────────┐
                    │  Planner / Router    │  ← context-aware, not rule-based
                    └──────────┬───────────┘
                               ↓
         ┌─────────────────────┼─────────────────────┐
         ↓                     ↓                     ↓
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  Retrieval      │  │  Tool Execution │  │  Specialist     │
│  Agent (RAG)    │  │  Agent          │  │  Agent          │
│                 │  │                 │  │                 │
│ hybrid search   │  │ external APIs   │  │ domain-specific │
│ re-ranking      │  │ structured data │  │ reasoning       │
│ context grounding│  │ side effects    │  │                 │
└────────┬────────┘  └────────┬────────┘  └────────┬────────┘
         └─────────────────────┼─────────────────────┘
                               ↓
                    ┌──────────────────────┐
                    │  Evaluation Layer    │  ← scorers run on every response
                    │                      │
                    │  faithfulness        │
                    │  relevance           │
                    │  task completion     │
                    └──────────┬───────────┘
                               ↓
                    ┌──────────────────────┐
                    │  Human Review Gate   │  ← not optional in enterprise
                    └──────────┬───────────┘
                               ↓
                    ┌──────────────────────┐
                    │  Traced Output       │  ← every span captured
                    └──────────────────────┘
```

The Evaluation Layer is not a post-launch concern.  
It runs in the request path, feeds the CI gate, and surfaces regressions before they reach production.

---

## 🚢 What I've Shipped

### 🏢 Enterprise Agentic Platform
Multi-agent system in production at NASDAQ-listed companies. Handles complex, multi-step enterprise workflows with tool execution, state persistence, and human-in-the-loop approval checkpoints. Designed for reliability under load — not just accuracy on evals.

**Architecture:** LangGraph · Azure AI Foundry · Azure OpenAI · FastAPI · Kubernetes  
**Problem it solves:** Automates workflows that previously required multiple human handoffs across departments.

---

### 🔍 Enterprise RAG Platform
Production RAG system for large-scale document corpora — contracts, compliance docs, technical manuals.  
Handles multimodal ingestion (PDFs, scanned docs, mixed formats) through Azure Content Understanding, feeds a hybrid retrieval layer, and grounds LLM responses with source attribution.

**Architecture:** Azure Content Understanding · OpenSearch · Cross-encoder re-ranking · LangChain · FastAPI  
**Key design decisions:** Semantic + BM25 hybrid retrieval outperformed pure dense search by ~18% on domain-specific corpora. Chunking strategy varies by document type — fixed-size for structured docs, semantic chunking for unstructured.

---

### 🧪 AI Quality Gate — Traces, Scorers, and CI Integration
An evaluation framework for AI applications. Captures traces across the full request path, runs a scorer library (LLM-as-judge + deterministic checks) against curated test datasets, and blocks a PR if quality scores regress below threshold.

```
PR opened
   ↓
Eval suite runs against golden dataset
   ↓
Scorers: faithfulness · relevance · task completion · format compliance
   ↓
Score delta computed against baseline
   ↓
CI gate: PASS (merge allowed) or BLOCK (regression detected)
```

**What this solves:** Most teams find out their LLM prompt change broke something from user complaints. This catches it at review time.  
**Tech:** OpenTelemetry · LangSmith · custom scorer library · GitHub Actions

---

### 📐 AI Engineering ROI Measurement
Instrumentation layer that measures whether AI coding tools are improving engineering delivery — not just adoption metrics.  
Tracks cycle time, review depth, defect rates, and PR quality before/after AI tool rollout. Surfaces the delta, not the vanity number.

```
Adoption metric (what most teams track): "X% of engineers use Copilot"
Delivery metric (what actually matters): "Cycle time dropped 23%, review comments on logic errors down 31%"
```

**Why it matters:** Most engineering orgs can't answer whether their AI tooling investment is working. This makes the answer measurable and defensible.  
**Tech:** GitHub API · custom analytics pipeline · Python · dashboarding layer

---

### 🔌 Enterprise MCP Server Ecosystem
Production-grade MCP servers connecting Claude to enterprise knowledge systems — Jira, Confluence, internal knowledge bases, ticketing systems.  
Designed for security, auditability, and low-latency tool execution in agentic workflows.

**Tech:** TypeScript · Node.js · MCP SDK · Claude · enterprise auth integration

---

## 🔥 Currently Working On

```
├── Extending the AI quality gate     — multi-model support, async scorer execution
├── Agentic RAG evaluation            — retrieval quality scoring in the request path
├── MCP in enterprise security perimeters — auth, audit logs, rate limiting
└── AI delivery ROI — expanding signals beyond GitHub to incident rate, oncall load
```

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=thinklikeacto&show_icons=true&theme=dark&hide_border=true&count_private=true" alt="GitHub Stats" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=thinklikeacto&layout=compact&theme=dark&hide_border=true" alt="Top Languages" height="165"/>
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=thinklikeacto&theme=dark&hide_border=true" alt="GitHub Streak"/>
</p>

---

## 📫 Connect

<p align="left">
  <a href="https://www.linkedin.com/in/thinklikeacto/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://thinklikeacto.medium.com/" target="_blank">
    <img src="https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"/>
  </a>
</p>

If you're building AI systems and want to talk evaluation architecture, production reliability, or making the ROI case for AI investment — reach out.

---

*Building in public. Shipping in production.* 🚀
