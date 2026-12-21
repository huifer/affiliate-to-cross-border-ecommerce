# Tutorial Series (06): Cross-Cutting — Data System and Weekly Ops SOP

> **Author**: Hangzhou OPC Zhang San

---

## 0. Why This Part Runs Through Everything

For a one-person global e-commerce operation, the biggest risk is not not knowing how to do a step — it is **doing many actions without knowing whether they connect into one business chain**. Keywords bring page visits, pages send users to affiliate products or inquiry forms, the affiliate dashboard records orders, CRM records corporate customers, and factories and banks provide cost and collection evidence — these records must be strung together by the same objects and IDs.

This part solves four problems:

1. What data each stage produces, and where each piece is recorded;
2. How to compare page traffic and commercial results on the same row;
3. How to run a fixed weekly rhythm instead of rethinking direction daily;
4. What evidence must appear before switching stages or business models.

This is a tool part, not a database-selection part. Spreadsheets suffice early; introduce a database or automation only when task count, relations, and maintenance complexity genuinely grow.

---

## 1. The Minimum Data System: Eight Core Objects

### 1.1 Core entity relations

First, a term. **Plain definition**: a data model assigns each record class "what it records and what it connects to"; **analogy**: like a set of courier forms — dispatch, waybill, and receipt have different fields but are strung by the same tracking number; **example**: one keyword brings one page visit, the page sends the user to an affiliate link, the affiliate dashboard records an order, and only then can commission be computed; **boundary**: the model produces no facts — facts come from GSC, GA4, affiliate dashboards, factory quotes, CRM, and bank inflows.

**Figure 6-1　Core entity relationships**

```mermaid
erDiagram
    KEYWORD ||--o{ PAGE : targets
    PAGE ||--o{ TRAFFIC : produces
    PAGE ||--o{ AFFILIATE_CLICK : hosts
    AFFILIATE_CLICK ||--o{ ORDER : converts
    PAGE ||--o{ INQUIRY : hosts
    PRODUCT ||--o{ SUPPLIER : supplied_by
    ORDER ||--o{ REVENUE : counts_into
    INQUIRY ||--o{ REVENUE : counts_into
```

Conclusion: revenue has two source ends; never write an inquiry amount directly into realized revenue.

### 1.2 Field dictionary

**Table 6-1　Core entity field dictionary**

| Entity | Key fields | Governs | Break point if missing |
|---|---|---|---|
| Keyword | keyword, intent, market, target_url | Demand entry | Cannot map pages to search intent |
| Page | page_id, url, type, publish_date | Content asset | Cannot aggregate performance per page |
| Traffic | gsc_impressions, gsc_clicks, ctr, position | Search performance | Cannot tell whether content has demand |
| Affiliate click | program, product, clicked_at, landing_page | Commercial handling | Cannot tell which page brings buying intent |
| Product | product_id, price, commission_rate, orders | Product validation | Cannot screen products worth operating |
| Supplier | factory_name, moq, lead_time, certifications | Supply capability | Cannot recompute profit and delivery |
| Inquiry | lead_id, source_page, quantity, status | B2B leads | Cannot attribute or follow up |
| Revenue | revenue_type, amount, recognized_at, evidence | Financial fact | Cannot separate expected from received |

How to read Table 6-1: "governs" first, then "break point if missing." Fields exist so the next judgment has evidence to check — not for completeness' sake.

### 1.3 Minimum ID rules

| Object | Primary key | Linkage | Notes |
|---|---|---|---|
| Keyword | `keyword_id` | Links to pages via `target_url` | One keyword keeps one primary target page |
| Page | `page_id` | `url` as a readable helper | Keep history when URLs change |
| Affiliate click | `click_id` | Links `page_id`, `program`, `product_id` | Keep click time and landing page |
| Order | `order_id` | Links affiliate click or B2B inquiry | Keep platform order ID separate from internal ID |
| Product | `product_id` | Links pages, affiliate programs, suppliers | Fix the rule for splitting variants |
| Supplier | `supplier_id` | Links products, quotes, sample records | Never overwrite old records on entity change |
| Inquiry | `lead_id` | Links `source_page` and later orders | Keep the original need and human grading |
| Revenue | `revenue_id` | Links orders or fulfilled business | Separate expected, receivable, collected |

**Table 6-2　Four kinds of money that must not be mixed**

