# Ibrahim Hamdy

**AI engineer building LLM agent systems.** Cairo · graduating 2027 · open to internships and junior roles.

**[Portfolio →](https://ibrahim-al-jid.github.io/)** · [العربية](README.ar.md) · [Email](mailto:ihamdy1552005@gmail.com)

## What I do

A language model is one component among several here: it plans, calls tools, keeps state, and gets checked by tests and review gates before anything ships. That means the orchestration, the API behind it, the schema, the client, and the container that runs it.

- **Agent systems.** Multi-agent orchestration with tool use, state and review gates. Basira runs five LangGraph roles over a security review of web projects; TraceX reviews source code and makes every finding cite the file, line and digest behind it.
- **Evaluation.** I publish the number next to the baseline. On 283k real card transactions the fraud model reaches PR-AUC 0.803 and catches 76% of fraud at 0.8 precision.
- **Data and backends.** The API, the schema, the cache and the tests that hold them together. Trendora runs 131 passing backend tests; Targo runs 132 API test files in CI across one API and four clients.
- **Arabic interfaces.** Right to left treated as its own case, not a flipped layout. This profile and the portfolio both ship English and Arabic from one set of content.

## Selected projects

Five projects, each with the number it is measured by. The rest of the work is in the [archive](https://ibrahim-al-jid.github.io/#work) and in my [repositories](https://github.com/Ibrahim-Al-Jid?tab=repositories).

| Project | What it is | Number |
| --- | --- | --- |
| [Basira](https://github.com/Ibrahim-Al-Jid/Basira) | Multi-agent security review of web projects: five LangGraph roles, a 114-check catalog, reports in Arabic and English | 61.5% recall on a 13-file DVWA sample, static checks alone (development score) |
| [TraceX](https://github.com/Ibrahim-Al-Jid/tracex) | Evidence-first security review of source code: every finding points at the file, line and digest behind it | Three of four phases built; phase 4 specified, not built |
| Targo (private) | Field-sales platform: promoter and supervisor apps, a supervisor web app and an Arabic owner console over one API | 132 API test files in CI |
| [Credit Card Fraud Detection](https://github.com/Ibrahim-Al-Jid/credit-card-fraud-detection) | Fraud detection on 283k real transactions, 0.17% fraud rate, chronological split | PR-AUC 0.803, 76% recall at 0.8 precision |
| [Trendora Control Center](https://github.com/Ibrahim-Al-Jid/Trendora-Control-Center) | Full-stack e-commerce platform with English and Arabic docs and an admin console for operations | 131 tests |

Numbers checked against each project's repository on 31 December 2026. Trendora was built by a five-person team. Targo is private, with an architecture walkthrough on request.

## How I work

- Architecture first: a living document and written decisions per project.
- Rules in code, not in prompts: permissions, budgets and review gates are enforced by the system.
- Tests and CI on every commit, and each project states what was and was not run.
- Baselines and confidence intervals; leaks measured and removed.
- English and Arabic interfaces, with RTL handled properly.

## Research in progress

Each of these names its own limits in its README, including where the data is simulated or a measurement is missing.

- [egycs-bench](https://github.com/Ibrahim-Al-Jid/egycs-bench): benchmark for Egyptian Arabic and English code-switched speech. Only an Arabic control is measured so far.
- [receipt-extract-ar](https://github.com/Ibrahim-Al-Jid/receipt-extract-ar): Arabic and English receipt field extraction with calibrated confidence and an abstain-and-ask route.
- [produce-grade-eg](https://github.com/Ibrahim-Al-Jid/produce-grade-eg): tomato grading from phone photos, tested on a synthetic proxy. No field-condition result is claimed.
- [factory-planner](https://github.com/Ibrahim-Al-Jid/factory-planner): predict-then-optimize production planning on a simulation, and the first result is negative.

## Elsewhere

[Portfolio](https://ibrahim-al-jid.github.io/) · [LinkedIn](https://www.linkedin.com/in/ibrahim-al-jid) · [Email](mailto:ihamdy1552005@gmail.com)
