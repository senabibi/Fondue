# 🫕 Fondue

> **AI-powered Swiss job market intelligence + autonomous GitLab career agent**
>
> *Built at GenAI Zürich Hackathon 2026 — Apify Challenge × GitLab Duo Agent Platform*

---

## What is Fondue?

Fondue melts down the complexity of the Swiss job market into one clear picture.

Upload your CV. Fondue scrapes live job listings from LinkedIn, Jobs.ch and Indeed Switzerland, figures out exactly which skills you're missing for your target role, and then — without you lifting a finger — opens a structured learning environment on GitLab: a repository, one issue per skill gap, and a CI pipeline that closes issues as you learn.

**This is not a chatbot.** Fondue reacts to a trigger and takes real, multi-step action across external systems.

---

## Demo

```
1. Upload CV  →  2. Agent scrapes Swiss job boards  →  3. Gap report generated
      →  4. GitLab repo auto-created  →  5. Learning issues opened  →  6. Ship it 🚀
```

> **Live demo:** Ask *"What are the top 10 most in-demand AI skills in Switzerland right now?"* — Fondue answers with live scraped data and a bar chart. Then upload a CV and watch a full GitLab learning environment appear in under 60 seconds.

---

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     Developer (browser)                      │
│               Lovable Frontend — React web app               │
│          CV upload · natural-language chat · skills chart    │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│               Orchestrator Agent  (Python / FastAPI)         │
│           Intent detection · task routing · scheduling       │
└───────────┬────────────────────────┬────────────────────────┘
            │                        │                    │
            ▼                        ▼                    ▼
  ┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐
  │  Market Agent    │   │  CV Gap Agent    │   │  GitLab Agent    │
  │                  │   │                  │   │  (custom public  │
  │  Apify scrape    │   │  CV parse        │   │   agent)         │
  │  + Qdrant RAG    │   │  skill diff      │   │                  │
  │                  │   │  evidence report │   │                  │
  └────────┬─────────┘   └────────┬─────────┘   └────────┬─────────┘
           │                      │                       │
           ▼                      ▼                       ▼
  ┌─────────────────┐   ┌──────────────────┐   ┌──────────────────────┐
  │  Apify Platform │   │  Featherless LLM │   │  GitLab Duo API      │
  │  LinkedIn Jobs  │   │  reasoning +     │   │  Repo · Issues       │
  │  Indeed CH      │   │  embeddings      │   │  CI Pipeline · Flow  │
  │  Jobs.ch        │   └──────────────────┘   └──────────────────────┘
  │  + Qdrant Cloud │
  └─────────────────┘
```

---

## The Three Agents

### 🟢 Market Agent
Runs Apify Actors on LinkedIn Jobs, Indeed CH and Jobs.ch. Each posting is chunked, embedded, and upserted into a Qdrant vector collection (`fondue_jobs`). Answers natural-language questions about the Swiss job market via RAG — every answer is cited with real postings, no hallucinations.

### 🟠 CV Gap Agent
Accepts a CV as PDF. Step one: the LLM extracts a structured skill inventory (skill name, years of experience, context). Step two: Qdrant is queried for the most frequently demanded skills in the target role. Step three: the LLM reasons over the diff and produces a ranked gap report backed by excerpts from actual job postings.

### 🔵 GitLab Agent *(custom public agent)*
Receives the gap report and autonomously:
- Creates a `fondue-learning` repository under the user's GitLab account
- Opens one Issue per skill gap, pre-filled with learning objective, resources, and a starter coding task
- Sets up a `.gitlab-ci.yml` — merging a practice branch auto-closes its corresponding issue
- Posts a weekly digest comment when new market data arrives

---

## GitLab Flow

A scheduled Flow triggers every **Monday at 07:00 CET**:

```
[Trigger: schedule]
     → Step 1: Market Agent   — re-scrape & refresh Qdrant index
     → Step 2: CV Gap Agent   — re-run gap analysis vs. latest data
     → Step 3: GitLab Agent   — post "Weekly Market Update" on open skill issues
     → Step 4: Send weekly digest email with top-10 skills chart
