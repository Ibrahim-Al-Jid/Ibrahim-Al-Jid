# Ibrahim Hamdy

**I build AI agents and the production software around them.**

Cairo, Egypt · Final-year Data Science student, Helwan National University · Open to opportunities

[![Portfolio](https://img.shields.io/badge/Portfolio-ibrahim--al--jid.github.io-0ea5e9?style=for-the-badge&logo=githubpages&logoColor=white)](https://ibrahim-al-jid.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ibrahim_Hamdy-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ibrahim-al-jid)
[![Email](https://img.shields.io/badge/Email-ihamdy1552005@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ihamdy1552005@gmail.com)
[![العربية](https://img.shields.io/badge/%D8%A7%D9%84%D9%86%D8%B3%D8%AE%D8%A9-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-0ea5e9?style=for-the-badge)](README.ar.md)

---

## About

I design systems where LLMs are software components, not chat boxes: agents that plan, call tools, keep state, and are checked by tests and review gates before anything ships.

I build the whole product around them, from the agent orchestration and the API to the schema, the web or mobile client, and the Docker setup that runs it. I care about architecture that is documented, tested, and honest about what is finished.

**Start here:** [Portfolio](https://ibrahim-al-jid.github.io) · [Basira](https://github.com/Ibrahim-Al-Jid/Basira) · [TraceX](https://github.com/Ibrahim-Al-Jid/tracex) · [Machine Learning portfolio](https://github.com/Ibrahim-Al-Jid/Machine-Learning-Portfolio) · [Information Modeling portfolio](https://github.com/Ibrahim-Al-Jid/Information-Modeling-Portfolio)

## Building now: TraceX

An evidence-first security review tool for source code, built with a team. Give it a project and it runs registered analysers inside a sandbox; every finding points at the file, the line and the digest behind it, and every run publishes a coverage record that says what was read, what was skipped and why.

- **78 capabilities over 50 weaknesses, across 7 tools at pinned versions.** Semgrep, OSV-Scanner, Gitleaks and Trivy, plus in-house checks for request-to-sink flows, npm and PyPI packaging, and Dockerfile instructions.
- **A finding needs a locator that resolves** in the pinned snapshot. A candidate that cannot be pointed at evidence is not reported as a finding.
- **Coverage, not silence.** A check that did not run is recorded with its reason, so a partial run says so instead of looking clean.
- **GitHub App intake pins the source by digest**, so a review reads the version it reviewed, not whatever the branch holds now.
- **68 API operations, 31 of them mutating, 20 taking an idempotency key**, with a generated TypeScript client and an authorization matrix the tests drive route by route.
- **Three of the four phases are built.** The review product, the engine, and evidence beyond the source tree with the SARIF export are in. The fourth, the finding lifecycle and action, is specified and not built. Every item in the delivery chapter says whether it exists.
- **Stack:** Python, FastAPI, PostgreSQL, React, nginx, Docker. AGPL-3.0.

[Repository](https://github.com/Ibrahim-Al-Jid/tracex) · [Design blueprint](https://github.com/Ibrahim-Al-Jid/tracex/tree/main/docs/blueprint) · [Delivery chapter, the four phases](https://github.com/Ibrahim-Al-Jid/tracex/blob/main/docs/blueprint/07-delivery.md)

## Flagship: Basira

My graduation project. A multi-agent security-review workspace for web projects: point it at a repository ZIP, an HTML file, a HAR capture, an OpenAPI document, a configuration bundle or a saved ZAP report, follow the scan as the agents work, and get a report in Arabic or English.

- **Five LangGraph agent roles.** A coordinator routes the work, then planning, analysis, verification and reporting run it, with parallel branches that merge before verification.
- **114 defensive checks** in a documented catalog. Findings carry redacted evidence, line numbers, severity, and a fix.
- **Reports people can use.** Export to HTML in Arabic or English, JSON, and PDF.
- **A workspace, not a one-shot scan.** Scan comparison, comments, finding statuses, and local accounts with email and password.
- **Model-optional.** Choose the provider and model in settings. If the provider fails, the scan completes with local analysis.
- **Tested.** 617 backend tests pass and 24 skip on Linux with Python 3.13, plus 11 frontend tests, verified on 28 November 2026 at commit `8d5319c`.
- **Stack:** Python, LangGraph, PostgreSQL, SQLite, React, Vite.

[Repository](https://github.com/Ibrahim-Al-Jid/Basira) · [Arabic README](https://github.com/Ibrahim-Al-Jid/Basira/blob/main/README.ar.md)

## Selected projects

### AI and agents

| Project | What it is | Stack |
|---|---|---|
| [**mcp-trace-guard**](https://github.com/Ibrahim-Al-Jid/mcp-trace-guard) | Learned anomaly detection on MCP tool-call traces, built on a sandbox that records what real MCP servers do. Three detectors compared on held-out servers, including an offline rubric judge that needs no API key. The attack traces are synthetic and the README says so. | Python, MCP, PyTorch |
| **Warsha** (private) | A software company staffed by role-based agents that plan, build, review, test and open real pull requests, with permissions, budgets and a human merge gate enforced in code. Live 3D office UI. | Python, FastAPI, React, PostgreSQL + pgvector, Docker |
| [**Data-Analysis-Agent**](https://github.com/Ibrahim-Al-Jid/Data-Analysis-Agent) | Chat with a CSV: an AI analyst whose every number comes from a real Pandas tool result. | FastAPI, React, Pandas |
| [**ReMindly-Agent**](https://github.com/Ibrahim-Al-Jid/ReMindly-Agent) | Turns raw notes into structured Markdown, with streaming, validation and a quality review step. | FastAPI |

### Products

| Project | What it is | Stack |
|---|---|---|
| **Targo** (private) | Field-sales workspace for promoters and supervisors: enrollment and sessions, branches and targets, catalog and stock with traceable movements, location-aware attendance with shelf photos, performance reviews, and branded PDF and Excel reports. Promoter and supervisor apps, a supervisor web app and an Arabic owner console over one API. | Expo / React Native, React, Express, Prisma, PostgreSQL |
| [**Trendora Control Center**](https://github.com/Ibrahim-Al-Jid/Trendora-Control-Center) | Full-stack e-commerce: 131 tests, English and Arabic docs. | FastAPI, PostgreSQL, Redis, React, TypeScript, Docker Compose |
| **Student Management System** (private) | University administration across admissions, credit-hour registration, attendance, grading, advising, student services and finance, with role-based access and an Arabic and English interface. | FastAPI, React, TypeScript, PostgreSQL |
| **San3a** (private) | Handmade-crafts marketplace with a buyer storefront and an artisan portal: catalog, cart, cash-on-delivery orders, reviews and support. Arabic-first. | TypeScript, React, D1 / SQLite, R2 |

### Mobile, games and data engineering

| Project | What it is | Stack |
|---|---|---|
| [**Mashwar**](https://github.com/Ibrahim-Al-Jid/mashwar) | An offline Android delivery game set in Cairo. Drive a motorcycle, a tuk-tuk or a microbus, take customer orders and deliver them across the districts, with the metro as a system, a clock, traffic, fares, night and weather. No server, no account, no network, and the APK requests no permissions. Phases 1 to 6 are closed at v0.6.0 and the headless suite is 135 test files. | Godot 4.7.2, GDScript |
| [**nile-delta-flights**](https://github.com/Ibrahim-Al-Jid/nile-delta-flights) | Live aircraft traffic over Cairo and the Nile Delta. NiFi polls the OpenSky states endpoint every five minutes for one fixed bounding box and publishes one JSON message per aircraft to Kafka; Spark Structured Streaming prints, per five-minute window and origin country, the aircraft count with average altitude and velocity. 14 filter tests run over a saved real response. | NiFi, Kafka, Spark Structured Streaming, PySpark |
| [**cairo-public-transport**](https://github.com/ZeinbAhmed21/cairo-public-transport) | Team project: which Greater Cairo metro, monorail and bus stations the saved records can actually substantiate, with every source audited and the gaps named, plus a Streamlit dashboard. | Python, Streamlit |

### Data science and databases

| Project | What it is |
|---|---|
| [**Machine-Learning-Portfolio**](https://github.com/Ibrahim-Al-Jid/Machine-Learning-Portfolio) | Hub of 10 end-to-end ML projects across classification, regression, clustering, time series, NLP, fraud detection, recommenders, survival analysis, explainability and vision. Every result comes with a baseline. |
| [**Information-Modeling-Portfolio**](https://github.com/Ibrahim-Al-Jid/Information-Modeling-Portfolio) | Hub of 10 database design projects: a client's story, the E-R model, normalized relational tables, a working SQLite build, and the queries the client actually needs. |
| [**Catalog Doctor**](https://github.com/Ibrahim-Al-Jid/catalog-doctor), [**Margin Radar**](https://github.com/Ibrahim-Al-Jid/margin-radar), [**Bundle Builder**](https://github.com/Ibrahim-Al-Jid/bundle-builder) | Three tools that run on the real Olist catalog: audit what is broken, find the order lines where freight is larger than the price, and propose bundles customers already buy together. |
| [**power-bi-analytics-portfolio**](https://github.com/Ibrahim-Al-Jid/power-bi-analytics-portfolio) | Five Power BI projects with DAX measures, dashboards and written findings. |
| [**oracle-university-database**](https://github.com/Ibrahim-Al-Jid/oracle-university-database) | Oracle XE registration database in SQL and PL/SQL: triggers, auto grading, least-privilege users, 30 self-checking tests. |
| [**company-database-design**](https://github.com/Ibrahim-Al-Jid/company-database-design) | End-to-end design: ERD, relational mapping, T-SQL schema, seed data, 12 analytical queries. |

### Security and systems

| Project | What it is |
|---|---|
| [**hnu-secure-student-records-system**](https://github.com/Ibrahim-Al-Jid/hnu-secure-student-records-system) | Database-centric security: RBAC, multilevel security (Bell-LaPadula), AES-256, SHA2-256, stored-procedure-only access, auditing. |
| [**hnu-campus-network-packet-tracer**](https://github.com/Ibrahim-Al-Jid/hnu-campus-network-packet-tracer) | Four-building campus network in Cisco Packet Tracer: 12 VLANs, /26 subnets, RIP, Telnet management. |
| [**algorithm-problems-python**](https://github.com/Ibrahim-Al-Jid/algorithm-problems-python) | Ten classic problems with optimized solutions, complexity analysis and unit tests. |

### Team and coursework

| Project | What it is |
|---|---|
| [**rl-traffic-signal-control**](https://github.com/ZeinbAhmed21/rl-traffic-signal-control) | Team RL project on four connected intersections in a 2x2 SUMO grid: one parameter-shared PPO agent per junction plus a DQN comparison, with permutation importance and integrated gradients explaining the decisions. The honest result is in the README: the gain comes from the shortest legal cycle, and a three-line hand-written controller reproduces it. |
| [**newsgroups-text-classification**](https://github.com/Ibrahim-Al-Jid/newsgroups-text-classification) | 20-class text classification on a by-date split: 71.9% accuracy honestly, against 86.2% when headers are allowed to leak the answer. |

## Research in progress

Each of these states its own limits in its README, including where the data is simulated or a measurement is still missing.

| Project | Status |
|---|---|
| [**egycs-bench**](https://github.com/Ibrahim-Al-Jid/egycs-bench) | Benchmark for Egyptian Arabic and English code-switching speech recognition: term-level metric and an evaluation harness for open ASR models. Measured on a real Egyptian Arabic control set so far; code-switching clips do not exist yet. |
| [**receipt-extract-ar**](https://github.com/Ibrahim-Al-Jid/receipt-extract-ar) | Arabic and English receipt field extraction with calibrated confidence and an "abstain and ask" route. The CPU path runs end to end on real data. |
| [**produce-grade-eg**](https://github.com/Ibrahim-Al-Jid/produce-grade-eg) | Grading fruit and vegetables from phone photos. Robustness is tested on a synthetic degradation of public photos; real field photos and an expert-reviewed grade scale are still missing. |
| [**factory-planner**](https://github.com/Ibrahim-Al-Jid/factory-planner) | Predict-then-optimize production planning for small factories, learned durations feeding a CP-SAT solver. Simulation only so far, and the first result is negative. |

## How I work

- **Architecture first.** Each project has a living architecture document, written decisions, and a staged plan.
- **Rules in code, not in prompts.** Permissions, budgets and review gates are enforced by the system.
- **Coverage over clean claims.** A check that did not run, a phase that is not built and a test that did not execute are named, not left to look finished.
- **Tested and verified.** Tests and integration runs against real databases, with the commit and the command recorded in the README.
- **Honest about results.** Synthetic or simulated data is labelled as such, weak results are reported next to strong ones, and a missing measurement is named instead of filled in.
- **Bilingual.** English and Arabic documentation and interfaces, with proper RTL support.

## Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Multi-agent](https://img.shields.io/badge/Multi--agent_orchestration-0ea5e9?style=flat-square)
![LLM tool use](https://img.shields.io/badge/LLM_tool_use-0ea5e9?style=flat-square)
![RAG / pgvector](https://img.shields.io/badge/RAG_/_pgvector-0ea5e9?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native_/_Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Godot](https://img.shields.io/badge/Godot_4-478CBF?style=flat-square&logo=godotengine&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Spark](https://img.shields.io/badge/Spark_Structured_Streaming-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![NiFi](https://img.shields.io/badge/Apache_NiFi-728E9B?style=flat-square&logo=apachenifi&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

## Currently

- Building **TraceX**, an evidence-first security review tool, with a team.
- Building **Targo**, a field-sales workspace for promoters and supervisors.
- Building **Mashwar**, an offline Cairo delivery game in Godot, one phase at a time.
- Going deeper on multi-agent orchestration, evaluation, and long-term agent memory.

---

**Let's build something intelligent.** [LinkedIn](https://www.linkedin.com/in/ibrahim-al-jid) · [Email](mailto:ihamdy1552005@gmail.com) · [Portfolio](https://ibrahim-al-jid.github.io)
