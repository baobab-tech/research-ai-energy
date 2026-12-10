# IEA baseline: data centres used 415 TWh in 2024 (1.5% of global electricity), projected to ~945 TWh by 2030

**Topic:** GHG emissions — authoritative aggregate electricity figures and scenario ranges
**Source:** International Energy Agency, *Energy and AI*, 2025
**Type:** agency report
**URL:** https://www.iea.org/reports/energy-and-ai/energy-demand-from-ai ; full report PDF: https://iea.blob.core.windows.net/assets/de9dea13-b07d-42c5-a398-d1b3ae17d866/EnergyandAI.pdf
**Published:** 2025-04

## Finding

The IEA's *Energy and AI* is the reference dataset nearly every downstream AI emissions estimate is built on, including de Vries-Gao (022) and Guidi et al. (030). It puts global data-centre electricity at about 415 TWh in 2024, roughly 1.5% of global electricity consumption, growing 12% annually over the prior five years. The Base Case reaches about 945 TWh by 2030 — just under 3% of global electricity. The full report puts CO2 from the electricity used by data centres at 180 Mt today, peaking around 320 Mt in 2030 and easing to about 300 Mt by 2035 in the Base Case, and up to 500 Mt in the Lift-Off Case. The IEA does **not** report an AI-specific figure directly; it attributes AI through the "accelerated servers" category, which is a hardware proxy, not a workload measurement.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Global data-centre electricity, 2024 | ~415 TWh (1.5% of global) | All data centres, facility-level incl. cooling |
| Growth, 2019-2024 | 12%/yr | |
| Base Case, 2030 | ~945 TWh (<3% of global) | ~15% CAGR 2024-2030 |
| Accelerated-server growth, Base Case | 30%/yr | vs 9%/yr conventional servers |
| AI attribution mechanism | Accelerated servers = ~half of net increase to 2030 | Hardware proxy, not workload metering |
| Lift-Off Case, 2035 | ~1,700 TWh (4.4% of global demand) | High AI adoption |
| High Efficiency Case, 2035 | ~970 TWh (2.6%) | Aggressive efficiency |
| Headwinds Case, 2035 | ~700 TWh (<2%) | Supply-chain/grid constraints |
| US increase to 2030 | +~240 TWh (+130%) | |
| China increase to 2030 | +~175 TWh (+170%) | |
| US + China share of growth to 2030 | ~80% | |
| Data-centre electricity CO2, today | 180 Mt | Emissions from electricity generation for data centres; full report |
| Same, Base Case | peak ~320 Mt (2030); ~300 Mt (2035) | Projection; below 1.5% of energy-sector emissions |
| Same, Lift-Off Case | up to 500 Mt (2035); plateau ~475 Mt in the 2030s | Projection |
| Same, High Efficiency Case, 2030 | ~265 Mt | Projection |

## Methodology

Bottom-up build from server installed base, split between conventional and accelerated (GPU/TPU/ASIC) servers, multiplied by utilisation and PUE assumptions, aggregated regionally. Inputs come substantially from proprietary market-research datasets (IDC, Omdia, SemiAnalysis) that are not publicly auditable. The four 2035 cases are scenarios, not forecasts with probabilities attached; the spread of 700-1,700 TWh is a factor of 2.4 and reflects genuine structural uncertainty about AI adoption, chip supply and grid interconnection, not measurement error.

## Limitations and conflicts

The IEA is an intergovernmental body funded by member states and has no commercial stake, but its inputs are purchased from vendors serving the data-centre industry. The report does not disaggregate AI from other accelerated workloads (scientific computing, rendering, crypto), so "AI share" is inferred. The demand page gives no CO2 figures; the CO2 projections sit in the full report and cover electricity supply only, with no embodied emissions. AI-specific emissions must still be derived by applying a grid intensity to an assumed AI share, which is where most downstream error enters. Facility-level PUE is modelled, not metered.

## Relation to existing corpus

The baseline that `research/ghg/022-de-vries-gao-2025-ai-carbon-water-footprint.md` builds on.
`research/ghg/024-iea-2026-key-questions-energy-ai.md` updates it with 2025 outturn and raises the
2035 CO2 projection from ~300 Mt to ~350 Mt. `research/datacenters/018-iea-2026-global-dc-electricity-us-share.md`
cites the same page for a different question, the US share of global data-centre electricity.

---
Retrieved: 2026-12-10
Search: Jina Reader on iea.org/reports/energy-and-ai/energy-demand-from-ai; Serper "iea.blob.core.windows.net EnergyandAI.pdf" for the full report PDF, extracted locally
