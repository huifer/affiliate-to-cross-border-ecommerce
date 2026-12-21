# Tutorial Series (04): Stage 4 — B2B Inquiry Handling (Day 121–150)

> **Author**: Hangzhou OPC Zhang San

---

## 0. Where This Part Sits

Stage 4 answers: **when corporate visitors actually ask about product, specs, quantity, and lead time, how do you turn a form message into an inquiry that is judgeable, traceable, and handoff-able?**

- **In**: the site is live, content and affiliate data are archivable per page; and enterprise visit signals appear — for example, Wholesale, Contact, or product pages drawing target-market business visitors.
- **Out**: at least one A-grade explicit procurement inquiry, or one B-grade inquiry whose missing fields have been filled and can be clearly judged.
- **Not doing**: no dressing up ordinary questions as opportunities, no writing inquiry amounts into revenue, no judging customer authenticity by email domain, no promising delivery without a source record.
- **Upstream artifacts**: Stage 1's Contact / Wholesale pages, Stage 2's page-level data, Stage 3's supplier and cost boundaries. See `01-stage1-product-selection-and-site.md`, `02-stage2-content-system-and-affiliate-validation.md`, `03-stage3-supply-chain-and-profit-model.md`.

**Judgment for this part**: the goal of inquiry management is not more form submissions, but turning "what the reader asked" into "what to ask next, who handles it, and whether it traces to a page."

---

## 1. Build the B2B Landing Pages First

### 1.1 The page is not a catalog — it is the entrance to procurement questions

B2B visitors are usually not asking "is this product good" but: what specs do you make, can you customize, what is the MOQ, how are samples arranged, which markets do you ship to, are the documents complete. The landing page's job is to state these questions openly, so the form collects genuinely procurement-intent information.

**Table 4-1　B2B landing page checklist**

| Page or module | Must state | Matching form info | Consequence if missing |
|---|---|---|---|
| Wholesale page | Serves wholesale, customization, procurement intent | Product need, quantity, purchase time | Corporate visitors find no clear entry |
| Product and specs | Model, size, material, function, customizable range | Specific product, spec requirements | Replies cannot enter quoting or matching |
| Cooperation terms | Samples, MOQ, sample fee, lead-time range, quoting method | Quantity, budget, target deadline | Both sides misunderstand the trade terms |
| Documents and capability | Certifications, tests, export cooperation range | Target market, required documents | Jurisdiction and compliance cannot align |
| Contact form | Contact info, company, country/region, procurement need | Source page, message | Leads cannot be attributed or graded |
| Privacy Policy | What data the form collects and how it is used | Data-processing statement | Basic trust and compliance gap |
| Affiliate Disclosure | Which pages carry affiliate relationships | N/A | Mixing disclosure with B2B pages misleads users |

Table 4-1 is a pre-launch check; v1 does not have to fill in everything — but you must state which questions you cannot yet answer and provide a manual reply path. Public boundaries beat vague promises.

### 1.2 The source must travel with the inquiry

A B2B form cannot have only name and email. Keep at least:

| Field | Purpose | Recording rule |
|---|---|---|
| lead_id | Unique inquiry identifier | System-generated, never reused |
| source_page | Which page the inquiry came from | Required; may fall to a specific URL |
| inquiry_text | The customer's original need | Save verbatim, not just a summary |
| country_region | Customer's country or region | Required; mark unknown explicitly if unknown |
| company_type | Business type or identity | Record when verifiable; otherwise pending |
| product_need | Product or category of interest | Required |
| quantity | Expected quantity | Keep the missing state if unknown |
| budget | Target budget or price expectation | Keep the missing state if unknown |
| deadline | Purchase or delivery time | Keep the missing state if unknown |
| customization | Customization requirements | Record if any, mark none if not |
| missing_fields | Information not yet obtained | Updated continuously by grading actions |
| status | Current follow-up status | Use unified status names |
| flag_reason | Reason for invalid or spam | Required for C/D grades |

`source_page` is the minimum unit of B2B attribution. If you only record "came from the website," you cannot tell whether the Best page, a comparison page, a tutorial page, or the Wholesale page produced the inquiry — and so cannot feed later deals back to the right pages and content.

---

## 2. Inquiry Grading: By Procurement Completeness, Not by Tone Enthusiasm

### 2.1 The four-level standard

**Table 4-2　Inquiry grading and actions**

| Level | Entry condition | Confirmed by | Recorded fields | Action |
|---|---|---|---|---|
| A Explicit procurement | Product, quantity, budget, deadline | Human | quantity, budget, deadline | Prioritize; verify buying capability |
| B Potential procurement | Product need exists; quantity or timing open | Human | product, missing_fields | Ask for missing info |
| C General inquiry | Only asks price or cooperation method | AI first pass | source_page, inquiry_text | Template reply; no heavy resources |
| D Invalid | Unrelated to business or obvious spam | AI first pass + human spot check | flag_reason | Archive or block |

How to read Table 4-2: entry condition first, then action; do not assign A because someone asked one price question, and do not skip human verification because the company looks big.

