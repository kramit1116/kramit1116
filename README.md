<div align="center">
  <img src="./banner.svg" alt="Amit Kumar Verma — builds AI systems end to end, and measures them" width="100%" />
</div>

<p align="center">
  <b>ML Engineer · AI / LLM Engineer · GenAI Engineer · Full-Stack Engineer</b><br>
  IIT Madras, B.S. Data Science &amp; Applications
</p>

<p align="center">
  <a href="https://kramit1116.me"><img src="https://img.shields.io/badge/kramit1116.me-0A0F1E?style=for-the-badge&logo=googlechrome&logoColor=E3A857" alt="Website: kramit1116.me" /></a>
  <a href="https://www.linkedin.com/in/kramit1116"><img src="https://img.shields.io/badge/LinkedIn-0A0F1E?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCc%2BPHBhdGggZmlsbD0nIzVGQkZCMCcgZD0nTTQuOTggMy41YTIuNSAyLjUgMCAxIDEgMCA1IDIuNSAyLjUgMCAwIDEgMC01ek0zIDloNHYxMkgzek05IDloMy44djEuN2guMDVjLjUzLTEgMS44NC0yLjA1IDMuNzktMi4wNUMyMC42IDguNjUgMjEgMTEuMiAyMSAxNC41VjIxaC00di01LjhjMC0xLjQtLjAzLTMuMi0xLjk1LTMuMi0xLjk1IDAtMi4yNSAxLjUyLTIuMjUgMy4xVjIxSDl6Jy8%2BPC9zdmc%2B" alt="LinkedIn" /></a>
  <a href="https://x.com/kramit1116"><img src="https://img.shields.io/badge/X-0A0F1E?style=for-the-badge&logo=x&logoColor=EDEFF4" alt="X" /></a>
  <a href="mailto:kramit1116@gmail.com"><img src="https://img.shields.io/badge/Email-0A0F1E?style=for-the-badge&logo=gmail&logoColor=E3A857" alt="Email" /></a>
  <a href="https://huggingface.co/kramit1116"><img src="https://img.shields.io/badge/Hugging_Face-0A0F1E?style=for-the-badge&logo=huggingface&logoColor=E3A857" alt="Hugging Face" /></a>
  <br>
  <a href="https://leetcode.com/u/kramit1116/"><img src="https://img.shields.io/badge/LeetCode-0A0F1E?style=flat-square&logo=leetcode&logoColor=E3A857" alt="LeetCode" /></a>
  <a href="https://codeforces.com/profile/kramit1116"><img src="https://img.shields.io/badge/Codeforces-0A0F1E?style=flat-square&logo=codeforces&logoColor=5FBFB0" alt="Codeforces" /></a>
  <a href="https://www.hackerrank.com/profile/kramit1116"><img src="https://img.shields.io/badge/HackerRank-0A0F1E?style=flat-square&logo=hackerrank&logoColor=5FBFB0" alt="HackerRank" /></a>
  <a href="https://monkeytype.com/profile/kramit1116"><img src="https://img.shields.io/badge/Monkeytype-0A0F1E?style=flat-square&logo=monkeytype&logoColor=E3A857" alt="Monkeytype" /></a>
</p>

### About

I like to know how a system works underneath, so I build the layer most people only call: an LLM inference engine
with its own KV cache and batching, a container runtime from Linux namespaces, an AI coding agent of my own.

