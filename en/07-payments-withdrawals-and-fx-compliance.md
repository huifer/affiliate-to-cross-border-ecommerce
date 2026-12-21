# Tutorial Series (07): Payments, Withdrawals, and Funds Compliance (Cross-Cutting)

> **Author**: Hangzhou OPC Zhang San
> **Standard note**: regulatory rules, platform terms, and fee structures in this part are **illustrative information verified at writing time**, each with its source type noted. Re-check official terms before acting — FX rules and platform policies change, and this part does not replace banks, licensed FX institutions, or tax professionals.

---

## 0. Where This Part Sits

The previous six parts cover "how the business runs." This one covers "**how money legally returns to your hands**." It is cross-cutting: Stage 2 affiliate commissions, Stage 3 product revenue, and Stage 5 trade collections must all pass this part's checks before any revenue is recognized.

- **In**: any revenue chain is about to produce its first real funds (first affiliate commission, first platform payout, first trade payment).
- **Out**: collection account, operating entity, and withdrawal bank card are consistent; the FX settlement path is documented; funds records feed the revenue entity in Part 06.
- **Not doing**: no receiving through others' accounts, no splitting to dodge quotas, no treating "the platform can withdraw" as "tax compliance done," no large settlements without transaction materials.

**Judgment for this part**: the goal of funds compliance is not "get the money back" but ensuring every inflow has a **real transaction background, a consistent entity, and verifiable vouchers**. When all three hold, money is an asset; miss one, and money is a risk.

---

## 1. Three Terms First: Collecting, Acquiring, Withdrawing

The most common beginner confusion is treating three different things as one.

**Table 7-1　Three easily confused funding concepts**

| Concept | Plain definition | Analogy | Where it happens in this series |
|---|---|---|---|
| Acquiring | The processing chain where overseas consumers **pay by card** on your site or a platform | The mall's cashier desk | Stage 6 standalone store (Stripe etc.) |
| Collection | The platform settling **money it already collected** to you | The mall remitting sales to the merchant | Stage 2 affiliate commissions, Stage 3 platform payouts |
| Withdrawal / FX settlement | Moving foreign currency from an overseas collection account **back onshore and converting to CNY** | Taking the cashier takings to the bank | Throughout: every inflow landing |

**Figure 7-1　The full funding chain of one affiliate commission**

```mermaid
flowchart LR
    A[Buyer orders on Amazon] --> B[Amazon acquires payment]
    B --> C[Amazon settles commission monthly]
    C --> D[Affiliate network / payment rail]
    D --> E[Withdraw to collection account<br/>e.g. Payoneer]
    E --> F[Settle onshore<br/>to your own bank card]
    F --> G[Part 06 revenue entity: Collected]
```

Conclusion: the chain has six links. If any link has a mismatched entity or missing voucher, the chain breaks at the "Collected" cell — and Part 06 Table 6-2 says only that last cell counts as revenue.

---

## 2. Three Revenue Chains, Three Funding Shapes

**Table 7-2　Funding shapes and channel types for the series' three revenue chains**

| Chain | Stage | Nature of income | Typical channel type | Main compliance focus |
|---|---|---|---|---|
| Affiliate commissions | Stage 2 | Service-trade income (promotion commission) | Affiliate network direct pay / Payoneer-class accounts | Platform payment terms, payee entity, tax nature |
| Product revenue (platforms) | Stages 3 & 6 | Goods-trade income | Platform payout → cross-border collection tool (WorldFirst / LianLian / Payoneer etc.) → domestic bank card | Genuine-transaction settlement, product-line choice |
| B2B trade payments | Stage 5 | Goods-trade income (large, business-oriented) | Bank wire / B2B trade collection products | Contract entity = collection entity, document consistency |

How to use this table: **identify which row your money belongs to, then open the matching checklist**. Rules do not transfer between chains — using a "cross-border B2C collection product" to receive a large B2B trade payment is the most common Stage 5 failure.

---

## 3. Channels for Mainland-China Individuals: Selection and Red Lines

### 3.1 Mainstream channels compared (verified at writing time; re-check official terms)

**Table 7-3　Mainstream cross-border collection/withdrawal channels (illustrative)**

| Channel | Available to mainland individuals? | Withdraw to your own mainland card? | Fits | Verified notes |
|---|---|---|---|---|
| Payoneer | Yes (personal account) | Yes, **same name required** | Affiliate commissions, freelancing, platform payouts | Personal accounts in principle withdraw only to the cardholder's own account; business accounts are a separate product line |
| WorldFirst (万里汇) | Yes (personal verification, subject to review) | Yes | Payouts from Amazon/Shopee/TikTok Shop etc., CNY settlement | **B2C cross-border e-commerce and B2B trade products are two lines**: the B2B trade product officially does not support personal collection/settlement; CNY settlement may require uploading transaction details |
| LianLian (连连) | Yes (subject to review) | Yes, **no withdrawal to others' cards** | Payouts from AliExpress/Shopee/Amazon etc. | Rules differ sharply across business lines; its B2B trade line stopped accepting pure personal-buyer payments from 2025 — that is not the same as B2C platform payouts |
| PingPong | Mostly businesses/sole proprietors | Product-dependent | Platform payouts | "Platform collection" and "standalone-store global acquiring" are two products: being able to receive Amazon money does not mean receiving standalone-store card payments |
| PayPal personal account | Yes | Withdrawal path per official info | Small-scale testing, social selling | The user agreement states: for mainland personal accounts **registered after 2026-06-30**, goods-and-services collection (beyond friends-and-family) will be restricted — do not make it your only long-term channel |

