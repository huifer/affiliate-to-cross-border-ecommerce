# Roadmap (en): Repository Roadmap + Learner 180-Day Route

> This is the **English edition** of the bilingual-split roadmap. The Chinese edition: [ROADMAP.zh.md](../zh/ROADMAP.zh.md).
> This roadmap covers two tracks: the **repository documentation-engineering roadmap** (how this repo keeps building) and the **learner action roadmap** (how a reader executes the 180-day program).

---

## Part 1: Repository Roadmap (Documentation Engineering)

### R0. Current baseline (state after this refactor)

| Item | Status |
|---|---|
| Language separation | ✅ Done: `zh/` and `en/` directories are fully separated; one file, one language; root README / ROADMAP act only as bilingual entry points |
| File naming | ✅ Done: Chinese and English sections share identical English numbered filenames (`00-overview-...` through `06-data-...`), mapping one-to-one across languages |
| Content coverage | ✅ 00 overview, Stages 01–05, 06 cross-cutting, 07 funds compliance, SERVICES page — complete in both languages |
| Shared assets | `images/` and `services/` stay globally shared; no duplicated copies |
| Version history | Preserved via `git mv` for all moved files |

### R1. Short term (P0, 1–2 weeks): stabilize the bilingual structure

| # | Item | Deliverable | Acceptance |
|---|---|---|---|
| 1 | Bilingual README entries | Root `README.md` + root `ROADMAP.md` | Entries cross-link; language switchers work; all relative paths clickable |
| 2 | Link integrity check | One full-repo link scan | No dead links: every `.md` reference resolves; `../images/` and `../services/` paths all resolve |
| 3 | Cross-language index table | Index tables in this file and en/ROADMAP.md | Filename tables match one-to-one on both sides; no missing parts |
| 4 | Translation consistency conventions | Write into `CONTRIBUTING.md` (optional) | Fixed glossary: Stage Gate=阶段门, Affiliate, SERP, GSC, GA4, MOQ, OEM/ODM — either untranslated or uniformly translated |

**P0 exit condition**: opening the root README on GitHub, a Chinese reader clicks into `zh/` and an English reader into `en/`, each walking the full index without friction; zero dead links.

### R2. Medium term (P1, 1–2 months): content deepening and companion assets

Ordered by priority:

| # | Item | Notes | Why this priority |
|---|---|---|---|
| 1 | **Template asset pack** | Extract the tables scattered across parts into downloadable templates: keyword library, supplier evaluation, profit model, inquiry CRM, weekly report, stage-gate record (suggest `templates/`, one per language or one bilingual sheet) | The biggest "follow-along" friction is the absence of ready-made tables |
| 2 | **Prompts as a separate volume** | Collect all prompts into `PROMPTS.zh.md` / `PROMPTS.en.md` for easy copying | Prompts are the most-used units in the whole series |
| 3 | **Time-sensitive review of the funds and tax parts** | Re-verify Parts 07/08's channel rules, quota wording, the PayPal 2026 clause, W-8BEN withholding, and affiliate-platform changes (e.g., ShareASale's closure) against official sources quarterly, updating the "verification date" | Regulator and platform policies move fast; a stale standard is more dangerous than none |
| 4 | **FAQ page** | Consolidate each part's "common mistakes" into a standalone FAQ organized by stage | Reduces per-part reading load |
| 5 | **Standalone glossary** | Expand 00's glossary into a bilingual glossary for translators and new readers | The foundation of translation consistency |
| 6 | **GitHub Pages / static site** | Optional: render the Markdown into a searchable site (Astro — itself recommended in the tutorial — makes good dogfooding) | The tutorial is the best case study for an Astro site |

**P1 exit condition**: template pack downloadable and usable; prompts volume standalone-readable; site (if built) indexing normally.

### R3. Long term (P2, quarterly): ecosystem and feedback loop

| # | Item | Notes |
|---|---|---|
| 1 | **Reader case intake** | Create `cases/` for anonymized real-data snapshots from readers executing the tutorial; feed back into the overview's "result snapshots" section |
| 2 | **Multi-language extension mechanism** | The current zh/en two-column structure reserves room for `ja/`, `es/`, etc.: a new language = a new directory + one line in the root entry; nothing else changes |
| 3 | **Versioned stage-gate thresholds** | Once enough reader data accumulates, upgrade "illustrative thresholds" into evidence-based reference ranges, version-labeled in the docs |
| 4 | **Services ↔ tutorial cross-linking upkeep** | Refresh SERVICES/services case data regularly (keep the "screenshot-reproducible" standard) and sync the README services section |
| 5 | **Issues / discussions operation** | Collect execution questions via GitHub Issues; distill frequent ones into the FAQ (back to R2-3) |

### R4. Repository maintenance conventions (long-term rules)

1. **Language-separation iron rule**: every new document goes into `zh/` or `en/`; never mix two languages in one file or at the root. Root may only hold bilingual entry files (README, ROADMAP, LICENSE, CONTRIBUTING-class).
2. **File-naming iron rule**: cross-language files share the same English numbered name; new parts continue the numbering (e.g., `07-...`), created on both sides simultaneously.
3. **Shared-images iron rule**: `images/` and `services/` are globally shared; documents reference them via `../images/...`; images are never duplicated.
4. **Translation-lag declaration**: when the Chinese edition updates first, mark the English page header `Last synced with zh: <date>` so readers do not mistake it for stale content.
5. **Numbers-standard red line** (inherited from the whole series): SERVICES and result snapshots carry only screenshot-verifiable numbers; roadmap updates must never introduce "up X%" style packaging.

