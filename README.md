<div align="center">

# Ibrahim Hamdy

<a href="https://github.com/Ibrahim-Al-Jid">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=900&color=0EA5E9&center=true&vCenter=true&width=720&lines=AI+Engineer;Evidence-first+security+review;Multi-agent+systems;Full-stack+products;Data+engineering;Tested%2C+documented%2C+shipped" alt="AI Engineer. Evidence-first security review. Multi-agent systems. Full-stack products. Data engineering. Tested, documented, shipped." />
</a>

**I build AI systems and the production software around them.**

Cairo, Egypt &nbsp;·&nbsp; Final-year Data Science student, Helwan National University &nbsp;·&nbsp; Open to opportunities

[![Portfolio](https://img.shields.io/badge/Portfolio-ibrahim--al--jid.github.io-0ea5e9?style=for-the-badge&logo=githubpages&logoColor=white)](https://ibrahim-al-jid.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ibrahim_Hamdy-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ibrahim-al-jid1)
[![Email](https://img.shields.io/badge/Email-ihamdy1552005@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ihamdy1552005@gmail.com)
[![العربية](https://img.shields.io/badge/%D8%A7%D9%84%D9%86%D8%B3%D8%AE%D8%A9-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-0ea5e9?style=for-the-badge)](README.ar.md)

</div>

---

## About

I design systems where LLMs are software components, not chat boxes: agents that plan, call tools, keep state, and are checked by tests and review gates before anything ships.

My work covers the whole product: agent orchestration, the API behind it, the database schema, the web or mobile client, and the Docker setup that runs it. Lately that has meant security review tooling, a field-sales platform, an Android game, and a streaming data pipeline. I care about architecture that is documented, tested, and honest about what is finished.

## Building now: TraceX

An evidence-first security review tool for source code, built with a team. Give it a project and it runs registered analysers inside a sandbox; every finding points at the file, the line and the digest behind it, and every run publishes a coverage record that says what was read, what was skipped and why.

<div align="center">
  <img src="assets/tracex-flow.svg" alt="TraceX pipeline: source, plan, run, evidence, coverage, report" width="100%" />
</div>

- **78 capabilities over 50 weaknesses**, running 7 tools at pinned versions: Semgrep, OSV-Scanner, Gitleaks, Trivy, Dockerfile checks and two in-house analysers for request-to-sink flows and npm/PyPI packaging.
- **A finding needs a locator that resolves** in the pinned snapshot. A candidate that cannot be pointed at evidence is not reported as a finding.
- **Coverage, not silence.** A check that did not run is recorded with its reason, so a partial run says so instead of looking clean.
- **60 API operations**, 27 of them mutating, 17 taking an idempotency key, with a generated TypeScript client and an authorization matrix the tests drive route by route.
- **Phases 1 and 2 are delivered** (the review product and the engine). Phases 3 and 4 are specified in the blueprint and not built, and the delivery chapter says so per item.
- **Stack:** Python, FastAPI, PostgreSQL, React, Semgrep, OSV-Scanner, Gitleaks, Trivy, Docker. AGPL-3.0.

[Repository](https://github.com/Ibrahim-Al-Jid/tracex) &nbsp;·&nbsp; [Design blueprint](https://github.com/Ibrahim-Al-Jid/tracex/tree/main/docs/blueprint)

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

### Products

| Project | What it is | Stack |
|---|---|---|
| **Targo** (private) | Field-sales workspace for promoters and supervisors: enrollment and sessions, branches and targets, catalog and stock with traceable movements, location-aware attendance with shelf photos, performance reviews, and branded PDF and Excel reports. Promoter and supervisor mobile apps, a supervisor web app and an Arabic owner console over one API. 132 API test files in CI, 284 promoter and 264 supervisor-mobile unit tests, the Docker stack smoke-tested on 3 December 2026. | Expo / React Native, React, Express, Prisma, PostgreSQL |
| [**Trendora Control Center**](https://github.com/Ibrahim-Al-Jid/Trendora-Control-Center) | Full-stack e-commerce platform with 131 tests and English and Arabic docs. | FastAPI, PostgreSQL, Redis, React, TypeScript, Docker Compose |
| **Student Management System** (private) | University administration: admissions, credit-hour registration, attendance, grading, finance. Eight roles with server-enforced permissions, Arabic/English with RTL, MFA, background workers. | FastAPI, SQLAlchemy, React 19, TypeScript, PostgreSQL, nginx |
| **San3a** (private) | Handmade-crafts marketplace with a buyer storefront and an artisan portal: catalog, cart, cash-on-delivery orders, reviews, and support. Arabic-first. | TypeScript, React, D1 / SQLite, R2 |

### Mobile and games

| Project | What it is | Stack |
|---|---|---|
| [**Mashwar**](https://github.com/Ibrahim-Al-Jid/mashwar) | An offline Android delivery game set in Cairo. Drive a motorcycle, a tuk-tuk or a microbus, take customer orders and deliver them across the districts, with the metro as a system, a clock, traffic, fares, night and weather. No server, no account, no network, and the APK requests no permissions. Phases 1 to 6 are closed at v0.6.0 and the headless suite is 135 test files; phases 7 to 10 cover audio, onboarding and accessibility, the phone, and release. | Godot 4.7.2, GDScript |

### AI and agents

| Project | What it is | Stack |
|---|---|---|
| [**mcp-trace-guard**](https://github.com/Ibrahim-Al-Jid/mcp-trace-guard) | Anomaly detection on MCP tool-call traces, built on a sandbox that runs real MCP servers. Three detectors compared on held-out servers, including an offline rubric judge that needs no API key. | Python, MCP, PyTorch |
| **Warsha** (private) | An AI software company simulation. Role-based agents (CEO, engineers, reviewers, QA) plan, build, review, test, and open real pull requests, with permissions, budgets, and a human merge gate enforced in code. Live 3D office UI. | Python, FastAPI, LangGraph, PostgreSQL + pgvector, React, Docker |
| [**Data-Analysis-Agent**](https://github.com/Ibrahim-Al-Jid/Data-Analysis-Agent) | Chat with a CSV. An AI analyst whose every number comes from a real Pandas tool result. | FastAPI, React, Pandas |
| [**ReMindly-Agent**](https://github.com/Ibrahim-Al-Jid/ReMindly-Agent) | Turns raw notes into structured Markdown, with streaming, validation, and a quality review step. | FastAPI |
| [**robot-delivery-dqn**](https://github.com/Ibrahim-Al-Jid/robot-delivery-dqn) | A 6x6 grid-world delivery game with two Deep Q-Network agents trained to play it. | Python, PyTorch, Tkinter |

### Data engineering

| Project | What it is | Stack |
|---|---|---|
| [**nile-delta-flights**](https://github.com/Ibrahim-Al-Jid/nile-delta-flights) | Live aircraft traffic over Cairo and the Nile Delta. NiFi polls the OpenSky Network states endpoint every five minutes for a fixed bounding box, keeps the airborne records and publishes one JSON message per aircraft to Kafka; Spark Structured Streaming reads the topic and prints, per five-minute window and origin country, the aircraft count with average altitude and velocity. A saved real OpenSky response drives an offline demo, and 14 filter tests run over it. | NiFi, Kafka, Spark Structured Streaming, PySpark |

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

### Team and coursework

| Project | What it is |
|---|---|
| [**rl-traffic-signal-control**](https://github.com/ZeinbAhmed21/rl-traffic-signal-control) | A team RL course project on four connected intersections in a 2x2 SUMO grid, one parameter-shared PPO agent per junction plus a DQN comparison, with permutation importance and integrated gradients explaining the decisions. The honest result is in the README: the gain comes from the shortest legal cycle, and a hand-written three-line controller reproduces it, so the write-up says the failure is in the learner rather than in the environment. |
| [**newsgroups-text-classification**](https://github.com/Ibrahim-Al-Jid/newsgroups-text-classification) | 20-class text classification with a by-date split, cross-validated model choice, and a measured header leak (86% against 72% honest). |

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
![Godot](https://img.shields.io/badge/Godot_4-478CBF?style=flat-square&logo=godotengine&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Spark](https://img.shields.io/badge/Spark_Structured_Streaming-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![NiFi](https://img.shields.io/badge/Apache_NiFi-728E9B?style=flat-square&logo=apachenifi&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

## How I work

- **Architecture first.** Each project has a living architecture document, written decisions, and a staged plan.
- **Rules in code, not in prompts.** Permissions, budgets, and review gates are enforced by the system.
- **Coverage over clean claims.** A check that did not run, a phase that is not built and a test that did not execute are named, not left to look finished.
- **Tested and verified.** Tests and integration runs against real databases, with the commit and the command recorded in the README.
- **Honest about results.** Synthetic or simulated data is labeled as such, weak results are reported next to strong ones, and a missing measurement is named instead of filled in.
- **Bilingual.** English and Arabic documentation and interfaces, with proper RTL support.

## Activity

<div align="center">
  <img src="https://streak-stats.demolab.com?user=Ibrahim-Al-Jid&background=0F172A&hide_border=true&ring=0EA5E9&fire=0EA5E9&currStreakLabel=0EA5E9&currStreakNum=E2E8F0&sideNums=E2E8F0&sideLabels=94A3B8&dates=64748B" alt="GitHub contribution streak" height="170" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ibrahim-Al-Jid&layout=compact&hide_border=true&bg_color=0f172a&title_color=0ea5e9&text_color=e2e8f0&langs_count=8" alt="Most used languages" height="170" />
</div>

## Currently

- Building **TraceX**, an evidence-first security review tool, with a team.
- Building **Targo**, a field-sales workspace for promoters and supervisors.
- Building **Mashwar**, an offline Cairo delivery game in Godot, one phase at a time.
- Going deeper on multi-agent orchestration, evaluation, and long-term agent memory.

<div align="center">

---

**Let's build something intelligent.** &nbsp; [LinkedIn](https://www.linkedin.com/in/ibrahim-al-jid1) · [Email](mailto:ihamdy1552005@gmail.com) · [Portfolio](https://ibrahim-al-jid.github.io)

</div>
