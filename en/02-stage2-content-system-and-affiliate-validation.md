# Tutorial Series (02): Stage 2 — Content System and Affiliate Validation (Day 8–90)

> **Author**: Hangzhou OPC Zhang San

---

## 0. Where This Part Sits

Stage 2 does not answer "how many articles per day." It answers: **which pages bring real demand, and does that demand convert into commercial clicks.**

- **In**: the site is live; the keyword library and first-version directory are usable.
- **Out**: GSC shows real impressions and long-tail terms; the affiliate dashboard shows trackable real clicks.
- **Not doing**: no volume-for-volume's-sake padding, no stocking up on a single click, no publishing raw AI drafts.
- **Upstream artifacts**: Stage 1's category decision, keyword library, and launched site. See `01-stage1-product-selection-and-site.md`.

**Judgment for this part**: the goal of a content system is not "publish as much as possible" but to build a repeatable, data-correctable "keyword → page → search performance → commercial click" chain.

---

## 1. Keywords Are the Business Entry, Not Title Material

### 1.1 Five search intents and page roles

**Table 2-1　Keyword types, page types, and commercial purpose**

| Type | Example | Page type | Commercial purpose |
|---|---|---|---|
| Informational | How does smart lighting work | Guides | Acquire users |
| Commercial-investigation | Best smart lighting systems | Best | Product recommendations |
| Transactional | Smart lighting price | Best / product page | Purchase decision |
| Comparison | Philips Hue vs Govee | Comparisons | Support the deal |
| B2B | Wholesale smart lighting | Wholesale | Corporate inquiries |

How to read Table 2-1: first decide what decision the user is trying to make, then the page form; do not pre-decide "Best" and force every keyword into it. One intent is served by one page type in principle, so pages do not fight over the same query.

The keyword table should keep at least these fields:

| Field | Purpose |
|---|---|
| keyword | The raw search term |
| search_intent | informational, commercial-investigation, transactional, comparison, or B2B |
| market | Target market |
| language | Page language |
| target_url | Which page should serve this term |
| page_type | Best, Comparison, Review, Guide, or Wholesale |
| content_status | to-write, brief, draft, verified, published |
| gsc_impressions | GSC impressions |
| gsc_clicks | GSC clicks |
| conversion_count | Affiliate clicks or inquiries the page produced |

If you keep only keyword and volume, a published article can no longer answer "did this page produce any commercial signal." A spreadsheet archive is the minimum viable approach; introduce a database only when tasks and joins genuinely grow. Field governance and data layering are covered in `06-data-system-and-weekly-ops-sop.md`.

**Figure 2-1　The keyword-to-page production pipeline**

```mermaid
flowchart LR
    A[Keyword pool] --> B[Intent classification]
    B --> C[SERP check]
    C --> D[Content brief]
    D --> E[AI draft]
    E --> F[Fact verification]
    F --> G[Publish]
    G --> H[GSC monitoring]
    H --> A
```

Conclusion: AI joins at the brief and draft; fact verification and pre-publish confirmation stay human; data returning to the keyword pool is what makes the pipeline a loop.

### 1.2 The first batch covers real questions

Plan 20–30 valid pages first: 5 topic pages, 8 Best / Buying Guides, 5 comparisons, 5 reviews, 5 tutorials. The numbers are an illustrative starting point — adjust per niche; do not produce pages without standalone value just to hit a count.

**Table 2-2　First content mix and task requirements**

| Page group | Illustrative count | Main job | Pre-publish focus |
|---|---:|---|---|
| Topic pages | 5 | Explain the domain, connect sub-content | Topic boundaries, internal links to children |
| Best / Buying Guide | 8 | Serve commercial investigation and buying judgment | Comparison dimensions, recommendation basis, affiliate disclosure |
| Comparison pages | 5 | Answer "A or B" | Use cases, difference items, source dates |
| Review pages | 5 | Answer "worth buying?" | Real testing, or explicitly "based on public information" |
| Tutorial pages | 5 | Answer concrete how-to questions | Complete steps, clear conditions, no over-promising |

**Figure 2-2　Topic-cluster structure**

```mermaid
flowchart TB
    A[Smart lighting topic] --> B[Best strips]
    A --> C[Brand comparison]
    A --> D[Product review]
    A --> E[Install guide]
    A --> F[Scenario plans]
```