```

This is exactly what GitLab requires: *agents that react to triggers and take action* — the trigger is the weekly schedule, the action spans three external systems.

---

## Tech Stack

| Layer | Tool | Hackathon Credential | Role |
|---|---|---|---|
| Web scraping | [Apify Platform](https://apify.com) | `GENAIHACKER` ($100 credits) | LinkedIn, Jobs.ch, Indeed Actors |
| Vector database | [Qdrant Cloud](https://qdrant.tech) | Free tier | Semantic search over job postings |
| LLM & embeddings | [Featherless AI](https://featherless.ai) | `GENAIZURICH26` (1 month free) | CV parsing, gap reasoning, RAG |
| LLM fallback | Openrouter via Apify proxy | Included with Apify | Secondary model access |
| Agent platform | [GitLab Duo](https://gitlab.com) | Hackathon group access | Custom agent + scheduled Flow |
| Backend | Python 3.11 + FastAPI | — | Orchestration layer |
| Frontend | [Lovable](https://lovable.dev) | `GENAIZURICH32190N` (100 credits) | Chat UI + skills dashboard |

---

## Project Structure

```
fondue/
├── agents/
│   ├── market_agent.py        # Apify scrape + Qdrant upsert + RAG query
│   ├── cv_gap_agent.py        # CV parse + skill diff + gap report
│   └── gitlab_agent.py        # GitLab repo / issue / pipeline automation
├── api/
│   └── main.py                # FastAPI orchestrator
├── scrapers/
│   └── apify_runner.py        # Apify Actor trigger + result download
├── vector/
│   └── qdrant_client.py       # Qdrant collection setup + upsert + search
├── flows/
│   └── weekly_flow.yml        # GitLab Flow definition (weekly schedule)
├── frontend/                  # Lovable-generated React app
├── .env.example
├── requirements.txt
└── README.md
```

---

## Setup

### Prerequisites

- Python 3.11+
- Apify account with `GENAIHACKER` promo → [console.apify.com](https://console.apify.com)
- Qdrant Cloud account (free) → [cloud.qdrant.io](https://cloud.qdrant.io)
- Featherless account with `GENAIZURICH26` → [featherless.ai](https://featherless.ai)
- GitLab account with Duo Agent Platform access → [gitlab.com](https://gitlab.com)
- Lovable account with `GENAIZURICH32190N` → [lovable.dev](https://lovable.dev)

### 1. Clone

```bash
git clone https://github.com/your-team/fondue
cd fondue
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment

```bash
cp .env.example .env
```

Fill in your `.env`:

```env
APIFY_API_TOKEN=your_token_here
QDRANT_URL=https://your-cluster.cloud.qdrant.io
QDRANT_API_KEY=your_key_here
FEATHERLESS_API_KEY=your_key_here
GITLAB_TOKEN=your_personal_access_token
GITLAB_USERNAME=your_gitlab_username
```

### 4. Run a scrape

```bash
python scrapers/apify_runner.py \
  --source linkedin \
  --query "machine learning" \
  --location "Switzerland"
# Downloads results → embeds → upserts into Qdrant
```

### 5. Start the API

```bash
uvicorn api.main:app --reload
# Running at http://localhost:8000
```

### 6. Run the full pipeline

```bash
curl -X POST http://localhost:8000/analyse \
  -F "cv=@your_cv.pdf" \
  -F "target_role=ML Engineer"

# Returns: gap report JSON + GitLab repo URL
```

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/analyse` | Upload CV → full pipeline → gap report + GitLab repo URL |
| `POST` | `/query` | Natural-language market question → RAG answer with citations |
| `GET` | `/skills` | Top 10 most demanded skills from current Qdrant index |
| `POST` | `/scrape` | Manually trigger Apify scrape for a query + location |
| `GET` | `/report` | Generate and return weekly market summary |

---

## Data Model

Each job posting stored in Qdrant:

```json
{
  "id": "uuid-v4",
  "vector": [0.021, -0.043, "...1536 dims"],
  "payload": {
    "title": "Senior ML Engineer",
    "company": "Migros",
    "location": "Zürich, Switzerland",
    "skills": ["Python", "PyTorch", "MLflow", "Kubernetes"],
    "salary_range": "130k–160k CHF",
    "source": "linkedin",
    "scraped_at": "2026-03-14T09:00:00Z",
    "url": "https://..."
  }
}
```

---

## RAG Pipeline

```
User asks: "How many fintech companies in Zürich are hiring React developers?"
    │
    ▼
Embed query  →  1536-dim vector
    │
    ▼
Qdrant semantic search  →  top 20 nearest postings
    │
    ▼
Format postings as context  →  pass to LLM with system prompt
    │
    ▼
Answer: "Based on 47 current listings, 12 fintech companies in Zürich are hiring
         React developers. Top employers: Neon Bank, Hypothekarbank Lenzburg,
         Six Group… [sources: linkedin/job/123, jobs.ch/456]"
```

Every answer cites real postings. The model cannot hallucinate jobs that don't exist in the index.

---

## Challenges Addressed

| Challenge | How Fondue qualifies |
|---|---|
| **Apify** — Build an AI Agent or RAG app using live web data | Market Agent uses Apify for live scraping + Qdrant RAG; CV Gap Agent adds agentic reasoning on top |
| **GitLab Duo Agent Platform** — Build an agent that reacts to triggers and takes action | Custom public GitLab Agent + weekly scheduled Flow; creates real repos, issues and CI pipelines autonomously |

---

## Ethics & Compliance

- Only **public job postings** are scraped — no candidate profiles, no PII
- Compliant with **Swiss FADP** and **GDPR** — no personal data stored server-side
- **Apify ToS** and `robots.txt` respected via Actor configuration
- All LLM outputs are **grounded in retrieved evidence** — hallucination-resistant by design
- GitLab Agent only acts on the user's own account with **explicit OAuth consent**

---

## Roadmap

- [ ] Salary extraction and normalisation across sources
- [ ] Multi-language support (DE / FR / IT)
- [ ] Company-level aggregation and trend charts
- [ ] Slack / Teams integration for weekly digest delivery
- [ ] Fine-tuned embedding model on Swiss job market vocabulary
- [ ] Browser extension: analyse any job posting in one click

---

<div align="center">

Built with 🫕 at **GenAI Zürich Hackathon 2026**

[genaizurich.ch](https://genaizurich.ch) · Apify Challenge × GitLab Duo Agent Platform

</div>