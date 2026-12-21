# Tutorial Series (01): Stage 1 — Product Selection and Site Build (Day 1–7)

> **Author**: Hangzhou OPC Zhang San

---

## 0. Where This Part Sits

Stage 1 does not deliver "a fully thought-out business plan." It delivers **a hypothesis that real data can correct, and a website that can collect data**.

- **In**: 1 niche segment selected.
- **Out**: Site reachable, sitemap OK, GSC and GA4 collecting data.
- **Not doing**: no brand design, no inventory, no full storefront, no 30-day market study.

**Judgment for this part**: selection ends not with "picking right" but with "picking a hypothesis that data can correct"; the site build ends not with "good-looking" but with "data archivable per page."

---

## 1. Product Selection: Give Yourself at Most 3 Days

### 1.1 The five-dimension niche scoring model

**Table 1-1　Five-dimension niche scoring model (illustrative weights)**

| Dimension | Weight | What to look at | Evidence source |
|---|---:|---|---|
| Overseas demand | 25% | Active search and clear buying scenarios | Google Trends, keyword tools, SERP |
| China supply-chain advantage | 25% | Factory count, industrial clusters, cost and capacity | 1688, Made-in-China, factory sites |
| Margin room | 20% | Price, commission, sourcing and fulfillment cost | Affiliate terms, quotes, profit formula |
| SEO entry feasibility | 15% | SERP competition, long-tail opportunities | Search results, GSC (post-launch) |
| Repeat and expansion | 15% | Consumables, accessories, upgrades, B2B procurement | Product structure, industry buying info |

The weights in Table 1-1 are an illustrative starting point, not an industry standard. Note: weights decide "which dimension is more fatal when it drags down the total" — they do not license you to skip a dimension.

**Table 1-2　Dimension pass/fail criteria**

| Dimension | Entry condition (illustrative) | Confirmed by | Recorded fields | Consequence of failing |
|---|---|---|---|---|
| Overseas demand | ≥10 relevant English search terms with verifiable demand signals | Operator screenshots for the record | demand_signals, checked_at | Personal interest only; cannot open a project |
| Supply-chain advantage | ≥3 domestic factories contactable | Operator records factory links and contacts | supplier_count, source_url | Cost cannot be validated later |
| Margin room | Can write a full cost-item list, not just a price | Operator recomputes with the Part 03 profit formula | cost_items, margin | Could sell more and lose more |
| SEO entry feasibility | Long-tail opportunities in the top 20 results | Operator saves a SERP snapshot | serp_snapshot, difficulty | Published content gets no impressions |
| Repeat and expansion | Can name accessories or B2B procurement scenarios | Operator records scenario sources | repeat_reason, b2b_signal | One-off deals only; assets hard to accumulate |

Table 1-2 is the "judgment manual" for Table 1-1: the entry condition decides whether you can score, the evidence decides who confirms, and missing fields break the data chain later. For example, writing "there seems to be a markup" for margin room without cost_items means that, when you compute the full cost in Part 03, international logistics, returns, and after-sales were never in the model.

Use Prompt 1 for the first pass: 20 niche segments → 5 candidates → 3 recommendations, then verify search volume, commissions, and supply capability with tools and real factories. **AI judgments are hypotheses, not data.**

**Figure 1-1　The selection funnel**

```mermaid
flowchart TB
    A[20 niche segments] --> B[Five-dimension scoring]
    B --> C[5 candidates]
    C --> D[3 recommendations]
    D --> E[1 testable market]
    E --> F[Correction by real data]
```

Conclusion: selection ends not with "picking right" but with "picking a hypothesis that data can correct."

---

## 2. Tech Stack and Cost: Keep the Foundation Light

### 2.1 Recommended stack

One key term first. **Astro (a static site generator), plainly**: it "prints" articles into static pages ahead of time, so visitors get the page directly instead of the server querying a database and assembling it live. **Analogy**: like a bookshop that shelves books in advance instead of a clerk copying one out on request. **Example**: the same "Best" article opens without a database query on a static site, and crawlers fetch it more directly; if you need logins, live inventory, or a cart, that is not its home turf. **Boundary**: suited to content-led sites with controllable update frequency; not suited to highly interactive transactional stores.

**Table 1-3　A one-person, low-cost tech stack**