Conclusion: one page can cover many keywords; never judge an article's value by a single keyword.

---

## 2. Content Briefs and the Pre-Publish Quality Gate

### 2.1 The brief decides what problem the page solves

A qualified brief answers at least: what is the real search intent, which questions do users care about, what structures already exist in the results, what do competing pages miss, and which specific problem does this page solve. Title, description, H1/H2/H3, internal and external links, FAQ, structured-data suggestions, and pre-publish checks all derive from those questions.

The brief is not a finished draft, nor a prompt for "making AI sound better" — it is a task contract: **page goal, audience questions, available evidence, and publishing no-gos are fixed before the draft.**

### 2.2 The pre-publish quality gate

**Table 2-3　Pre-publish content quality gate**

| Check | Pass standard | Confirmed by | Failure exit |
|---|---|---|---|
| Search intent | Page form matches the query purpose | Operator | Rewrite the page type |
| Specs and prices | Official source with date | Operator | Mark as unverified; do not publish |
| User reviews | No fabrication, no unlicensed copying | Operator | Delete the section |
| Testing experience | Write "tested" only with real records | Operator | Change to "based on public information" |
| Fact vs inference | Written in two separate columns | Operator | Add labels |
| Internal links | At least 2 links to same-topic pages | Operator | Add links before publishing |
| Disclosure | Includes affiliate-relationship statement | Operator | Add the disclosure link |

How to read Table 2-3: every item has a confirmer and a failure exit. A check without an exit is no check, because nobody knows whether to publish, rework, or retract when a problem appears.

AI is good at research, structure, and drafts; it must not replace these four judgments: whether facts are true, whether prices and specs are still valid, whether user experience is fabricated, and whether the page truly matches search intent.

---

## 3. The Weekly Rhythm: Turn Content Production into a Line

**Table 2-4　A one-person weekly content rhythm (illustrative)**

| Work | Frequency | How | Output |
|---|---|---|---|
| Keyword research | 20–30/week | AI clustering + human confirmation | New keyword-library rows |
| New content | 3–5/week | AI draft + human verification | Published pages |
| Old-content optimization | 2–3/week | GSC-data driven | Update records |
| Internal-link check | 1/week | Script + manual spot check | Link tasks |
| Data analysis | 1/week | AI summarizing GSC / GA4 | Weekly report |

Frequency is capacity planning, not a hard quota. If verification or internal links are behind, publish less — do not push unverified drafts into the queue. The full weekly arrangement is in `06-data-system-and-weekly-ops-sop.md`.

### 3.1 Diagnose by symptom; do not overturn direction on a whim

**Table 2-5　Four symptoms and their actions**

| Symptom | Check first | Action |
|---|---|---|
| No impressions | Crawl, indexing, keyword difficulty, content quality | Fix technical items or switch to easier long-tails |
| Impressions but no clicks | Title, description, intent match | Rewrite title and first paragraph |
| Clicks but no affiliate clicks | Commercial handling, link placement, recommendation reasons | Add comparison tables and purchase paths |
| Affiliate clicks but no deals | Price, brand, purchase experience, attribution window | Change product or check affiliate rules |

The diagnostic order must run left to right: fix upstream data and technical issues first, then content and commercial handling, and only then discuss products and attribution. With multiple symptoms at once, handle the most upstream bottleneck first — otherwise later fixes cannot be attributed.

### 3.2 The change traffic lights: grade actions by risk

Symptom diagnosis answers "what to change"; the traffic lights answer "how big an action, at what pace." The same action carries different risk on different sites — the tables below are a general grading for content sites and standalone stores (illustrative, not official rules). Even green-light items need a change log, or problems cannot be attributed. One principle runs through all four tables: after a yellow action, wait 2–4 weeks of data before the next batch; red does not mean "never do it" — it means "not as a single overnight action."

**Table 2-5A　Body-content traffic lights**