How to read Table 7-3: the "available?" column is finally decided by **the official review result when you actually register**; the table is a selection starting point, not an admission promise.

### 3.2 Three selection steps

1. **Identify the revenue chain** (Table 7-2): commission, platform revenue, or trade payment;
2. **Confirm the product line**: B2C and B2B products of the same provider follow different rules — check official terms for "personal + your scenario" before registering;
3. **Lock the same-name principle**: platform shop entity, collection account, and withdrawal bank card should be **the same person (or entity)** wherever possible. Entity mismatch is the first thing bank reviews and platform risk controls watch for.

**Figure 7-2　The same-name principle**

```mermaid
flowchart LR
    A[Platform shop entity<br/>you] --> B[Collection account<br/>same name]
    B --> C[Withdrawal bank card<br/>yours]
    A -.mismatch.-> X[High risk: review stall,<br/>funds returned or frozen]
```

### 3.3 Behavioral red lines

Never do these at any stage (sources: personal FX administration rules and bank AML practice; defer to the latest official wording):

| Red line | Why |
|---|---|
| Receiving or withdrawing through friends'/family accounts | Your shop, money landing in multiple unrelated accounts — a textbook signature of proxy collection and abnormal flows |
| Borrowing others' annual quotas to split settlements | Personal FX rules explicitly ban splitting or borrowing quotas to evade authenticity review |
| Long-term receiving for other sellers on a personal account | May be deemed fund aggregation; the account gets restricted |
| Fabricating orders, contracts, or logistics documents | Banks and providers can demand materials; severe cases mean account suspension and reporting |
| Underground banking, offsetting, private currency exchange | Card freezes, AML investigations, unexplainable funds |
| Using PayPal's "friends and family" mode for commercial payments | PayPal explicitly prohibits merchants steering buyers to personal-transfer payment |

---

## 4. FX Compliance: How the USD 50,000 Quota Actually Works

### 4.1 Two settlement paths

**Table 7-4　Two personal settlement paths (illustrative)**

| Path | Basis | Quota | Fits |
|---|---|---|---|
| Facilitated-quota settlement | Your ID card | **USD 50,000 equivalent per person per year** (calendar year, aggregated nationwide per person — not per bank) | Small amounts, or a fallback when materials are incomplete |
| Genuine-transaction settlement | Transaction-bearing materials: platform orders, settlement statements, collection-platform transaction details, logistics records, customs documents, contracts/invoices | In principle settled at the actual transaction amount, **not consuming** the facilitated quota | The proper path for e-commerce and trade income |

### 4.2 Three common misconceptions

| Misconception | Fact |
|---|---|
| "Above 50K you simply cannot settle" | 50K is the **facilitated quota**, not a ceiling; genuine lawful income can still be settled with materials — it just goes through document review |
| "Withdrawing via Payoneer/WorldFirst means no quota and no review" | Whether a platform withdrawal consumes the quota **is decided by your receiving bank and the actual channel**; forum anecdotes are not regulatory conclusions. Before a first large amount, ask your bank's international desk (use Prompt 2's wording) |
| "Settlement done = tax done" | FX compliance and tax compliance are **two systems**. Ongoing business income generally involves personal business income tax, with prepayments and an annual reconciliation by March 31 of the following year; confirm applicable treatment with a tax professional |

### 4.3 Minimum materials per inflow

| Category | Materials |
|---|---|
| Platform side | Shop entity info, settlement reports, order details, refund/commission records, the platform's payout flow to the collection tool |
| Transaction side | Product name/quantity/amount, order and payment times, buyer country/region, logistics records, purchase contracts or invoices |
| Funds side | Collection-account verification records, withdrawal records, bank-card statements, FX rate and fee records, settlement/CNY arrival records |

These materials map one-to-one onto Part 06's revenue entity fields (see Section 5) — not extra burden, but the evidence that makes the "Collected" cell stand up.

---

## 5. Integration with the Part 06 Data System

Part 06's revenue entity (Table 6-1) needs a set of funding fields, or "Collected" is just an amount with no chain:

