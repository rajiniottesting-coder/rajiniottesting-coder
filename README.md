# Hi, I'm Rajkumar 👋

**Technical Architect · Test Automation · AI/ML · Quantitative Finance**

I build production-grade systems at the intersection of software engineering, AI, and financial analysis. Here's what I'm working on:

---

## 🔭 Active Projects

### 📈 NSE/BSE Stock Analyser *(Public)*
> Automated Indian equity research engine

Fully automated daily screener that refreshes technical indicators for ~6,200 NSE/BSE ticker symbols active in the past week, then takes every stock traded that day — about 5,200, counting a company listed on both exchanges once — down to the top 100 through a 3-stage funnel, holds back its Gold picks when the market regime turns bearish, and emails an 8-sheet Excel dashboard every trading morning — with forensic fundamentals, headline-based news analysis, and real outcome tracking for every Gold pick.

**Stack**: Python · GitHub Actions · SQLite · pandas · openpyxl · LLM via OpenAI-compatible API · Gmail SMTP · Windows Task Scheduler (weekly local NSE data job)
**Highlights**:
- 15-condition Gold filter + market-regime gate (Nifty vs 20-day SMA with a tolerance band)
- 7 fair-value models (DCF, Graham, PE, PB, EV/EBITDA, DDM, PEG) blended into a composite fair value and margin of safety
- Stop-loss and target sized from each stock's own volatility (ATR) and volatility regime; risk-parity position sizing keeps each pick at or below ~1% portfolio risk
- LLM news analysis that keeps an insider, bulk-deal or regulatory flag only when the model quotes the headline behind it
- NSE pledge/promoter data from a weekly local fetch, used only while fresh (≤ 14 days) — an honest blank beats a stale number
- Outcome tracking with a parallel *shadow* trailing stop, so exit rules change on evidence, not intuition
- Altman Z · Beneish M · Piotroski F (approximated from free data) · Sharpe/Sortino/Calmar · survivorship audit
- Nearly 100 regression tests, green on Linux and Windows; new guards are verified to fail when their bug is reintroduced

**Status**: Live — runs every trading day; logic held steady while a clean outcome cohort builds up before the next tuning round