| Light | Action | Pace requirement |
|---|---|---|
| 🟢 Go | Fix typos, repair dead links, add real data, refresh outdated info | Ship normally; only touch the update date when content actually changed; keep a change log |
| 🟡 Caution | Major rewrites of core landing-page copy, retargeting the goal keyword | Change one variable at a time; wait 2–4 weeks of GSC data |
| 🔴 Stop | Changing nothing yet bumping publish dates daily or lastmod site-wide | Do not; this fakes freshness to search engines and damages trust across the whole site |

**Table 2-5B　Title traffic lights**

| Light | Action | Pace requirement |
|---|---|---|
| 🟢 Go | Fix duplicate titles, fix clearly broken titles | Ship normally; duplicate titles are defect repair, not an optimization attempt |
| 🟡 Caution | GSC shows high impressions with low clicks — targeted CTR optimization | Locate by the Table 2-5 symptoms, then change batch by batch; wait 2–4 weeks |
| 🔴 Stop | Rewriting titles three times a week to get lucky; force-stuffing years for freshness | Do not; titles are the attribution unit — after frequent changes the data cannot tell which version worked |

**Table 2-5C　Redesign traffic lights**

| Light | Action | Pace requirement |
|---|---|---|
| 🟢 Go | Local style tweaks, loading-speed work, fixing mobile layout breaks | Ship normally; keep a change log |
| 🟡 Caution | Swapping templates section by section, adjusting internal-link structure | Batch and stage; wait 2–4 weeks of data before the next batch |
| 🔴 Stop | A whole-site overnight redesign that also changes URLs without 301s | Do not; when URLs must change, roll 301s batch by batch and monitor indexing |

**Table 2-5D　Page-addition traffic lights**

| Light | Action | Pace requirement |
|---|---|---|
| 🟢 Go | Lay down 10–20 core pages before launch; after launch, publish steadily at high-quality capacity | Every page passes the publishing quality gate (Table 2-3) |
| 🟡 Caution | Programmatic SEO (pSEO) released in batches | Let the indexing rate decide the next batch; if it keeps falling, stop and fix quality |
| 🔴 Stop | Flooding a new site with hundreds of homogeneous AI articles overnight | Do not; this is exactly the scaled content abuse red line, and it fails this part's Table 2-3 quality gate |

How to read it: all yellow actions across the four tables share one staging rule — do them in batches, wait 2–4 weeks of data, then the next batch. If GSC data goes wrong during staging (impressions drop, mass de-indexing), roll back to the previous batch first, then diagnose with Table 2-5 — do not stack new actions on top. If a red action truly must happen (e.g., URL changes), split it into small batches with a rollback path (e.g., 301s), converting it into yellow-green pace.

---

## 4. Affiliate Validation: Check the Rules First, Then the Clicks

### 4.1 The revenue equation is not an earnings promise

Monthly affiliate commission = orders × average order value × effective commission rate.

Illustration: 50 orders × $100 × 3% = $150. The equation only shows that "traffic is not revenue, clicks are not deals"; in reality deduct returns and cancellations, and respect attribution windows and settlement rules. Only orders and commissions in the affiliate dashboard count as evidence of income facts.

### 4.2 Check program terms before applying

**Table 2-6　Affiliate program intake check**

| Check | Where | If it fails |
|---|---|---|
| Accepts new sites | Program terms | Switch programs or build content first |
| Content-count requirements | Program terms | Add content before applying |
| Country restrictions | Program terms | Adjust the target market |
| Traffic requirements | Program terms | Keep doing SEO |
| Minimum payout | Payment page | Assess whether it is worth it |
| Payee entity | Payment terms | Switch to a program supporting your entity |
| SEO / paid-promotion rules | Program terms | Avoid violating promotion |
| Brand-term bidding limits | Program terms | Adjust the bidding strategy |

Every row of Table 2-6 should open to an official terms page or dashboard as evidence; if you cannot find it, mark it "to verify" — do not substitute experience or secondhand articles. Start with 1–3 well-matched programs; do not apply to dozens of low-match ones at once. For payment methods, tax forms (e.g., W-8BEN), and withholding specifics, see Part 08, "Tax and Overseas Affiliate Platforms."

### 4.3 Four-step diagnosis for affiliate stagnation

**Figure 2-3　Four-step diagnosis for affiliate stagnation**

