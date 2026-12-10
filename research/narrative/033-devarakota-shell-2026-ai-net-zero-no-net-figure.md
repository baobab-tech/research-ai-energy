# Shell-authored review projects AI a net source of CO2 until possibly beyond 2035 and declines to compute a net figure

**Topic:** narrative — an oil major's peer-reviewed account of AI's net climate effect
**Source:** Pandu Devarakota, Apurva Gala, Detlef Hohl (Shell Information Technology International), Nicolas Tsesmetzis, Faruk O. Alpak (Shell International Exploration and Production), 2026
**Type:** peer-reviewed (technical review, *Data-Centric Engineering* 7:e38, open access CC BY)
**URL:** https://doi.org/10.1017/dce.2026.10058
**Published:** 2026-09

## Finding

Five Shell employees, funded by Shell, project data-centre and AI-workload CO2 under Shell's 2025 Energy Security Scenarios matched to IEA cases, and treat AI's decarbonisation benefits qualitatively. They state that "it will take several years, possibly beyond 2035," before AI has a net emissions-reducing effect; before then they expect a net increase (written in the paper as a "net positive impact on carbon emissions"). They decline to compute a net figure, stating that it "requires complex macroeconomic tracking of rebound effects outside our current scope." The introduction quotes industry estimates that AI "could potentially reduce global GHG emissions by 4%–16% by 2030" and the IEA's 1.4 Gt, without assessing them.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Data-centre CO2, Headwinds and High Efficiency cases | plateau ~130-150 Mt/yr by 2030 | Projection; CO2 intensity of primary energy (not electricity) in matched Shell scenarios |
| Data-centre CO2, Base and Lift-Off cases, 2035 | ~210 and ~300 Mt/yr, still rising | Same |
| AI-workload CO2, Shell scenarios | Sustainable AI and Limits to Growth plateau ~115 Mt/yr by 2030; Abundance without Boundaries 240 Mt by 2035; Energy Crisis peaks 130 Mt (2030), falls to 35 Mt (2035) | Same |
| Data-centre electricity, Surge / Lift-Off / Abundance without Boundaries group | >1,700 TWh after 2035, AI over three-quarters of it | Matched Shell, IEA and Paccou and Wijnhoven scenarios |
| Industry estimate quoted | AI could cut global GHG 4-16% by 2030 | Cited to Maher et al. 2022 and Shell 2025; not assessed |
| Timing of net emissions reduction from AI | "possibly beyond 2035" | Authors' expectation; not modelled |

## Methodology

Scenario synthesis. Data-centre and AI electricity trajectories from the IEA *Energy and AI* cases and Paccou and Wijnhoven (2024) are mapped onto the socioeconomic narratives of Shell's 2025 Energy Security Scenarios. Emissions use the CO2 intensity of each scenario's primary energy mix because electricity-specific factors were unavailable. A Monte Carlo over the driving factors gives P5, P50 and P95 cases around a mean scenario. Benefits are reviewed qualitatively across sectors. Rebound is discussed but, by the authors' statement, not "mathematically integrated" into the model. The data and models are stated to be confidential.

## Limitations and conflicts

Funded by Shell Information Technology International; all authors are Shell employees; the paper declares no competing interests. A disclaimer states the findings do not reflect Shell's business strategy. The data and scenario models cannot be reproduced. The authors dismiss an energy-crisis outcome as having no precedent "in the last 20 years," which is a judgement, not a model result. The paper does not mention AI's use in oil and gas production, the authors' own sector; the only Shell AI application it describes is carbon capture and storage siting.

## Relation to existing corpus

Shares the IEA data-centre trajectories in `ghg/023-iea-2025-energy-and-ai-datacentre-electricity.md`. The enabled-emissions channel it leaves out is the subject of `narrative/032-alpine-2026-cge-enabled-exceed-avoided-emissions.md` and `narrative/027-roussilhe-2026-ict-oil-and-gas-counting-own-goals.md`. The 4-16% it quotes belongs to the family of consultancy figures traced in `narrative/030-bcg-2021-2023-ai-5-to-10-percent-claim-origin.md`.

---
Retrieved: 2026-12-10
Search: OpenAlex `filter=from_publication_date:2026-09-01,title.search:AI net zero`; Crossref DOI check; Cambridge Core open-access PDF text-extracted