| Field | What it records | Break point if missing |
|---|---|---|
| revenue_channel | Which chain this money took (affiliate / platform / B2B) | Cannot tell which compliance rules apply |
| collection_account | Collection account and provider (pseudonymized) | Cannot reconcile with platform statements |
| withdraw_record | Withdrawal time, amount, fees, FX rate | Cannot recompute actual arrival |
| fx_settlement | Settlement path (within quota / with materials), date | No materials when the bank asks about a large settlement |
| evidence_refs | Pointers into the 4.3 minimum material set | "Collected" degrades into a bare number |

**Rule**: these fields join Part 06's weekly data checks (Table 6-9), handled on the same row as the "revenue state" check.

---

## 6. Prompts for This Part (2)

### Prompt 1　Collection channel verification checklist

Input: revenue chain type, entity status, target platforms.

```text
You are a cross-border funds compliance assistant.
Scenario: mainland China resident, entity is [individual / sole proprietor / company], revenue chain is [affiliate commission / platform revenue / B2B trade payment], platforms involved: [names].
Output:
1. Candidate collection and withdrawal channels for this scenario;
2. Official terms items to verify per channel (personal admission, same-name rules, B2C/B2B product line, minimum payout, fees, settlement material requirements);
3. Three columns: confirmable by official terms / to verify / explicitly unsupported.
Note the source-link type and verification date for every conclusion. Do not write forum experience as regulatory conclusion.
```

Output: a channel verification table. Red line: all admission and quota conclusions follow official terms and your bank's answers.

### Prompt 2　Pre-settlement question list for your bank

Input: expected amount, funding chain.

```text
Help me draft a question list for my receiving bank's international desk. Scenario:
I receive [chain type] income via [collection provider]; cumulative settlement this year is expected to exceed USD 50,000 equivalent.
Questions must cover: how this funds' inbound transaction nature is declared; whether it consumes my personal annual facilitated settlement quota; materials required above the quota; the path and timing of CNY arrival.
Output: a ready-to-send question list. Do not conclude on the bank's behalf.
```

Output: a bank consultation list. Red line: the bank's answer is the standard; everything else — including this part — is illustrative.

---

## 7. Entity Upgrade Path: When to Move from Individual to Sole Proprietorship/Company

**Table 7-5　Entity choice reference (illustrative, not legal advice)**

| Situation | More robust entity | Trigger signal |
|---|---|---|
| Small-scale testing, unstable income | Individual + complete material archive | Stage 2 commission scale is small |
| Ongoing operation, purchases and invoices needed | Sole proprietorship (个体工商户) | Supply chain enters small batches; cost invoices needed |
| Multi-platform, hiring, overseas warehouse | Company | Stage 6 platformization or teaming |
| Export tax rebates, formal customs, B2B trade | Company or a qualified entity | Stage 5 trade cooperation starts |
| Platform requires a business entity | Per platform terms | Check platform terms before registering |

Funding actions on upgrade: switch shop, collection platform, and bank account **wholesale to the same new entity**; zero out and archive the old account's balance; never mix collections across two entities.

---

## 8. Common Mistakes, Deliverables, and Checks

**Table 7-6　High-frequency funds-compliance mistakes**

| Mistake | Symptom | Consequence | Fix |
|---|---|---|---|
| Treating withdrawal as the compliance finish line | Money lands, case closed | Tax and material gaps explode later | Archive 4.3 materials for every inflow |
| Mixing B2C/B2B product lines | Using a platform-payout product for large trade payments | Funds returned, account restricted | Map to Table 7-2 before registering |
| Entity mismatch | Shop under ID A, collection account under B | Bank review stalls | Same-name principle; switch wholesale |
| Relying on forum posts for quota questions | "I heard Payoneer doesn't consume quota" | Large settlement blocked | Follow your bank's written answer |
| Treating settlement as tax completion | Only recording CNY arrival | Back taxes plus late fees at reconciliation | Sync revenue records with tax treatment; consult a professional |
| Rotating money through friends'/family accounts | Multiple accounts receiving one shop's money | Suspected proxy collection and splitting | Stop immediately; return to the same-name chain |

**Deliverables**: collection channel verification table, bank consultation list (if needed), funds field table (merged into Part 06), material archive structure. Format: tables + bank/platform vouchers. Verifier: the operator.

**Checks (folded into each stage's promotion check)**:

1. Before the first real funds land, you can state which chain (Table 7-2), which channel, and which card it withdraws to;
2. Shop entity, collection account, and withdrawal bank card share the same name or entity;
3. Every inflow's minimum material set (4.3) is archived and linked to a `revenue_id` in Part 06's revenue entity;
4. If annual settlement may exceed USD 50,000 equivalent, you have obtained a recordable position from your bank in advance;
5. None of the red-line behaviors in Table 7-6.

**Boundary restated**: this part provides question lists, record-keeping methods, and verification order. Tax applicability, individual FX cases, and contract entity design belong to your bank's international desk, licensed professionals, and tax advisors — their wording takes precedence over this part.