<div align="center">
  <img src="./banner.svg" alt="Amit Kumar Verma: builds AI systems end to end, and measures them" width="100%" />
</div>

<p align="center">
  I build software, from the screen people use down to the parts they never see.<br>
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

Then I measure it, starting with a simple baseline to compare against. The eleven projects in the first three tables run their
tests in CI, keep their results in the repo, and list what doesn't work yet. You can also see them on
[kramit1116.me](https://kramit1116.me).

### LLM & AI engineering

| Project | Measured |
|---|---|
| **[invoice-audit-agent](https://github.com/kramit1116/invoice-audit-agent)**<br>A LangGraph agent that reads invoice PDFs and scans and checks them against purchase orders, receipts and GST rules. It cites evidence for every finding, then waits for a person to approve. Has MCP tools and a prompt-injection test set, and runs on Claude or a local llama.cpp model. | With Claude Haiku reading, it found 98.0% of injected errors and raised 6.7 false alarms per 100 clean invoices. Tested on 150 invoices in layouts it had never seen. |
| **[llm-inference-engine](https://github.com/kramit1116/llm-inference-engine)**<br>An LLM server written from scratch in PyTorch, with an OpenAI-compatible API. Has continuous batching, a paged KV cache, prefix caching, int8 and int4 quantization, and speculative decoding. | Prefix caching cut median time to first token from 6.2 s to 0.16 s. int4 took the model from 1,447 MB to 364 MB. Logits match 🤗 transformers within 1.5e-4. |
| **[mcp-gateway](https://github.com/kramit1116/mcp-gateway)**<br>Sits between AI agents and MCP tool servers. It denies any call the policy doesn't allow, asks a person about risky ones, and keeps an audit log that shows tampering. Uses OAuth 2.1. | Stopped 13 of 15 attack scenarios; the README explains the two it doesn't. Blocked 0 of 100 normal calls and added about 6.5 ms at the median. |
| **[agent-trace-evals](https://github.com/kramit1116/agent-trace-evals)**<br>Self-hosted OpenTelemetry tracing for AI agents, plus a GitHub Action that blocks a release when its scores are worse by more than a set margin and the data backs that up. | Lost 0 of 68,400 acknowledged spans when I killed it 20 times under load. Takes in 11,489 spans a second. |

### ML systems & MLOps

| Project | Measured |
|---|---|
| **[realtime-fraud-detection](https://github.com/kramit1116/realtime-fraud-detection)**<br>Scores card payments as they stream through Kafka, using LightGBM. It watches for drift, retrains, tries the new model on part of the traffic and rolls back if it does worse. Analysts get a queue of alerts to review. | PR-AUC 0.81, against 0.19 for rules. When the fraud pattern shifted, it lost 171,122 USD, against 396,311 USD without retraining (simulated payments). |
| **[defect-inspection-service](https://github.com/kramit1116/defect-inspection-service)**<br>Marks defects in product photos on a CPU. A SegFormer-B5 ensemble is distilled into a 27.5 MB ONNX model, with drift monitoring, canary releases and a UI for labelling new photos. On Kubernetes it scales with the length of the queue. | The small model keeps about 92% of the ensemble's score and handles 22.1 images a second on 4 vCPUs. [Model on 🤗](https://huggingface.co/kramit1116/defect-inspection-student) |
| **[two-stage-recommender](https://github.com/kramit1116/two-stage-recommender)**<br>Picks short videos in two steps, two-tower retrieval and then ranking. Trained on KuaiRand-Pure and judged on the part of it where videos were shown at random. | recall@50 of 0.0141, against 0.0126 for just showing what's popular. The gap is small and not clearly established. |
| **[lowres-speech-recognition](https://github.com/kramit1116/lowres-speech-recognition)**<br>Whisper-small fine-tuned with LoRA for Magahi, on 40 hours of speech from one dialect. No speaker or sentence is shared between training and test. Includes a recording page that asks for consent first. | Word error rate of 35.8%, against 92.5% before training. It's 23% on the dialect it was trained on and 58% on the one it does worst on. [Model on 🤗](https://huggingface.co/kramit1116/whisper-small-magahi-lora) |
| **[small-model-training](https://github.com/kramit1116/small-model-training)**<br>Tests whether a small fine-tuned model can beat a large prompted one at reading GST invoices. Qwen3.5-0.8B with LoRA and DPO, against Claude Sonnet 5.5 with three examples. | It can't. On layouts it had never seen, the small model got 0% to 14% of invoices fully right over six training runs. Claude got 87.3%. [Model on 🤗](https://huggingface.co/kramit1116/qwen3.5-0.8b-gst-invoice-lora) |

### Full stack & real time

| Project | Measured |
|---|---|
| **[incident-room](https://github.com/kramit1116/incident-room)**<br>A shared document for handling an outage. It keeps working offline (Yjs CRDT), can replay the incident to any moment, and takes alerts from signed webhooks. Postgres row-level security keeps each team's data separate. | With 100 people editing at once, 95% of edits arrived within 227 ms. 34 end-to-end checks in a real browser. |
| **[job-market-radar](https://github.com/kramit1116/job-market-radar)**<br>Collects postings from four official job APIs, pulls out the skills, seniority and location, and shows trends. You can check your CV for missing skills, and it never leaves your browser. | 4,609 distinct postings. Hybrid search scores 0.71 nDCG@10, against 0.61 for keyword search. |

### Data analysis

| Project | Measured |
|---|---|
| **[co2-emissions-power-bi](https://github.com/kramit1116/co2-emissions-power-bi)**<br>A Power BI report and an Excel dashboard on the CO2 of 220 countries, from 1850 to 2025. A star schema with 27 DAX measures, saved as text files. | Its numbers are compared with plain Python in CI: Power BI on a Windows machine, Excel with LibreOffice. |

### Open one in the browser

No account needed. The apps have one-click demo logins, and their data starts fresh every night.

| | |
|---|---|
| **[Placement Portal](https://placement-portal-v2-five.vercel.app)**<br>One campus placement season for students, companies and the placement office. Vue.js, Flask and Celery. | [code](https://github.com/kramit1116/Placement-Portal-V2) · [first version](https://placement-portal-v1-omega.vercel.app) · [its code](https://github.com/kramit1116/Placement-Portal-V1) |
| **[Appointment book](https://hospital-appointments-theta.vercel.app)**<br>A hospital's bookings, seen by patients, doctors and the front desk. Flask and PostgreSQL. | [code](https://github.com/kramit1116/hospital-management-system) |
| **[Grocery](https://grocery-sigma-virid.vercel.app)**<br>A small kirana shop with a basket, bills and a shopkeeper's side. Flask and PostgreSQL. | [code](https://github.com/kramit1116/grocery-web-app) |
| **[Smart MCQ solver](https://smart-mcq-solver.vercel.app)**<br>A model scored 0.998 out of 1 on five-option questions. This is how I found out that it had seen most of them before. | [code](https://github.com/kramit1116/smart-mcq-solver) |
| **[Job market radar](https://job-market-radar-nine.vercel.app)**<br>Which skills do employers ask for, and which ones does a CV miss? The demo uses made-up postings. FastAPI, Next.js and PostgreSQL. | [code](https://github.com/kramit1116/job-market-radar) |
| **[Comment sorter](https://comment-sorter.vercel.app)**<br>Sorts comments into four categories and marks the words that decided. The full LightGBM model has a macro-F1 of 0.834. | [code](https://github.com/kramit1116/comment-category-prediction) |
| **[ClimateMind](https://climatemind.vercel.app)**<br>A room with twelve doors. Each is an excuse about the climate, and the room asks back until it shuts. It leaves need alone and asks whom we admire. Around it, real data for every country since 1960. Next.js and D3. | |

### Earlier work

- [HyprClaw](https://github.com/kramit1116/HyprClaw) is an AI coding agent for the terminal, written in TypeScript with Bun and the Vercel AI SDK. It shows each file change as a diff and waits for a yes. It also runs as a Telegram bot.
- [mini-docker](https://github.com/kramit1116/mini-docker) is a container runtime in Bash, with no Docker daemon. It uses 6 kernel namespaces, `pivot_root` and cgroup limits.

### Tools I use

<table>
  <tr><td><b>Languages</b></td><td><img src="https://img.shields.io/badge/Python-0A0F1E?style=flat-square&logo=python&logoColor=E3A857" alt="Python" /> <img src="https://img.shields.io/badge/TypeScript-0A0F1E?style=flat-square&logo=typescript&logoColor=5FBFB0" alt="TypeScript" /> <img src="https://img.shields.io/badge/JavaScript-0A0F1E?style=flat-square&logo=javascript&logoColor=E3A857" alt="JavaScript" /> <img src="https://img.shields.io/badge/SQL-0A0F1E?style=flat-square&logo=postgresql&logoColor=EDEFF4" alt="SQL" /> <img src="https://img.shields.io/badge/Bash-0A0F1E?style=flat-square&logo=gnubash&logoColor=5FBFB0" alt="Bash" /></td></tr>
  <tr><td><b>ML & deep learning</b></td><td><img src="https://img.shields.io/badge/PyTorch-0A0F1E?style=flat-square&logo=pytorch&logoColor=E3A857" alt="PyTorch" /> <img src="https://img.shields.io/badge/scikit--learn-0A0F1E?style=flat-square&logo=scikitlearn&logoColor=5FBFB0" alt="scikit-learn" /> <img src="https://img.shields.io/badge/LightGBM-0A0F1E?style=flat-square&logoColor=EDEFF4" alt="LightGBM" /> <img src="https://img.shields.io/badge/ONNX_Runtime-0A0F1E?style=flat-square&logo=onnx&logoColor=EDEFF4" alt="ONNX" /> <img src="https://img.shields.io/badge/Hugging_Face-0A0F1E?style=flat-square&logo=huggingface&logoColor=E3A857" alt="Hugging Face" /> <img src="https://img.shields.io/badge/MLflow-0A0F1E?style=flat-square&logo=mlflow&logoColor=5FBFB0" alt="MLflow" /></td></tr>
  <tr><td><b>LLMs & agents</b></td><td><img src="https://img.shields.io/badge/LangGraph-0A0F1E?style=flat-square&logo=langchain&logoColor=5FBFB0" alt="LangGraph" /> <img src="https://img.shields.io/badge/MCP-0A0F1E?style=flat-square&logo=anthropic&logoColor=EDEFF4" alt="MCP" /> <img src="https://img.shields.io/badge/Claude_API-0A0F1E?style=flat-square&logo=anthropic&logoColor=E3A857" alt="Claude API" /> <img src="https://img.shields.io/badge/llama.cpp-0A0F1E?style=flat-square&logoColor=EDEFF4" alt="llama.cpp" /> <img src="https://img.shields.io/badge/OpenTelemetry-0A0F1E?style=flat-square&logo=opentelemetry&logoColor=5FBFB0" alt="OpenTelemetry" /></td></tr>
  <tr><td><b>Backend & data</b></td><td><img src="https://img.shields.io/badge/FastAPI-0A0F1E?style=flat-square&logo=fastapi&logoColor=5FBFB0" alt="FastAPI" /> <img src="https://img.shields.io/badge/PostgreSQL-0A0F1E?style=flat-square&logo=postgresql&logoColor=E3A857" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/ClickHouse-0A0F1E?style=flat-square&logo=clickhouse&logoColor=E3A857" alt="ClickHouse" /> <img src="https://img.shields.io/badge/Redis-0A0F1E?style=flat-square&logo=redis&logoColor=E3A857" alt="Redis" /> <img src="https://img.shields.io/badge/Kafka-0A0F1E?style=flat-square&logo=apachekafka&logoColor=EDEFF4" alt="Kafka" /> <img src="https://img.shields.io/badge/Flask-0A0F1E?style=flat-square&logo=flask&logoColor=EDEFF4" alt="Flask" /> <img src="https://img.shields.io/badge/Power_BI-0A0F1E?style=flat-square" alt="Power BI" /> <img src="https://img.shields.io/badge/Excel-0A0F1E?style=flat-square" alt="Excel" /></td></tr>
  <tr><td><b>Frontend</b></td><td><img src="https://img.shields.io/badge/Next.js-0A0F1E?style=flat-square&logo=nextdotjs&logoColor=EDEFF4" alt="Next.js" /> <img src="https://img.shields.io/badge/React-0A0F1E?style=flat-square&logo=react&logoColor=5FBFB0" alt="React" /> <img src="https://img.shields.io/badge/Vue.js-0A0F1E?style=flat-square&logo=vuedotjs&logoColor=5FBFB0" alt="Vue.js" /> <img src="https://img.shields.io/badge/Playwright-0A0F1E?style=flat-square&logo=playwright&logoColor=E3A857" alt="Playwright" /></td></tr>
  <tr><td><b>Infrastructure</b></td><td><img src="https://img.shields.io/badge/Docker-0A0F1E?style=flat-square&logo=docker&logoColor=5FBFB0" alt="Docker" /> <img src="https://img.shields.io/badge/Kubernetes-0A0F1E?style=flat-square&logo=kubernetes&logoColor=5FBFB0" alt="Kubernetes" /> <img src="https://img.shields.io/badge/GitHub_Actions-0A0F1E?style=flat-square&logo=githubactions&logoColor=EDEFF4" alt="GitHub Actions" /> <img src="https://img.shields.io/badge/Prometheus-0A0F1E?style=flat-square&logo=prometheus&logoColor=E3A857" alt="Prometheus" /> <img src="https://img.shields.io/badge/Grafana-0A0F1E?style=flat-square&logo=grafana&logoColor=E3A857" alt="Grafana" /> <img src="https://img.shields.io/badge/Linux-0A0F1E?style=flat-square&logo=linux&logoColor=EDEFF4" alt="Linux" /></td></tr>
</table>

### Education

- B.S., Data Science and Applications, IIT Madras (Diploma → BSc)
- B.Sc., Physics (Honours), Magadh University, Bodh Gaya (First Class)

My IIT Madras coursework is at [github.com/24f1000489](https://github.com/24f1000489).