| State | Meaning | Evidence | Counts as "realized revenue"? |
|---|---|---|---|
| Expected | Derived from clicks, quotes, or order values | Models and assumptions | No |
| Contract | Customer ordered, contract established | Orders and contracts | No — confirm fulfillment and payment conditions first |
| Receivable | Fulfilled or confirmed receivable, not yet arrived | Delivery, invoices, receivable records | No |
| Collected | Funds confirmed by bank or payment provider | Collection vouchers | Yes |

This table is the financial red line of the whole data system. Platform-displayed sales, affiliate commissions, inquiry budgets, and modeled LTV all fail to automatically become "collected revenue."

---

## 2. Two Commercialization Paths: Pages Must Trace to Results

**Figure 6-2　Two paths from keyword to revenue**

```mermaid
flowchart LR
    A[Keyword] --> B[Page]
    B --> C[Organic traffic]
    C --> D[Affiliate click]
    D --> E[Product order]
    E --> H[Revenue]
    B --> F[B2B inquiry]
    F --> G[Quote & trade order]
    G --> H
```

Conclusion: the two paths share "keyword → page" and then fork; each needs its own evidence — affiliate dashboards for one, CRM and collection vouchers for the other. Neither set of numbers may substitute for the other.

### 2.1 Page-level performance

**Table 6-3　Page-level performance illustration (not real data)**

| Page | GSC clicks | Affiliate clicks | Deals | Commission |
|---|---:|---:|---:|---:|
| Best LED Strips | 800 | 120 | 8 | $24 |
| LED Strip Review | 300 | 90 | 12 | $36 |
| Lighting Guide | 1,200 | 15 | 1 | $3 |
| Outdoor Lighting | 600 | 100 | 10 | $45 |

The conclusion of Table 6-3 is not in the cells but in the arithmetic: the highest-traffic page earns only $3 in commission, while the review page turns 300 clicks into $36. Judging page value requires SEO data and commercial data on the same row.

Every page must at least answer:

1. Which keywords bring it impressions and clicks;
2. How many affiliate clicks it hosts;
3. How many orders and commissions those clicks produced;
4. Whether it brings corporate inquiries;
5. Which content has traffic but no commercial handling.

### 2.2 Data layering

**Table 6-4　Data layers and usage boundaries**

| Layer | Examples | Allowed use | Forbidden use |
|---|---|---|---|
| Fact | GSC clicks, affiliate orders, bank inflows | Quote directly with source and date | Rewrite as speculation |
| Computed | Commission rate, margin, page conversion | State the formula and denominator | Present results as dashboard facts |
| Judgment | A category is "worth doing" | Label as judgment with basis | Write as a validated conclusion |

**Table 6-5　Computed metrics must carry their denominator**

| Metric | Formula | Denominator boundary | Common miscomputation |
|---|---|---|---|
| Page affiliate CTR | Affiliate clicks ÷ page visits | Same window, same page | Substituting GSC clicks for page visits |
| Affiliate click conversion | Affiliate orders ÷ affiliate clicks | Same window, same attribution window | Dividing across attribution windows |
| Page commission yield | Page commission ÷ page visits | Same window, same page | Allocating site-total commission as causal |
| Inquiry conversion | Valid inquiries ÷ Wholesale/Contact visits | Same window, same source | Counting general questions as valid inquiries |
| Operating margin | Operating profit ÷ revenue | Same order or cost model | Putting expected revenue in the denominator |

A metric's denominator, observation window, filters, and version must be fixed. If the definition changes, do not put the two periods on one trend line.

---

## 3. The Weekly Operations Loop

**Table 6-6　A week of operations SOP**

| Day | Work | How | Output | Human checkpoint |
|---|---|---|---|---|
| Mon | GSC data analysis | AI summary | Impression, click, position changes | Judge whether it is a real signal |
| Tue | Keyword research | AI clustering | New keywords and page mapping | Confirm search intent |
| Wed | Content production | AI draft | Drafts pending verification | Facts and prices |
| Thu | Publishing and internal links | Script + human | Published pages | Links and disclosure |
| Fri | Affiliate data | AI summary | Clicks, orders, commissions | Reconcile line by line with dashboards |
| Sat | Factory and product research | AI-assisted | Supplier table updates | Samples and quotes |
| Sun | Weekly report and next week's tasks | AI-generated | Report, task list | Decide next-stage actions |

