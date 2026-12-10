# The "AI for Climate" Narrative

19 excerpts on claims that AI reduces more emissions than it adds: where the published figures come from, what they count, and what deployment evidence stands behind them.

[Full index](_index.md)

## Established figures

| Figure | Boundary | Status | Excerpt |
|---|---|---|---|
| AI could mitigate 5-10% of global GHG by 2030 (2.6-5.3 GtCO2e) | Global; basis stated as "our experience with a number of clients" | Consultancy claim, no method published | [030](030-bcg-2021-2023-ai-5-to-10-percent-claim-origin.md) |
| 1.4 GtCO2 reduction in 2035, ~4% of energy-sector emissions (~5% in the IEA executive summary) | Industry, transport and buildings only; existing applications; adoption barriers assumed overcome; rebound excluded | Scenario (IEA Widespread Adoption Case) | [021](021-iea-2025-energy-and-ai-avoided-emissions-scenario.md) |
| Data-centre indirect CO2 ~180 Mt today; 300 Mt (Base) to 500 Mt (Lift-Off) in 2035 | Electricity only, all workloads | IEA estimate and projection | [021](021-iea-2025-energy-and-ai-avoided-emissions-scenario.md) |
| 3.2-5.4 GtCO2e/yr reduction by 2035, against +0.4-1.6 Gt/yr from AI and data-centre power | Power, meat and dairy, light vehicles; footprint at global-average grid intensity; rebound excluded | Model output | [031](031-stern-2025-ai-3-to-5-gt-vs-datacentre-netted.md) |
| Net CO2 +0.47 to +1.8 Gt/yr (enabled 0.6-2.4 Gt/yr) | Global CGE; AI productivity gains in fossil and renewable supply at equal adoption; data centres excluded; CO2 only | Model output | [032](032-alpine-2026-cge-enabled-exceed-avoided-emissions.md) |
| US net energy +2.16 quads (90% range +0.52 to +4.12) from AI adoption, against ~0.6 quads of US data-centre electricity | US end-use sectors, rebound included | Model output | [026](026-he-2026-adoption-side-net-energy-increase.md) |
| 41 MtCO2e "enabled" by nine Google products in 2025; Google Earth 27.8 Mt (68%) | Counterfactual; no attribution fraction; plants built since 2020 counted in full each year | Corporate claim, not independently verified | [022](022-google-2026-enabled-emissions-41mt.md) |
| ~2.9 MtCO2e "avoided" by Google PUE improvement, 2025 | Fleet PUE held at its 2008 value of 1.21 as counterfactual | Corporate claim, not independently verified | [024](024-google-2026-frozen-2008-pue-baseline-and-deepmind-claim.md) |
| Microsoft–XTO Permian deal: ~6.7 MtCO2 added in 2025, 43% of Microsoft's 2024 market-based footprint | Extrapolated from vendor and press figures; EPA conventional-oil factor | Authors' estimate | [027](027-roussilhe-2026-ict-oil-and-gas-counting-own-goals.md) |
| 82% of 523 environmental studies portray AI as positive; 92% of application-level, 53% of systemic | Literature to end-2024; sentiment coding | Systematic review count | [028](028-carmeno-2026-systematic-review-82-percent-positive.md) |
| 4 of 66 LLM-for-HVAC studies reach pilot evidence; 0 report sustained deployment | Peer-reviewed, 2023 to March 2026 | Systematic review count | [025](025-neubauer-2026-llm-hvac-no-sustained-deployment.md) |
| 2 of 14 methodological components common to five avoided-emissions guidance documents | Guidance documents | Document comparison | [023](023-okeeffe-brander-2026-avoided-emissions-methodology-comparison.md) |
| 64.4% adaptation, 16% mitigation, 19.4% both, of 385 studies | Search string requires a resilience term | Systematic review count | [018](018-ai-climate-resilience-systematic-review-2025.md) |

## How to read the numbers

**Gross potential and net effect are different quantities.** The BCG, IEA and Stern figures count emissions-reducing applications only. The IEA and Stern et al. set a data-centre footprint beside the benefit and report no single net number ([021](021-iea-2025-energy-and-ai-avoided-emissions-scenario.md), [031](031-stern-2025-ai-3-to-5-gt-vs-datacentre-netted.md)). Neither includes rebound. The two models that include induced demand or fossil-supply effects both find a net increase ([026](026-he-2026-adoption-side-net-energy-increase.md), [032](032-alpine-2026-cge-enabled-exceed-avoided-emissions.md)).

