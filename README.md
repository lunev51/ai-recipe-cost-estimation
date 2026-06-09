# AI Recipe Cost Estimation — Telegram Bot

> A production AI automation for a cosmetics manufacturer. A Telegram bot prices a product
> recipe in **about 30 seconds** instead of **about 30 minutes by hand**, for **around $0.05 per run**.

**Role:** AI Automation Engineer — built solo, end to end
**Type:** Production system, real client (shared with permission; client data and code omitted)
**Stack:** n8n · Claude (Anthropic) · OpenAI embeddings · Qdrant · Python · Telegram · Google Sheets

---

## The problem

To price one recipe, the technologist had to:

- open ~14 supplier price lists (PDF and Excel — different formats, mixed languages, 3 currencies);
- find the matching product for every ingredient by hand;
- read the current price, convert it to UAH, and add up the batch cost.

The math is trivial. The real problem is **matching**: the same raw material appears under different
trade names (e.g. *Tegosoft*, *Tween*), different packaging, INCI names and spellings, and the text
pulled from PDFs is messy. Keyword rules don't hold up. The whole thing took ~30 minutes per recipe
and was easy to get wrong.

## What I built

A Telegram bot the technologist now uses every day. She sends an Excel recipe and gets a finished
cost report back in seconds.

```
Telegram: recipe.xlsx  ──►  n8n parses and cleans the rows
                                   │
                                   ▼
                   Claude agent (tool-use, JSON output)
                     • embed ingredient → search top-10 ───►  Qdrant (9,285 materials)
                     • pick the real match by INCI / trade name / supplier hint
                                   │
                                   ▼
                   Convert currency · score confidence ·
                   mark found / doubtful / not found
                                   │
                                   ▼
                   Build formatted Excel report  ──►  send back to Telegram
```

## The harder parts

What made this a real product, not a demo:

- **Matching with vector search.** All 9,285 materials are embedded into Qdrant, so search is by
  meaning instead of keywords — this absorbs the name and spelling differences between suppliers.
- **The agent.** A Claude agent with tool-use and structured output, with explicit rules: search by
  name and INCI first; if it's a brand with a low score, retry on the chemistry name; prefer the same
  supplier as the recipe; never call the tool for water; give up after two tries and flag the line.
  On the test set this took unmatched items from **7/18 down to 0**.
- **Excel without the usual libraries.** The host blocks the `xlsx` and `zlib` libraries, so I wrote a
  small XLSX generator in JavaScript by hand — opens a template, edits cells, forces a recalculation
  on open, and zips it back.
- **Reliability.** A JSON snapshot before each deploy, a separate error-alert workflow, input
  deduping, and a "needs human" branch for bad inputs instead of crashing.
- **Cost control.** A cheap embedding model, temperature 0, and a cap on agent steps keep it around
  $0.05 per run.

## Stack

| Layer | Tools |
|---|---|
| Orchestration | n8n (cloud) |
| LLM | Claude (Anthropic) — tool-use and structured output |
| Search | OpenAI embeddings, Qdrant vector DB |
| Scripting | Python (PDF and data extraction), custom JS for XLSX |
| Interface & data | Telegram Bot API, Google Sheets API |
| Currency | live exchange rates (UAH / EUR / USD) |

## Results

| Metric | Before | After |
|---|---|---|
| Time per estimate | ~30 minutes | **~30 seconds** |
| Unmatched ingredients (test set) | 7 / 18 | **0 / 18** |
| Cost per run | — | **~$0.05** |
| Materials searchable | manual lookup across 13 suppliers | **9,285 indexed** |
| Currencies | manual conversion | **3, live conversion** |

Used every day through a Telegram bot.

---

> **Note:** This is a write-up of a client project. Client data, credentials, and the production
> workflow JSON are intentionally not included. Happy to walk through the architecture on a call.

**Danil Krutov** — AI Automation Engineer, Warsaw
[LinkedIn](https://www.linkedin.com/in/danil-krutov-378215401) · danilol9393@gmail.com