Grading looks at information completeness and executability: the more complete product, quantity, budget, and deadline, the closer to a real purchase; few fields but business-relevant stays B with follow-up; clearly irrelevant or spam goes to D. AI may organize and give a first pass, but A/B must be confirmed by a human.

### 2.2 From raw text to the next action

**Figure 4-1　The inquiry handling flow**

```mermaid
flowchart LR
    A[Inquiry form] --> B[AI first-pass grading]
    B --> C[Human confirmation]
    C --> D[Supply-chain matching]
    D --> E[Trade cooperation]
    E --> F[Deal or archive]
```

Conclusion: source attribution must follow the inquiry all the way to deal or archive — otherwise you cannot judge which content to keep investing in.

**Table 4-3　Handling exits for the four grades**

| Level | What to fill next | Allowed | Not allowed |
|---|---|---|---|
| A | Verify company, buying entity, payment capability | Quoting, samples, professional checks | Writing "deal closed" before verification |
| B | Ask item by item per `missing_fields` | Answer product questions; complete specs and timing | Writing "budget sufficient" when budget is missing |
| C | State standard cooperation terms or route to FAQ | Standardized replies | Custom proposals and heavy resources |
| D | Record `flag_reason` | Archive or block | Mixing into the same stats as real inquiries |

These exits are not fixed support scripts but operating rules: every level must enter an explicit state with matching records.

---

## 3. AI First Pass: Summarize and Ask — Never Judge Customer Authenticity for the Human

### 3.1 Three things AI is good at

1. Turning a long message into a structured summary: country/region, company type, product need, quantity, budget, deadline, customization.
2. Giving a preliminary grade against the four-level definition and listing missing fields.
3. Generating suggested follow-up questions and supply-chain matching directions.

### 3.2 Three things AI must not do

1. Assert customer authenticity from email domain, tone, or company name alone;
2. Automatically promise price, samples, lead time, or shipping plans;
3. Write an inquiry's budget, expected order volume, or contract amount into revenue facts.

**Table 4-4　Boundary between AI first pass and human confirmation**

| Action | AI may | Human must confirm |
|---|---|---|
| Field extraction | Flag fields grounded in the original text | Missing, conflicting, or ambiguous fields |
| Grading | Suggest a level and reasons | Final grading of A and B |
| Follow-up | Draft questions | Choosing what to ask and promise |
| Supply-chain matching | Candidate product directions | Matching against verified specs and quotes |
| Risk flags | Flag information gaps or conflicts | Customer authenticity, entity, transaction risk |

---

## 4. Prompt for This Part (1)

### B2B inquiry analysis

Input: raw inquiry text and customer info.

```text
You are a B2B foreign-trade sales assistant.
Analyze: country/region, company type, product need, quantity, budget, deadline, customization, genuine procurement intent.
Grade: A explicit / B potential / C general / D invalid.
Output: requirement summary, missing information, suggested follow-up questions, recommended supply-chain direction, follow-up priority.
Do not judge customer authenticity from email or text alone.
```

Output: a grading result and follow-up list. Red line: grading is assistance; deal judgment is human.

In use, force the output into three columns: `grounded in the original text`, `AI suggestion`, `human confirmation`. Anything not in the original text enters the missing fields — the model is not allowed to complete it.

---

## 5. Common Mistakes, Deliverables, and the Promotion Check

**Table 4-5　Stage-4 high-frequency mistakes**

| Mistake | Symptom | Consequence | Fix |
|---|---|---|---|
| Treating inquiries as deals | Budgeting off inquiry amounts | Cash mismatch | Record inquiries and deals separately |
| Keeping only name and email | No attribution after submission | Cannot tell which pages work | Enforce recording `source_page` |
| AI directly grading A | Enthusiastic tone, incomplete need fields | Heavy resources on dead leads | A/B must be human-confirmed |
| Procurement pages with only product images | No MOQ, specs, sample, or deadline boundaries | Visitors bounce after round trips | State the trade terms you can confirm |
| Forgetting affiliate disclosure | Recommendation pages mixed with B2B pages | Users misunderstand the relationship | Disclose commercial relationships page by page |
| Not archiving C/D | Spam re-enters the queue | Time eaten by junk messages | Archive or block by `flag_reason` |

**Deliverables**: B2B landing pages, inquiry form with protection, CRM/inquiry records, source attribution fields, grading action list; format: site + form + CRM/tables; verifier: the operator.

**Promotion check**:

1. A test inquiry can be submitted and a real notification received;
2. Inquiry records include `lead_id`, `source_page`, the original need, and grading status;
3. All four grades have explicit human actions and recorded fields;
4. Raw inquiries, summaries, and human conclusions are stored separately;
5. At least one A-grade inquiry exists, or one B-grade inquiry's missing fields are filled and the procurement need is clearly judgeable;
6. Inquiry amounts, expected orders, and confirmed revenue are recorded separately.

Items 1–4 mean the system is usable; item 5 is the stage gate into Stage 5 "trade cooperation and model choice." Item 6 must always hold. With no qualified inquiries, keep adding procurement content and page handling — do not fabricate trading opportunities because the date arrived.