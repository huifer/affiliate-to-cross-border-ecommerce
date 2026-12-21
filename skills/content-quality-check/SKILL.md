---
name: content-quality-check
description: Use when auditing a page, article, or content template for content quality, E-E-A-T, helpfulness, or page experience before publishing or refreshing; runs an evidence-based 10-area checklist with a KEEP/IMPROVE/CONSOLIDATE/REMOVE verdict and per-finding evidence, never a single quality score. Not for structural tag audits (on-page SEO), crawl/index issues, or domain-level trust scoring. 内容质量审计/E-E-A-T/发布前质检/内容删留决策
---

# Content Quality Check

Audit one content artifact (or one template) against a 10-area, evidence-oriented checklist. Output is a prioritized issue list with evidence per finding plus a **KEEP / IMPROVE / CONSOLIDATE / REMOVE** verdict — never a composite quality score.

Framework adapted from the [SEOFOMO content-quality checklist](https://checklists.seofomo.co/content-quality/) methodology (10 areas, ~88 checks, source-labeled guidance, decision guide). Full checklist: [references/checklist.md](references/checklist.md).

## When to Use

- User asks: "check this page's content quality", "E-E-A-T review", "is this publishable", "should we keep/prune this page", "审核这个页面", "内容质量检查", "发布前质检".
- A drafted or refreshed page needs a quality gate before publishing.
- A weak page is suspected: decide optimize vs consolidate vs prune.
- An AI-assisted content batch needs a review pass before publication.

**When NOT to use:**
- Narrow title/meta/header/structural checks → use `on-page-seo-checker`.
- Crawl, indexing, Core Web Vitals infrastructure issues → use `technical-seo-checker` / `web-perf`.
- Domain-level authority or citation trust → use `domain-authority-auditor`.
- Keyword demand or topic gaps → use `keyword-research` / `content-gap-analysis`.

## The Iron Law

**Every finding needs evidence; every verdict needs reasons.**

- A finding without a URL, screenshot, quoted text, or measurable observation is deleted, not reported.
- No composite score is ever produced. "82/100" style outputs are a contract violation — report area-level states instead.
- A check that cannot be performed is marked `NOT ASSESSED` with the reason and where evidence would come from — never guessed as pass or fail.
- Low traffic alone is never a reason for REMOVE.

## Starting Modes (pick first)

| Mode | When | Areas covered |
|---|---|---|
| Quick page review | Single page, pre-publish | Areas 1–5 + 6 (if product page) |
| Full audit | Site section, template, or deep review | All 10 areas |
| Reviews / ecommerce | Best/Comparison/Review/product pages | Quick + Area 6 in full |
| YMYL review | Health/finance/safety/legal content | All areas; Area 2 & 3 vetoes stricter |
| AI batch review | AI-assisted publishing workflow | Areas 2, 3, 4 + template checks |
| Prune decision | Page already suspected weak | Decision guide only |

Ask the user which mode if ambiguous; default to Quick page review for a single URL.

## Workflow (6 steps)

### Step 1 — Declare scope

Record before auditing:

```text
URL/artifact:        <one page or one template>
Page type:           Best / Comparison / Review / Guide / Wholesale / other
Market & language:   <target market>
YMYL?                yes/no (health, finance, safety, legal)
Mode:                quick / full / reviews / ymyl / ai-batch / prune
```

### Step 2 — Walk the checklist, skipping what does not apply

Open [references/checklist.md](references/checklist.md) and evaluate each area's checks. For every item record exactly one state:

| State | Meaning |
|---|---|
| MEETS | Verified with evidence |
| PARTLY | Gap confirmed but partial coverage — describe what is missing |
| DOES NOT MEET | Verified gap; evidence required |
| N/A | Explicitly not applicable — state why |
| NOT ASSESSED | Cannot check now — state what evidence and where to get it |

Areas: 1 Purpose & satisfaction · 2 Content quality · 3 Trust & authorship · 4 AI & production · 5 Policy risks · 6 Reviews & comparisons · 7 Page experience · 8 Maintenance · 9 Search presentation · 10 Editorial validation.

Label each failing check with its source type: **[G]** Google documentation / **[R]** rater guidelines / **[P]** practical recommendation — a [P] failing is lower severity than a [G] failing.

### Step 3 — Compare with relevant alternatives

For pages with a "reason to choose" check (2.6), open the top 2–3 competing results for the target query and name concretely what this page has that they lack — or confirm it has nothing.

### Step 4 — Prioritize fixes

Order findings: critical (veto) → high (blocks publish) → medium (this cycle) → low (log). Each fix must be concrete ("add author bio with credentials link", "date and source the price claim"), never vague ("improve trust").

### Step 5 — Verdict via the decision guide

```mermaid
flowchart TD
    A[Veto: misleading, fabricated, spam policy, YMYL accuracy?] -->|yes| R[REMOVE or block until fixed]
    A -->|no| B[Fits audience & site purpose?]
    B -->|no| C[CONSOLIDATE or REMOVE]
    B -->|yes| D[Duplicates/cannibalizes a stronger page?]
    D -->|yes| E[CONSOLIDATE into the stronger page]
    D -->|no| F[Completes task & has reason to choose?]
    F -->|no| G[IMPROVE with listed fixes]
    F -->|yes| H[KEEP; log minor improvements]
```

### Step 6 — Report

Output exactly this structure (no score anywhere):

```markdown
# Content Quality Report: <url>

## Verdict: KEEP | IMPROVE | CONSOLIDATE | REMOVE
Reason (2-3 sentences, tied to checklist findings):

## Area summary
| Area | States (MEETS/PARTLY/NOT/N-A) | Key notes |
|---|---|---|
| 1 Purpose & satisfaction | … | … |
| … (10 rows) |

## Findings (priority order)
| # | Severity | Area | Check | Finding | Evidence | Source | Fix | Retest |
```

Every DOES NOT MEET / PARTLY row must carry: evidence (quote/screenshot reference/measurement), source type, one concrete fix, and how to retest.

## Common Mistakes

| Mistake | Fix |
|---|---|
| Producing a 0–100 score | Never; report area states + prioritized findings only |
| Marking checks MEETS from assumption | NOT ASSESSED with evidence source instead |
| "Add more expertise" as a fix | Fixes must be concrete: author bio with credentials link, test photos, dated source citations, etc. |
| Removing a page because traffic is low | Traffic is not a prune criterion; harm, duplication, and task-completion are |
| Skipping Area 6 for Best/Review pages | Product-recommendation pages always run the full reviews area |
| Treating AI-assisted content as auto-fail or auto-pass | Judge use appropriateness + human review + disclosure (Area 4) |
| Auditing a template as if it were one page | For templates, evaluate one representative instance AND the template rules (titles, structured data, internal links) |
| Claiming a traffic drop proves a quality problem | Correlation is not diagnosis; run the checklist, do not assume the cause |

## Boundary

This skill judges content quality and the keep/improve/consolidate/remove decision for **one artifact or template**. Passing all checks does not guarantee rankings, indexing, or AI citations — E-E-A-T is not itself a ranking factor, and quality raters do not change rankings directly. This is hygiene, not a ranking promise.