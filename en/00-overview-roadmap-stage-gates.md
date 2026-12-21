# Tutorial Series (00): Overview — Route, Stage Gates, and the First Batch of Result Snapshots

> **Author**: Hangzhou OPC Zhang San

---

## 0. How to Use This Series

First, let's define "framework" plainly. **Plain definition**: a framework is a construction schedule that states, for every step, what to do, with what, producing what, and what condition counts as done. **Analogy**: it is not a travelogue but an interior-renovation drawing set — the worker does not need a speech on "why renovate"; they build to the drawing and accept at checkpoints. **Concrete example**: without a framework you spend 30 days researching product selection and another 30 days redesigning the site; with one, Day 1–3 produces a category decision, Day 4–7 the site is live, and real data corrects the rest. **Boundaries**: this is a playbook (action manual), not a profitability-guaranteed SOP; every stage gate is a self-set illustrative threshold that you should version-adjust against your own data.

The series is split into 7 parts, each independently readable:

| # | File | Stage covered | Core question |
|---|---|---|---|
| 00 | This file | Overview | Route, stage gates, the 180-day master schedule, first result snapshots |
| 01 | `01-stage1-product-selection-and-site.md` | Day 1–7 | What to pick, how to build the site |
| 02 | `02-stage2-content-system-and-affiliate-validation.md` | Day 8–90 | Where content comes from, how to validate a business |
| 03 | `03-stage3-supply-chain-and-profit-model.md` | Day 91–120 | Who supplies you, does the math work |
| 04 | `04-stage4-b2b-inquiry-handling.md` | Day 121–150 | How to receive corporate buyers |
| 05 | `05-stage5-trade-cooperation-and-model-choice.md` | Day 151–180 | How to sign, which business model to run |
| 06 | `06-data-system-and-weekly-ops-sop.md` | All stages | How to record data, how the week runs |
| 07 | `07-payments-withdrawals-and-fx-compliance.md` | All stages | Payments, withdrawals, and funds compliance |
| 08 | `08-tax-and-overseas-affiliate-platforms.md` | All stages | Tax and overseas affiliate platforms |

Hold three non-negotiables while reading:

1. **Estimates are not facts.** Keyword-tool search volume is a market estimate; Search Console impressions and clicks are facts about your own site; orders and commissions in the affiliate dashboard are the revenue facts. A third-party tool's "Value: $1.4M" is estimated traffic value, not money in the bank.
2. **Validated is not profitable.** Passing a stage only means you may start validating the next one; it does not mean the project earns money.
3. **Time is not promotion.** If Day 151 arrives with no real inquiry, keep doing B2B validation — do not force yourself to register an Amazon seller account.

---

## 1. The Six-Stage Route: One More Capability per Step Right

### 1.1 Route and stage gates

**Table 0-1　The six-stage route and stage gates**

| Stage | Entry condition (illustrative) | Core task | Revenue source | Main risk | Exit condition (illustrative) |
|---|---|---|---|---|---|
| 1 Content site | 1 niche segment selected | Build site, keyword library, first content | None yet | Uncertain traffic | Site reachable, indexable, data collectable |
| 2 Affiliate | First content published | Affiliate signup, commercial-intent content, link tracking | Affiliate commissions | Thin commissions, limited attribution | Real impressions and affiliate clicks exist |
| 3 China supply chain | Products clicked repeatedly | Factory screening, quotes, small-batch test | Product margin | Quality and fulfillment | At least 1 factory can supply in small batches |
| 4 B2B inquiries | Enterprise visit signals appear | Procurement pages, inquiry form, CRM | Inquiry conversion | Uneven inquiry quality | An A-grade or clear B-grade inquiry appears |
| 5 Trade cooperation | A real large-order opportunity | Contract, documents, payment, fulfillment | Cooperation revenue | Compliance and collection | One real fulfillment completed, or explicitly abandoned |
| 6 Platform or brand | Margin and cash model hold | Amazon / Shopify / continue affiliate | Product profit | Inventory and cash flow | Steady-state operations reached |

How to read Table 0-1: check the entry condition first, then the exit condition; the middle three columns are for working, not for judging promotion. If the exit condition is unmet, stay in the current stage and gather more evidence — the date does not move you forward.