This table is a fixed rhythm, not a demand that every day produce everything. In a week without factory research, put the time into content verification, page optimization, or data repair; but Monday analysis and Sunday decisions must not be skipped for long — otherwise you only execute and never adjust direction.

**Figure 6-3　The weekly operations loop**

```mermaid
flowchart LR
    A[Mon data] --> B[Tue keywords]
    B --> C[Wed drafts]
    C --> D[Thu publish]
    D --> E[Fri affiliate]
    E --> F[Sun report]
    F --> A
```

Conclusion: give repetitive labor to AI, keep judgment and confirmation human — that is how one person runs this chain.

### 3.1 A weekly report has only six parts

| Part | Content | Boundary |
|---|---|---|
| Facts this week | Raw readings from GSC, GA4, affiliate, inquiries, spend | State source and window |
| Delta vs last week | Changes in same-definition metrics | Comparable only if definitions unchanged |
| Anomalies | Spikes, drops, missing data, conflicts | List causes to check |
| Actions executed | Publishing, redesigns, applications, supplier talks | Write action and result |
| Next week's tasks | Executable, owned, with deliverables | No vague goals |
| Questions needing human decision | Direction, budget, risk, stage switch | State the choice and deadline |

A weekly report cannot only list "what we did this week." A useful report answers: which facts changed, which anomalies need handling, what to stop and what to continue next week.

---

## 4. Stage Decisions: Let Evidence Trigger Actions

### 4.1 Action trigger conditions

**Table 6-7　Stage decision conditions**

| Signal | Evidence | Action |
|---|---|---|
| Impressions and long-tails keep growing | GSC trend | Keep investing in SEO |
| Traffic but weak conversion | Page-level and affiliate clicks | Optimize commercial handling |
| Product has real orders | Affiliate dashboard + cost recheck | Start supply-chain validation |
| Corporate procurement demand appears | Inquiry records + supplier matching | Start B2B |
| Margin and cash both validated | Profit table + fulfillment records | Evaluate Amazon / Shopify |

Every row of Table 6-7 has at least two evidence entries: a business signal and supporting evidence. Signal without evidence — do not switch; evidence without a surviving signal — do not continue investing.

**Figure 6-4　The decision tree**

```mermaid
flowchart TD
    A[Real impressions?] -->|no| B[Fix indexing and keywords]
    A -->|yes| C[Affiliate clicks?]
    C -->|no| D[Add commercial handling]
    C -->|yes| E[Orders or inquiries?]
    E -->|no| F[Keep validating the product]
    E -->|yes| G{Where do orders come from}
    G -->|affiliate| H[Keep scaling and selecting]
    G -->|B2B| I[Enter trade cooperation]
    H --> J[Evaluate self-operated models]
    I --> J
```

Conclusion: not every project must end at Amazon or Shopify; staying where cash flow is stable is also a sound decision.

### 4.2 Stage-gate records

Each time you prepare to switch stages, write a short record:

| Field | Filling requirement |
|---|---|
| Current stage | Use the tutorial's official stage name |
| Target stage | Write only the next one |
| Trigger signal | What specifically happened |
| Supporting evidence | Source, window, record ID or file |
| Unmet conditions | List honestly; do not hide |
| Decision | Continue / pause / switch / abandon |
| Investment ceiling | Time, cash, tools |
| Review time | When to re-judge |

Without stage-gate records, it is easy to mistake "the calendar arrived" for "the evidence arrived."

---

## 5. Prompt for This Part (1)

### Weekly business report

Input: a week of GSC, GA4, affiliate, inquiry, spend data.

```text
Generate a weekly report from the provided data.
Structure: facts this week, delta vs last week, anomalies, actions executed, next week's tasks, questions needing human decision.
Write facts and computations separately; GSC clicks must not be written as revenue; inquiry amounts must not be written as deal amounts.
Output: the report and a decision list.
```

Output: the weekly report. Red line: speculative data must be labeled as speculative.

**Table 6-8　Four steps to turn an AI weekly report into an actionable one**

| Step | What to do | Acceptance |
|---|---|---|
| 1 Fix definitions | State window, denominator, metric version | Two weeks directly comparable |
| 2 Attach raw readings | Every conclusion traces to a table or dashboard | No "probably" replacing a source |
| 3 Separate fact from judgment | Fact, computation, judgment in separate sections | No conclusion masquerading as dashboard data |
| 4 Give actions and exits | Every anomaly has an action, owner, stop condition | Directly executable next week |

