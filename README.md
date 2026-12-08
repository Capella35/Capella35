<h1 align="center">Hi, I'm YCeyhan 👋</h1>
<h3 align="center">AI Engineer · Forward Deployed Engineer · AI Data Engineer</h3>
<p align="center">I take AI agents, RAG and data systems from an empty folder to something a customer can trust,<br>with guardrails, evals and observability built in.</p>

<p align="center">
  <a href="https://www.linkedin.com/in/yceyhan/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Arctic_Code_Vault-Contributor-7DD3FC?style=flat&logo=github&logoColor=white" alt="Arctic Code Vault Contributor">
</p>

---

## 🧭 About me

- 🤖 I build **AI agents and RAG systems**: multi-agent support desks, voice agents, agentic routers and retrieval pipelines
- 🛡️ I care most about the **system around the model**: guardrails, permission-scoped tools, evals with thresholds set in advance, and tracing
- 🔁 I work **spec-first with coding agents**: PRD → SPEC → DESIGN → CLAUDE.md → build log → evals
- 🌱 Currently exploring: **MCP, A2A, agent observability and cost-aware data tooling**
- 💼 **Open to roles as a Forward Deployed Engineer, AI Data Engineer or AI Engineer:** let's [connect on LinkedIn](https://www.linkedin.com/in/yceyhan/)

## 🚀 Featured projects

| Project | What it does | Highlights |
|---|---|---|
| [**network_incident_agent**](https://github.com/Capella35/network_incident_agent) | Turns a cellular network's alarm storm into one incident with a root node, fault type, severity and owning team, plus an ops agent that explains it with cited evidence. Only a human can close or re-route an incident, and that rule is enforced in code | Kafka · Spark Structured Streaming · XGBoost · MLflow promotion gates · PostgreSQL · Grafana · Streamlit · LLM agent with 6 read-only tools · on held-out weeks: 9,370 alarms → 96 incidents, root node ranked #1 in 94%, agent 92% correct with verified citations |
| [**Customer_Support_Agent**](https://github.com/Capella35/Customer_Support_Agent) | Multi-agent support desk for an online shop that answers from the real order database and remembers each customer | ADK · A2A · MCP tools · input/output guardrails · shared memory · Phoenix tracing · ruff + mypy gates |
| [**Query_Cost_Guard**](https://github.com/Capella35/Query_Cost_Guard) | Pre-run check for analytics SQL: allows, warns, rewrites or blocks queries before they cause wrong results, runaway joins or surprise bills | sqlglot AST rules · DuckDB & BigQuery dry runs · MCP server · Superset hook · Claude API · OpenTelemetry |
| [**voice_agent**](https://github.com/Capella35/voice_agent) | "Aurora" hotel-reservations voice agent: STT → router → LLM → RAG & tools → TTS | LiveKit · WebRTC VAD & barge-in · EN/ES routing · SQLite FTS5 RAG · red-team evals · capacity planning |
| [**Moment_RAG**](https://github.com/Capella35/Moment_RAG) | Topic-shift "moment" chunking vs. fixed-window RAG on a 70-min lecture transcript | Hybrid embeddings + BM25 with RRF · LLM judge · hit@5 rose from 17/21 to 20/21 |
| [**Agentic_Router_RAG**](https://github.com/Capella35/Agentic_Router_RAG) | Agentic RAG that routes each question to docs, 10-K filings or live web search before retrieving | Router prompt · Qdrant · OpenAI · Colab-ready notebook |
| [**mock_interview_coach**](https://github.com/Capella35/mock_interview_coach) | Interview prep agent that reads a resume, LinkedIn export and job description, then builds a sourced Fact Sheet and Match/Gap Map. Spoken mock interviews with recruiter, technical and hiring-manager personas come in later milestones | Groq · Pydantic · role packs (starting with FDE) · PII redaction and a private-data pre-commit hook · dry-run mode · pytest |

## 🛠️ Tech stack

**Agents & LLMs:** Claude API · OpenAI · Groq · Google ADK · MCP · A2A · Claude Code  
**Retrieval:** Qdrant · embeddings · BM25 / hybrid search · SQLite FTS5 · semantic chunking  
**Voice:** LiveKit · WebRTC VAD · STT / TTS pipelines · SIP / IVR flows  
**Data:** Python · SQL · Google BigQuery · MongoDB · Neo4j · DuckDB · sqlglot · Apache Superset  
**Quality & ops:** pytest · ruff · mypy · uv · Pydantic · pre-commit hooks · OpenTelemetry · Arize Phoenix · Docker · eval and red-team suites

## ⚙️ How I build

Most of my projects ship with:

- 📄 **Written intent before code:** `PRD.md`, `SPEC.md` and `DESIGN.md` with a decision log
- 🤖 **Agent-ready repos:** `CLAUDE.md` / `AGENTS.md` so coding agents follow the same rules I do
- ✅ **Evals with pre-committed thresholds:** measure both blocked attacks *and* wrongly refused real users
- 🔍 **Tracing for every step**, so "what happened?" always has an answer
- 🔒 **Permissions in the tool, not the prompt:** least-privilege data access and fail-closed checks
- 💸 **Zero-cost paths:** mock providers and local backends, so anyone can run the project without an API bill

## 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Capella35&show_icons=true&hide_border=true" alt="GitHub stats">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Capella35&layout=compact&hide_border=true" alt="Top languages">
</p>

---

<p align="center"><i>Thanks for stopping by! ⭐ Star a repo if it helps you.</i></p>