**Figure 0-1　The six-stage progression**

```mermaid
flowchart LR
    A[Content site] -->|indexable| B[Affiliate validation]
    B -->|deal signals| C[Factory engagement]
    C -->|supply capability| D[B2B inquiries]
    D -->|real demand| E[Trade fulfillment]
    E -->|margin holds| F[Platform or brand]
```

Conclusion after the figure: this route is not "finish affiliate, close it, do Amazon" — each step right adds one reusable business capability.

### 1.2 Four asset classes that compound over time

**Figure 0-2　From traffic assets to brand assets**

```mermaid
flowchart TB
    A[Traffic assets: domain, content, rankings] --> B[Commercial assets: conversion data, suppliers]
    B --> C[Transaction assets: orders, contracts, customers]
    C --> D[Brand assets: repeat channels, awareness]
```

Conclusion: Shopify and Amazon are tools and channels; what you actually accumulate stage by stage are these four asset classes. Three business models can coexist: the content site keeps doing SEO, affiliate covers products you do not self-operate, Amazon sells standardized products, Shopify sells differentiated ones, and B2B pages serve corporate procurement.

---

## 2. First Batch of Result Snapshots

The following are the 7 dashboard screenshots in `images/` (shared directory at the repo root). They show real interfaces and the boundaries of what readings mean; the screenshots themselves do not represent income, causality, or one site's growth curve, and third-party tool readings remain estimates.

**Figure 0-3　case-03**

![case-03](../images/case-03.png)

**Figure 0-4　case-04**

![case-04](../images/case-04.png)

**Figure 0-5　case-05**

![case-05](../images/case-05.png)

**Figure 0-6　case-06**

![case-06](../images/case-06.png)

**Figure 0-7　case-07**

![case-07](../images/case-07.png)

**Figure 0-8　case-08**

![case-08](../images/case-08.jpg)

**Figure 0-9　case-11**

![case-11](../images/case-11.png)

---

## 3. The 180-Day Master Schedule

Table 0-2 is the master schedule for the whole series. Reading rule: the "acceptance condition" column is the stage gate; the "if unmet" column is the fallback action; time only orders the sequence, it does not promise speed.

**Table 0-2　The 180-day master schedule**

| Days | Core task | Tools | Deliverables | Acceptance condition (illustrative) | If unmet |
|---|---|---|---|---|---|
| 1–3 | Product selection, keywords, competitors, supply-chain first pass | AI research prompts, SERP, 1688 | Category decision, keyword library, supplier shortlist | 1 niche + 3 candidate categories | Narrow scope and re-screen; do not extend research |
| 4–7 | Domain, build, deploy, data setup | Astro, Cloudflare Pages, GSC, GA4 | Launched site | Pages reachable, sitemap OK, GSC verifiable | Fix crawl and indexing first; add no content |
| 8–15 | Content architecture, first content, affiliate applications | Keyword library, content templates, affiliate dashboards | Content system, 1–3 affiliate applications | 20–30 valid page plans done | Cut volume to a verifiable quality |
| 16–30 | Content updates, internal links, SEO monitoring | GSC, GA4, internal-link script | First content assets, monitoring process | Data archivable per page | Fix the data pipeline; do not chase rankings |
| 31–60 | Ongoing content, data analysis | Content-production prompts, weekly report | Search performance, product click data | Impressions exist, long-tail terms surface | Return to keyword difficulty and intent match |
| 61–90 | Page optimization, product screening, affiliate conversion | Page-level data table, affiliate dashboards | Product validation report | Affiliate clicks or deal signals exist | Keep validating; do not switch categories |
| 91–120 | Factory contact, quotes, samples, fulfillment test | Supplier table, profit formula | Supplier database, cost model | ≥1 factory can supply in small batches | Change factory or category — but do not stockpile |
| 121–150 | B2B pages, inquiry system, CRM | Form, Turnstile, CRM | Inquiry management system | Source-traceable inquiry records exist | Add procurement pages and source attribution |
| 151–180 | Trade cooperation, business-model evaluation | Contract template, three-model checklist | Business-model decision memo | Choose continue/platform/brand with written rationale | Stay in the current stage and keep validating |

