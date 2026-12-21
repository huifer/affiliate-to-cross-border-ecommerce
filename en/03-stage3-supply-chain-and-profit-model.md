# Tutorial Series (03): Stage 3 — Supply Chain and Profit Model (Day 91–120)

> **Author**: Hangzhou OPC Zhang San

---

## 0. Where This Part Sits

Stage 3 answers: **can a product already validated by real clicks be supplied at controllable cost, stable quality, and suitable lead time?**

- **In**: the content and affiliate validation stage has produced a product clicked repeatedly; the affiliate dashboard or page-level data points to the specific product.
- **Out**: at least 1 factory willing to provide samples or small batches at an acceptable MOQ, price, lead time, and quality boundary.
- **Not doing**: no bulk stocking after one viral spike, no judging by ex-factory price alone, no private label before demand is validated, no treating blank cells in the supplier table as advantages.
- **Upstream artifacts**: Stage 2's content system, page-level data table, affiliate clicks and product shortlist. See `02-stage2-content-system-and-affiliate-validation.md`.

**Judgment for this part**: finding a factory is not about the lowest price, but about a set of supply terms jointly validated by the profit model, samples, and fulfillment evidence.

---

## 1. When to Enter Supply-Chain Validation

The trigger signal is not "the site has traffic" but **a specific product being clicked repeatedly**. For example, the same strip light repeatedly earning affiliate clicks across review and Best pages, with matching click records in the affiliate dashboard. Only then is there reason to answer: are consumers willing to buy, and does this product deserve inventory and fulfillment risk?

Prepare four inputs before entering:

| Input | Must include | Used for |
|---|---|---|
| Product demand | Product name, category, target market, target use | Matching against factory products |
| Commercial evidence | Source pages, click counts, visible deal signals | Telling persistent demand from noise |
| Target price | Acceptable price, expected commission or margin bound | Quoting and MOQ questions |
| Operating constraints | Acceptable MOQ, lead time, dropship or small-batch tolerance | Excluding non-viable suppliers |

**Table 3-1　Minimum information to enter the supplier scoring table**

| Info | Minimum qualified | If missing |
|---|---|---|
| Entity | Verifiable factory name and contact channel | Not a candidate |
| Product | Clear model, specs, material, key parameters | Get specs before quoting |
| Trade terms | Written reply on MOQ, sample price, bulk price, lead time | Mark as to-verify |
| Fulfillment capability | Explainable capacity, export experience, QC method | Request more evidence |
| Risk documents | Verifiable required certifications, tests, compliance files | Verify separately per target market |

Table 3-1 is the threshold to enter the scoring table, not sufficient proof that a supplier is reliable. Complete materials only mean communication can continue; they do not replace samples, factory audits, and document verification.

---

## 2. The Supplier Evaluation Table: Every Field Serves a Later Action

### 2.1 Required fields

**Table 3-2　Supplier information collection fields**

| Field | Why it must be recorded | Consequence if missing |
|---|---|---|
| factory_name | Establishes the entity | Source untraceable |
| product_category | Matches the product | Wrong factory found |
| location | Industrial cluster and logistics | First-mile estimate distorted |
| factory_type | Factory vs trading company | Quotes incomparable |
| minimum_order_quantity | Whether small batches are possible | Forced to hold stock |
| sample_price | Cost of validating quality | No sample testing |
| bulk_price | Computes margin | Cannot price |
| production_capacity | Delivery capability | Cannot take large orders |
| lead_time | Replenishment cycle | Stockouts |
| export_experience | Export cooperativeness | Document stage stalls |
| certifications | Compliance baseline | Listing or customs blocked |
| dropshipping_support | Key to early light operations | Forced to build a warehouse |
| oem_support | Later differentiation option | Upgrade path unassessable |

How to read Table 3-2: these fields feed directly into the data model and profit formula. Without `bulk_price` you do not know what cost to price from; without `lead_time` you cannot judge the stockout window; without `certifications` you cannot judge the target market's basic bar.

### 2.2 Verification order from inquiry to small batch

**Table 3-3　Supplier verification sequence and evidence requirements**