```mermaid
flowchart TD
    A[Idepressions?] -->|no| B[Check crawl, index, term difficulty]
    A -->|yes| C[Clicks?]
    C -->|no| D[Fix title and intent match]
    C -->|yes| E[Affiliate clicks?]
    E -->|no| F[Add commercial handling and links]
    E -->|yes| G[Deals?]
    G -->|no| H[Check price and attribution rules]
    G -->|yes| I[Enter product validation]
```

Conclusion: four symptoms, four actions — none of them requires changing domains and starting over; fix the most upstream first, then look downstream.

---

## 5. Prompts for This Part (4)

> Each comes with "input — prompt — output — red line." Prompts are scaffolding, not sources of fact.

### Prompt 1　SEO content brief

Input: niche, target keyword, page type.

```text
You are an overseas SEO content strategist.
Site positioning: [niche]; target market: [market and language];
target keyword: [keyword]; page type: [Best/Review/Comparison/Guide].
First analyze: real search intent, user questions, common structures in results, competitor gaps, the specific problem this page solves.
Output: SEO Title, Meta Description, H1, H2/H3 structure, internal-link suggestions, authoritative external sources, FAQ, Schema suggestions, pre-publish verification checklist.
Do not fabricate specs, prices, reviews, or testing experience.
```

Output: a content brief. Red line: every number in the brief must trace back to a source.

### Prompt 2　Content production

Input: brief, verified materials.

```text
Write a first draft from the brief and the provided verified materials.
Requirements: conclusion first, then reasons; one idea per paragraph; separate fact from inference; label specs and prices with source dates; no keyword stuffing; no fabricated first-hand testing.
Output: draft body, a list of data for human verification, and suggested internal-link insertion points.
```

Output: a draft pending review. Red line: AI drafts must not be published directly.

### Prompt 3　Content update and optimization

Input: GSC data, existing page.

```text
Below are a page's GSC data and body.
Identify where these three problems appear: high impressions/low clicks, positions 5–20, impressions without clicks.
Output: titles and first paragraphs to rewrite, content gaps to fill, expected impact and uncertainty.
Do not promise ranking or traffic gains.
```

Output: an update task sheet. Red line: updates must be based on real GSC data.

### Prompt 4　Affiliate program screening

Input: product category, site status.

```text
List affiliate program candidates matching [category].
Check each item: accepts new sites, content-count requirements, regional limits, commission and attribution window, payout threshold, payee entity, SEO and brand-term rules.
For each item note the source link and verification date; mark anything unverifiable as "to verify".
Output: three columns — can apply, to verify, not recommended.
```

Output: an application list. Red line: commissions and windows follow official terms.

---

## 6. Common Mistakes, Deliverables, and the Promotion Check

**Table 2-7　Stage-2 high-frequency mistakes**

| Mistake | Symptom | Consequence | Fix |
|---|---|---|---|
| Publishing AI drafts directly | Unreliable specs, prices, reviews | Trust and compliance risk | Verify manually before publishing |
| Batch-applying to affiliates | Dozens of programs, zero conversion | Rising maintenance cost | Start with 1–3 well-matched programs |
| Reshaping the whole site daily | Cannot tell which action worked | Attribution chaos | Change page by page, symptom by symptom |
| Treating GSC clicks as revenue | Pretty reports, no cash | Distorted decisions | Revenue = affiliate dashboard and bank inflows only |
| Lowering quality for publish count | Duplicate pages, unanswered questions | Indexing and trust damage | Cut volume to a verifiable quality |

**Deliverables**: content system, 1–3 affiliate applications, monitoring process, first content assets, page-level data table; format: repo + GSC/GA4 + affiliate dashboards + data tables; verifier: the operator.

**Promotion check**:

1. GSC shows real impressions and clicks per page, not just "installation complete";
2. At least one batch of long-tail terms appears, and you know which pages are being recalled;
3. The affiliate dashboard shows trackable real clicks, or an explicit record of "applied, no clicks yet";
4. Pages, search clicks, and affiliate clicks are archived under the same `target_url / page_id`;
5. All published commercial content carries the affiliate disclosure.

Items 1, 2, 4, and 5 met, plus a real affiliate click on item 3 → you may enter Stage 3 "supply chain and profit model" for product validation. No real affiliate clicks does not mean failure — keep working the diagnostic table; but do not skip validation and stockpile inventory.