**Figure 0-10　Stage gates and promotion evidence**

```mermaid
flowchart LR
    A[Day 1–7 launch] -->|indexable| B[Day 8–30 content & affiliate]
    B -->|impressions| C[Day 31–90 product validation]
    C -->|clicks & deals| D[Day 91–120 supply chain]
    D -->|quotes & samples| E[Day 121–150 B2B]
    E -->|real inquiries| F[Day 151–180 model decision]
```

Conclusion: this figure mechanizes "do not rush" — promotion runs on evidence, not on dates.

---

## 4. Ten High-Frequency Mistakes (Master Table)

**Table 0-3　High-frequency mistakes and fixes**

| Mistake | Symptom | Consequence | Fix |
|---|---|---|---|
| 30 days of product selection | Never launches | No data to correct assumptions | 3 days to candidates; launch first |
| A month of site building | Forever editing the template | Misses the content validation window | Finish v1 in 1–2 days |
| Publishing AI drafts directly | Unreliable specs, prices, reviews | Trust and compliance risk | Verify manually before publishing |
| Treating GSC clicks as revenue | Pretty reports, no cash | Distorted decisions | Revenue = affiliate dashboard and bank inflows only |
| Batch-applying to affiliates | Dozens of programs, zero conversion | Rising maintenance cost | Start with 1–3 well-matched programs |
| Early private-label stockpiling | Inventory chokes cash flow | Turnover trouble | Small batches and dropshipping first |
| Treating inquiries as deals | Budgeting off inquiry amounts | Cash mismatch | Record inquiries and deals separately |
| Borrowing export qualifications | Signing under someone else's entity | Transaction and document risk | Name the real parties in the contract |
| Changing direction weekly | Domain, category, keywords keep rotating | No asset accumulation | Diagnose by symptom; do not restart wholesale |
| Treating three models as replacements | Closing the content site to do Amazon | Losing the traffic entry | Allow multiple models to coexist |

For stage-specific avoidance, see "common mistakes" at the end of each part.

---

## 5. The 180-Day Deliverables Table

**Table 0-4　Deliverables over 180 days**

| Stage | Deliverables | Format | Verifier |
|---|---|---|---|
| Day 1–7 | Category decision, keyword library, launched site | Tables + site | The operator |
| Day 8–30 | Content system, affiliate applications, monitoring process | CMS / repo + dashboards | The operator |
| Day 31–90 | Product validation report, page-level data table | Data tables | The operator |
| Day 91–120 | Supplier database, profit model | Tables + formulas | The operator |
| Day 121–150 | Inquiry system, source attribution records | CRM | The operator |
| Day 151–180 | Business-model decision memo | One-page doc | The operator |

---

## 6. Glossary

**Table 0-5　Glossary for this series**

| Term | One-line explanation |
|---|---|
| Affiliate | Promoting someone else's products for a commission on sales |
| FBA | Amazon's warehousing-and-shipping service |
| Content site | A site that earns search traffic via content, without selling directly |
| Transactional store | A storefront handling payment, orders, logistics itself |
| SEO | Earning organic search traffic via content and structure |
| GSC | The official tool for your own real search performance |
| GA4 | The tool for user-behavior analytics |
| SERP | The search results page, used to judge intent and competition |
| MOQ | A factory's minimum order quantity |
| OEM / ODM | Manufactured to your design / factory-designed with your label |
| CRM | A system for recording customers and follow-up status |
| Turnstile | A human-verification service that reduces spam form submissions |

---

## Closing

This framework turns "do not rush" into three concrete mechanisms: time only orders the sequence, it never decides promotion; every stage has an evidence gate; AI does repetitive labor, humans confirm facts and make business judgments. A one-person operation's real starting point is not a warehouse, inventory, or team — it is an indexable website, a database that traces revenue, and a niche-segment hypothesis that real data can correct. Traffic first, then products; validate demand first, then commit capital; integrate resources first, then build the brand.

**Next**: `01-stage1-product-selection-and-site.md` — the Day 1–7 selection scoring, first-version pages, and tech stack, put into practice.