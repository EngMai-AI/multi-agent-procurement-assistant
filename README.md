# 🛒 Multi-Agent Procurement Assistant (CrewAI)

A team of five AI agents that turns a purchase request into a **professional HTML procurement report**: it searches the web, reads product pages, checks every price against the page text, ranks the options by company policy, and writes a recommendation.

> Example request: *"We need 20 laptops for our developers. Budget 24,000 USD. 16 GB RAM, 512 GB SSD, 8-core CPU, 14–16", 2+ years warranty."*

## How it works

```
Request ─▶ [1 Requirements Analyst] ─▶ [2 Search Agent · Tavily] ─▶ [3 Data Collector · ScrapeGraph (+ Tavily Extract fallback)]
                                                                         │
 HTML report ◀─ [5 Report Writer] ◀─ [4 Analyst & Ranker (cost + scoring tools)] ◀┘
```

| Project requirement | Where in the notebook |
|---|---|
| CrewAI setup, sequential workflow | Sections 1, 6, 8 |
| Company context (policy, budget rules, weights) | Section 2 |
| Agents for search, collection, scraping, report | Section 5 |
| Tavily Search + ScrapeGraph tools | Section 4 |
| Compare and rank by price, specs, value | `rank_products` (Section 4) |
| Final HTML report | Sections 7, 8 |

**Design idea:** the LLM does the *judgement* (requirements, picking a configuration, scoring specs and reputation). Everything that must be **exact is plain Python**: URL filtering, price extraction, **price verification against the page text**, budget / warranty / spec checks, and the weighted ranking. If a price is not on the page, the product is excluded.

**Scoring (company policy):** 35% price · 30% specs · 20% warranty · 15% reputation. Products that pass more policy checks (budget, 2-year warranty, must-have specs) are ranked first.

## Run it

1. Open `crewai_procurement_assistant_v7.ipynb` in **Google Colab**, **Kaggle** or Jupyter.
2. Add three keys as Secrets (Colab: 🔑 Secrets · Kaggle: Add-ons ▸ Secrets) or paste them when asked:
   - `GEMINI_API_KEY` (free: aistudio.google.com) — or set `LLM_PROVIDER = "groq"` and use `GROQ_API_KEY`
   - `TAVILY_API_KEY` (app.tavily.com)
   - `SCRAPEGRAPH_API_KEY` (scrapegraphai.com)
3. **Run all.** Read the *pre-flight check* first: it tests the LLM, Tavily and both ScrapeGraph connection paths.
4. The report is saved as `procurement_report.html`. A Gradio demo cell at the end puts the same pipeline behind a text box.

Kaggle: turn **Internet: On** in the notebook settings.

## What the pipeline does for reliability

- Free-tier Gemini returns 503/429 often → models are tried in order (`MODEL_FALLBACKS`), with retries.
- Search results are filtered in code (no category/search/PDF/non-US pages, max 2 per store).
- ScrapeGraph first; if it is unreachable, **Tavily Extract** reads the page; for JavaScript-only pages one more **price-rescue** lookup is tried. The report states which source each page used.
- Honest output: if nothing meets the policy, the report says so and names the closest option and what is missing.

## Sample output

See [`sample_output/procurement_report.html`](sample_output/procurement_report.html) (run of 2026-11-26, Google Colab).
Result: **no product met the company policy**. The two priced options (Dell Pro 14, $1,778 and $1,806 per unit) were over the $1,200 per-unit ceiling and include only a 1-year warranty, so the report names the closest option, says what is missing, and suggests asking Dell for a quote with a 2–3 year warranty and volume pricing. Showing "no match" instead of forcing a recommendation is intended behaviour (policy: do not recommend what cannot be verified or does not comply).

## Known limitations (honest status)

- **ScrapeGraph was not reachable from Google Colab in my runs** (`SSL: SSLV3_ALERT_HANDSHAKE_FAILURE` on `api.scrapegraphai.com`; the key is valid). The integration is implemented and has an automatic fallback, so in the sample report all pages were read with **Tavily Extract**. The pre-flight cell tells you which reader is active on your machine.
- Lenovo and HP product pages render prices with JavaScript; without ScrapeGraph they have no readable price and are excluded (listed in the report, not silently dropped).
- Most business laptops in US stores include a 1-year base warranty, so a strict "2 years included, $1,200 per unit" policy often ends with "no compliant product". Change `COMPANY` and the request in the notebook to test other scenarios.

## Limitations

- Prices and stock change; always confirm before ordering. Delivery and tax are not included.
- Some store pages render prices with JavaScript; coverage depends on ScrapeGraph being reachable from your runtime.
- Specs and reputation scores come from an LLM judgement; price, budget, warranty and ranking math do not.

## License

MIT