| Step | What to do | Evidence required | If it fails |
|---|---|---|---|
| 1 Define specs | Write model, size, material, function, packaging requirements | Your own product requirement sheet | No quote — only a generic catalog |
| 2 Verify entity | Check factory name, location, factory vs trader identity | Official site, shop entity, contact channel | Drop or mark to-verify |
| 3 Ask trade terms | Sample fee, bulk price, MOQ, lead time, customization | Dated written reply | Do not enter the profit model |
| 4 Verify documents | Check certifications, tests, export documents per target market | Verifiable files or an explicit gap | Pause the affected sales plan |
| 5 Buy samples | On arrival, check specs, quality, packaging | Sample record, photos, issue list | Change model or factory |
| 6 Recompute profit | Compute with the full cost formula | Cost model and data sources | If price does not work, stop |
| 7 Small-batch test | Place the minimum viable order and record fulfillment | Order, lead time, arrival result | Adjust process or switch supplier |

This order cannot be reversed. Quoting without specs compares different products; sampling without a cost model may yield a great sample that cannot make money; going big without a small-batch fulfillment treats one success as stable capability.

**Figure 3-1　The supplier verification loop**

```mermaid
flowchart LR
    A[Define product specs] --> B[Screen suppliers]
    B --> C[Verify quotes & documents]
    C --> D[Buy samples]
    D --> E[Small-batch test]
    E --> F[Update cost & fulfillment]
    F --> A
```

Conclusion: a supply chain is not a one-time chosen supplier list, but a screening mechanism that keeps eliminating wrong candidates and filling evidence gaps.

---

## 3. The Profit Model: Full Cost First, Then Cooperation

### 3.1 The per-unit operating-profit formula

Actual operating profit = revenue − product cost − packaging − international logistics − payment fees − platform commission − advertising − return losses − after-sales − taxes.

The formula's purpose is to compare all cost items under one standard. Record source, currency, date, and whether estimated for every field; never write a single "shipping" — shipping varies with volume, weight, route, and batch.

**Table 3-4　Profit-model field checklist**

| Cost item | What to record | Data source | Common omission |
|---|---|---|---|
| Revenue | Deal price, currency, whether tax is included | Product and order dashboards | Assuming the price stays fixed |
| Product sourcing | Unit price, MOQ, tiered pricing | Written factory quote | Ignoring packaging and surcharges |
| Packaging | Per-unit and shipping packaging | Factory quote, sample record | Double-counting or missing vs logistics volume |
| International logistics | First/last mile, chargeable or volumetric weight | Logistics quote | Ignoring volumetric weight |
| Payment fees | Rate, minimum charge | Payment-provider terms | Assuming a fixed percentage |
| Platform commission | Rate or per-order fee | Platform terms | Missing affiliate or transaction fees |
| Advertising | Per-order acquisition cost and attribution basis | Ad dashboards, order records | Allocating all selling cost to ads |
| Return losses | Return rate, unsellable share | Order and after-sales records | Deducting refunds but not lost goods |
| After-sales | Reshipments, support, compensation | After-sales records | Not counting at all |
| Taxes | Verify per applicable jurisdiction | Official rules and professional advice | Replacing verification with verbal estimates |
| Capital tie-up | Cash pressure from purchase to collection | Cash-flow records | Ignoring turnover days and FX swings |

### 3.2 An illustrative calculation

Standalone-store scenario (author-constructed): price $60; sourcing 12; packaging 1; international logistics 6; payment fees 3% = 1.8; platform commission 0; advertising 8; return losses 5% = 3; after-sales 1; taxes not counted here.

Computation: 60 − 12 − 1 − 6 − 1.8 − 0 − 8 − 3 − 1 = $27.2, a margin of about 45%.

This figure excludes capital tie-up, FX swings, and taxes; it is not a real earnings forecast. It only demonstrates the correct order: deduct real costs from revenue item by item, then look at profit. You cannot take 60 − 12 = 48 as profit and treat everything else as "later."

**Figure 3-2　Profit calculation order**

```mermaid
flowchart LR
    A[Revenue] --> B[Deduct sourcing & packaging]
    B --> C[Deduct logistics & payment]
    C --> D[Deduct platform & ads]
    D --> E[Deduct returns & after-sales]
    E --> F[Actual operating profit]
```

