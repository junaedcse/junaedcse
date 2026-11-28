<div align="center">

# 👋 MD JUNAEDUR RAHMAN
### Applied AI Engineer · Agentic Systems, RAG, MCP & Production ML · Ottawa, Canada

![](https://img.shields.io/badge/AI%20%2F%20ML%20Engineer-9%2B%20Years%20Production-2563EB?style=for-the-badge) ![](https://img.shields.io/badge/PhD%20Candidate-Computer%20Science%20%C2%B7%20Western-16A34A?style=for-the-badge) ![](https://img.shields.io/badge/Focus-Agentic%20AI%20for%20Software%20Engineering-7C3AED?style=for-the-badge)

</div>

<div align="center">

![](https://img.shields.io/badge/Building%20AI%20systems%20you%20can%20measure%20and%20trust-Ottawa%2C%20ON-2563EB?style=for-the-badge)

![Profile Views](https://komarev.com/ghpvc/?username=junaedcse&color=2563EB&style=for-the-badge&label=PROFILE+VIEWS)

</div>

---

<div align="center">

### ⚡ 9+ Years · 6 Employers · 12+ Fortune 500 Engagements · Real Production Impact

| 🔎 50K+ | 📉 −38% | 🤖 0.82 → 0.94 | ⚡ <50 ms | 🛡️ 41 / 46 |
|:---:|:---:|:---:|:---:|:---:|
| RAG queries / month @ Caylent | Hallucinations in production RAG | Multi-agent decision accuracy | P99 ad-serving latency @ Loblaw | CVEs resolved @ Loblaw |

</div>

---

## 🧠 Who Am I?

```python
junaed = {
    "role":        "Applied AI Engineer · ML Architect",
    "location":    "Ottawa, ON, Canada",
    "education":   "PhD in Computer Science (in progress) · Western University",
    "research":    "Multi-agent framework on local open models",
    "building":    ["Agentic workflows for software engineering", "RAG & context engineering",
                    "MCP servers", "Evaluated, guarded, production LLM systems"],
    "experience":  "9+ years · Loblaw Digital · Caylent · Factory Bucket · Quantiphi · Global IQX · Densyfy",
    "evaluates_with": ["Ragas", "DeepEval", "promptfoo", "LangSmith", "Langfuse"],
    "superpower":  "Turning AI prototypes into tested, observable systems with numbers to back them",
}
```

---

## 💼 Experience

<details>
<summary><b>🛒 Senior Machine Learning Engineer — Loblaw Digital</b> &nbsp;|&nbsp; Dec 2025 – Sep 2026</summary>

<br>

| Achievement | Impact |
|---|---|
| CTR prediction, bid valuation and ad-search ranking on GKE behind a Redis-backed gRPC API | **Sub-50 ms P99** across 4 environments |
| Hourly BigQuery pipelines with validation logging, lineage and alerting | **~297,000 campaigns** refreshed hourly |
| Three-gate drift-detection framework for a forecasting product | **< 7% weighted MAD** |
| Bid-valuation endpoint contract backed by an 81-test pytest suite | **81 contract tests** · design ambiguities closed |
| Security hardening with Workload Identity Federation, GitLab CI/CD, ArgoCD/Helm | **41 of 46 CVEs resolved** |
| Multi-model traffic routing (XGBoost, ACTR, relevancy) via ConfigMaps + consistent hashing | **Zero-redeploy** model shifts |

</details>

<details>
<summary><b>☁️ Machine Learning Architect — Caylent</b> &nbsp;|&nbsp; Sep 2024 – Oct 2025</summary>

<br>

| Achievement | Impact |
|---|---|
| Agentic RAG over enterprise knowledge (OpenSearch, Pinecone, Bedrock Knowledge Bases) | **50K+ queries/month · +47% relevance · −38% hallucinations** |
| Multi-agent workflows (LangChain, LangGraph, Bedrock Agents) | **Decision accuracy 0.82 → 0.94 · task time −65%** |
| Model Context Protocol servers managing state, context windows and memory across agents | Secure enterprise integration |
| Multi-LLM strategy (Claude, Bedrock, Azure OpenAI) at 1M+ events/month | **−35% latency · −27% cost per call** |
| Event-driven document AI on AWS (OCR, layout parsing, NER) | **100K+ docs/month · −42% exceptions** |
| Llama 2 fine-tuning for field extraction | **F1 0.78 → 0.91** |
| GenAI workflow automation for a freight-brokerage client | **200+ labour hours saved per week** |

</details>

<details>
<summary><b>🏭 Head of Artificial Intelligence — Factory Bucket</b> &nbsp;|&nbsp; Feb 2024 – Sep 2024</summary>

<br>

| Achievement | Impact |
|---|---|
| LLM-based Production Planner inside an ERP product | **+30% client satisfaction · +20% dev efficiency** |
| RAG and NLP pipelines; LLM benchmarking on quality and cost (GPT, Claude, Llama, Mistral) | Evidence-based model choice |
| AI data governance: PII/PHI handling, GDPR/HIPAA-aligned access controls | Compliance by design |

</details>

<details>
<summary><b>📊 Machine Learning Engineer, Tech Lead — Quantiphi</b> &nbsp;|&nbsp; Aug 2021 – Jan 2024</summary>

<br>

| Achievement | Impact |
|---|---|
| Solution architect for Fortune 500 engagements in healthcare, finance and logistics | **12+ engagements** |
| Analytics pipelines on AWS/GCP | **5M+ records/day** |
| HIPAA-compliant AI with de-identification, RBAC, audit logging; Arize monitoring | **−20% drift incidents** |
| Led 3 concurrent projects with 15+ engineers; Terraform CI/CD | **95% on-time · 99.9% uptime · −25% deploy cost** |

</details>

<details>
<summary><b>🧩 AI Developer — Global IQX</b> &nbsp;|&nbsp; Jul 2019 – Jul 2021</summary>

<br>

- ML and AI solutions, services and web applications for insurance companies (Python, JavaScript)
- Data Vault modelling with data scientists and the data solution architect
- ML deployed on Spark clusters; AI-driven business intelligence applications

</details>

<details>
<summary><b>🎥 AI Developer — Densyfy</b> &nbsp;|&nbsp; Aug 2017 – Jul 2019</summary>

<br>

- ML infrastructure for video processing: computer vision, speech, cyber-physical systems
- Speech recognition and speaker diarization with DeepSpeech
- Prototypes taken through testing to documented production systems

</details>

---

## 🚀 Projects

> Every repository below ships with a **benchmark harness**, **seeded data**, **tests in CI** (ruff · mypy --strict · pytest ≥ 80% coverage) and a **results/** folder generated by the harness. The numbers are measured, not claimed, and each README documents its limitations.

### 🤖 Agentic Systems & Multi-Agent Orchestration

| Repository | What it delivers | Headline result | Stack |
|---|---|---|---|
| [**multi-agent-decision-engine**](https://github.com/junaedcse/multi-agent-decision-engine) | Supervisor, voting, debate and critic patterns for claim adjudication, compared under one cost matrix | Accuracy **0.667 → 0.939**, 1.3 pts from the ceiling | LangGraph `Send` · Pydantic |
| [**incident-rca-agents**](https://github.com/junaedcse/incident-rca-agents) | Root-cause agents that verify hypotheses against telemetry over a read-only MCP warehouse | **98%** RCA accuracy · precision **1.00 vs 0.35** without verification | LangGraph · MCP · SQLite |
| [**codebase-refactor-agent**](https://github.com/junaedcse/codebase-refactor-agent) | Code-smell refactoring agent gated by differential execution and mutation testing | **125/125** fixed · gate rejects **95%** of bad patches | LangGraph · AST |

### 🧠 RAG, Memory & Context Engineering

| Repository | What it delivers | Headline result | Stack |
|---|---|---|---|
| [**enterprise-rag-engine**](https://github.com/junaedcse/enterprise-rag-engine) | Hybrid retrieval with ACLs, query expansion, grounded generation and an abstention gate | Accuracy **0.68 → 0.97** · hallucination **0.32 → 0.04** · **0** ACL leaks | LangChain · LangSmith · FastAPI |
| [**mcp-agent-memory-server**](https://github.com/junaedcse/mcp-agent-memory-server) | Long-term agent memory as an MCP server: consolidation, conflict resolution, budgeted context | **100%** recall in 256 tokens · **−97%** tokens · **0** lost writes | MCP · LangGraph · SQLite |

### 🛠️ Agent Tools, Protocols & Frameworks

| Repository | What it delivers | Headline result | Stack |
|---|---|---|---|
| [**agent-tool-registry**](https://github.com/junaedcse/agent-tool-registry) | Typed tool contracts, argument repair, retries, circuit breakers, idempotency, permission scopes | **0** crashes · **0** duplicate refunds (direct calls: **$5.6K** lost) | Pydantic · LangChain · MCP |
| [**agent-frameworks-shootout**](https://github.com/junaedcse/agent-frameworks-shootout) | One task, four implementations: plain Python, LangChain, LangGraph, AutoGen | Token overhead **+11% / +13% / +32%** vs plain | LangChain · LangGraph · AutoGen |

### 🛡️ AI Safety, Guardrails & Governance

| Repository | What it delivers | Headline result | Stack |
|---|---|---|---|
| [**llm-guardrails-firewall**](https://github.com/junaedcse/llm-guardrails-firewall) | Prompt-injection detection, validated PII/secret redaction, leak canaries, YAML policy engine | **100%** seen / **83%** unseen attacks · **0%** false positives | OWASP LLM Top 10 · LangChain · FastAPI |

### 📈 ML Systems, MLOps & Deployment

| Repository | What it delivers | Headline result | Stack |
|---|---|---|---|
| [**tabular-ml-lifecycle**](https://github.com/junaedcse/tabular-ml-lifecycle) | Data contracts → training → MLflow registry → promotion gates → serving → drift → retraining | AUC **0.788 vs 0.740** after drift · **−8%** business cost | MLflow · LightGBM · FastAPI · Docker |

---

## 🛠️ Tech Stack

<div align="center">

**Agentic AI & LLMs**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangSmith](https://img.shields.io/badge/LangSmith-F97316?style=for-the-badge&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-7C3AED?style=for-the-badge&logoColor=white)
![Bedrock](https://img.shields.io/badge/Amazon_Bedrock-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Hugging Face](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![AutoGen](https://img.shields.io/badge/AutoGen-0F172A?style=for-the-badge&logoColor=white)

**RAG & Vector Search**

![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logoColor=white)
![Bedrock KB](https://img.shields.io/badge/Bedrock_Knowledge_Bases-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)

**Evaluation & Observability**

![Ragas](https://img.shields.io/badge/Ragas-0EA5E9?style=for-the-badge&logoColor=white)
![DeepEval](https://img.shields.io/badge/DeepEval-6366F1?style=for-the-badge&logoColor=white)
![promptfoo](https://img.shields.io/badge/promptfoo-E11D48?style=for-the-badge&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-0A0A0A?style=for-the-badge&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![Arize](https://img.shields.io/badge/Arize-7C3AED?style=for-the-badge&logoColor=white)

**Machine Learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=for-the-badge&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-9ACD32?style=for-the-badge&logoColor=black)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=for-the-badge&logo=spacy&logoColor=white)
![SageMaker](https://img.shields.io/badge/SageMaker-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**APIs & Services**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=for-the-badge&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)

**Cloud, DevOps & Data**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![ArgoCD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)

**AI-Assisted Engineering**

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logoColor=white)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logoColor=white)
![GitHub Copilot](https://img.shields.io/badge/GitHub_Copilot-24292F?style=for-the-badge&logo=githubcopilot&logoColor=white)

</div>

---

## 🎓 Education

<div align="center">

| 🎓 PhD (in progress) | 🎓 M.Phil | 🎓 M.S. | 🎓 B.Sc. |
|:---:|:---:|:---:|:---:|
| Computer Science | Computer Science | Computer Science | Computer Science |
| Western University, Canada | Kingston University, England | Dalarna University, Sweden | Ahsanullah University of Science & Technology, Bangladesh |
| Multi-agent framework on local open models · defence 2027 | | | |

</div>

---

## 🌐 Leadership

- 👥 **Led cross-functional teams** of 7+ data scientists, engineers and product managers delivering AI across business units
- ⚖️ **Established an AI ethics committee** to govern responsible AI development and deployment
- 🧑‍🏫 **Mentored engineers** in LLM frameworks, AI architecture and production AI practices
- 🏃 **Agile delivery lead** for 3 concurrent projects with 15+ distributed engineers (95% on time)

---

## 📊 GitHub Stats

<div align="center">

<img height="180em" src="https://github-readme-stats.vercel.app/api?username=junaedcse&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true&hide_border=true&bg_color=0D1117&title_color=2563EB&icon_color=0EA5E9&text_color=ffffff"/>

<img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=junaedcse&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=2563EB&text_color=ffffff"/>

</div>

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=junaedcse&theme=tokyonight&hide_border=true&background=0D1117&ring=2563EB&fire=0EA5E9&currStreakLabel=ffffff)](https://git.io/streak-stats)

</div>

---

## 🤝 Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/junaedr/)
[![GitHub](https://img.shields.io/badge/GitHub-junaedcse-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/junaedcse)

</div>
