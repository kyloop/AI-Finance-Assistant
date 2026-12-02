# Finnie — AI Finance Assistant

Finnie is a multi-agent personal-finance education assistant. A **React** (Vite + TypeScript) frontend talks to a
**FastAPI** backend with a **SQLite** database (or Turso). Chat runs through a **LangGraph** workflow of eight agents
plus routing, guard and checking steps; answers come from a **Qdrant** knowledge base of Wikipedia pages and our own tax
notes, live Yahoo Finance data, Wikipedia and (as a last resort) the web. Calculations are always done in Python, never
by the LLM. Finnie explains and looks things up; it gives no personal advice and never changes your data from the chat.

[spec.md](spec.md) is the product spec; [mds/](mds/README.md) holds the design decision records and the measurements
behind them (see [Metrics and evaluations](#metrics-and-evaluations)).

**Slides:** [presentation/finnie-overview.pptx](presentation/finnie-overview.pptx) is a 23-slide overview of Finnie:
what it does, the architecture and the question-to-answer flow, the eight agents, how the Calculator, News and Tax
agents work, the knowledge base and the evaluation results, how it runs in production and what comes next.

## Current setup

| | |
|---|---|
| LLM | OpenAI (the key in `.env`; `llm.provider: auto` picks the first of Anthropic, OpenAI, Gemini whose key is set). The **Calculator** runs on **`gpt-4o`** (`llm.role_models.calc` in `config.yaml`, since 2026-11-27); every other step on **`gpt-4o-mini`** (`llm.models.openai`) |
| Without a key | *Basic mode*: keyword router, Wikipedia excerpts and the Python calculators. Every LLM step has a non-LLM path |
| Knowledge base | Qdrant Cloud collection **`finnie_kb`** (local embedded Qdrant at `src/data/qdrant/` when `QDRANT_CLUSTER_ENDPOINT` is unset): **664 documents, 13,279 chunks**, one chunk per section, split only above **250 tokens**, embedded with `BAAI/bge-small-en-v1.5` (fastembed). Categories: basics, bonds, stocks, etfs-and-mutual-funds, taxes-and-accounts, retirement, tax-notes ([RAG data design §7](mds/rag-data-design.md#7-current-index)) |
| Other collections | `finnie_news` (news stories, refreshed every 15 min by a background poller) and `finnie_symbols` (every US-listed stock and ETF, plus currencies, crypto, commodities, rates, indices and sectors) |
| Tax scope | **US federal income tax only**, tax years 2025 and 2026 (`src/data/tax_rules.yaml`); the tax categories of the knowledge base keep US sections only (`rag.us_only`) |
| Market data | Yahoo Finance through yfinance, cached in SQLite (bundled sample data in `src/data/mock_market/` as the offline fallback); a Yahoo WebSocket stream for live prices |
| Web search | Tavily, Research's last resort and the News agent's fallback (needs `TAVILY_API_KEY`) |
| Tracing | Langfuse, one trace per chat turn with personal fields masked (needs the `LANGFUSE_*` keys) |

## Run

One command starts both servers (backend :8000, frontend :5173); Ctrl+C stops both. It uses `.venv/bin` for Python
**and Node**, installs the frontend packages if missing and seeds `finnie.db` if it doesn't exist:

```bash
./dev.sh
```

First-time setup needs **Python 3.11 or newer**. On a Mac, `python3` may be Apple's 3.9 and `python` may not exist,
so check with `python3 --version` and, if it's older than 3.11, install a newer one (e.g. `brew install python@3.12`)
and create the virtualenv with it. Node is installed into the virtualenv with nodeenv:

```bash
python3.12 -m venv .venv && source .venv/bin/activate   # any Python 3.11+; after activation `python` is that version
pip install -r requirements.txt       # includes langchain-openai; see the key table below for other providers
pip install nodeenv && nodeenv -p     # puts node and npm in .venv/bin, which dev.sh expects
cp .env.example .env                  # then fill in the keys you have (all optional, see below)
python -m scripts.seed_db             # creates finnie.db (or the Turso database), seeds glossary + KB metadata; idempotent
```

**Knowledge base.** The proof-of-concept vector database (the `finnie_kb`, `finnie_news` and `finnie_symbols`
collections) is hosted on **Qdrant Cloud** and is used when `QDRANT_CLUSTER_ENDPOINT` and `QDRANT_CLUSTER_API_KEY` are
in `.env`. It is not in this repository. Without those keys, build a local copy once before relying on knowledge-base
answers; it goes to `src/data/qdrant/`, and the app must be stopped while it builds:

```bash
python -m src.rag.build_index         # downloads the Wikipedia pages in src/data/kb_topics.yaml, chunks, embeds (several minutes)
python -m src.rag.build_tickers       # the ticker and company-name directory (finnie_symbols)
```

Until then the app still runs, but the Q&A and Tax agents answer from live Wikipedia instead of the knowledge base.
The news collection fills itself while the app runs.

Or run the two servers in separate terminals:

```bash
uvicorn src.api.main:app --reload     # http://localhost:8000/docs
cd frontend && npm install && npm run dev   # http://localhost:5173 (proxies /api -> :8000)
```

Checks:

```bash
pytest                                # all backend tests, offline and LLM-free (tests/conftest.py)
cd frontend && npm run build          # tsc --noEmit + vite build; the only frontend check
```

### Keys and settings (`.env`)

Copy [.env.example](.env.example) to `.env` to start. Everything is optional; without any key the app runs in basic
mode. All tunables (cache TTLs, RAG
thresholds, risk-profile returns, feature flags) are in `config.yaml`.

| Variable | What it turns on |
|---|---|
| `OPENAI_API_KEY` | LLM through `langchain-openai` (in requirements.txt) |
| `ANTHROPIC_API_KEY` / `GOOGLE_API_KEY` | LLM through `langchain-anthropic` / `langchain-google-genai` (install the package yourself) |
| `QDRANT_CLUSTER_ENDPOINT`, `QDRANT_CLUSTER_API_KEY` | Qdrant Cloud instead of the local embedded store |
| `TAVILY_API_KEY` | Web search for Research and News |
| `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_BASE_URL` | Langfuse tracing |
| `TURSO_DATABASE_URL` + `TURSO_AUTH_TOKEN` (or `TURSO_API_KEY`) | Remote Turso database through the pure-Python driver in `src/db/turso_http.py`; the market cache then stays in a local `market_cache.db` (`MARKET_CACHE_URL` overrides) |
| `DATABASE_URL` | Any other SQLAlchemy URL instead of `finnie.db` |
| `CORS_ORIGINS` | Origins allowed to call the API, comma-separated (default `http://localhost:5173`) |

### Knowledge base and indexes

```bash
python -m src.rag.build_index         # (re)build finnie_kb for rag.categories in config.yaml
python -m src.rag.build_tickers       # refresh the ticker directory (mds/ticker-index.md) and finnie_symbols
python -m scripts.market_symbols      # dry run of the market list (src/data/markets.yaml); --check-news, --write, --verify
python -m src.kb.ingest --dry-run     # Wikipedia ingest for the knowledge-base pages
```

A category is added to `rag.categories` only after its token statistics and retrieval test are recorded in `mds/`.
With the local embedded store only one process may open it at a time, so stop the app before `build_index`.

### Secret scanning (pre-commit)

API keys live only in `.env`, which is gitignored. A pre-commit hook in `.githooks/` runs
[gitleaks](https://github.com/gitleaks/gitleaks) on the staged changes and blocks a commit that contains a key, token,
private key or password. It runs locally and offline. Enable it once per clone:

```bash
brew install gitleaks                 # or a release binary from github.com/gitleaks/gitleaks/releases
git config core.hooksPath .githooks
gitleaks git . --redact               # optional: scan the whole history
```

A false positive can be listed by its fingerprint in `.gitleaksignore`.

## Layout

| Path | Purpose |
|---|---|
| `src/api/` | FastAPI app; routers under `/api`: sessions, chat (incl. the NDJSON stream), portfolio, market (quotes, history, news, fund and stock research, market boards, live price WebSocket), goals, knowledge |
| `src/workflow/` | The LangGraph chat workflow: `graph.py` (wiring + UI layout), `nodes.py` (every agent and step), router, proofread context, topic memory, and the Calculator, Tax, Market and News helpers ([agent code map](mds/agent-code-map.md)) |
| `src/core/` | Config, LLM provider, Python calculators and calculation-plan engine, income tax, cached market service, market boards, portfolio data, Tavily, article reader, Langfuse tracing |
| `src/rag/` | Knowledge-base cleaning, section chunker, Qdrant build and search; the news index and the symbol directory |
| `src/kb/` | Live Wikipedia client (Research's first lookup) and page ingest |
| `src/db/` | SQLAlchemy models: sessions, profiles, conversations, messages, topics, portfolios/holdings, goals, market cache, KB metadata, glossary, aliases; the Turso driver |
| `src/data/` | Tax rules, our own tax notes, market list, sample portfolios, mock market data, raw Wikipedia pages |
| `frontend/` | React app: Portfolio, Live Market, Research and Goals tabs, a chat dock with the agent-flow panel, and a profile sidebar |
| `scripts/` | Database seed, knowledge-base statistics and every evaluation in [Metrics and evaluations](#metrics-and-evaluations) |
| `tests/` | pytest suite; fixtures in `tests/data/` (KB and news snapshots, eval question sets) |

## Portfolio tab

The user's holdings and one report on them (`GET /api/sessions/{id}/portfolio/analysis`), computed in Python with no LLM.
The Portfolio agent answers chat questions from the same functions, so the tab and the chat give the same numbers. Details
and limits of each metric are in [Portfolio agent: data needs](mds/agent-portfolio-agent.md).

**What the user enters** (`GET` / `PUT /api/sessions/{id}/portfolio`; typed into the table, uploaded as a CSV with the
columns `ticker, shares[, cost_basis, purchase_date]`, or loaded from the balanced or tech-heavy sample):

| Field | Required | Used for |
|---|---|---|
| Ticker | yes | Price, asset type, sectors and fees. `CASH` (or a money-market fund such as `SPAXX`) counts at $1 a share |
| Shares | yes, above 0 | Value of the holding |
| Cost basis / share | no | Gain / loss and total return. Without it those show "n/a" for the holding |
| Purchase date | no | The day performance starts counting the holding. Left empty, the field shows `01-01-2026` and that date is used (`portfolio.default_purchase_date` in `config.yaml`) |

**Where the market data comes from** (the cached market service: Yahoo through yfinance, with the bundled sample
instruments as the offline fallback; `src/core/portfolio_data.py`):
- *Price and previous close*: the quote of each holding. The "Prices" badge shows the least fresh quote used.
- *Asset type, sectors and fees*: the bundled record when there is one, otherwise the Yahoo fund profile (what the fund
  mostly holds decides whether it is a bond, cash, real estate, international, thematic or broad stock fund), otherwise
  the stock profile. A ticker that cannot be priced or classified is skipped and listed in a warning.
- *Daily closes*: for each holding and the benchmark (`portfolio.benchmark`, the S&P 500), going back to the earliest
  purchase date, 10 years at most.
- *Dividends*: the payments of the last 12 months from each holding's stock profile.

**What the report shows** (`analyze_portfolio` and `portfolio_performance` in `src/core/calculators.py`):
- *Summary cards*: total value; total return (value against cost basis, for the holdings that have one); today's change
  (each holding against its previous close, the total weighted by value); diversification score out of 100 (up to 40
  points for the effective number of holdings, 30 for how many of the five asset classes are present, 30 for no single
  equity sector dominating); risk level from 1 to 5 (the value-weighted average of a fixed score per asset type, cash 1
  to individual stocks 5); yearly fees (value × expense ratio).
- *Warnings*: a holding above 20% of the portfolio, an expense ratio above 0.5%, an equity sector above 40% once fund
  holdings are included, a risk level above the profile's risk tolerance, no international exposure, skipped tickers.
- *Performance vs the S&P 500*: return since the start date, annualized return, volatility, max drawdown, Sharpe and
  Sortino ratios (risk-free rate from `portfolio.risk_free_rate`), and a chart of the portfolio's value against the same
  money put into the index on the same dates. Returns are time-weighted, so a purchase adds to the value without counting
  as a gain. Each holding counts from its purchase date, or from its own first close when that is later (a recent
  listing does not hold the others back); the note under the chart names the holdings this applies to. Under 30 trading
  days only the period return and drawdown are shown.
- *Top winners and losers*: three each, by return on cost basis when any holding has one, otherwise by today's move.
- *Dividend income*: the last 12 months of payments per share × current shares, by month, with the yield on today's value.
- *Allocation, sector and geographic exposure*: by asset class; by sector, looking through funds to their sector weights;
  and by US stocks / international stocks / bonds / cash, approximated from the asset type (a single stock counts as US).
- *Holdings table*: value, allocation, today's change and gain / loss per holding, with a total row.

There is no transaction history: each holding has one purchase date and one average cost basis for all its shares.

## Research tab

Two sub-tabs, both fed by yfinance (see the [yfinance library reference](mds/yfinance-capabilities.md)) through the cached
market service, with the bundled sample instruments as the offline fallback. Every figure has a one-line beginner
explanation, "Ask Finnie about X" sends the ticker to the chat, and "—" marks anything Yahoo doesn't report.

**Fund research** (`GET /api/market/fund/{symbol}`, yfinance `funds_data`, cached for a day) looks inside an ETF or mutual
fund (VOO, QQQ, BND, VFIAX…): category and fund family, expense ratio and turnover against the category average, total
assets, yield, the mix of stocks / bonds / cash, sector weights, top 10 holdings, the valuation of the stocks it holds
(P/E, P/B, P/S, P/CF) and, for bond funds, maturity, duration, share in government bonds and credit ratings. A stock or
index gets "AAPL is a stock, not a fund".

**Stock research** (`GET /api/market/stock/{symbol}`, cached for 6 hours; ~15 Yahoo requests fetched in parallel) covers a
company in three sections:
- *Earnings & estimates*: next report date with the expected EPS and revenue ranges, the next dividend and ex-dividend
  dates, the earnings track record (estimate vs reported, surprise, "beat in N of the last N"), analysts' EPS and
  revenue estimates for this and next quarter and year, how the EPS estimate moved over 90 days, up / down revisions,
  and expected growth against the S&P 500.
- *Financial statements*: the key lines of the income statement, balance sheet and cash flow (annual, quarterly or
  trailing 12 months; Yahoo has no TTM balance sheet), with a chart of the two headline lines and a tooltip per line.
- *Dividends & splits*: dividends per share by year (the current year marked "so far"), recent payments, shares
  outstanding over 5 years (falling = buybacks), stock splits and, for funds, capital gains distributions.

A fund entered here shows only its dividends, splits and capital gains, with a pointer to Fund research; an index gets
"no company data to research".

Yahoo's raw values are corrected before they are shown (`_fund_payload` and `_stock_payload` in
`src/core/market_service.py`). The fund valuation ratios arrive inverted (VOO's "P/E" is 0.040, i.e. 24.8). "Total Net
Assets" is unreliable, so total assets come from `info`, covering every share class. "US government" is the share in
government bonds, not a credit rating. A turnover of exactly 0 means "not reported". Earnings surprises come in percent
from one endpoint and as a fraction from another, so both are made fractions.

## Live Market tab

Live prices for a watchlist (kept in the browser) and any looked-up ticker, streamed from Yahoo's WebSocket
(`src/core/live_stream.py`), with a chart (1D/1M/3M/6M/1Y) and the ticker's news, or market news when nothing is
selected. Below it, the market overview (`GET /api/market/boards/*`, `src/core/market_boards.py`): sectors by their
SPDR fund, a sector's industries, the 10 largest US companies, regions by their main index and today's most active
stocks, each over 1D/1M/3M/YTD/1Y, plus sector news. The Market agent reads the same boards, so chat and charts agree.
These endpoints are Yahoo-only: offline they say so instead of showing sample data.

## Goals tab

A savings goal (target amount, horizon, current savings, monthly contribution, risk tolerance) is projected with the
risk profile's assumed return and a Monte Carlo simulation (`POST /api/sessions/{id}/goals/project`; 2,000 runs, percentile
bands per year and "the monthly amount that reaches the target in 80% of runs"; settings under `monte_carlo` in `config.yaml`),
with an illustrative stock/bond/cash split. Goals are saved per session, and the latest one is what the Goal and Tax
agents read in the chat ("how is my plan taxed?").

## Chatbot orchestrator (LangGraph)

Eight agents (**Q&A, Tax, Market, News, Portfolio, Goal, Calculator, Clarify**) sit between the routing steps
(proofread, router, topic), two guard nodes (read-only, off-topic) and the checking and writing steps. The graph is
built in `get_graph()` in `src/workflow/graph.py`; every node is a function in `src/workflow/nodes.py`.

```mermaid
flowchart LR
    START([START: user message]) --> proofread[proofread<br/><i>fix spelling, grammar,<br/>abbreviations, complete a follow-up</i>]
    proofread --> router[router<br/><i>LLM intent classifier<br/>or keyword fallback,<br/>resolves companies</i>]
    router --> topic{topic<br/><i>which conversation topic:<br/>continue, return to, or new<br/>+ earlier chats as background</i>}

    topic -- qa --> qa_agent[qa_agent<br/><i>knowledge base</i>]
    topic -- tax --> tax_agent[tax_agent<br/><i>US federal tax: Python estimate<br/>from tax_rules.yaml, what-if tools,<br/>tax knowledge base</i>]
    topic -- market --> market_agent[market_agent<br/><i>tool calling: quotes, performance,<br/>sectors, company and fund profiles</i>]
    topic -- news --> news_agent[news_agent<br/><i>live headlines, news index,<br/>Tavily web news</i>]
    topic -- portfolio --> portfolio_agent[portfolio_agent<br/><i>portfolio report data</i>]
    topic -- goal --> goal_agent[goal_agent<br/><i>goal projection maths</i>]
    topic -- calc --> calc_agent[calc_agent<br/><i>sourced equations,<br/>Python computes</i>]
    topic -- unreadable, alone --> clarify[clarify<br/><i>asks to rephrase</i>]
    topic -- asks to change something --> read_only[read_only<br/><i>guard: Finnie is read-only</i>]
    topic -- not about finance --> off_topic[off_topic<br/><i>guard: finance only</i>]

    qa_agent --> verifier
    tax_agent --> verifier
    market_agent --> verifier
    news_agent --> verifier
    portfolio_agent --> verifier
    goal_agent --> verifier
    calc_agent --> verifier
    clarify --> verifier
    read_only --> verifier
    off_topic --> verifier

    verifier{verifier<br/>recheck each new output once:<br/>answered / not_found / need_info}
    verifier -- not_found,<br/>not yet researched --> research[research<br/>Wikipedia by exact title,<br/>then the web via Tavily]
    research -- recheck what it found --> verifier
    verifier -- still not_found after research<br/>and fewer than 3 replans --> replan{replan<br/>LLM picks agents not yet tried<br/>that could supply what is missing}
    replan -. picked agents run,<br/>then back to the verifier .-> qa_agent & tax_agent & market_agent & news_agent & portfolio_agent & goal_agent & calc_agent
    replan -- no agent can help --> illustrate
    verifier -- otherwise --> illustrate
    illustrate[illustrate<br/>worked example by the calculator<br/>for numeric concepts] --> synthesizer

    synthesizer[synthesizer<br/>writes only from answered outputs;<br/>calculations + follow-ups passed through] --> followups[followups<br/>suggest a calculation, an example,<br/>a related question]
    followups --> compliance[compliance<br/>strip advice + add disclaimer]
    compliance --> END([END: answer + sources + trace + choices])
    END -. after the reply: topic and summary saved,<br/>a clicked choice is a new message .-> START
```

Which tools each agent calls, and the data source behind each tool, are mapped in [Agent tools](mds/agent-tools.md). Where each agent lives in the code (function, file, helpers) is in [Agent code map](mds/agent-code-map.md).

The router can pick several agents for one question; they run in parallel. If no intent matches, it falls back to
`qa_agent`; `clarify`, `read_only` and `off_topic` run only when they are the sole intent (`route_after_router` in
`src/workflow/nodes.py`, applied after the topic step). Adding or renaming a node means updating `FLOW_NODES` in
`graph.py` (the UI layout); `tests/test_flow.py` checks it matches the compiled graph.

### Guardrails

- **Read-only agents.** Every node reads; none can change your portfolio, goals or profile, place trades, move money,
  or alter the system. Your data reaches the graph only as copies, and the writes a node can make are limited to the
  caches it fills from outside (market data, ticker lookups, indexed news headlines). Changes go through the Portfolio
  and Goals tabs and the profile sidebar, never through the chat. The router flags a request to change something ("add
  10 AAPL to my portfolio", "sell half my TSLA", "delete my goal", "drop table holdings"): it goes to the `read_only` node
  alone, and the reply starts with **⚠️ Request flagged: Finnie is read-only.** It runs with or without an LLM. The audit
  of each node, the detection rules and the tests are in [mds/read-only-guardrail.md](mds/read-only-guardrail.md).
- **Finance only.** With an LLM, the router sends a message that isn't about finance ("who won the World Cup?",
  "a recipe for banana bread") to the `off_topic` node alone: the reply starts with **🚫 Off topic: Finnie only covers
  personal finance.** and nothing is looked up. A message with a finance part is still answered for that part. In every
  mode, Wikipedia pages and web results that aren't about finance are dropped, so an off-topic question that gets past
  the router ends in "I'd rather not guess". Details in [mds/topic-guardrail.md](mds/topic-guardrail.md).
- **No personal advice.** Compliance removes advice-like sentences ("you should buy…", promised returns) and appends the
  disclaimer to every answer (`src/workflow/safety.py`). Questions like "should I buy X?" are answered with facts and
  concepts, plus a note that Finnie can't say what to buy or sell.
- **Grounded answers.** The synthesizer writes only from agent outputs the verifier accepted. Calculations and tax
  figures are done in Python and shown word for word.

### Steps and agents

- **Proofread** (`proofread_node` in `nodes.py`): with an LLM, rewrites the message with spelling, grammar and
  abbreviations fixed ("tsla last 10 yrs" → "TSLA over the last 10 years"), and turns a follow-up into a complete question
  from the conversation context ("compare to starbucks" → "Compare TSLA and Starbucks over the last month"). A rewrite that
  drops a number or ticker, or adds a company or number that is in neither the message nor the context, is discarded.
  Every later node reads the corrected `question`; `original_question` keeps what was typed (the chat stores the original).
  Without an LLM the message passes through and a follow-up is recognised by its wording.
- **Conversation context** (`src/workflow/context.py`): each answer is saved with what the turn used, in `messages.context`:
  the corrected question, its intents, the companies, the period and the figures the agents reported (prices, period
  returns, the tax estimate). The next turn starts from it: proofread completes the follow-up with it, the router adds the
  earlier companies ("which did better?", "compare to X"), the market agent reuses the period, the Tax agent redoes its
  estimate ("what if I'm married?"), and the calculator is given the figures ("if SBUX rose 2%" uses the quoted price). A
  message that isn't a follow-up starts afresh, except a calculation, which keeps the subject.
- **Router** (`src/workflow/router.py`, `nodes.py`): LLM intent classifier when a model is connected, keyword/regex
  fallback otherwise. Q&A is the default. Goal Planning, Portfolio and Tax run only when the message explicitly asks
  for their job (a savings plan or how much to save, an analysis of the user's own holdings, tax treatment or
  tax-advantaged accounts); mentioning retirement, saving or an amount is not enough ("I plan to retire with $1 million
  and need $50,000 a year" goes to Q&A and the Calculator, not Goal Planning). A message laying out a whole tax situation
  (a salary, a rental, a stock sale) goes to the Tax agent even when the LLM picks the Calculator.
- **Companies and markets** are resolved once, by the router, with the recent conversation (`entities["companies"]`;
  `symbols.subjects` in `src/workflow/symbols.py`): one LLM call corrects misspellings ("nvdia" → NVIDIA), resolves "them"
  / "the same sector" to the company discussed earlier and separates companies from markets (currencies, crypto,
  commodities, rates, indices, sectors; [mds/market-symbols.md](mds/market-symbols.md)); the symbol directory and Yahoo
  map names to tickers. A price question that names nothing we can identify asks which company is meant.
- **Topic** (`topic_node`, `src/workflow/topics.py`; [mds/topic-memory.md](mds/topic-memory.md)): decides which topic of
  the conversation the message belongs to: the one just discussed, an older one it names again ("back to Tesla", whose
  subject, period and figures then fill in what the message leaves out), or a new one, linked to earlier chats about the
  same thing, whose dated summaries reach the synthesizer as background. After the reply, `topics.record_turn` gives the
  turn a topic and a one-sentence summary. The similarity thresholds are still provisional (`topics:` in `config.yaml`).
- **Agents** report a status with their output: `answered`, `not_found` (nothing usable yet) or `need_info` (a
  follow-up question for the user). They are wrapped (`safe()`) so a failure is recorded in state and the other agents
  still answer.
  - *Q&A* searches the knowledge base (top 5 chunks, cited by section); below `rag.min_score` (0.68) it is `not_found`.
  - *Tax* ([mds/agent-tax-agent.md](mds/agent-tax-agent.md)) owns every tax figure, **US federal only**. "I earn $200k,
    stocks made $30k, how much tax?" is read by the LLM into kinds of income (each amount checked to be the user's, none
    left out) and computed in Python by `src/core/income_tax.py` from `src/data/tax_rules.yaml` (2025 and 2026, all four
    filing statuses, credits, a rental with the passive-loss limit, a home sale with the Section 121 exclusion, the IRA
    limit). The answer is numbered steps; the open point that moves the total most is asked with answer buttons. With a
    tool-calling model it first picks a what-if tool (an extra amount, Roth vs traditional, a sale's gain…). It explains
    rules from the `tax-notes`, `taxes-and-accounts` and `retirement` categories, and the tax on a saved Goals plan.
  - *Market* is a tool-calling agent over `src/workflow/market_tools.py`: the LLM picks quotes, performance over a
    period, sector and industry boards, company and fund profiles; Python computes every figure. A keyword path covers
    basic mode.
  - *News* answers "latest on AAPL" from the live feed and a question with a topic ("NVDA news about export
    restrictions") by similarity search over `finnie_news` ([mds/news-topic-similarity.md](mds/news-topic-similarity.md)),
    adding Tavily web news when fewer than 3 relevant stories are found. A story shown in an answer has its page read
    and summarized (Yahoo gives headlines only). It never falls through to Wikipedia.
  - *Portfolio* answers from the same data and maths as the Portfolio tab (below), so the numbers match.
  - *Goal* projects savings toward a target and reads the saved Goals plan.
  - *Calculator*: see below. *Clarify* asks to rephrase a message that can't be understood.
- **Verifier** rechecks every output before anything is written. It runs again after research and after each replan
  round, but checks each output only once:
  - a knowledge-base answer whose chunks don't actually answer the question (LLM check) becomes `not_found` and goes to
    research;
  - a **researched** answer gets the same check. If it doesn't answer either, the output stays `not_found`, the check's
    note on what is missing is kept for replan, and the research is kept aside as a last-resort fallback;
  - a `need_info` follow-up gets 2–3 clickable **choices**, written as messages the user would send (for example
    "I want to save $20,000 for a house in 3 years").
- **Research** handles `not_found`: the LLM names Wikipedia concept articles (once per pass, shared by every agent
  being researched), each fetched by exact title (a search is used only if the title doesn't exist, and a result must
  share a word with it). Without an LLM, the router's keyword query is searched. If Wikipedia has nothing that answers,
  a second pass sends the question (only the question; never the conversation or your portfolio) to
  [Tavily](https://docs.tavily.com) and uses up to 3 page extracts, each cited by title and domain; social sites are
  excluded (`tavily.exclude_domains`). What it finds goes back to the verifier.
- **Replan** (the loop back to the agents): when an output is still `not_found` after research, the LLM is told which
  agents already ran and what is missing, and picks agents **not yet tried** that could supply it (for example Q&A
  found only what an ETF is, so it hands "popular ETFs and their performance" to News). The picked agents run in
  parallel and report back to the verifier. If it picks Market or News and no company was resolved yet, it resolves
  one the way the router does. It runs at most `workflow.max_replans` times per question (3, in `config.yaml`), never
  re-runs an agent, and is skipped without an LLM. When no agent can help, the answer is written from whatever was
  found; if nothing answered at all, from the research the verifier found incomplete, and the reply says what it
  couldn't cover.
- **Calculator** (`src/workflow/calc_pipeline.py`, `src/workflow/calc.py`, `src/core/calc_plan.py`; design in
  [mds/calc-pipeline-design.md](mds/calc-pipeline-design.md)), on `gpt-4o`: separate LLM steps (1) understand the
  question, (2) define what to calculate, one target per part of the question, (3) find each standard equation in the
  knowledge base **and** on the web (Tavily), copied as the source writes it and converted by Python into its own
  notation, with an LLM judge checking that the two agree and fit the question (a second search when they don't; it asks
  you if they still disagree), (4) fill the equation's variables; then Python checks the numbers (none invented, every
  number in the question used, the formula solves the source's equation), computes the result and shows the working with
  the equations' verbatim quotes and links. Questions no single equation answers (paying 3% of a balance each month,
  withdrawals rising with inflation) get a period-by-period model designed by the LLM and checked by its own test cases
  ([mds/calc-plan-design.md](mds/calc-plan-design.md)), marked as not sourced. Numbers you didn't give are marked
  *(sample)*. Asking to see a calculation ("show me an example of how to calculate WACC") gives a worked example with
  sample numbers and the quoted formula. Without an LLM a keyword fallback covers growth and doubling time with
  `src/core/calculators.py`. "How much should I save each month to reach $X" stays with Goal Planning, and tax
  questions with the Tax agent. After changing a prompt or the model, run `python -m scripts.eval_calc`.
- **Illustrate**: conceptual answers about numeric topics come with a worked example straight away, without being asked.
  The LLM picks the fitting calculation and sample numbers (compound interest → growth of $10,000 at 6% over 10 years;
  mortgages → a loan payment; inflation → purchasing power; APY → APY from APR …), and the Calculator computes it
  exactly. It's shown under "Example with sample numbers". Non-numeric topics (e.g. what a green bond is) get none. To
  go deeper, the follow-up suggestions offer the same calculation with different numbers.
- **Synthesizer** writes the reply from `answered` outputs only and may not add facts of its own; if something wasn't
  covered it says so. Follow-up questions, calculator results and the Tax agent's steps are passed through unchanged.
  **Compliance** removes advice-like sentences and appends the disclaimer.
- **Follow-ups**: after a real answer, the followups node suggests up to three next questions: a worked calculation
  with example numbers (which goes to the Calculator when clicked), a request for a real-life example, and a related
  concept. They must be questions in the user's voice; anything else is dropped. This costs one extra LLM call per answer.
- **Choices** (follow-ups, or the options offered when more details are needed) appear as buttons under the reply; a
  click sends the choice as the next message, so it is routed again from the start.
- **Agent flow panel**: a dock fixed to the bottom of the screen shows the graph working on each question. `POST
  /api/sessions/{id}/chat/stream` runs the same graph as `/chat` but streams newline-delimited JSON: a `node_start` /
  `node_end` event per LangGraph node (from `stream_chat` in `src/workflow/graph.py`; parallel agents overlap), then the
  stored reply. The panel (`frontend/src/components/AgentFlow.tsx`) lights the running node, ticks finished ones with
  their time and status (answered / not found / needs info / failed), and dims agents the router (or a replan round) didn't
  pick. A node that ran more than once in the loop shows a count (Verifier ×3). Lines between the nodes are the compiled
  graph's own edges (`GET /api/chat/flow`): the path a question took turns green (blue and dashed while it's in
  progress), worked out from the order the nodes actually ran. A skipped step is bypassed visibly (Verifier → Illustrate
  curves under Research and Replan), and the loops back (Research → Verifier, Replan → agents) arc over the top. The panel's height is
  adjustable: drag the handle on its top edge (or focus it and use ↑/↓), double-click it or press Hide to collapse. The
  diagram zooms with the height (up to 2.5×, scrolling sideways once it is wider than the screen), and the size is remembered. A− / A+ in the panel header change the text size inside the diagram (50–150%,
  default 85%) and − / + under "Boxes" change the size of the squares (60–200%, default 100%); the two are independent of each other and of the panel's zoom. Click a percentage to reset it; both are remembered. Nodes stay
  lit at least ~0.3 s so instant steps (basic mode) are still visible, and the answer appears once the panel has caught
  up. Node layout comes from `GET /api/chat/flow`; `tests/test_flow.py` keeps it in step with the graph.
- Every reply stores a **trace** ("How I answered" in the UI), the agents used, source citations and any choices, and
  with Langfuse keys set each turn is traced there too (`src/core/tracing.py`).

## Metrics and evaluations

Every measurement in the repo, newest first within each group. Each report says how to regenerate it. **Stale** means
the code it measures has changed since the run, so the numbers describe an older version of Finnie.

**Whole chat (end to end)**

| Report | Run | What it measures | Headline | Status |
|---|---|---|---|---|
| [Conversation eval, cross-topic](mds/conversation-eval-cross.md) ([HTML](mds/data/conversation-eval-cross.html)) | 2026-11-04 | 30 conversations, 321 turns through the real workflow; answered and graded by `gpt-4o-mini` | relevance 4.71/5, faithfulness 0.96, correctness 4.57/5, completeness 0.95; median 11.1 s a turn | **Stale**: before the Tax agent rebuild (Nov 24–27), topic memory (Nov 26) and the Calculator's move to `gpt-4o` (Nov 27) |
| [Conversation eval](mds/conversation-eval.md) ([HTML](mds/data/conversation-eval.html)) | 2026-11-04 | 9 conversations, 38 turns; same method | relevance 4.74/5, faithfulness 0.99, correctness 4.50/5, completeness 0.96; median 10.7 s a turn | **Stale**: same as above |

**Agents**

| Report | Run | What it measures | Headline | Status |
|---|---|---|---|---|
| [Calculator chain eval](mds/calc-chain-eval.md) | 2026-11-27 | 30 three-message calculation conversations, expected figures within 0.5% | 20/30 chains, 77/90 messages (up from 6/30 before `gpt-4o`) | Current |
| [Calculator eval](mds/calc-eval.md) | 2026-11-27 | 26 single calculation questions against Python references | 18/26 passed (4 after the repair round) | Current |
| [Tax agent eval](mds/tax-eval.md) | 2026-11-27 | 43 cases (87 messages): who answered, filing status, how each amount was sorted, tax within $1 | 43/43 cases | Current |
| [News: topic or latest](mds/news-topic-similarity.md) | 2026-11-23 | Similarity scores that decide whether a news question has a topic | threshold measurements per question | Current |
| [News index eval](mds/news-eval.md) | 2026-10-01 snapshot | 190 Yahoo stories, 51 questions: retrieval and answer quality, title+summary vs title only | hit@5 40/40, MRR 1.0; relevance 4.76, faithfulness 0.96 | Older: measures the index alone, before web news and article excerpts were added |

**Knowledge base (retrieval and answer quality, 512- vs 250-token chunks)**

| Report | Run | Headline (max 250) | Status |
|---|---|---|---|
| [Evaluation summary, all categories](mds/kb-eval-summary.md) | 2026-11-24/25 | 252 questions: hit@5 246, MRR 0.864, 756 tokens to the LLM; relevance 4.94, faithfulness 0.98, correctness 4.88, completeness 0.94 | Current except the two tax notes added 2026-11-26 |
| [basics](mds/kb-token-stats-basics.md) | 2026-09-30 | 50 pages | Current |
| [bonds](mds/kb-token-stats-bonds.md) | 2026-09-30 | 50 pages | Current |
| [stocks](mds/kb-token-stats-stocks.md) | 2026-10-01 | 150 pages | Current |
| [etfs-and-mutual-funds](mds/kb-token-stats-etfs-and-mutual-funds.md) | 2026-10-01 | 50 pages | Current |
| [taxes-and-accounts](mds/kb-token-stats-taxes-and-accounts.md) | 2026-11-25 | 338 pages, US sections only | Current |
| [retirement](mds/kb-token-stats-retirement.md) | 2026-11-24 | 15 pages | Current |
| [tax-notes](mds/kb-token-stats-tax-notes.md) | 2026-11-25 | 9 of the 11 notes | Missing the home-office and wash-sale notes (added 2026-11-26) |
| [goal-planning](mds/kb-token-stats-goal-planning.md) | 2026-10-02 | 150 pages | Measured, **not indexed** |
| [RAG data design: validation](mds/rag-data-design.md#validation) | 2026-09-30 | Why 250-token chunks: nearly equal quality at about 35% fewer tokens | Decision record |

**Data sources (checked live)**

| Report | Checked | What |
|---|---|---|
| [Market symbols](mds/market-symbols.md) | 2026-10-26/27 | Currencies, crypto, commodities, rates, indices and sectors checked against Yahoo |
| [Ticker directory](mds/ticker-index.md) | 2026-10-03 | Every US-listed stock and ETF; lookup checks for names and mistyped tickers |
| [yfinance library reference](mds/yfinance-capabilities.md) | 2026-10-02 | What yfinance 1.7.0 can fetch, called live |

## Design notes

Decision records live in [`mds/`](mds/README.md):

- [RAG data design](mds/rag-data-design.md): how the knowledge base is stored (collection → category → document →
  section → chunk), why Qdrant over FAISS, and why each section is one chunk (never merged; split only above 250 tokens).
- [Agent code map](mds/agent-code-map.md): where each agent and workflow step lives in the code, and the steps to add a
  new node. [Agent tools](mds/agent-tools.md): which tools each agent calls and the data source behind each tool.
- [Tax agent](mds/agent-tax-agent.md), [Portfolio agent: data needs](mds/agent-portfolio-agent.md).
- [Calculator pipeline](mds/calc-pipeline-design.md) and [Calculator plan engine](mds/calc-plan-design.md).
- [News index and News agent](mds/news-index.md), [News: topic or latest](mds/news-topic-similarity.md).
- [Topic memory](mds/topic-memory.md), [Market symbols](mds/market-symbols.md), [Ticker directory](mds/ticker-index.md).
- [Read-only guardrail](mds/read-only-guardrail.md), [Topic guardrail](mds/topic-guardrail.md).
