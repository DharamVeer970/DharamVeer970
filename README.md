<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,50:8957e5,100:238636&height=180&section=header&text=Dharam%20Veer&fontColor=ffffff&fontSize=52&fontAlignY=34&desc=Agentic%20AI%20Engineer%20%C2%B7%20Multi-Agent%20Systems%20%C2%B7%20AI%20Automation&descAlignY=54&descSize=16&animation=fadeIn" width="100%" alt="Dharam Veer — Agentic AI Engineer" />

<a href="https://github.com/DharamVeer970">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&pause=1200&color=8957E5&center=true&vCenter=true&width=780&height=45&lines=I+build+agents+that+act%2C+not+chatbots+that+talk.;Multi-agent+orchestration+with+LangGraph+%2B+FastAPI;90-tool+voice+agent+running+on+bare+Windows+APIs;Self-healing+DevOps+agents+that+diagnose+and+fix;MCP+servers%2C+tool-calling+runtimes%2C+agent+memory" alt="What I build" />
</a>

<br/>

<a href="https://www.linkedin.com/in/dharam-veer-657711226/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:dharamveeer4@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
<img src="https://komarev.com/ghpvc/?username=DharamVeer970&style=flat-square&color=8957e5&label=profile+views" alt="Profile views" />
<a href="https://github.com/DharamVeer970?tab=followers"><img src="https://img.shields.io/github/followers/DharamVeer970?style=flat-square&color=1f6feb&labelColor=161b22&logo=github" alt="Followers" /></a>

</div>

---

## `>` Whoami

```text
$ agent.invoke("who is dharam veer?")

  planner      → decompose(query) ................... 4 subtasks
  retriever    → scan(github, projects, shipped) .... 25 repos
  synthesizer  → build_profile() .................... ok

╭──────────────────────────────────────────────────────────────╮
│  name       Dharam Veer                                      │
│  role       Agentic AI Engineer · AI Automation Builder      │
│  builds     multi-agent systems, tool-calling runtimes,      │
│             memory-backed workflows, MCP integrations        │
│  stack      Python · LangGraph · FastAPI · MCP · Gemini      │
│  shipping   Wilco — voice agent for Windows, 90 tools        │
│  also       self-healing DevOps agent · LinkedIn autopilot   │
│  belief     an agent is only as good as its tool layer       │
╰──────────────────────────────────────────────────────────────╯

✔ 3 steps · 0 hallucinations · returning control to user
```

> I build agents around a simple rule: reasoning should be flexible, but actions should be observable, bounded, and safe.

---

## `>` Agent systems, at a glance

