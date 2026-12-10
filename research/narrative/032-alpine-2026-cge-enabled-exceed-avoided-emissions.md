# In a global general-equilibrium model, AI productivity gains in fossil supply enable more CO2 than renewables gains avoid: +0.47 to 1.8 Gt a year

**Topic:** narrative — enabled emissions from AI in fossil-fuel supply, netted against avoided emissions
**Source:** Will Alpine (Enabled Emissions Campaign), Nathan Geldner (unaffiliated), Holly Alpine (Enabled Emissions Campaign), Maksym G. Chepeliev (Purdue University), 2026
**Type:** peer-reviewed (*npj Climate Action* 5:71, open access CC BY)
**URL:** https://doi.org/10.1038/s44168-026-00411-0
**Published:** 2026-08

## Finding

Treating AI as a productivity gain applied to both fossil-fuel and renewable supply in a global computable general equilibrium model, the authors find that net annual CO2 rises by 0.47-1.8 Gt when both pathways adopt AI at the same tier, 1.2-4.8% of 2024 global energy-related CO2. Enabled emissions from fossil productivity gains are 0.6-2.4 Gt a year. Net reductions occur only when renewables productivity gains are 4-5 times fossil gains; across 64 scenario combinations, net emissions fall only where fossil gains are zero. Grid and demand-side gains moderate the result by up to about 0.1 Gt, and carbon prices up to USD 308/tCO2 reduce it without reversing it. The model is comparative-static and its results are conditional scenarios, not forecasts.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Net CO2 change, parallel adoption | +0.47 to +1.8 Gt/yr (1.2-4.8% of 2024 energy-related CO2) | Model output; CO2 from fossil combustion only; second- and higher-order effects |
| Enabled emissions, fossil pathways | 0.6-2.4 Gt/yr | Model output |
| Same, against IEA data-centre emissions | 3.3-13.3x the IEA's 0.18 Gt (2025); 1.2-8x its 0.3-0.5 Gt (2035) | Authors' comparison for scale; not an aggregation |
| Breakeven | Renewables gains 4-5x fossil gains; 1% fossil gain needs 4-5% renewables gain | Uniform-shock analysis |
| Enabled-to-avoided ratio under sensitivity | ~2-3x (net +1.0-1.3 Gt) to ~7x (net +2.4 Gt) | Capital-energy and cross-technology substitution elasticities varied ±50% |
| Fuel-neutral (grid, demand-side) effect | ~0.1 Gt/yr reduction in a high fuel-neutral adoption case | Model output; demand side covers energy-intensive industry and shipping, ~25% of the IEA's projected AI end-use savings |
| Carbon pricing tested | USD 80-308/tCO2 (social cost of carbon at 3% and 1.5% discount rates) | Net increase persists at all levels under parallel adoption |
| Renewables shock range | Upper bounds of documented technical potential, 2-30% | Calibrated from literature; authors found limited evidence of realised sector-wide gains |

## Methodology

GTAP-E-Power, a global CGE model with 11 generation technologies, calibrated to the GTAP-Power database version 11 (2017 base year, renewables adjusted toward 2024 levels), resolved at 5 regions and 20 sectors. Fossil pathways receive factor-augmenting shocks to capital, labour, energy and natural-resource inputs; renewables receive output-augmenting total-factor-productivity shocks. Shock sizes come from sources attributing gains to AI or machine learning and are treated as ceilings. The experimental design runs uniform shocks of 0-100% to find breakeven, then 64 combinations of none, low, medium and high adoption across fossil, renewables and fuel-neutral pathways. The analysis is consequential: emissions follow from market responses, not from fixed attributional boundaries. First-order data-centre emissions are excluded from the equilibrium; the authors state that including them would add to the net increase.

## Limitations and conflicts

William and Holly Alpine are affiliated with the Enabled Emissions Campaign, a nonprofit research and advocacy project on AI's climate impacts, and declare this as a non-financial competing interest. The work had no dedicated grant funding; the campaign received about USD 3,000 of organisational support from Lush Cosmetics, stated to have had no role in the study. Chepeliev is the author of the GTAP-Power database the model uses.

The result depends on fossil productivity gains propagating into lower costs and expanded supply, which is the mechanism the authors set out to quantify. The 2017 base year predates the generative-AI period and the cost declines in renewables since then. The model tracks CO2 only, so methane-detection benefits in oil and gas are outside it, and technologies without a GTAP sector (green hydrogen, small modular reactors, direct air capture) are absent. Demand-side AI savings are modelled only for energy-intensive industry and shipping. Comparative statics capture a one-step equilibrium shift, not adoption dynamics over time.

## Relation to existing corpus

Quantifies at global scale the mechanism `narrative/027-roussilhe-2026-ict-oil-and-gas-counting-own-goals.md` documents through input-output flows and contracts. Reaches the opposite sign from `narrative/031-stern-2025-ai-3-to-5-gt-vs-datacentre-netted.md`, which models only emissions-reducing applications, and from the IEA's 1.4 Gt end-use case in `narrative/021-iea-2025-energy-and-ai-avoided-emissions-scenario.md`, which models fossil-plant efficiency separately and excludes rebound. Agrees in sign with the US adoption-side result in `narrative/026-he-2026-adoption-side-net-energy-increase.md`, through a different mechanism.

---
Retrieved: 2026-12-10
Search: Serper "Nvidia COP31 climate AI emissions blog November 2026" (qdr:m2) returned a Climate Action Against Disinformation newsletter citing the paper; Crossref DOI check; nature.com open-access PDF text-extracted