---

## 6. Data Quality Checks and Common Mistakes

### 6.1 Weekly data checks

**Table 6-9　Data quality checklist**

| Check | Pass standard | If it fails |
|---|---|---|
| Page key | One page has one primary `page_id` | Merge duplicates; keep URL mapping |
| Source page | Affiliate clicks and inquiries land on a specific page | Add sources; do not default to "direct" |
| Time window | Compared metrics share one observation window | Mark incomparable; stop trend conclusions |
| Denominator | Every ratio has an explicit numerator and denominator | Fix the definition; do not compare by feel |
| Revenue state | Expected, contract, receivable, collected separated | Split records; fix the financial definition |
| Human confirmation | A/B inquiries, publishing, contract clauses confirmed by a human | Return to the responsibility table; no auto-pass |
| Version | Metric, scoring, rule changes dated | Present pre/post-change data in segments |

### 6.2 High-frequency mistakes

| Mistake | Symptom | Consequence | Fix |
|---|---|---|---|
| Treating GSC clicks as revenue | Pretty reports, no cash | Distorted decisions | Revenue = transaction and collection evidence only |
| Treating inquiry amounts as deals | Forecasting revenue from customer budgets | Cash mismatch | Record inquiries and deals separately |
| Treating third-party valuations as facts | Quoting the tool's Value directly | Exaggerating results | Label estimates and their algorithm |
| Metrics without denominators | Only "8% conversion" | Cannot tell good from bad | Write formula, denominator, window |
| Mixing denominators | Dividing GSC clicks by GA4 visits | Distorted conversion | Fix the two click/visit definitions |
| Page-ID drift | One page split into two rows after a URL change | History incomparable | Keep URL mapping and a stable primary key |
| Weekly reports that only summarize | Lots of numbers, no decisions | Next week repeats old actions | Add pending questions and exits |
| Reshaping the whole site daily | Cannot tell which action worked | Attribution chaos | Change by page, hypothesis, and window |

---

## 7. Deliverables of This Part

**Table 6-10　Cross-cutting data and ops deliverables**

| Deliverable | Minimum content | Format | Verifier |
|---|---|---|---|
| Keyword table | Keyword, intent, target page, status, performance | Table | Operator |
| Page data table | Page, traffic, affiliate clicks, inquiries, revenue state | Table | Operator |
| Product and supplier table | Product, quotes, MOQ, lead time, samples, evidence | Tables + files | Operator |
| Inquiry records | Original text, source, grade, missing fields, status | CRM / table | Operator |
| Revenue records | Expected, contract, receivable, collected + vouchers | Table / finance system | Operator |
| Weekly report | Facts, deltas, anomalies, actions, pending decisions | Doc | Operator |
| Stage-gate records | Trigger signal, evidence, unmet conditions, decision | Doc | Operator |

---

## Closing

The value of a data system is not "how complete the tables look" but making every business judgment trace back to evidence. Keywords tell you where demand comes from; pages tell you what content did; affiliate clicks and inquiries tell you whether commercial handling happened; suppliers, costs, and collections tell you whether the business holds. Weekly reports turn evidence into next actions; stage gates stop time and investment from replacing evidence.

At this point the full one-person global e-commerce playbook forms a complete loop:

1. `00-overview-roadmap-stage-gates.md`: route, stage gates, master tables, and result figures;
2. `01-stage1-product-selection-and-site.md`: pick a testable niche and build the site and data chain;
3. `02-stage2-content-system-and-affiliate-validation.md`: connect keywords, pages, impressions, and commercial clicks;
4. `03-stage3-supply-chain-and-profit-model.md`: validate supply with samples and full cost;
5. `04-stage4-b2b-inquiry-handling.md`: turn corporate visitors into gradeable, traceable inquiries;
6. `05-stage5-trade-cooperation-and-model-choice.md`: turn a real opportunity into one fulfillment with clear responsibilities;
7. `06-data-system-and-weekly-ops-sop.md`: run the whole journey on one data system and weekly rhythm;
8. `07-payments-withdrawals-and-fx-compliance.md`: keep every inflow backed by real transactions, a consistent entity, and verifiable vouchers;
9. `08-tax-and-overseas-affiliate-platforms.md`: give every tax type an owner, and every affiliate commission the right platform.

Traffic first, then products; validate demand first, then commit capital; integrate resources first, then build the brand.