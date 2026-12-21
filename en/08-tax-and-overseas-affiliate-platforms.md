# Tutorial Series (08): Tax and Overseas Affiliate Platforms (Cross-Cutting)

> **Author**: Hangzhou OPC Zhang San
> **Standard note**: tax frameworks, withholding rules, and platform terms in this part are **illustrative information verified at writing time**. Tax questions depend heavily on entity, goods flow, inventory location, and sales location — **this part is not tax or legal advice**. Bring individual cases to tax professionals; platform terms follow what the official dashboards actually show.

---

## 0. Where This Part Sits

Part 07 covers "how money legally comes back." This part covers "**which taxes that money faces, and which platforms the affiliate income comes from**." It is also cross-cutting, but its triggers come earlier:

- **Stage 2 (affiliate validation)**: tax forms (e.g., W-8BEN) and withholding appear when you apply to affiliate programs — read this before the first commission lands;
- **Stages 3 & 6 (products and platforms)**: once you sell goods, China VAT, US sales tax, and EU VAT all enter;
- **Throughout**: domestic business income tax closes the loop with Part 07's "settlement ≠ tax compliance."

- **In**: about to apply to the first affiliate program, or about to earn the first product sale.
- **Out**: you can name the tax types your income touches, who owns each filing duty, and each platform's payment and tax requirements.
- **Not doing**: no treating platform withholding as complete tax handling, no reading "4% assessed rate" as a tax rate, no large cross-border tax decisions without professional advice.

**Judgment for this part**: the goal of tax compliance is not "pay less" but **every tax type having a clear owner, filing path, and records** — misplaced responsibility is more dangerous than the tax burden itself.

---

## 1. The Tax Map: Checkpoints a Cross-Border Revenue Passes

**Figure 8-1　Tax checkpoints on one platform sale**

```mermaid
flowchart LR
    A[Overseas consumer orders] --> B[Destination indirect tax<br/>US sales tax / EU VAT]
    B --> C[Platform collects or seller collects]
    C --> D[Platform pays out net of fees]
    D --> E[Collection & settlement<br/>Part 07 chain]
    E --> F[China side:<br/>VAT/export relief + income tax]
```

**Table 8-1　Responsibility split across four tax types (illustrative)**

| Tax type | Where levied | Usually responsible | Where triggered in this series |
|---|---|---|---|
| US sales tax | US states | Platform (marketplace facilitator states) or seller (standalone store) | Stage 6 Amazon/eBay/own store |
| EU VAT | EU / UK | Platform (deemed-supplier cases) or seller (IOSS/OSS/local registration) | Stage 6 EU marketplaces / own store |
| China VAT & export relief | China | The Chinese exporting entity | Stage 3 onward, once real goods flow |
| Income tax (business/Corporate/personal) | Mainly China; possibly US etc. | The operating entity | Throughout, assessed once income exists |

**How to read it**: indirect taxes (sales tax/VAT) and income tax are two systems. A platform collecting sales tax does not handle your China income tax; a W-8BEN only settles the US payer's withholding, not your China filings.

---

## 2. Domestic Tax: Individual, Sole Proprietorship, Company

### 2.1 Stage comparison

**Table 8-2　Entity forms and domestic tax duties (illustrative; verify against current policy)**

| Stage | Entity | Income-tax path | VAT path | Typical trigger |
|---|---|---|---|---|
| Pure-individual testing | Individual | Business income: tax on revenue minus costs/expenses; prepay and reconcile by March 31 of the following year | Small-scale taxpayers exporting goods are usually VAT-exempt but cannot claim export refunds | Stage 2 commissions growing |
| Ongoing operation | Sole proprietorship (个体工商户) | Business income | Depends on registration and policy | Stage 3 small-batch purchasing, cost vouchers needed |
| Incorporated | LLC etc. | Corporate income tax; dividends to individuals taxed separately | General taxpayers may use export refund/exemption; comprehensive pilot zones have "invoice-free exemption" and assessed-collection policies | Stage 6 platformization/branding |

### 2.2 Three statements people most often misread

| Statement | Correct reading |
|---|---|
| "Pilot-zone assessed collection is 4%" | **4% is the taxable-income rate, not the tax rate.** Taxable income ≈ revenue × 4%, then apply the corporate rate and small-business preferences; it also requires pilot-zone registration, platform registration, and prescribed customs modes — not automatic for every seller |
| "Money sitting in Payoneer means no revenue recognized" | Revenue is recognized when the transaction happens, not by which account holds the cash. The platform's net payout ≠ sales revenue: order amount, taxes collected, commissions, ads, and refunds must be split into columns (feeds Part 06's revenue entity) |
| "Affiliate commission is just freelance income, report it casually" | Ongoing, business-like promotion income is usually treated as business income; whether the commission is China-source or foreign-source and which tax category applies is a question for a tax professional |

