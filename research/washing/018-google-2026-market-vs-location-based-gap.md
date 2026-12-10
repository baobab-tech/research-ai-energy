# Google counts the gap between its two Scope 2 methods as 12 Mt of "avoided" emissions in 2025, inside a 58 Mt total built from seven counterfactuals

**Topic:** Greenwashing evidence — market-based vs location-based Scope 2; avoided-emissions claims
**Source:** Google/Alphabet, 2026 Environmental Report (calendar year 2025)
**Type:** corporate disclosure
**URL:** https://sustainability.google/files/google-2026-environmental-report.pdf
**Published:** 2026-06-30

## Finding

Google reported 2025 Scope 2 emissions of 2,815,000 tCO2e market-based and 15,148,700 tCO2e location-based, a 12.33 Mt gap with the location-based figure 5.4x the market-based one. Google reports that its operational clean energy avoided "approximately 12 million tCO2e" in 2025, and endnote 144 defines that figure as market-based Scope 2 compared with location-based Scope 2: the gap between two accounting conventions applied to the same electricity. That 12 Mt is one of seven components of the headline "over 58 million tCO2e" avoided in 2025; the largest components are machine hardware efficiency (24.3 Mt) and software and computing efficiency (14.1 Mt), each against a Google-defined no-improvement baseline. The cumulative 2012-2025 clean-energy figure of about 57 Mt is computed the same way, and endnote 142 states "This estimate hasn't been independently verified." Google's headline operational emissions (Scope 1 + Scope 2 market-based, 2,901,100 tCO2e) fell 2.3% in 2025 while its location-based Scope 2 rose 36.9% and its electricity load grew 37%.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Scope 2 location-based 2025 | 15,148,700 tCO2e | annual grid-average factors (EPA, eGRID, IEA, DESNZ, Climate Registry) |
| Scope 2 market-based 2025 | 2,815,000 tCO2e | GHGP market-based, incl. EACs from clean energy agreements and Granular Certificates |
| Gap 2025 | 12,333,700 tCO2e (5.4x) | this excerpt's arithmetic on the two reported figures |
| Scope 2 location-based 2024 → 2025 | 11,067,100 → 15,148,700 (+36.9%) | percentage is this excerpt's arithmetic |
| Scope 2 market-based 2024 → 2025 | 2,898,600 → 2,815,000 (−2.9%) | percentage is this excerpt's arithmetic |
| Scope 2 location-based 2019 → 2025 | 5,173,000 → 15,148,700 (+193%) | percentage is this excerpt's arithmetic |
| Operational emissions (S1 + S2 market-based) 2025 | 2,901,100 tCO2e (−2.3% YoY) | Google's headline metric; +240% vs 2019 per Google |
| Avoided by operational clean energy, 2025 | ~12 Mt tCO2e | market-based vs location-based Scope 2 (endnote 144); 81% from long-term PPAs, 19% from retired Granular Certificates |
| Avoided by operational clean energy, 2012-2025 | ~57 Mt tCO2e | same construct; "hasn't been independently verified" (endnote 142) |
| Total avoided, 2025 | >58 Mt tCO2e | sum of seven estimates, below |
| Machine hardware efficiencies | ~24.3 Mt | modelled counterfactual |
| Software and computing efficiencies | ~14.1 Mt | modelled counterfactual |
| PUE improvement | ~2.9 Mt | modelled counterfactual |
| Data centre design and construction | ~2.6 Mt | modelled counterfactual |
| Fleet Deployment Sustainability | ~1.5 Mt | modelled counterfactual |
| Supply chain clean energy | ~1.2 Mt | value chain vs location-based baseline with no clean electricity procured (endnote 147) |
| AI accelerator operational carbon intensity, location-based | 793, 712, 195 gCO2e/EFLOP | Google's restatement of its market-based compute carbon intensity (endnote 48) |

## Methodology

Google reports Scope 2 under both GHGP methods. Location-based applies average grid factors from the sources listed above; market-based applies factors for retired EACs and Granular Certificates plus residual-mix factors where available. Endnotes 142 and 144 define operational avoided emissions as market-based Scope 2 against location-based Scope 2, "the emissions we would have reported if we didn't use any market-based interventions," and describe the certificates as "accounting-based reductions." Endnote 144 states that the 2025 market-based and location-based figures were independently verified; endnote 142 states the 2012-2025 cumulative estimate was not. Endnote 147 says supplier-reported EAC data was verified "but other data and claims were not." Google states that without these interventions its 2025 ambition-based footprint "would have been five times larger."

Endnote 48 gives the location-based version of Google's TPU compute carbon intensity and states that Ironwood's embodied share of total intensity would drop from 23% to 8% on that basis.

## Limitations and conflicts

Self-reported. The operational clean-energy component of avoided emissions is not an emissions measurement: it is the arithmetic difference between two accounting conventions, so it rises automatically as consumption grows or as the grids Google draws from get dirtier. Google's endnotes say so; the report's highlights present the 58 Mt total without that qualification. The efficiency components rest on counterfactual baselines Google defines, and the report gives no independent verification for them. Google's position is that its contracted clean energy (over 12 GW signed in 2025) displaces grid generation; neither GHGP method measures how much emission that displacement causes.

## Relation to existing corpus

The same report is read as an emissions inventory in `research/ghg/028-google-2026-environmental-report-accounting-gap.md`, for the ambition boundary in `research/washing/019-google-2026-ambition-boundary-exclusions.md`, for water replenishment in `research/washing/023-water-positive-pledge-accounting-2026.md`, for target framing in `research/washing/026-restated-climate-targets-2026.md`, and for enabled emissions and the PUE baseline in `research/narrative/022-google-2026-enabled-emissions-41mt.md` and `research/narrative/024-google-2026-frozen-2008-pue-baseline-and-deepmind-claim.md`; this file carries the avoided-emissions construct. Meta reports the same construct as "Operational emissions reduced: 7.8 M MT CO2e in 2025" (`research/washing/020-meta-2026-scope2-restatement-and-reduction-claim.md`). Microsoft removed its certificate layer and its market-based number rose (`research/washing/017-microsoft-2026-unbundled-rec-withdrawal.md`).

---
Retrieved: 2026-12-10
Search: Web search "Google 2026 Environmental Report location-based market-based Scope 2"; PDF text extracted from the full report (Avoided emissions section, environmental data tables, endnotes 48, 142, 144, 147)
