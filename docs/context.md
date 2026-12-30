# Context

Written 2026-12-30 from the planning-agent sessions of 2026-12-20 and 2026-12-30.

## Origin

On 2026-12-20 the owner shared an Instagram post (https://www.instagram.com/p/Df9xCJlElgP/) listing 7 classic AI FDE builds. They are patterns, not products; the domains were suggested by the planning agent:

| # | Build | Suggested domain |
|---|---|---|
| **1** | **Document extraction + review queue** | **Factory inspections (this project)** |
| 2 | Permission-aware RAG | M&A deal room |
| 3 | MCP server for a legacy system | Plane crash investigations (NTSB) |
| 4 | Agent that acts, human approves | EV charging operations |
| 5 | Eval set from real data | NBA refereeing (Last Two Minute reports) |
| 6 | AI cost dashboard | Product-sense voice game |
| 7 | Deploy in the client's cloud | Bank sanctions screening (OpenSanctions) |

On 2026-12-30 the owner picked #1 and asked for this folder.

## Pitch

**Problem.** France has about 137,000 classified industrial sites (ICPE): factories, warehouses, chemical plants, waste sites (count from a third-party scraper, not official). State inspectors (DREAL) visit them, and inspection reports are now published on Géorisques, one web page per visit. Each report has the site context, what was checked, what didn't comply, the inspector's proposed follow-up (e.g. a formal notice / "mise en demeure"), the legal basis (order and article) and a deadline (e.g. "proof within 90 days"). Only the publishable part of each report goes online.

The information is public but buried in French free text across tens of thousands of separate pages. Nobody can ask it:
- "Which sites near our assets have unresolved violations?"
- "Is this supplier a repeat offender?"
- "Did the plant we're about to buy get a formal notice last year?"

**Who pays (hypotheses, not validated):**
- Insurers underwriting industrial / environmental risk.
- Banks doing credit or ESG due diligence.
- M&A teams and buyers of industrial land.
- Supply-chain risk teams.

**Product.** Turn every report into structured findings; send uncertain extractions to a human review queue; serve portfolio queries and alerts on top.

**Why it's a good FDE build:**
- Messy real documents, in French.
- Extraction quality you can measure against a hand-labelled gold set.
- A real human-in-the-loop design (what goes to review, how corrections feed back).
- Entity resolution (site → company) and geographic joins (site → client assets).
- Close to Azard's climate-risk work (an application in progress, see the vault's `Agent/Applications.md`).

## Components the pattern implies (NOT the architecture)

How each block works is the owner's decision.

```
report pages ──> ingest ──> extract findings ──> validate / score confidence
                                                   │            │
                                          confident│            │unsure
                                                   v            v
                                            findings store <── review queue (human)
                                                   │
                             link site -> company, site -> location
                                                   │
                                     query / alerts by portfolio or area
```

## Decisions owned by the owner

- Ingest and refresh: how reports are found, fetched and kept up to date.
- Findings schema: what one finding is.
- Extraction approach and what "unsure" means (confidence, validation rules).
- Review queue: what the reviewer sees, and how corrections feed back.
- Site → company matching, site → location.
- Query / alert interface (CLI, MCP, UI, ...).
- Evals: gold set size and labelling, metrics per field, review-queue metrics.
- v1 scope (one region? one sector? one year?) and what makes it a success.

## Input from the stress test (2026-12-30, not decided)

Another agent reviewed the 7 builds and kept this one. Its advice:
- Scope the crawl to 1-2 départements, so most of the time goes to extraction, confidence scoring and the review queue, not scraping.
- Write the repo like a client case study: messy data, a real constraint, measured before/after numbers, an honest log of what broke.
- Consider ending with a hardening sprint (timeouts, caching, regression tests) and measuring it.
- If possible, find one real user (e.g. someone in insurance or due diligence) for feedback.

Full note: `agent-vault/Agent/reports/FDE builds stress test (2026-12-30).md`.

## Risks and open questions

- **Bulk access to reports is unconfirmed** (go/no-go, see `docs/data-sources.md`).
- Some reports may be scanned PDFs rather than text.
- Buyers are hypotheses; no user interview yet.
- Portfolio timing: the 2 games (Business Lives, Ship or Skip) were due the week of 2026-12-28; news-oracle and the LinkedIn tool run to ~2027-01-06. The planning agent suggested parking new projects until one ships.
