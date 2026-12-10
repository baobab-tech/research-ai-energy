# US Data Centres Could Need 697-1,451 Million Gallons a Day of New Public Water Capacity by 2030, Set by Peak Days, Not Annual Volume

**Topic:** Water — peak-day demand on public water systems; consumptive ratio and peaking factor
**Source:** Yuelin Han (UC Riverside), Pengfei Li (Rochester Institute of Technology), Adam Wierman (Caltech), Shaolei Ren (UC Riverside), 2026, "Small Bottle, Big Pipe: Quantifying and Addressing the Impact of Data Centers on Public Water Systems"
**Type:** preprint (arXiv 2603.02705v2, cs.CY; not peer reviewed)
**URL:** https://arxiv.org/abs/2603.02705
**Published:** 2026-03

## Finding

The authors argue the binding constraint data centres place on US public water systems is peak daily capacity. From 2024 sustainability reports of five hyperscale and seven colocation operators (about 86% and 22% of US hyperscale and colocation IT load), they derive consumptive ratios of 0.77 (hyperscale) and 0.79 (colocation), against about 12% for US public supply. Applying an average peaking factor of 4.5, they project 697-1,451 MGD of new peak water capacity needed from 2024 to 2030 if 2024 water intensity holds, and 227-604 MGD with a 10% compound annual reduction. Annual totals stay small: 80-150 billion gallons withdrawn and 60-110 billion consumed in 2030, 0.6-1.1% of public-supply withdrawals.

## Key Data

| Metric | Value | Boundary / method |
|---|---|---|
| Consumptive ratio, hyperscale aggregate | 0.77 | Scope 1 consumption ÷ withdrawal, 2024 operator reports; some operators' ratios assigned (0.75) where not disclosed |
| Consumptive ratio, colocation aggregate | 0.79 | As above |
| Public-supply consumptive ratio, US | about 12% | USGS, cited |
| Aggregate WUE (consumption ÷ IT energy) | 0.55 L/kWh hyperscale; 0.65 colocation | 2024 reports, Table 2 |
| Peaking factor used for capacity | 4.5 average | Authors' choice from public records; described as conservative |
| Observed or planned peaking factors cited | > 30 (Wisconsin, planned capacity vs average demand); about 8 (Leesburg VA, inferred); 6.3 or higher (Indiana, from allocation agreements); 10 (Prince William Water, measured 2024) | Mixed: one measured, others planned or inferred |
| New peak capacity need 2024-2030 | 697-1,451 MGD baseline; 227-604 MGD optimistic | Projection; low- to high-growth IT load (LBNL CAGRs extended to 2030) |
| Annual withdrawal / consumption, 2030 | 80-150 / 60-110 billion gallons | Baseline projection, Scope 1 only |
| Share of US public-supply totals, 2030 | 0.6-1.1% of withdrawals; 4-7% of consumptive use | Projection |
| Capacity valuation | $7-28 billion (low growth) to $15-58 billion (high growth), baseline | Projection |

## Methodology

Peak demand = peaking factor × average daily Scope 1 water. IT load grows at LBNL's low (13% total-energy CAGR) and high (27%) rates, extended from 2028 to 2030; WUE held constant (baseline) or reduced 5% or 10% a year. Operator data are taken from 2024 sustainability reports with some values assigned from third-party sources (marked in Table 2). Off-site water for electricity is outside the boundary.

## Limitations and conflicts

Preprint. Only Scope 1. Projections, not measurements; peaking factors are mostly from planned allocations or inference, with one measured utility-level value. The 4.5 factor drives every capacity figure. No funding statement; the acknowledgement thanks reviewers from the Water Environment Federation and UCLA. Affiliations: UC Riverside, RIT, Caltech. Ren is co-author of the Li et al. water-footprint papers in this folder.

## Relation to existing corpus

`research/water/033-akinade-2026-water-consumption-impact-utility-burden.md` takes its assumed consumptive ratio of 0.77 and the Indiana peaking factor of 6.3 from this paper; both match the source (0.77 is the hyperscale aggregate in Table 2; 6.3 is a planned peaking factor from allocation agreements, not metered). The same authors' subwatershed tracing is `research/water/051-han-2026-every-liter-zip-code-subwatershed.md`. Metered English data in `research/water/048-wrc-mosl-2026-english-data-centre-metered-water.md` show the same concentration of demand in a few large sites.

---
Retrieved: 2026-12-10
Search: named lead (arXiv 2603.02705); arXiv API id_list query (v2, 2026-03-18); PDF from arxiv.org/pdf/2603.02705 extracted with pdftotext -layout