| Module | Recommended | Free to start | Why | When to switch |
|---|---|---|---|---|
| AI coding | Claude Code / Codex-class coding agents | Usage-based | Helps one person build, script, and batch-edit | Reduce usage once stable |
| Frontend | Astro | Yes | Static HTML, good for SEO content sites | Switch to a transactional store when logins/trading are needed |
| Styling | Tailwind CSS | Yes | Fast visual consistency | Usually never |
| Content | Markdown / MDX | Yes | Articles as files, version-friendly | Move to a CMS for multi-person collaboration |
| Hosting | Cloudflare Pages | Free tier | Static hosting, few servers to maintain | Beyond bandwidth or dynamic needs |
| Versioning | GitHub | Yes | Content and code stay traceable | Usually never |
| Search data | Google Search Console (GSC) | Yes | Real impressions, clicks, positions of your own site | Never — it is a source of facts |
| Behavior data | GA4 | Yes | Page visits and user behavior | Never — just keep it separate from revenue |
| Form protection | Cloudflare Turnstile + lightweight form service | Free tier | Fewer spam inquiries | Move to a mature form tool at volume |
| Database | MySQL, or none yet | Optional early | Introduce only when relational queries are truly needed | When data relations get complex |
| Automation | n8n / cron | Free tier | GSC sync, weekly reports, content checks | Pay as tasks grow |

How to read Table 1-3: look at "free to start" first, then "when to switch" — the latter is your trigger for not spending money too early. The database row's "none yet" means: archive GSC, GA4, and affiliate-dashboard data into per-page spreadsheets first; only introduce MySQL when you truly need cross-table joins.

**Table 1-4　Early cash-cost estimate (illustrative, USD/year)**

| Item | Early cost | Notes | When it becomes paid |
|---|---:|---|---|
| Domain | 10–20 | Annual renewal | Always needed |
| Static hosting | from 0 | Free tier suffices | Beyond bandwidth or dynamic needs |
| Code hosting | from 0 | Private repos usually have a free tier | Teams or advanced features |
| GSC / GA4 | 0 | Search and behavior data | Free, but fixed feature boundaries |
| AI tools and APIs | usage-based | Prompt and automation calls | As content or automation scales |
| Keyword tools | from 0 | Run the process on free tools first | When you need more accurate volume/difficulty |
| Forms / CRM | from 0 | Start on free tiers | As leads and seats grow |
| Samples and international shipping | separate | Only in supply-chain validation | Pay once product validation starts |
| Payments, logistics, compliance | separate | Only with real transactions | Pay once the transaction stage starts |

This table draws one line: the first seven rows are **infrastructure cost**, compressible to near zero; the last two are **operating cost**, which become real the moment you validate products and transactions. **Zero infrastructure cost does not equal zero operating cost.**

**Figure 1-2　The low-cost technical architecture**

```mermaid
flowchart TB
    A[AI coding agents] --> B[Astro content site]
    B --> C[Static deploy and access]
    C --> D[GSC & GA4 data]
    C --> E[Affiliate clicks & inquiries]
    D --> F[Business data tables]
    E --> F
    F --> G[Revenue attribution report]
```

Conclusion: the point of the architecture is not how much tech, but that keywords, pages, clicks, inquiries, and revenue can be strung on one line. The field dictionary and the two commercialization paths are detailed in Part 06.

---

## 3. Site Build: First Version in 1–2 Days

The first-version directory only needs:

```text
/
├── Home
├── Categories
├── Best Products
├── Comparisons
├── Reviews
├── Guides
├── About
├── Contact
├── Wholesale (later)
├── Privacy Policy
└── Affiliate Disclosure
```

**Table 1-5　First-version page list and acceptance**