### 2.3 Domestic record-keeping checklist (merges into Part 07 §4.3)

- Platform settlement reports and order details (revenue-side evidence);
- Purchase invoices, logistics documents, customs declarations (cost and export-relief evidence);
- Platform commission, advertising, and storage fee records (pre-tax deduction evidence — whether foreign vouchers qualify under Chinese tax law requires professional judgment);
- Filing/payment records (proof the filing duty was met).

---

## 3. Foreign Tax: Two Indirect-Tax Checkpoints (US and EU)

### 3.1 US sales tax: platform collection ≠ seller is clear

| Scenario | Typical arrangement | What the seller still does |
|---|---|---|
| Marketplace sales (Amazon/eBay) | In most states the platform is a marketplace facilitator collecting and remitting | Keep the platform's per-state sales-tax reports; note some states (e.g., Washington's B&O tax) still impose seller filing duties |
| Standalone store | Seller judges economic nexus per state | Register above thresholds, charge tax at checkout, file periodically — Amazon's collection does not cover your own store |
| US warehouse / FBA inventory | Inventory may create state-level presence | Keep a per-state inventory table: state, inventory, marketplace sales, store sales, registration status |

### 3.2 EU VAT: direct shipping and EU warehousing are two different logics

| Scenario | Key mechanism | Points |
|---|---|---|
| Direct from China, ≤€150 per consignment | IOSS | Charge destination-country VAT at payment; non-EU businesses usually need an EU intermediary |
| Marketplace sales (certain cases) | Deemed supplier | Platform collects/files/pays; seller still keeps platform VAT reports, order countries, logistics records |
| Shipping from EU warehouses | Inventory-country VAT registration + OSS | Complexity rises sharply; OSS does not automatically replace all local registrations |
| Standalone store | No platform backstop | IOSS/OSS/VAT registration, checkout tax display, refund adjustments all on the seller |

**Red line**: do not read "we use Shopify" as "Shopify handles VAT" — Shopify provides tooling; the tax responsibility sits with the seller entity.

### 3.3 US income tax: when it can touch you

A Chinese entity selling into the US does not automatically incur US income tax, but if a US trade or business is formed (own employees, warehouse operations, dependent agents), profits may constitute ECI (effectively connected income), implicating filings such as Form 1120-F. That judgment requires factual analysis and professional advice; this part only lists trigger signals: US hires, leased warehouses, offices, or related-party operations.

---

## 4. Overseas Affiliate Platforms: Selection, Payments, and Tax

### 4.1 Mainstream platforms compared (verified at writing time; ShareASale closed on 2025-10-06 — new users register with Awin directly)

**Table 8-3　Overseas affiliate platforms (illustrative)**

| Platform | Typical categories & commission | Payment methods | PayPal | Notes for mainland promoters |
|---|---|---|---|---|
| Amazon Associates | Physical e-commerce, ~1%–10% (mostly 3%–5%) | Bank direct deposit (mainland cards usually unsupported), gift card $10, check $100 less $15 fee | Not supported | Pays ~60 days after the commission month; tax interview required first (see 4.2) |
| CJ Affiliate | Large-brand e-commerce/SaaS/finance, ~2%–30% (merchant-set) | Bank direct deposit, **Payoneer** | Usually not | Relatively stable overall for mainland promoters; some advertisers reject China traffic |
| Impact.com | Brand partnerships, SaaS, subscriptions; varied models | Bank, PayPal (~2% fee, capped at $20) | Supported (country-dependent) | $10 minimum payout; actual availability depends on account review |
| ClickBank | Digital products, commonly 50%–70%+ | Direct deposit, Payoneer, check, wire ($45/send) | Not supported | Mainland usually via Payoneer; wires impractical for small balances; higher refund/compliance risk |
| Awin | Merchant-set (absorbed ShareASale merchants) | Per current platform options | Per platform | Migrated ShareASale users must re-set up; old Payoneer accounts cannot be carried over directly |

### 4.2 US tax forms: W-8BEN and the 30% withholding

Mainland individuals joining US affiliate programs (e.g., Amazon Associates) usually complete a tax interview:

| Item | Standard |
|---|---|
| What to file | Non-US tax residents file **W-8BEN** (individuals); companies use W-8BEN-E; when unsure, ask a professional — do not guess |
| Key fields | Country of tax residence = China; **where services are performed** follows where you actually operate (in mainland China making content = outside the US); Foreign TIN filled truthfully |
| Withholding rate | Nothing filed or filed wrong → US-source income may be withheld at **30%**; filing a W-8BEN does **not guarantee** 0% or 10% — the commission's character (business profits vs royalties) is classified by the payer's system; trust what is displayed and Form 1042-S |
| If already withheld 30% | ① Redo the tax interview ② Check a valid foreign TIN was provided ③ Ask the platform about correcting future payments ④ Keep Form 1042-S (usually by mid-March the following year) ⑤ China-side filing and foreign tax credit follow Chinese tax law separately |
| Validity | W-8BEN generally runs to the end of the third calendar year after signing; refile on changes of residence, address, or service location |