🔗 [View Repository](https://github.com/rajiniottesting-coder/Sharemarket_Analyser_tool)

---

### 🤖 Multi-Agent Test Automation Framework *(Private)*
> Six AI agents that take a Jira story to a reviewed, executed test pull request — and keep the existing tests right when the application changes

A reusable, application-agnostic framework. A new story goes from acceptance criteria to test cases, Playwright + BDD code, an AI code review, a browser run and a verdict on the Jira story. A story that **changes** behaviour first gets an impact analysis: which existing tests it breaks, ranked with evidence, for a person to decide. There is no orchestrator: each agent runs in its own CI job, state lives in Jira labels, marker comments and the pull request, and **a person approves at every gate** — the pipeline never merges its own code.

**Stack**: Python · Playwright · pytest-bdd · Page Object Model · any OpenAI-compatible LLM · Pydantic · Jira Cloud · GitHub Actions · Allure

#### The six agents

| # | Agent | What it does | Model calls |
|:-:|---|---|---|
| 0 | **Impact Analyst** | For a change story, finds the existing tests it affects through three layers — a structural code graph (scenario → step → page method → selector), word-overlap similarity, and model judgement that must cite a graph path or a verbatim step — then ranks them and opens an Impact Review. Hands the decisions over, opens a context-update PR for stale app notes, and undoes everything if the story's PR is closed unmerged. Also comments on every PR that changes page objects or the inventory, and turns nightly selector drift into an inventory-update PR | 2 to analyse, up to 2 for the context update; 0 on PR and drift checks |
| 1 | **Test Designer** | Drafts the fewest test cases that cover the story as Jira Test Case issues, with a coverage map naming the test that verifies each acceptance criterion; for a change story, revises approved tests in place and adds only what is missing | 1 |
| 2 | **Coder** | Plans the code, writes it one file at a time, grounded in real method signatures, behind a 37-check static validator gate with targeted repair, then opens the PR. Splices revised scenarios into the files that own them, fixes what a reviewer asks for (`/fix`), and drafts a missing page-object method when it has to refuse a story | 1 plan + 1 per file + 2 audits |
| 3 | **Reviewer** | Reviews only the changed lines; may block only by naming a concrete failure, which Agent 4's run on the same commit can refute | 1 |
| 4 | **Runner** | Runs the framework's unit suite, then the BDD tests in a real browser on the PR; runs all of `main` every night and raises one defect per test that fails twice | 0 |
| 5 | **Reporter** | Posts the verdict, failure evidence and the story's model cost to Jira; scores Agent 0's prediction (recall and precision) on change stories | 1 |

Measured: a clean new story takes **9 model calls (about $1.21)**; a change story with all six agents ran **13 calls ($1.54)**.

#### Features

**Change-impact analysis (Agent 0)**
- Impact Review where a person approves, rejects or retires each affected test; every revision is snapshotted and can be undone
- Deterministic ranking that can never place a test above the model's own verdict; verdicts with no real evidence are dropped
- Three triggers: change stories, pull requests touching page objects or the inventory, and the nightly drift report

**Code generation that has to prove itself**
- Plan-then-generate, one file at a time; a failure becomes a repair prompt naming the file and the rule, and only broken files are regenerated
- Every model reply parsed through a Pydantic schema (35 models); one repair attempt, then it stops before any side effect
- Every acceptance criterion must map to a step that can fail — a removed field needs a step proving it is gone
- Stories in flight never collide: a story waits rather than write a file another open PR is changing
- `ai-update` splices only changed scenarios; `ai-regenerate` rewrites a story's code on a fresh branch
- A refused story restarts by itself once a person merges the missing method or inventory entry

**A self-maintaining application inventory**
- Selectors captured by crawling the live app with Playwright, ranked in Playwright's recommended order, and measured on the page before they are written
- Nightly Inventory Health check: stale, ambiguous or missing selectors become an inventory-update PR; a page the server failed to serve is reported apart from real drift
- Missing pages explored and proposed as a PR; a selector that changed on `main` is healed before any defect is raised

**Running, reporting and operations**
- Browser runs take turns across PRs; flaky tests are retried once and named, never hidden; an application outage is reported apart from test failures
- Reports on GitHub Pages: Allure, a results history, a dashboard, a traceability matrix (story → criterion → test case → scenario → result → defect) and a PDF summary
- Per-story token and cost ledger on the Jira story; budgets per story ($8) and per day ($100) checked before every model call
- One pipeline health issue in Jira instead of watching the Actions tab: failing schedules, expiring credentials, outages, budget alerts
- 17 GitHub Actions workflows — agents on a business-hours schedule that start each other when work arrives, plus a sweeper, Done-on-merge, artifact cleanup and a prompt-regression check for prompt changes

**Built to be reused**
- Everything app-specific lives in config, the inventory JSON, app notes and one reference trio; onboarding a new app means editing configuration, never agent code
- Tracker and code host behind two Protocols (Jira and GitHub today), with the whole pipeline also tested against fakes of both
- About 5,200 offline unit tests, running in about a minute on all CPUs, including a guard that fails if any framework file names the application under test

**Engineering principles**: application-agnostic framework code, deterministic code deciding what the model only proposes, validator/repair loops, every fix proven live on a real story before it counts as done
**Status**: Active development — all six agents live and validated on a demo e-commerce application

🔗 [View Repository](https://github.com/rajiniottesting-coder/multi-agent-test-automation)

---

### 🧠 AI/ML Learning & Experimentation *(Private)*
> Coursework and machine-learning experiments

Coursework notebooks (Semester 1, Programming in AI) — Python, NumPy, pandas, matplotlib, image processing, classical ML with scikit-learn (regression, classification, PCA, clustering) and deep learning (an ANN on MNIST and an RNN on IMDB in TensorFlow; PyTorch networks trained on a Colab GPU) — plus data-visualisation experiments with seaborn and plotly, run in Jupyter and Google Colab.

**Stack**: Python · PyTorch · TensorFlow · scikit-learn · Jupyter
**Status**: Ongoing
*(Private repository — experimentation and learning workspace)*

---

## 🛠️ Tech Stack

**Languages**: Python · SQL
**AI/ML**: LLM integration (Claude, OpenAI-compatible APIs) · LangChain · TensorFlow · PyTorch · scikit-learn
**Test Automation**: Playwright · pytest · pytest-bdd · Allure · multi-agent pipelines · change-impact analysis · self-maintaining locator inventory · Jira Cloud
**Data & Finance**: pandas · SQLite · openpyxl · NSE/BSE market data
**DevOps**: GitHub Actions · CI/CD pipelines · branch protection · regression testing

---

## 📊 What I focus on

- **Institutional-quality engineering** — my production projects ship with regression tests, proper documentation, and production-grade error handling
- **AI-augmented workflows** — using LLMs not as toys but as production components, with guardrails that make their output verifiable
- **Honest measurement** — if a system produces numbers (stock picks, test results, model accuracy), those numbers must be verifiable and auditable

---

## 📫 Get in touch

- 💼 [LinkedIn](https://www.linkedin.com/in/raj-kumar-7b32ab21b)
- 📧 rajiniottesting@gmail.com
- 🐙 [GitHub](https://github.com/rajiniottesting-coder)

---

*The private learning repository is available for review on request — reach out via LinkedIn or email.*
