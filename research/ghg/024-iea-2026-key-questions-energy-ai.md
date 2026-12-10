# IEA 2026 update: data centres consumed 485 TWh in 2025, on track to ~950 TWh by 2030, with CO2 doubling to ~350 Mt by 2035

**Topic:** GHG emissions — most recent IEA aggregate for data-centre electricity and its CO2
**Source:** International Energy Agency, *Key Questions on Energy and AI*, 2026
**Type:** agency report
**URL:** https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary ; full report PDF: https://iea.blob.core.windows.net/assets/3179f7f8-01f6-4dd6-bffa-c9f7b73f1dc9/KeyQuestionsonEnergyandAI.pdf
**Published:** 2026-04-16

## Finding

The IEA's one-year follow-up to *Energy and AI* holds its central trajectory almost unchanged despite a capital-expenditure surge that might have been expected to push it up. Data-centre electricity consumption was 485 TWh in 2025 and is projected to roughly double to about 950 TWh by 2030 (~3% of global electricity). Data-centre electricity grew 17% in 2025 and AI-focused data centres 50%. The IEA projects emissions associated with data centres to double, reaching around 350 MtCO2 in 2035, about 2% of global electricity-sector emissions; the 2025 report's Base Case gave about 300 Mt for 2035. Electricity consumption by AI-focused data centres triples over 2025-2030.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Data-centre electricity, 2025 | 485 TWh | Facility level, all data centres |
| Central projection, 2030 | ~950 TWh (~3% of global electricity) | Base/central case |
| AI-focused data-centre electricity | Triples 2025-2030 | Grows faster than total |
| Data-centre electricity growth, 2025 | 17%; AI-focused data centres 50% | Estimate |
| Data-centre CO2, 2035 | ~350 Mt (~2% of electricity-sector emissions), double today's | Central projection; electricity supply only |
| Renewables in DC generation, 2030 | ~360 TWh, more than one-third | Projection, full report ch. 5 |
| Gas in DC generation, 2030 | ~340 TWh, ~30%, more than double today | Projection; renewables and gas together over 65% |
| Big-five tech capex, 2025 | >USD 400 bn | Reported |
| Big-five tech capex, 2026 | +75% on 2025 | Expected |

## Methodology

Same modelling frame as the 2025 report, re-based on 2025 outturn data. The IEA states its central projection "remains close to the trajectory set out in the IEA's 2025 report." New in this edition is an explicit analysis of value-chain bottlenecks — turbines, transformers, grid interconnection, chip supply — which the IEA uses to argue *against* the more aggressive near-term scenarios while acknowledging upside after 2030. So the stability of the central case is not the absence of new information; it is capex pressure and supply constraint offsetting each other.

## Limitations and conflicts

The ~350 Mt CO2 for 2035 is a scenario output conditional on the projected supply mix, in which gas generation for data centres more than doubles to 2030 alongside renewables; it covers electricity supply only, not embodied emissions. The same proprietary-data dependency as the 2025 report applies. "AI-focused data centres" remains a facility classification, not a workload measurement — a facility is either counted as AI-focused or it is not. The report gives no uncertainty interval around the 485 TWh outturn figure.

## Relation to existing corpus

Updates `research/ghg/023-iea-2025-energy-and-ai-datacentre-electricity.md` with 2025 outturn and raises its 2035 Base Case CO2 projection from ~300 Mt to ~350 Mt. De Vries-Gao's AI-only 2025 estimate of 32.6-79.7 MtCO2 (`research/ghg/022-de-vries-gao-2025-ai-carbon-water-footprint.md`) is a subset of an all-data-centre total the IEA put at 180 Mt in its 2025 report, so the two are consistent in scale.

---
Retrieved: 2026-12-10
Search: Jina Reader on the executive summary; Serper "IEA \"Key Questions on Energy and AI\" data centres renewables nuclear share 2030 60%" for the full report PDF, extracted locally. Earlier: WebSearch "IEA Energy and AI Observatory 2026 update data centre electricity TWh"