**Connection to Part 07**: US withholding tax is part of the "Collected" amount — revenue records must show pre-withholding, withholding, and net arrival, or commissions will not reconcile.

### 4.3 Three platform-selection questions (extends Part 02 Table 2-6's intake check)

1. **Does the payment path work**: among the platform's payment methods, is there one a "mainland individual + existing account" can actually use (mostly Payoneer or wire)?
2. **Are tax requirements visible**: tax forms, withholding rules, and 1099/1042-S-type reports visible before applying?
3. **Is the traffic policy compatible**: does the advertiser accept traffic from your target market (some brands only accept US/EU traffic)?

If any question fails, return to Part 02's "switch programs or build content first" — do not force it.

---

## 5. Prompts for This Part (2)

### Prompt 1　Tax duty mapping checklist

Input: entity form, revenue chains, sales locations, warehouse locations.

```text
You are a cross-border tax documentation assistant (not a tax advisor).
Scenario: entity is [individual / sole proprietor / company], revenue chains are [affiliate commission / platform revenue / B2B payments], sales locations are [US / EU / other], warehousing is [direct ship / platform warehouse / overseas warehouse].
Output:
1. A list of potentially applicable tax types (destination indirect taxes, China VAT and export relief, income taxes), each annotated with the responsible party (platform/seller) and trigger conditions;
2. A record-keeping material checklist;
3. A list of questions requiring professional consultation.
Three columns: confirmable by official source / to verify / explicitly not applicable.
Do not give specific tax-rate conclusions or tax-avoidance advice.
```

Output: a tax duty mapping table. Red line: every conclusion carries a source; rates and applicability go to professionals.

### Prompt 2　Affiliate platform tax and payment verification

Input: target affiliate platform, entity status.

```text
Verify the requirements for [mainland China individual/company] promoters on affiliate platform [name].
Check item by item: available payment methods (Payoneer/wire supported?), minimum payout, payment cycle, tax form requirements (W-8BEN/W-8BEN-E), withholding rules, tax reports (1042-S etc.), traffic regional restrictions.
Note the source link and verification date for each item; mark anything unverifiable as "to verify".
Output: three columns — can apply / to verify / not recommended.
```

Output: a platform tax-and-payment verification table. Red line: the official dashboard is the standard, not forum posts.

---

## 6. Common Mistakes, Deliverables, and Checks

**Table 8-4　High-frequency tax and platform mistakes**

| Mistake | Symptom | Consequence | Fix |
|---|---|---|---|
| Treating net payout as revenue | Only recording the arrived amount | Revenue, taxes, and fees entangled | Split columns per Part 06: sales / taxes collected / commissions / refunds / net |
| Platform collection = tax done | Assuming Amazon's sales-tax collection covers everything | Missed filings in some states; store sales untaxed | Archive platform reports; judge own-store duties separately |
| Reading 4% assessed rate as a tax rate | Estimating tax as revenue × 4% | Massively underestimating burden | 4% is an income rate; apply the tax rate, then consult a professional |
| Filling W-8BEN carelessly | Wrong service location or TIN | Withheld at 30% with painful correction | Fill by facts; ask when unsure |
| Using ShareASale for new selection | Following an old article | Platform closed | After 2025-10, new registrations go to Awin |
| Chasing high commission without checking risk | Only seeing the 70% rate | Refund rates and compliance blowups | Check refund rates, product compliance, and ad policies first |

**Deliverables**: tax duty mapping table, affiliate platform tax-and-payment verification table, tax record-keeping structure (merged into Part 07's material set). Format: tables + official-terms screenshots. Verifier: the operator.

**Checks (folded into relevant stage promotion checks)**:

1. Before applying to the first affiliate program, you can see its payment methods and tax form requirements, and have completed the tax interview;
2. When the first commission lands, revenue records distinguish pre-withholding amount, withholding tax, and net arrival (linked to Part 07's `withdraw_record`);
3. Before the first product sale, you have listed the tax types involved and their responsible parties;
4. The domestic business-income filing duty and timeline are confirmed (with professional advice on record);
5. None of the red-line behaviors in Table 8-4.

**Boundary restated**: this part provides the tax map, responsibility split, trigger signals, and verification order. Specific rate applicability, treaty benefits, and filing operations follow tax advisors, lawyers, and the official authorities.