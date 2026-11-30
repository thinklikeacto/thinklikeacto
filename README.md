# Hey, I'm Naresh Thakur 👋

**Engineering Leader · AI Architect · "Think Like a CTO" Guy**

17 years shipping production software — from founding a company at 22, to scaling engineering orgs to 80+ people, to wiring AI agents into Fortune 500 workflows.

My current obsession: figuring out why companies spend millions on AI tools and can't tell if any of it is working.

> *"Think like a CTO. Build like an engineer."*

---

## 🧠 About Me

I sit at the intersection of two things most people treat as separate:

- **Building high-performing engineering teams** — the humans, the culture, the org design
- **Building AI-first products** — the systems, the architecture, the actual code

I've led LLM, Generative AI, and Agentic AI initiatives in production. I've helped organisations move from "we ran a ChatGPT pilot" to AI systems that deliver measurable outcomes.

After 17 years, here's what I've learned:

```
Good engineering = boring decisions + relentless execution
Good AI engineering = all of that + surviving hallucinations in prod 🙃
```

Companies are pouring money into AI tools and have no idea if it's working.  
That's the gap I'm focused on.

---

## 🚀 What You'll Find Here

Experiments, builds, and documented thinking across the AI engineering stack.

No tutorial rewrites. No copy-paste repos.  
Just real problems, real architectures, and honest post-mortems.

```
📦 RAG Pipelines          — built, broken, rebuilt better
🤖 Agentic Workflows      — multi-agent systems that actually finish tasks
📊 LLM Evaluation         — measuring what most teams ignore
🔌 MCP Integrations       — Model Context Protocol in practice
📝 Doc-Driven Development — with Claude Code and Cursor
```

---

## 🛠️ What I Build With

### 🤖 Agentic AI & Orchestration
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![AutoGen](https://img.shields.io/badge/AutoGen-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Semantic Kernel](https://img.shields.io/badge/Semantic_Kernel-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Microsoft Agent Framework](https://img.shields.io/badge/Microsoft_Agent_Framework-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=anthropic&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-FF6B6B?style=for-the-badge&logoColor=white)

Multi-agent orchestration, tool calling, human-in-the-loop workflows.  
One LLM doing everything was never the plan. Five agents arguing with each other is somehow the answer. 🤝

### 🔍 RAG & Vector Search
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Vectorize-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

Semantic search, hybrid retrieval, re-ranking, hallucination reduction.  
Every RAG system works great on demos. Production is a different conversation. 😅

### 🧠 LLM Platforms
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic_Claude-CC785C?style=for-the-badge&logoColor=white)
![AWS Bedrock](https://img.shields.io/badge/AWS_Bedrock-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Azure AI Foundry](https://img.shields.io/badge/Azure_AI_Foundry-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Azure Content Understanding](https://img.shields.io/badge/Azure_Content_Understanding-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Vertex AI](https://img.shields.io/badge/Vertex_AI-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)

### ☁️ Infra & MLOps
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

It works in staging. It will also work in prod.  
*(It did not work in prod.)* 😶

### 💻 Languages & Frameworks
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)

---

## 🏗️ How My AI Systems Usually Look

```
                    ┌──────────────────┐
                    │   Business Goal  │
                    └────────┬─────────┘
                             ↓
                    ┌──────────────────┐
                    │  Orchestrator /  │
                    │  Planner Agent   │
                    └────────┬─────────┘
                             ↓
         ┌───────────────────┼───────────────────┐
         ↓                   ↓                   ↓
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  Retrieval      │ │  Tool / API     │ │  Specialist     │
│  Agent (RAG)    │ │  Agent          │ │  Agent          │
└────────┬────────┘ └────────┬────────┘ └────────┬────────┘
         └───────────────────┼───────────────────┘
                             ↓
                    ┌──────────────────┐
                    │   Evaluator /    │
                    │   Validator      │
                    └────────┬─────────┘
                             ↓
                    ┌──────────────────┐
                    │  Human Review    │  ← this is not optional
                    └────────┬─────────┘
                             ↓
                    ┌──────────────────┐
                    │  Measured Output │
                    └──────────────────┘
```

Notice the Evaluator. Notice the Human Review step.  
Most teams skip both. That's why most AI projects fail in production. 🎯

---

## 🧪 Current Experiments

### 🔬 AI ROI Measurement Framework
Enterprises spend on AI. Nobody tracks outcomes.  
Building a framework to close the measurement gap — from token costs to business value.

**Tech:** Python · LangSmith · Custom Eval Harness · LangGraph

---

### 🕸️ Agentic Knowledge Graph Builder
Takes unstructured documents → builds a queryable knowledge graph → enables multi-hop reasoning across enterprise data.

**Tech:** Python · LangGraph · Neo4j · Claude · FastAPI

---

### 🔁 Self-Healing RAG Pipeline
RAG that monitors its own retrieval quality and auto-tunes chunking, embedding strategy, and re-ranking weights.

**Tech:** Python · FAISS · Pinecone · LangChain · LLM-as-Judge

---

### 📋 MCP Server Ecosystem
Building production-grade MCP servers for enterprise workflows — Jira, Confluence, internal knowledge bases.

**Tech:** TypeScript · Node.js · MCP SDK · Claude Code

---

## 🔥 Currently Thinking About

```
├── LLM Evaluation at scale          — not vibes, actual metrics
├── Agentic system reliability        — failure modes in multi-agent loops
├── MCP as enterprise middleware      — the protocol that might actually stick
├── AI org design                     — what does the AI-native eng team look like?
└── Documentation-driven development  — Claude Code + Cursor in production
```

The AI tooling landscape changes every two weeks.  
I stopped chasing every framework.  
Now I focus on what works at the system level. 🏗️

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

## 📫 Let's Connect

<p align="left">
  <a href="https://www.linkedin.com/in/thinklikeacto/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://thinklikeacto.medium.com/" target="_blank">
    <img src="https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"/>
  </a>
</p>

If you're building AI systems and running into the gap between "it works in the demo" and "it works in production" — let's talk.

---

*Building in public. Thinking out loud. Shipping anyway.* 🚀
