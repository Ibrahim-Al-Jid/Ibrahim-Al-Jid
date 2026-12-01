<div align="center">

# Ibrahim Hamdy

<a href="https://github.com/Ibrahim-Al-Jid">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=900&color=0EA5E9&center=true&vCenter=true&width=720&lines=AI+Engineer;I+build+multi-agent+systems;Security-review+agents+with+Basira;Backend+%C2%B7+Frontend+%C2%B7+Data+%C2%B7+DevOps;Tested%2C+documented%2C+shipped" alt="AI Engineer. I build multi-agent systems. Backend, frontend, data, DevOps. Tested, documented, shipped." />
</a>

**I build AI agents and the production software around them.**

Cairo, Egypt &nbsp;·&nbsp; Final-year Data Science student, Helwan National University &nbsp;·&nbsp; Open to opportunities

[![Portfolio](https://img.shields.io/badge/Portfolio-ibrahim--al--jid.github.io-0ea5e9?style=for-the-badge&logo=githubpages&logoColor=white)](https://ibrahim-al-jid.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ibrahim_Hamdy-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ibrahim-al-jid1)
[![Email](https://img.shields.io/badge/Email-ihamdy1552005@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ihamdy1552005@gmail.com)
[![العربية](https://img.shields.io/badge/%D8%A7%D9%84%D9%86%D8%B3%D8%AE%D8%A9-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-0ea5e9?style=for-the-badge)](README.ar.md)

</div>

---

## About

I design systems where LLMs are software components, not chat boxes: agents that plan, call tools, keep state, and are checked by tests and review gates before anything ships.

My work covers the whole product: agent orchestration, the API behind it, the database schema, the web or mobile client, and the Docker setup that runs it. I care about architecture that is documented, tested, and honest about what is finished.

## Flagship: Basira

A multi-agent security-review workspace for web projects. Point it at a repository ZIP, an HTML file, a HAR capture, an OpenAPI document, a configuration bundle or a saved ZAP report, follow the scan as the agents work, and get a report in Arabic or English.

<div align="center">
  <img src="assets/basira-flow.svg" alt="Basira pipeline: input, coordinator, planning, analysis, verification, reporting, report" width="100%" />
</div>

- **114 defensive checks** in a documented catalog. Findings carry redacted evidence, line numbers, severity, and a fix.
- **Live scan view.** Follow each agent role as it runs, or use the step-by-step presenter to reveal findings one at a time.
- **Reports people can use.** Export to HTML (Arabic or English), JSON, PDF, and SARIF.
- **Model-optional.** Choose the provider and model in settings. If the provider fails, the scan completes with local analysis.
- **Tested.** 617 backend tests pass and 24 skip on Linux with Python 3.13, plus 11 frontend tests, verified on 28 November 2026 at commit `8d5319c`.
- **Stack:** Python, LangGraph, PostgreSQL, SQLite, React, Vite.

[Repository](https://github.com/Ibrahim-Al-Jid/Basira) &nbsp;·&nbsp; [Arabic README](https://github.com/Ibrahim-Al-Jid/Basira/blob/main/README.ar.md)

## Selected projects

### AI and agents

| Project | What it is | Stack |
|---|---|---|
| [**mcp-trace-guard**](https://github.com/Ibrahim-Al-Jid/mcp-trace-guard) | Anomaly detection on MCP tool-call traces, built on a sandbox that runs real MCP servers. Three detectors compared on held-out servers, including an offline rubric judge that needs no API key. | Python, MCP, PyTorch |
| **Warsha** (private) | An AI software company simulation. Role-based agents (CEO, engineers, reviewers, QA) plan, build, review, test, and open real pull requests, with permissions, budgets, and a human merge gate enforced in code. Live 3D office UI. | Python, FastAPI, LangGraph, PostgreSQL + pgvector, React, Docker |
| [**Data-Analysis-Agent**](https://github.com/Ibrahim-Al-Jid/Data-Analysis-Agent) | Chat with a CSV. An AI analyst whose every number comes from a real Pandas tool result. | FastAPI, React, Pandas |
| [**ReMindly-Agent**](https://github.com/Ibrahim-Al-Jid/ReMindly-Agent) | Turns raw notes into structured Markdown, with streaming, validation, and a quality review step. | FastAPI |
| [**robot-delivery-dqn**](https://github.com/Ibrahim-Al-Jid/robot-delivery-dqn) | A 6x6 grid-world delivery game with two Deep Q-Network agents trained to play it. | Python, PyTorch, Tkinter |

### Full-stack products

| Project | What it is | Stack |
|---|---|---|
| [**Trendora Control Center**](https://github.com/Ibrahim-Al-Jid/Trendora-Control-Center) | Full-stack e-commerce platform with 131 tests and English and Arabic docs. | FastAPI, PostgreSQL, Redis, React, TypeScript, Docker Compose |
| **Student Management System** (private) | University administration: admissions, credit-hour registration, attendance, grading, finance. Eight roles with server-enforced permissions, Arabic/English with RTL, MFA, background workers. | FastAPI, SQLAlchemy, React 19, TypeScript, PostgreSQL, nginx |
| **Voltex** (private) | Field-sales platform: sales, inventory, attendance, performance. Promoter and supervisor mobile apps, a supervisor web dashboard, one shared API. | Expo / React Native, React, Express, Prisma, PostgreSQL |
| **San3a** (private) | Handmade-crafts marketplace with a buyer storefront and an artisan portal: catalog, cart, cash-on-delivery orders, reviews, and support. Arabic-first. | TypeScript, React, D1 / SQLite, R2 |

### Data science and databases

| Project | What it is |
|---|---|
| [**Machine-Learning-Portfolio**](https://github.com/Ibrahim-Al-Jid/Machine-Learning-Portfolio) | Hub of 10 end-to-end ML projects across classification, regression, clustering, time series, NLP, fraud detection, recommenders, survival analysis, explainability and vision. Every result comes with a baseline. |
| [**Information-Modeling-Portfolio**](https://github.com/Ibrahim-Al-Jid/Information-Modeling-Portfolio) | Hub of 10 database design projects: a client's story, the E-R model, normalized relational tables, a working SQLite build, and the queries the client actually needs. |
| [**power-bi-analytics-portfolio**](https://github.com/Ibrahim-Al-Jid/power-bi-analytics-portfolio) | Five Power BI projects with DAX measures, dashboards, and written findings. |
| [**oracle-university-database**](https://github.com/Ibrahim-Al-Jid/oracle-university-database) | Oracle XE registration database in SQL and PL/SQL: triggers, auto grading, least-privilege users, 30 self-checking tests. |
| [**company-database-design**](https://github.com/Ibrahim-Al-Jid/company-database-design) | End-to-end design: ERD, relational mapping, T-SQL schema, seed data, 12 analytical queries. |

### Security and systems

| Project | What it is |
|---|---|
| [**hnu-secure-student-records-system**](https://github.com/Ibrahim-Al-Jid/hnu-secure-student-records-system) | Database-centric security: RBAC, multilevel security (Bell-LaPadula), AES-256, SHA2-256, stored-procedure-only access, auditing. |
| [**hnu-campus-network-packet-tracer**](https://github.com/Ibrahim-Al-Jid/hnu-campus-network-packet-tracer) | Four-building campus network in Cisco Packet Tracer: 12 VLANs, /26 subnets, RIP, Telnet management. |
| [**algorithm-problems-python**](https://github.com/Ibrahim-Al-Jid/algorithm-problems-python) | Ten classic problems with optimized solutions, complexity analysis, and unit tests. |

## Research in progress

Each of these states its own limits in its README, including where the data is simulated or a measurement is still missing.

| Project | Status |
|---|---|
| [**egycs-bench**](https://github.com/Ibrahim-Al-Jid/egycs-bench) | Benchmark for Egyptian Arabic and English code-switching speech recognition: term-level metric and an evaluation harness for open ASR models. Measured on a real Egyptian Arabic control set so far; code-switching clips do not exist yet. |
| [**receipt-extract-ar**](https://github.com/Ibrahim-Al-Jid/receipt-extract-ar) | Arabic and English receipt field extraction with calibrated confidence and an "abstain and ask" route. CPU path runs end to end on real data. |
| [**produce-grade-eg**](https://github.com/Ibrahim-Al-Jid/produce-grade-eg) | Grading fruit and vegetables from phone photos. Robustness is tested on a synthetic degradation of public photos; real field photos and an expert-reviewed grade scale are still missing. |
| [**factory-planner**](https://github.com/Ibrahim-Al-Jid/factory-planner) | Predict-then-optimize production planning for small factories, learned durations feeding a CP-SAT solver. Simulation only so far, and the first result is negative. |

## Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=python,fastapi,nodejs,express,postgres,sqlite,redis,prisma&perline=9" alt="Python, FastAPI, Node.js, Express, PostgreSQL, SQLite, Redis, Prisma" /><br />
  <img src="https://skillicons.dev/icons?i=ts,react,vite,tailwind,docker,nginx,githubactions,git&perline=9" alt="TypeScript, React, Vite, Tailwind, Docker, nginx, GitHub Actions, Git" />
</p>

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Multi-agent](https://img.shields.io/badge/Multi--agent_orchestration-0ea5e9?style=flat-square)
![LLM tool use](https://img.shields.io/badge/LLM_tool_use-0ea5e9?style=flat-square)
![RAG / pgvector](https://img.shields.io/badge/RAG_/_pgvector-0ea5e9?style=flat-square)
![React Native](https://img.shields.io/badge/React_Native_/_Expo-000020?style=flat-square&logo=expo&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

## How I work

- **Architecture first.** Each project has a living architecture document, written decisions, and a staged plan.
- **Rules in code, not in prompts.** Permissions, budgets, and review gates are enforced by the system.
- **Tested and verified.** Tests and integration runs against real databases, with the commit and the command recorded in the README.
- **Honest about results.** Synthetic or simulated data is labeled as such, weak results are reported next to strong ones, and a missing measurement is named instead of filled in.
- **Bilingual.** English and Arabic documentation and interfaces, with proper RTL support.

## Activity

<div align="center">
  <img src="https://streak-stats.demolab.com?user=Ibrahim-Al-Jid&background=0F172A&hide_border=true&ring=0EA5E9&fire=0EA5E9&currStreakLabel=0EA5E9&currStreakNum=E2E8F0&sideNums=E2E8F0&sideLabels=94A3B8&dates=64748B" alt="GitHub contribution streak" height="170" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ibrahim-Al-Jid&layout=compact&hide_border=true&bg_color=0f172a&title_color=0ea5e9&text_color=e2e8f0&langs_count=8" alt="Most used languages" height="170" />
</div>

## Currently

- Building a private security-review product: scan a repository ZIP or a GitHub repository with Semgrep, OSV and model review, then produce a report with confidence and suggested fixes.
- Finishing the **Information Modeling** set: ten database projects, each with its own repository and documentation.
- Going deeper on multi-agent orchestration, evaluation, and long-term agent memory.

<div align="center">

---

**Let's build something intelligent.** &nbsp; [LinkedIn](https://www.linkedin.com/in/ibrahim-al-jid1) · [Email](mailto:ihamdy1552005@gmail.com) · [Portfolio](https://ibrahim-al-jid.github.io)

</div>
