# IEA's 1.4 Gt AI emissions-reduction figure is an exploratory end-use case that assumes adoption barriers are overcome and excludes rebound

**Topic:** narrative — the agency avoided-emissions claim and what it assumes
**Source:** International Energy Agency, 2025 — *Energy and AI*, section 5.8 "An exploratory approach to determine the potential impact of AI on emissions" and Box 3.1
**Type:** agency report
**URL:** https://iea.blob.core.windows.net/assets/de9dea13-b07d-42c5-a398-d1b3ae17d866/EnergyandAI.pdf
**Published:** 2025-04

## Finding

The IEA estimates that existing AI applications in industry, transport and buildings "could lead to 1.4 gigatonnes of CO2 emissions reductions in 2035 in the Widespread Adoption Case." The case assumes that current barriers to sector-wide adoption, such as limited data availability and missing interoperability standards, are overcome; the IEA calls it "an ambitious pathway" and states that rebound effects are not considered in it (Box 3.1). The same section states that "there is currently no momentum that could ensure the widespread adoption of these AI applications" and that the aggregate impact "could be marginal." The report compares the 1.4 Gt with data-centre emissions (three times the Lift-Off Case, nearly five times the Base Case) and shows low and high rebound bars in a chart, but gives no netted figure in text.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Emissions reductions, Widespread Adoption Case, 2035 | 1.4 Gt CO2 | Modelled; end-use sectors only (industry, transport, buildings); existing applications only; excludes "breakthrough discoveries" and rebound |
| Same, as share of energy-sector emissions, 2035 | ~4% (section 5.8); "around 5% of energy-related emissions" (executive summary) | The report gives both shares |
| Data-centre indirect CO2, today | ~180 Mt (0.5% of 35 000 Mt fuel-combustion CO2, 2024) | Electricity consumption only; excludes backup generation; all workloads |
| Data-centre indirect CO2, 2035 | 300 Mt (Base Case); up to 500 Mt (Lift-Off Case) | Executive summary; scenario projection |
| Data-centre share of combustion CO2, 2030 | 1% (Base Case); 1.4% (Lift-Off Case) | Indirect emissions |
| Adoption needed for AI reductions to equal Base Case data-centre emissions | ~1/3 of energy-intensive industries, ~1/4 of high-tech industries, 15% of other light industries | IEA estimate, section 5.8.2 |
| Industry split of the reduction potential | ~1/3 direct emissions (incremental savings 2-6% in energy-intensive industry); ~2/3 indirect, via reduced electricity demand | Modelled |
| Transport split | Road ~2/3 of transport savings, half of that from road-freight fleet optimisation at 50-70% deployment by country; aviation, shipping and rail routing ~1/3 | Modelled |
| Separate power-sector case, not in the 1.4 Gt | 3% average efficiency gain at fossil plants: 200 Mtce coal and 95 bcm gas saved, 850 Mt CO2 avoided per year | Chapter 3, Widespread Adoption Case |
| Rebound illustration | USD 10/bbl fall in crude prices raises global CO2 by the equivalent of 20 million cars | Illustrative; the IEA states it is not an output of its AI analysis |

## Methodology

Scenario modelling. Box 3.1 defines the Widespread Adoption Case by three rules: only AI interventions documented in real-world case studies and scalable to sector level; existing adoption barriers assumed overcome; adoption limited by structural constraints such as regional digital infrastructure, so the case stops short of full technical potential. Deployment assumptions are given qualitatively by subsector (high in machinery and transport equipment, low in wood products and mining; higher in services buildings than residential). Only road freight carries a stated deployment rate (50-70%). Emissions baselines follow a scenario "guided by today's policy settings" (note to Figure 5.28).

The 1.4 Gt covers end-use sectors. The five mechanisms listed on the chapter web page include methane leak detection in oil and gas and efficiency gains at fossil-fired power plants. Those supply-side effects are modelled separately in Chapter 3 and are outside the 1.4 Gt. Chapter 3 also states that AI could cut costs in oilfield development "potentially improving the affordability of fuels" with "broader ramifications, including increased emissions," and puts the cost reduction for a new deepwater project at up to 10%.

## Limitations and conflicts

The IEA is an intergovernmental agency. The report acknowledges contributions from Google, Iberdrola, Microsoft, ReNew, Schneider Electric and Siemens Energy, and its peer reviewers include staff of Amazon Web Services, Google, Microsoft, Nvidia, OpenAI, Hess and TotalEnergies alongside academics. Data-centre capacity data in adjacent charts is licensed from Omdia.

The 1.4 Gt is a conditional potential: it holds if barriers fall and before rebound. The IEA does not quantify the rebound bars in text, so no netted figure can be cited from the report. The report states the share of energy-sector emissions as ~4% in section 5.8 and ~5% in the executive summary, and the multiple over Base Case data-centre emissions as "nearly five times" in the PDF and "four times" on the chapter web page (https://www.iea.org/reports/energy-and-ai/ai-and-climate-change). Citing the 1.4 Gt without the "no momentum" and "could be marginal" qualifiers misrepresents the source.

## Relation to existing corpus

The same report's data-centre electricity figures are held in `ghg/023-iea-2025-energy-and-ai-datacentre-electricity.md` and `datacenters/018-iea-2026-global-dc-electricity-us-share.md`; this file covers the emissions-reduction case, a different finding. `narrative/026-he-2026-adoption-side-net-energy-increase.md` models the adoption side for the US with rebound included and reaches a net energy increase. `narrative/023-okeeffe-brander-2026-avoided-emissions-methodology-comparison.md` finds the avoided-emissions guidance documents mutually inconsistent.

---
Retrieved: 2026-12-10
Search: Serper "iea.blob.core.windows.net EnergyandAI.pdf \"Widespread Adoption Case\""; full PDF downloaded and text-extracted (sections 5.8, Box 3.1, executive summary, Chapter 3 power and oil-and-gas sections); chapter web page via Exa contents