| System | What proves it is agentic | Production-minded constraint |
|---|---|---|
| [**Wilco**](https://github.com/DharamVeer970/Wilco) | Voice-driven agent runtime with **90 Windows tools**, MCP exposure, and provider-swappable tool calling | Explicit confirmation before delete, shutdown, or send actions |
| [**Self-Healing DevOps Agent**](https://github.com/DharamVeer970/Self_Healing_Devops) | Observe → diagnose → decide → heal → verify feedback loop | LLM explains the root cause; deterministic code decides and acts |
| [**LinkedIn Post Automation**](https://github.com/DharamVeer970/LinkedIN_Post_Automation) | Research, draft, critique, image generation, vision QA, and scheduled publishing | Quality checks before publishing—not one-shot generation |

<sub>Interested in a system that can use tools safely and reliably? The project pages contain the implementation details.</sub>

---

## `>` Featured work

<sub>Selected systems where orchestration, tool use, and verification are part of the product—not an afterthought.</sub>

### 🎙️ Wilco — Voice-Controlled Agent for Windows

> Speak to your machine, it acts. Whisper transcribes, an agent loop reasons, **90 tools** touch the real OS.

Not a wrapper around a chat API — a full agent runtime with two execution paths, a safety gate, and real system access.

| Capability | Why it matters |
|---|---|
| **Dual execution** | Instant regex path for common commands, full tool-calling agent loop for everything else — so trivial requests never pay LLM latency |
| **90 tools** | Apps, files, folders, volume, brightness, media, Windows settings, controls inside any window, web search, YouTube, PowerShell |
| **Agent, not parser** | Reads what each tool returned, chains further calls when the job needs them, and falls back to conversation instead of a dead end |
| **Spoken replies** | Neural text-to-speech with thirteen voice packs, switchable by voice mid-conversation |
| **Provider-agnostic** | Cohere, OpenAI, Anthropic, Groq, HuggingFace, Ollama — swapped by config, not code |
| **MCP server** | Exposes its own toolset over Model Context Protocol to Claude Desktop and other clients |
| **Safety gates** | Confirmation required before destructive actions — delete, shutdown, send |

<a href="https://github.com/DharamVeer970/Wilco"><img src="https://img.shields.io/badge/View_Repo-Wilco-1f6feb?style=for-the-badge&logo=github&logoColor=white" alt="View Wilco" /></a>
<img src="https://img.shields.io/badge/Python_3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP" />

<br/>

### More agents I've shipped

<sub>Each project has a clear autonomy boundary: the model can reason, while policy and deterministic code govern real-world actions.</sub>

| Project | What it does | Stack |
|---|---|---|
| [**Self-Healing DevOps Agent**](https://github.com/DharamVeer970/Self_Healing_Devops) | Watches a service and runs observe → diagnose → decide → heal → verify → report on loop. The LLM writes the root-cause analysis; deterministic code decides and acts — that split is what keeps the autonomy safe | Python · LangGraph · LLM · no Docker |
| [**LinkedIn Post Automation**](https://github.com/DharamVeer970/LinkedIN_Post_Automation) | Picks a fresh topic, drafts a post, self-critiques and revises, generates an explainer image, QA-checks the image text with a vision model, then publishes — every 4 days, unattended | Python · LangGraph · Gemini · Cloudflare Workers AI · ChromaDB · GitHub Actions |
| **Trading Agent** `private` | Autonomous market-analysis agent — signal ingestion, LLM reasoning over indicators, decision logging | Python · LLM tool calling |
| [**Profile Telemetry Reporter**](scripts/profile_agent.py) | A deterministic scheduled job that turns public GitHub activity into the live profile signal below | Python stdlib · GitHub API · GitHub Actions |

### Full-stack builds

<sub>The same product mindset applied beyond agents: useful interfaces, reliable data flows, and deliberate constraints.</sub>

| Project | What it does | Stack |
|---|---|---|
| [**Reels Aggregator**](https://github.com/DharamVeer970/Reels-aggregator) | One snap-scroll feed that merges YouTube Shorts, Instagram Reels, and Apify-sourced TikTok, Moj and Facebook Reels behind a cached backend | TypeScript · React · Vite · Node.js |
| [**Orbit To-Do**](https://github.com/DharamVeer970/Todo_List) | Zero-dependency to-do app — recurring tasks, tags, drag-to-reorder, keyboard shortcuts, browser reminders, daily email nudges. No pip, no npm, no build step | Python stdlib · SQLite · vanilla JS |
| [**Stock Management System**](https://github.com/DharamVeer970/Stock_management_system) | Inventory app with live type-ahead search, add products, and one-click stock adjustments backed by MongoDB | Next.js · React · Tailwind · MongoDB |
| [**ChatGPT Clone**](https://github.com/DharamVeer970/Chatgpt-Clone) | ChatGPT-style UI wired to the OpenAI API; answers are cached in MongoDB so a repeated question costs no API call | Flask · Tailwind · MongoDB · OpenAI API |

<details>
<summary><b>Earlier work — machine learning &amp; Java</b></summary>
<br/>

| Project | What it does | Stack |
|---|---|---|
| [**Cancer Treatment ML**](https://github.com/DharamVeer970/Cancer_treatment_Project) | Classification pipeline for treatment outcome prediction — preprocessing, training, evaluation | scikit-learn · Jupyter |
| [**House Price Prediction**](https://github.com/DharamVeer970/House_Price_Prediction) | Regression modelling with feature engineering and error analysis | pandas · scikit-learn |
| [**Wine Quality Prediction**](https://github.com/DharamVeer970/Wine_Quality_Prediction) | Multi-class classification on physicochemical features | pandas · scikit-learn |
| [**Iris Flower Classification**](https://github.com/DharamVeer970/Iris_Flower_Classification) | Compares five classifiers on the Iris dataset — most reach 95–100% accuracy | pandas · scikit-learn |
| [**Brick Breaker**](https://github.com/DharamVeer970/Brick_Breaker_Game) | Breakout arcade game in pure JDK — no external libraries | Java · Swing/AWT |
| [**ATM Simulator**](https://github.com/DharamVeer970/ATM-Simulated-System) | Desktop ATM — multi-page signup, card + PIN login, deposit, withdrawal, fast cash, mini statement, PIN change | Java Swing · JDBC · MySQL |

</details>

---

## `>` How I architect agents

Every system I build follows the same spine: **plan → route → act → remember → critique → repeat.**
The critic loop is the part most "AI apps" skip — and it is where production failures usually surface. Tool access, memory, and verification are treated as first-class system components.

<div align="center">

<img src="assets/agent-architecture.svg" width="100%" alt="Agent architecture: input passes guardrails into either a deterministic fast path or a planner; the planner routes to research, code and system agents that share a tool layer backed by memory; a critic either replans or releases the final response." />

</div>

---

## `>` Tech arsenal

<sub>Tools I have used to build, evaluate, automate, and ship products. The stack follows the problem—not the hype cycle.</sub>

<details open>
<summary><b>🤖 Agentic AI &amp; LLM</b></summary>
<br/>

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square&logo=groq&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Whisper](https://img.shields.io/badge/Whisper_STT-412991?style=flat-square&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Cloudflare Workers AI](https://img.shields.io/badge/Cloudflare_Workers_AI-F38020?style=flat-square&logo=cloudflare&logoColor=white)

`tool calling` · `function schemas` · `RAG` · `agent memory` · `multi-agent routing` · `reflection loops` · `prompt engineering`

</details>

<details>
<summary><b>⚙️ Backend &amp; APIs</b></summary>
<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![REST](https://img.shields.io/badge/REST_APIs-005571?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</details>

<details>
<summary><b>📊 Data &amp; Machine Learning</b></summary>
<br/>

![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=python&logoColor=white)

</details>

<details>
<summary><b>🎨 Frontend</b></summary>
<br/>

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

</details>

<details>
<summary><b>🗄️ Data Stores &amp; Tooling</b></summary>
<br/>

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</details>

---

## `>` Open-source signals

<sub>A compact view of public traction and project activity. The live report below provides the detailed signal.</sub>

<div align="center">

<!-- Flagship repo: DharamVeer970/Wilco. Its name is baked into the badge URLs
     below and into the language row further down. Renaming the repo means
     updating every one of those URLs together. -->

<img src="https://img.shields.io/github/followers/DharamVeer970?style=for-the-badge&logo=github&logoColor=white&label=Followers&labelColor=161b22&color=1f6feb" alt="GitHub followers" />
<img src="https://img.shields.io/github/stars/DharamVeer970/Wilco?style=for-the-badge&logo=github&logoColor=white&label=Wilco%20stars&labelColor=161b22&color=8957e5" alt="Stars on Wilco" />
<img src="https://img.shields.io/github/last-commit/DharamVeer970/Wilco?style=for-the-badge&logo=git&logoColor=white&label=Wilco%20last%20commit&labelColor=161b22&color=238636" alt="Wilco last commit" />

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=DharamVeer970&hide_border=true&background=0d1117&stroke=30363d&ring=8957e5&fire=1f6feb&currStreakLabel=8957e5&sideLabels=c9d1d9&dates=8b949e&currStreakNum=c9d1d9&sideNums=c9d1d9" />
  <img src="https://streak-stats.demolab.com?user=DharamVeer970&hide_border=true&ring=8957e5&fire=1f6feb&currStreakLabel=8957e5" height="165" alt="Contribution streak" />
</picture>

<br/><br/>

<sub><b>PRIMARY LANGUAGE PER PROJECT</b> — read live from the GitHub API</sub>

<br/>

<a href="https://github.com/DharamVeer970/Wilco"><img src="https://img.shields.io/github/languages/top/DharamVeer970/Wilco?style=flat-square&label=Wilco&labelColor=161b22&color=8957e5" alt="Top language in Wilco" /></a>
<a href="https://github.com/DharamVeer970/Self_Healing_Devops"><img src="https://img.shields.io/github/languages/top/DharamVeer970/Self_Healing_Devops?style=flat-square&label=Self-Healing%20DevOps&labelColor=161b22&color=8957e5" alt="Top language in Self-Healing DevOps Agent" /></a>
<a href="https://github.com/DharamVeer970/LinkedIN_Post_Automation"><img src="https://img.shields.io/github/languages/top/DharamVeer970/LinkedIN_Post_Automation?style=flat-square&label=LinkedIn%20Agent&labelColor=161b22&color=8957e5" alt="Top language in LinkedIn Post Automation" /></a>
<a href="https://github.com/DharamVeer970/Reels-aggregator"><img src="https://img.shields.io/github/languages/top/DharamVeer970/Reels-aggregator?style=flat-square&label=Reels%20Aggregator&labelColor=161b22&color=8957e5" alt="Top language in Reels Aggregator" /></a>
<a href="https://github.com/DharamVeer970/Todo_List"><img src="https://img.shields.io/github/languages/top/DharamVeer970/Todo_List?style=flat-square&label=Orbit%20To-Do&labelColor=161b22&color=8957e5" alt="Top language in Orbit To-Do" /></a>
<a href="https://github.com/DharamVeer970/Stock_management_system"><img src="https://img.shields.io/github/languages/top/DharamVeer970/Stock_management_system?style=flat-square&label=Stock%20System&labelColor=161b22&color=8957e5" alt="Top language in Stock Management System" /></a>

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=DharamVeer970&theme=github-compact&bg_color=0d1117&color=c9d1d9&line=8957e5&point=1f6feb&area=true&hide_border=true&custom_title=Dharam%20Veer%27s%20Contribution%20Graph" />
  <img src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=DharamVeer970&theme=github-light&line=8957e5&point=1f6feb&area=true&hide_border=true&custom_title=Dharam%20Veer%27s%20Contribution%20Graph" width="100%" alt="Contribution activity graph" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=DharamVeer970&theme=github_dark" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=DharamVeer970&theme=github" alt="GitHub stats" width="100%" />
</picture>

</div>

---

## `>` Live engineering signal

> This block is generated by a deterministic scheduled job ([`scripts/profile_agent.py`](scripts/profile_agent.py)).
> It queries the GitHub API daily, rewrites the section only when the underlying activity changes,
> and calls older work “last shipped” rather than pretending that it is current.

<!-- AGENT-LOG:START -->

### 🔦 Currently building — [`LinkedIN_Post_Automation`](https://github.com/DharamVeer970/LinkedIN_Post_Automation)

> Autonomous LinkedIn posting agent — LangGraph-orchestrated pipeline that generates unique AI content + images (Gemini + Cloudflare) and auto-publishes every 4 days via GitHub Actions.

`Python` · last push 26 Dec 2026

### 📡 Recent signals

| date | what |
|:--|:--|
| `26 Dec 2026` | pushed **3 commits** to [`LinkedIN_Post_Automation`](https://github.com/DharamVeer970/LinkedIN_Post_Automation) |

### 🧬 What I actually write

<sub>share of public projects by primary language · notebooks count as Python · tutorial and practice repos excluded</sub>

```text
Python      ██████████████████████░░░░░░░░░░░░   64.3%  9 projects
Java        █████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   14.3%  2 projects
CSS         ██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░    7.1%  1 project
JavaScript  ██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░    7.1%  1 project
TypeScript  ██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░    7.1%  1 project
```

<div align="right">

<sub>🤖 generated by <code>profile_agent.py</code> · 23 public repos · 1 star · data as of 26 Dec 2026</sub>

</div>

<!-- AGENT-LOG:END -->

---

## `>` What's next

<sub>What I am deliberately building depth in next—agent systems that earn autonomy through measurement and safeguards.</sub>

```yaml
now:
  - Wilco v2 — parallel tool execution + streaming voice responses
  - Multi-agent orchestrator with shared episodic memory
  - Publishing reusable MCP servers for local system control

learning:
  - Agent evaluation: how do you unit-test something non-deterministic?
  - Long-horizon memory — compaction, retrieval, forgetting
  - Cost-aware routing: cheapest model that still gets it right

open_to:
  - Agentic AI / LLM engineering roles
  - Collaborations on open-source agent tooling
```

---

## `>` Contribution graph, eaten

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DharamVeer970/DharamVeer970/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/DharamVeer970/DharamVeer970/output/github-snake.svg" />
  <img src="https://raw.githubusercontent.com/DharamVeer970/DharamVeer970/output/github-snake.svg" alt="Contribution snake animation" />
</picture>

</div>

---

<div align="center">

## `>` Let's build something autonomous

<p>Have a workflow that needs reliable tool use, sensible guardrails, or an agent that can verify its own work? I would love to hear about it.</p>

<a href="mailto:dharamveeer4@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/dharam-veer-657711226/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/DharamVeer970"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>

<br/><br/>

**⭐ Anything here useful? A star helps more than you'd think.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:238636,50:8957e5,100:1f6feb&height=120&section=footer" width="100%" alt="" />

</div>