| Page | Job | Must-have elements | Acceptance |
|---|---|---|---|
| Home | States which niche the site covers | Topic statement, category entries | A visitor knows the topic at a glance |
| Categories | Bridging category entries | Category descriptions, internal links | Every category reaches real content |
| Best Products | Serves commercial-investigation intent | Recommendation reasons, comparison dimensions | Clear purchase-decision info |
| Comparisons | Serves comparison intent | Side-by-side dimensions, use cases | No conclusion from one "better" |
| Reviews | Serves review intent | Fact sources, testing boundaries | No fabricated testing experience |
| Guides | Serves informational search | Steps, scenarios, problem solving | Answers the user's question standalone |
| About | Baseline trust | Positioning and editorial principles | No invented credentials |
| Contact | Receives inquiries and contact | Form, response method | Form submits and you receive it |
| Wholesale | Later B2B reception | Procurement terms, customization notes | Placeholder OK pre-launch |
| Privacy Policy | Basic compliance | Data-usage statement | Consistent with form behavior |
| Affiliate Disclosure | Affiliate-relationship disclosure | Commission-relationship statement | Done before applying to any affiliate program |

Read Table 1-5 by "which step breaks if it is missing": no disclosure page and affiliate applications may fail review; no Contact and the B2B inquiries of Part 04 have nowhere to land.

On "indexing": **plainly**, it means a search engine has put your pages in its catalog; **analogy**, like a library cataloging new books — uncataloged books cannot be found; **example**, if GSC's "indexed" page count stays at 0, no amount of writing gets you into the search catalog; **boundary**, indexing does not equal ranking, and ranking does not equal clicks. A first launch only needs: reachable, sitemap OK, robots.txt not blocking by mistake, sane titles/descriptions, mobile usable, and GSC + GA4 collecting data.

**Figure 1-3　Site information architecture**

```mermaid
flowchart TB
    A[Home] --> B[Best]
    A --> C[Comparisons]
    A --> D[Reviews]
    A --> E[Guides]
    A --> F[Categories]
    A --> G[Wholesale inquiries]
```

Conclusion: the directory is organized by search intent, not by the product list in your head.

---

## 4. Prompts for This Part (3)

> Each comes with "input — prompt — output — red line." Prompts are scaffolding, not sources of fact.

### Prompt 1　Niche product selection

Input: target market, business model, candidate industries.

```text
You are a global cross-border e-commerce market research analyst.
Goal: find overseas niche segments suitable for a one-person company.
Model: SEO content site for traffic → affiliate marketing for validation → China supply chain → B2B inquiries → optional private brand.
Analyze along: English-market demand, Google search demand, keyword competition, average order value, affiliate program availability, China supply-chain advantage, factory count, logistics complexity, repeat purchase and accessories, B2B opportunity, compliance risk.
Output: 20 niche segments with scoring rationale, top 5 candidates, final 3 recommendations, main risk per market.
Do not fabricate search volume, commissions, or market size; mark missing data as "to verify".
```

Output: candidate-market table and a verification checklist. Red line: AI judgments are hypotheses; verify with tools and real factories.

### Prompt 2　Competitor and SERP research

Input: target keyword, target market.

```text
You are an SEO analyst.
Analyze the current search results for [keyword]: page-type distribution, common content structures, main competing sites, content gaps, likely follow-up questions.
Describe only what is verifiable in the results; do not speculate on search volume.
Output: a competition-structure table, entry angles, and a list of pages to open manually.
```

Output: a SERP snapshot summary and entry angles. Red line: do not write speculated competition strength as fact.

### Prompt 3　Keyword clustering and page mapping

Input: a keyword list.

```text
Cluster the following keywords by search intent: informational, commercial-investigation, transactional, comparison, B2B.
For each class give: representative terms, recommended page type, matching section, priority.
One intent is served by one page type only; do not build duplicate pages.
Output: a keyword-to-page mapping table.
```

Output: a table ready to import into the keyword library. Red line: do not substitute word frequency for intent judgment.

---

## 5. Common Mistakes and Deliverables

**Table 1-6　Stage-1 high-frequency mistakes**

| Mistake | Symptom | Consequence | Fix |
|---|---|---|---|
| 30 days of product selection | Never launches | No data to correct assumptions | 3 days to candidates; launch first |
| A month of site building | Forever editing the template | Misses the content validation window | Finish v1 in 1–2 days |

**Deliverables**: category decision, keyword library, launched site; format: tables + site; verifier: the operator (first row of Table 0-5 in the overview).

**Promotion check**: open GSC — site verified, sitemap submitted, pages being crawled; open GA4 — visit events arriving. All three pass → move to `02-stage2-content-system-and-affiliate-validation.md`; otherwise fix crawl and data plumbing first, add no content.