Then I measure it. Models are compared with a simple baseline first, every number in a README points to a results
file in the repo, every repo runs its tests in CI, and what does not work yet is written down under **Limitations**
instead of hidden. Every project and its numbers are also on **[kramit1116.me](https://kramit1116.me)**.

---

### LLM & AI engineering

| Project | Measured |
|---|---|
| **[invoice-audit-agent](https://github.com/kramit1116/invoice-audit-agent)**<br>A LangGraph agent that reads invoice PDFs and scans, checks them against purchase orders, receipts and GST rules, cites the evidence for every finding, and waits for a person to approve. MCP tools, prompt-injection test set, local llama.cpp model or Claude. | With Claude Haiku reading: **98.0%** of injected errors found, **6.7** false alarms per 100 clean invoices, on 150 invoices in layouts it never saw |
| **[llm-inference-engine](https://github.com/kramit1116/llm-inference-engine)**<br>An LLM inference engine from scratch in PyTorch: KV cache, continuous batching, paged KV, prefix caching, int8 / int4 quantization, speculative decoding, an OpenAI-compatible server. | Prefix caching: p50 time to first token **6.2 s → 0.16 s**. int4: **1,447 → 364 MB**. Logits match 🤗 transformers within **1.5e-4** |
| **[mcp-gateway](https://github.com/kramit1116/mcp-gateway)**<br>A security gateway between AI agents and MCP tool servers: OAuth 2.1, deny-by-default policy, human approval for risky calls, tamper-evident audit log. | **13 of 15** attack scenarios stopped (the other 2 documented), **0 of 100** normal calls blocked, about **6.5 ms** added at p50 |
| **[agent-trace-evals](https://github.com/kramit1116/agent-trace-evals)**<br>Self-hosted OpenTelemetry tracing for AI agents, evaluations with confidence intervals, and a statistical release gate that runs as a GitHub Action. | **0 of 68,400** acknowledged spans lost across 20 SIGKILLs under load. **11,489** spans/s ingest |

### ML systems & MLOps

| Project | Measured |
|---|---|
| **[realtime-fraud-detection](https://github.com/kramit1116/realtime-fraud-detection)**<br>Streaming card-fraud scoring: features computed in Kafka, LightGBM, MLflow registry, drift monitoring, retraining, canary release and automatic rollback, an analyst queue. | PR-AUC **0.81** vs **0.19** for rules. When the fraud pattern shifts, the release loop loses **171,122 USD** vs **396,311 USD** without retraining (simulated payments) |
| **[defect-inspection-service](https://github.com/kramit1116/defect-inspection-service)**<br>A CPU segmentation service: a SegFormer-B5 ensemble distilled into a 27.5 MB ONNX model, shadow and canary releases, drift monitoring, a labelling UI, Kubernetes with KEDA autoscaling on queue depth. | Keeps about **92%** of the teacher's score. **22.1** images/s on 4 vCPUs. [Model on 🤗](https://huggingface.co/kramit1116/defect-inspection-student) |
| **[two-stage-recommender](https://github.com/kramit1116/two-stage-recommender)**<br>Two-tower retrieval and ranking for short video on KuaiRand-Pure, judged on its random-exposure data with bootstrap intervals and off-policy estimates. | recall@50 **0.0141** vs **0.0126** for popularity, reported as the small win it is |

### Full stack & real time

| Project | Measured |
|---|---|
| **[incident-room](https://github.com/kramit1116/incident-room)**<br>A live workspace for handling an outage: Yjs CRDT editing that works offline, presence, replay to any moment, signed alert webhooks, Postgres row-level security. | p95 edit propagation **227 ms** with 100 editors. **34** real-browser end-to-end checks |
| **[job-market-radar](https://github.com/kramit1116/job-market-radar)**<br>Collects postings from four official job APIs, extracts skills, seniority and location, and offers trends, hybrid search and a skill-gap check against a CV that never leaves the browser. | **4,609** distinct postings. Hybrid search nDCG@10 **0.71** vs **0.61** for keyword |

### Earlier work

- **[HyprClaw](https://github.com/kramit1116/HyprClaw)** — a terminal AI coding agent (TypeScript, Bun, Vercel AI SDK); every file change is shown as a diff and goes through `pending → approved → executed`. Also runs as a Telegram bot.
- **[mini-docker](https://github.com/kramit1116/mini-docker)** — a container runtime in Bash with no Docker daemon: 6 kernel namespaces, `pivot_root`, cgroup limits.
- **[Placement Portal](https://github.com/kramit1116/Placement-Portal-V1)** — a three-role placement platform, Flask/SQLite in v1, Vue.js, Celery and Redis in v2. Graded S in both of IIT Madras's Modern Application Development courses.
- **[Comment Category Prediction](https://github.com/kramit1116/MLP-Project)** — TF-IDF + LightGBM text classifier, 0.834 macro-F1 on an imbalanced 4-class dataset.
- **[ClimateMind](https://climate-mind.vercel.app/)** — climate data visualization with a policy simulator and a 3D Earth view.

---

### Tools I use

<table>
  <tr><td><b>Languages</b></td><td><img src="https://img.shields.io/badge/Python-0A0F1E?style=flat-square&logo=python&logoColor=E3A857" alt="Python" /> <img src="https://img.shields.io/badge/TypeScript-0A0F1E?style=flat-square&logo=typescript&logoColor=5FBFB0" alt="TypeScript" /> <img src="https://img.shields.io/badge/JavaScript-0A0F1E?style=flat-square&logo=javascript&logoColor=E3A857" alt="JavaScript" /> <img src="https://img.shields.io/badge/SQL-0A0F1E?style=flat-square&logo=postgresql&logoColor=EDEFF4" alt="SQL" /> <img src="https://img.shields.io/badge/Bash-0A0F1E?style=flat-square&logo=gnubash&logoColor=5FBFB0" alt="Bash" /></td></tr>
  <tr><td><b>ML & deep learning</b></td><td><img src="https://img.shields.io/badge/PyTorch-0A0F1E?style=flat-square&logo=pytorch&logoColor=E3A857" alt="PyTorch" /> <img src="https://img.shields.io/badge/scikit--learn-0A0F1E?style=flat-square&logo=scikitlearn&logoColor=5FBFB0" alt="scikit-learn" /> <img src="https://img.shields.io/badge/LightGBM-0A0F1E?style=flat-square&logoColor=EDEFF4" alt="LightGBM" /> <img src="https://img.shields.io/badge/ONNX_Runtime-0A0F1E?style=flat-square&logo=onnx&logoColor=EDEFF4" alt="ONNX" /> <img src="https://img.shields.io/badge/Hugging_Face-0A0F1E?style=flat-square&logo=huggingface&logoColor=E3A857" alt="Hugging Face" /> <img src="https://img.shields.io/badge/MLflow-0A0F1E?style=flat-square&logo=mlflow&logoColor=5FBFB0" alt="MLflow" /></td></tr>
  <tr><td><b>LLMs & agents</b></td><td><img src="https://img.shields.io/badge/LangGraph-0A0F1E?style=flat-square&logo=langchain&logoColor=5FBFB0" alt="LangGraph" /> <img src="https://img.shields.io/badge/MCP-0A0F1E?style=flat-square&logo=anthropic&logoColor=EDEFF4" alt="MCP" /> <img src="https://img.shields.io/badge/Claude_API-0A0F1E?style=flat-square&logo=anthropic&logoColor=E3A857" alt="Claude API" /> <img src="https://img.shields.io/badge/llama.cpp-0A0F1E?style=flat-square&logoColor=EDEFF4" alt="llama.cpp" /> <img src="https://img.shields.io/badge/OpenTelemetry-0A0F1E?style=flat-square&logo=opentelemetry&logoColor=5FBFB0" alt="OpenTelemetry" /></td></tr>
  <tr><td><b>Backend & data</b></td><td><img src="https://img.shields.io/badge/FastAPI-0A0F1E?style=flat-square&logo=fastapi&logoColor=5FBFB0" alt="FastAPI" /> <img src="https://img.shields.io/badge/PostgreSQL-0A0F1E?style=flat-square&logo=postgresql&logoColor=E3A857" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/ClickHouse-0A0F1E?style=flat-square&logo=clickhouse&logoColor=E3A857" alt="ClickHouse" /> <img src="https://img.shields.io/badge/Redis-0A0F1E?style=flat-square&logo=redis&logoColor=E3A857" alt="Redis" /> <img src="https://img.shields.io/badge/Kafka-0A0F1E?style=flat-square&logo=apachekafka&logoColor=EDEFF4" alt="Kafka" /> <img src="https://img.shields.io/badge/Flask-0A0F1E?style=flat-square&logo=flask&logoColor=EDEFF4" alt="Flask" /></td></tr>
  <tr><td><b>Frontend</b></td><td><img src="https://img.shields.io/badge/Next.js-0A0F1E?style=flat-square&logo=nextdotjs&logoColor=EDEFF4" alt="Next.js" /> <img src="https://img.shields.io/badge/React-0A0F1E?style=flat-square&logo=react&logoColor=5FBFB0" alt="React" /> <img src="https://img.shields.io/badge/Vue.js-0A0F1E?style=flat-square&logo=vuedotjs&logoColor=5FBFB0" alt="Vue.js" /> <img src="https://img.shields.io/badge/Playwright-0A0F1E?style=flat-square&logo=playwright&logoColor=E3A857" alt="Playwright" /></td></tr>
  <tr><td><b>Infrastructure</b></td><td><img src="https://img.shields.io/badge/Docker-0A0F1E?style=flat-square&logo=docker&logoColor=5FBFB0" alt="Docker" /> <img src="https://img.shields.io/badge/Kubernetes-0A0F1E?style=flat-square&logo=kubernetes&logoColor=5FBFB0" alt="Kubernetes" /> <img src="https://img.shields.io/badge/GitHub_Actions-0A0F1E?style=flat-square&logo=githubactions&logoColor=EDEFF4" alt="GitHub Actions" /> <img src="https://img.shields.io/badge/Prometheus-0A0F1E?style=flat-square&logo=prometheus&logoColor=E3A857" alt="Prometheus" /> <img src="https://img.shields.io/badge/Grafana-0A0F1E?style=flat-square&logo=grafana&logoColor=E3A857" alt="Grafana" /> <img src="https://img.shields.io/badge/Linux-0A0F1E?style=flat-square&logo=linux&logoColor=EDEFF4" alt="Linux" /></td></tr>
</table>

### Education

- 🎓 **B.S., Data Science and Applications** — IIT Madras *(Diploma → BSc)*
- 🎓 **B.Sc., Physics (Honours)** — Magadh University, Bodh Gaya *(First Class)*

### Open to

Full-time roles as an **ML Engineer**, **AI / LLM Engineer**, **GenAI Engineer** or **Full-Stack Engineer**.
Coursework and IIT Madras submissions: [github.com/24f1000489](https://github.com/24f1000489).

### Find me

<table>
  <tr><td>Website</td><td><a href="https://kramit1116.me">kramit1116.me</a></td></tr>
  <tr><td>Email</td><td><a href="mailto:kramit1116@gmail.com">kramit1116@gmail.com</a></td></tr>
  <tr><td>LinkedIn</td><td><a href="https://www.linkedin.com/in/kramit1116">linkedin.com/in/kramit1116</a></td></tr>
  <tr><td>X</td><td><a href="https://x.com/kramit1116">@kramit1116</a></td></tr>
  <tr><td>Hugging Face</td><td><a href="https://huggingface.co/kramit1116">huggingface.co/kramit1116</a></td></tr>
  <tr><td>LeetCode</td><td><a href="https://leetcode.com/u/kramit1116/">leetcode.com/u/kramit1116</a></td></tr>
  <tr><td>Codeforces</td><td><a href="https://codeforces.com/profile/kramit1116">codeforces.com/profile/kramit1116</a></td></tr>
  <tr><td>HackerRank</td><td><a href="https://www.hackerrank.com/profile/kramit1116">hackerrank.com/profile/kramit1116</a></td></tr>
  <tr><td>Monkeytype</td><td><a href="https://monkeytype.com/profile/kramit1116">monkeytype.com/profile/kramit1116</a></td></tr>
</table>