Conclusion: products that look cheap domestically may have no margin after logistics, returns, and after-sales; compute the full cost before talking cooperation.

### 3.3 Why not rush into private label early

Private label brings MOQ, packaging cost, product development, brand design, inventory risk, and product liability all at once. Early on, validate demand with the factory's existing products, small batches, dropshipping, or compliant direct shipping; write down the transaction entity, payment collection, export, and after-sales responsibilities before cooperating.

**Table 3-5　The boundary between light validation and private label**

| Mode | Stage problem it solves | New responsibilities | Priority now? |
|---|---|---|---|
| Factory's existing products + small batch | Validate real demand and basic quality | Purchasing, inventory, returns | Yes |
| Factory dropship or compliant direct ship | Validate demand with lower inventory | Entity, timing, after-sales boundary | Worth evaluating first |
| OEM / ODM private label | Build differentiation and brand assets | MOQ, design, tooling, quality liability | Not until demand and fulfillment are validated |

---

## 4. Prompts for This Part (2)

> Prompts only organize and ask questions; they do not replace real communication, samples, document verification, or professional advice.

### Prompt 1　Product profit calculation

Input: price, sourcing cost, logistics, commission, ads, returns, etc.

```text
Compute per-unit actual operating profit with this formula:
revenue − product sourcing − packaging − international logistics − payment fees − platform commission − advertising − return losses − after-sales − taxes.
List each amount, share, and data source; mark estimated items "illustrative".
Output: a profit table, break-even advertising cost, and fields needing human confirmation.
```

Output: a cost model. Red line: do not omit returns, after-sales, or capital tie-up.

### Prompt 2　China factory screening

Input: product name, target market, sourcing mode.

```text
You are a China supply-chain sourcing analyst.
Product: [name]; target market: [country]; sourcing mode: small batches early, dropshipping supported, later OEM/ODM, stable quality.
Build a supplier evaluation table with fields: factory authenticity, capacity, MOQ, quotes, sample fee, lead time, export experience, certifications, dropshipping, QC, after-sales.
List the questions that must be asked of factories.
Do not write unverified information as fact.
```

Output: a supplier table and question list. Red line: samples and documents must be verified by a human.

---

## 5. Common Mistakes, Deliverables, and the Promotion Check

**Table 3-6　Stage-3 high-frequency mistakes**

| Mistake | Symptom | Consequence | Fix |
|---|---|---|---|
| Only hunting the lowest ex-factory price | The quote table has only product price | Sell more, lose more | Compare with the full profit model |
| Bulk ordering before sample verification | Sample color, size, or packaging differs | Return and inventory losses | Small batch only after sample acceptance |
| Ignoring capital tie-up | Paper margin positive but cash stuck in stock | Tight cash flow | Put turnover days in the model |
| Trusting a trader as a factory | `factory_type` unverified | Uncontrollable quotes and lead times | Verify entity and production info |
| Direct private-label stockpiling early | MOQ, packaging, design hit at once | Turnover trouble | Validate with existing products in small batches first |
| Treating estimated commissions as revenue | Only expected commissions, no dashboard orders | Misjudging the business | Revenue = transaction and settlement evidence only |

**Deliverables**: supplier database, sample records, full profit model, small-batch test records; format: tables + quote/sample/order evidence; verifier: the operator.

**Promotion check**:

1. At least 1 supplier has written evidence for specs, quote, MOQ, lead time, and after-sales boundary;
2. Cost fields are entered per Table 3-4 with no blanks left for taxes, capital tie-up, etc.;
3. Samples received with conforming items, differences, and dispositions recorded;
4. The minimum viable order has been tested, or there is an explicit record of why not yet;
5. Supplier entity, payment collection, and fulfillment responsibility do not borrow a mismatched entity.

After items 1, 2, and 5, you may start testing "backup supply," "small-batch stability," and "B2B inquiry handling"; after all 5, you have the realistic basis to enter Stage 4 "B2B inquiry handling." Note: **a workable supply chain does not mean B2B customers exist** — B2B signals must come from real inquiries.