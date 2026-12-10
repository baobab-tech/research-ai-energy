# Data-Centre Water Estimates Span 24-Fold for One US 2030 Scenario Depending on Which Published Inputs Are Chosen; 85% of Studies With Indirect Estimates Do Not State Their Hydropower Accounting

**Topic:** Water — methodological review of 31 data-centre water-use studies; why published estimates diverge
**Source:** Eric Masanet (Bren School of Environmental Science and Management and Department of Mechanical Engineering, University of California, Santa Barbara), 2026
**Type:** preprint (arXiv 2610.04735, review; not peer reviewed)
**URL:** https://arxiv.org/abs/2610.04735
**PDF:** https://arxiv.org/pdf/2610.04735
**Published:** 2026-10-03

## Finding

The review proposes 14 best practices for estimating data-centre water use and rates 31 published macro-level studies against them. An illustrative US 2030 case shows how far apart defensible-looking choices land: combining the highest and lowest values for IT electricity demand, WUE, PUE and the electricity-water intensity factor (EWIF) that appear in the reviewed US studies gives a roughly 24-fold spread in total consumption. The review also finds that the literature is clear about scope but inconsistent about terms, and mostly silent on how hydropower evaporation is allocated.

## Key Data

### The 24-fold case (US, 2030, water consumption)

| Input | Low | High | Source in the paper |
|--------|-----|------|---------------------|
| IT electricity demand | 295 TWh | 612 TWh | EPRI (2026) low and high scenarios; the wider literature spans 235 to over 1,000 TWh |
| On-site WUE | 0.22 L/kWh | 2.5 L/kWh | Lowest assumes a substantial shift to advanced liquid cooling by 2030; highest assumes mostly air-cooled racks with evaporative heat rejection. Both are consumption |
| PUE | 1.04 | 1.75 | Paired with the WUE extremes in their original sources |
| EWIF, consumption-based | 1.11 L/kWh (2026, excludes hydropower) | 7.6 L/kWh (projected 2030 national value) | PUE × EWIF = 1.15 and 13.3 |
| On-site consumption, 2030 | 66 billion L | 1.5 trillion L | Factor of more than 20 |
| Total (direct + indirect) | — | — | "Roughly 24-fold" (stated). Recomputed from the inputs above: 612 × (2.5 + 13.3) ÷ [295 × (0.22 + 1.15)] = 23.9 |

The extremes are combined with each other, so 24-fold is the span of the stated assumptions, not the observed difference between two actual studies.

### Rating of the 31 studies

| Practice | Result |
|--------|-------|
| Studies published since 2023 | 90% |
| Explicit description of water-use stages included (BP1) | 68% explicit, 19% adequate |
| Explicit definition of water component (BP2) | 35% |
| Avoids competing, imprecise terms such as "footprint", "demand", "usage" (BP3) | 29%; imprecise terms outnumber "withdrawal" and "consumption" by about 1.5 to 1 |
| Declare assumed electricity demand / WUE / PUE / EWIF (BP4) | 77% / 67% / 62% / 70% |
| Studies with indirect estimates that neither acknowledge nor explain the hydropower evaporation basis (BP6) | 85%; lowest mean alignment of any practice (1.2) |
| Studies that state the allocation of reservoir evaporation to hydropower | 3 of 31; 1 declares a hydropower-free grid mix |
| Studies that count water used to fill cooling loops | 0 of 31 |

### Definitions that change a WUE value

Green Grid site WUE (2011) counts water inputs including blowdown ("usage"). ISO/IEC 30134-9 Category 1 is water input; Category 2 is input minus water returned, which is consumption. A Category 1 value equals consumption only if discharges are zero. Withdrawal-based hydropower factors can exceed consumption-based ones by more than 1,000-fold within one region.

## Methodology

A literature review with a structured rubric. The 31 studies are listed in Supplementary Table S1 and scored in a separate spreadsheet (both outside the arXiv PDF). The 24-fold case is an illustration built from the highest and lowest values the author found in those studies, run through the standard estimation equation (direct = IT energy × WUE; indirect = IT energy × PUE × EWIF).

## Limitations and conflicts

Single author, preprint, not peer reviewed. Funded by the ClimateWorks Foundation, the Mellichamp Academic Initiative in Sustainability (UCSB) and the EDITS network (RITE and IIASA, funded by Japan's Ministry of Economy, Trade and Industry); no competing interests declared. The author co-wrote Shehabi et al. (2024) and several Lei et al. papers that the review cites, so some of the rated literature is the author's own group's. The rubric scores and Table S1 were not retrieved, so the percentages above are the paper's text, not rechecked against the spreadsheet.

## Relation to existing corpus

Bears on why `research/water/029-shehabi-2024-lbnl-direct-vs-indirect-water.md` (about 12:1 indirect to direct), `research/water/032-guidi-dominici-2026-scope1-scope2-water-geography.md` (3:1) and `research/water/034-crs-2026-data-centers-water-faq.md` (1.5:1) differ: the review identifies the hydropower evaporation convention as the least-declared assumption in the literature, which is the cause the README already traces. Shows EWIF values for the same eGrid subregions differing across three published sources because of hydropower allocation and system-boundary choices. The WUE definitions apply to the EU figure in `research/policy/028-ec-2026-com-500-data-centre-energy-efficiency-report.md`, which is water input, and to the withdrawal-against-consumption split among hyperscalers in `research/water/039-iea-2026-powering-ai-wue-measures-water-stress.md`.

---
Retrieved: 2026-12-10
Search: OpenAlex title_and_abstract.search "data center water" from 2026-08-20 → arXiv API record confirmed (title, author, date); PDF downloaded and extracted with pdftotext -layout