---

## Part 2: Learner Roadmap (180-Day Action Edition)

> A one-page quick reference for readers. Full operations live in each part; here there is only **route, stage gates, and judging actions**.

### Overview: six stages + two commercialization paths

```mermaid
flowchart LR
    S1["① Select & build<br/>Day 1–7"] -->|"indexable<br/>data flowing"| S2["② Content & affiliate validation<br/>Day 8–90"]
    S2 -->|"real impressions<br/>affiliate clicks"| S3["③ Supply chain & profit model<br/>Day 91–120"]
    S3 -->|"1 factory can supply<br/>small batches"| S4["④ B2B inquiry handling<br/>Day 121–150"]
    S4 -->|"A/B-grade inquiry"| S5["⑤ Trade cooperation<br/>Day 151–180"]
    S5 -->|"one real fulfillment<br/>or explicit abandonment"| S6["⑥ Platform or brand<br/>steady-state ops"]
```

Two commercialization paths fork at "page"; their evidence sources differ and must not substitute for each other:

```mermaid
flowchart LR
    A[Keyword] --> B[Page]
    B --> C[Affiliate path: impressions → affiliate clicks → orders → commissions]
    B --> D[B2B path: inquiry → quote → trade order → collection]
```

### Stage-gate quick reference

| Stage | Entry condition | Exit evidence (all required) | If unmet | Part |
|---|---|---|---|---|
| ① Select & build | 1 niche selected | Site reachable, sitemap OK, GSC/GA4 collecting | Fix crawl and data plumbing; add no content | 01 |
| ② Content & affiliate | First content live | Per-page real impressions and long-tails in GSC; trackable affiliate clicks (or explicit "none yet" record); page/clicks/inquiries archived under one ID; all commercial content disclosed | Work the four-step diagnostic upstream; do not switch categories | 02 |
| ③ Supply chain | Product clicked repeatedly | ≥1 supplier with written specs/quote/MOQ/lead time; no blank cost fields; samples verified; no borrowed entities | Change factory or category — do not stockpile | 03 |
| ④ B2B | Enterprise visit signals | Test inquiry submittable and receivable; records carry lead_id/source_page/grade; A/B human-confirmed; ≥1 A-grade or completed B-grade inquiry | Add procurement pages and source attribution; do not fabricate opportunities | 04 |
| ⑤ Trade cooperation | Real large-order opportunity | Written records for entities/contract/payment/after-sales; one complete order evidence pack; four revenue states separated; review done; decision memo produced | Explicit abandonment is also a legal exit — leave a decision record | 05 |
| ⑥ Model decision | Margin and cash model hold | Decision memo states primary direction, evidence, investment ceiling, stop condition | Staying where cash flow is stable is also a sound decision | 05 |

### Three iron rules (throughout)

1. **Estimates ≠ facts**: keyword-tool volume is an estimate; GSC impressions are facts; affiliate dashboards and bank inflows are the only revenue.
2. **Validated ≠ profitable**: passing a stage only means you may validate the next one.
3. **Time ≠ promotion**: if the date arrives without evidence, stay put; run part 06's weekly ops SOP and let evidence trigger stage-gate records.

### Milestone checkpoints (stick these on your desk)

| Checkpoint | Question | Where the answer lives |
|---|---|---|
| Day 7 | Is the site live? Can GSC verify it? | Part 01 promotion check |
| Day 30 | Can data be archived per page? | Part 02, Table 2-1 fields |
| Day 90 | Any real affiliate clicks? | Part 02 promotion check, item 3 |
| Day 120 | One factory that can supply small batches? | Part 03 promotion check |
| Day 150 | An A-grade or completed B-grade inquiry? | Part 04 promotion check, item 5 |
| Day 180 | Is the decision memo written? | Part 05, Table 5-8 template |

---

## Appendix: Change log of this refactor

- The original 9 root-level Chinese documents moved into `zh/` with English numbered filenames (`git mv`, history preserved).
- Added a full English set under `en/` (README, services, 00–07), mapping one-to-one with `zh/`.
- Added root `README.md` (bilingual entry) and this roadmap (bilingual split edition).
- `images/` and `services/` remain globally shared; image paths inside `zh/services.md` updated to `../services/`.
- Added Part 07 "payments, withdrawals, and funds compliance" (split zh/en): mainland-individual collection channel selection, the USD 50K facilitated quota vs genuine-transaction settlement, the same-name principle and red lines, integration with the Part 06 data system, and the entity upgrade path; linked from both READMEs and the 00 overview index.
- Added Part 08 "tax and overseas affiliate platforms" (split zh/en): domestic three-stage tax duties (business income / VAT / the correct reading of the 4% assessed rate), US sales tax and W-8BEN/30% withholding, EU VAT/IOSS/OSS, and a five-platform affiliate comparison (including ShareASale's October 2025 closure); cross-referenced from Part 02's program checklist and Part 07's material set.