**The global models disagree in sign because they count different channels.** Stern et al. model AI raising adoption of renewables, alternative proteins and EVs. Alpine et al. model AI raising productivity in fossil and renewable supply alike; equal gains add CO2, and renewables gains must be 4-5 times fossil gains to break even. A Shell-authored review expects AI to be a net CO2 source until "possibly beyond 2035" and computes no net figure ([033](033-devarakota-shell-2026-ai-net-zero-no-net-figure.md)).

**The 1.4 Gt excludes the IEA's fossil-supply effects.** Methane leak detection and fossil-plant efficiency are modelled separately in the IEA report; fossil-plant efficiency alone is put at 850 MtCO2 a year. The IEA states there is "no momentum" toward the adoption its case assumes ([021](021-iea-2025-energy-and-ai-avoided-emissions-scenario.md)).

**The 5-10% has no published derivation.** BCG's 2021 sentence calls it 5-10% "of that needed reduction" while giving a Gt range equal to 5-10% of total emissions; the two readings differ by a factor of two. The 2023 restatement, seven of whose fifteen authors work at Google, cites the 2021 sentence ([030](030-bcg-2021-2023-ai-5-to-10-percent-claim-origin.md)).

**Corporate claims are unverified and unnetted.** Google's 41 Mt carries the footnote that the data and claims "have not been independently verified." Two-thirds of it comes from Google Earth imagery, which is not a machine-learning system, and is not offset against Google's own ~14.5 Mt ([022](022-google-2026-enabled-emissions-41mt.md)). The only netted line in the report is a contrails model: 380 tCO2e of compute against 3,000 tCO2e avoided. Microsoft publishes no quantified AI-for-climate figure.

**Avoided-emissions accounting is not standardised.** Five guidance documents share 2 of 14 components ([023](023-okeeffe-brander-2026-avoided-emissions-methodology-comparison.md)). Assessments omit AI-side emissions and the lag between carbon spent and benefit realised; under discounting, the ranking of stylised cases reverses, and for the use-phase pair the net-impact break-even rate is well below the ~8.2% efficiency break-even ([029](029-xu-2026-time-aware-carbon-cost-of-ai-decarbonization.md)).

**Deployment evidence is thin.** The DeepMind 2016 claim of a 40% cooling-energy cut rests on one data centre and "a typical day of testing"; no independent verification exists, and Google's 2026 report does not restate it ([024](024-google-2026-frozen-2008-pue-baseline-and-deepmind-claim.md)). No LLM-for-HVAC study reports sustained deployment ([025](025-neubauer-2026-llm-hvac-no-sustained-deployment.md)). In wastewater treatment, two full-scale operational digital twins are identified, one covering only the sewer network ([020](020-ai-wastewater-treatment-limits-2025.md)). A catalogue of 55 green AI initiatives rests largely on vendor claims the authors say need empirical evaluation ([010](010-alzoubi-2024-green-ai-initiatives-validation-gap.md)).

**The literature is skewed by what it studies.** Positive findings concentrate in application-level studies of tools designed to improve environmental performance; 11% of environmental studies address systemic effects ([028](028-carmeno-2026-systematic-review-82-percent-positive.md)). Resilience-framed AI research is mostly adaptation, a result of a search string that requires a resilience term ([018](018-ai-climate-resilience-systematic-review-2025.md)).

**Macro panels do not measure AI as now used.** A 67-country panel proxies AI by industrial-robot stock over 1993-2019; the coefficient is -0.0018% footprint per 1% robot stock, beside an energy-use coefficient of +0.1673 in the same regression ([007](007-wang-2024-ai-ecological-footprints-67-countries.md)).

**Attribution inside a data centre is structurally hard.** Practitioners report suppliers releasing energy data only under non-publication contracts and workloads that cannot be attributed to a device or service ([005](005-samuel-2024-carbon-accounting-uncertainty.md)). The hype literature's environmental figures are third-hand ([002](002-markelius-2024-ai-hype-planetary-costs.md)).

## Gaps

- No source quantifies whether clean generation or interconnection capacity allocated to AI displaces electrification of heating, transport or industry.
- No systematic review nets AI's footprint against claimed benefits. The two global models that set both sides against each other disagree in sign ([031](031-stern-2025-ai-3-to-5-gt-vs-datacentre-netted.md), [032](032-alpine-2026-cge-enabled-exceed-avoided-emissions.md)), and neither covers rebound and fossil-supply effects together with the data-centre footprint.
- No public dataset or method supports the 5-10% figure ([030](030-bcg-2021-2023-ai-5-to-10-percent-claim-origin.md)).
- No independent, measured, at-scale AI deployment with before-and-after data that also nets the AI system's own energy is held.
- No company reports emissions enabled by AI it sells to oil and gas customers.
