# EPRI models each added MWh of US data-centre demand at 0.3 to 0.4 tCO2 under current policy, met mainly by gas

**Topic:** GHG — marginal (consequential) emissions of added data-centre load; generation response
**Source:** Electric Power Research Institute (EPRI), *Powering Intelligence 2026: Updated Scenarios of U.S. Data Center Electricity Use and Power Strategies*, white paper 3002034696; principal investigators Geoff Blanford, Tom Wilson, John Bistline, Nils Johnson, 2026
**Type:** agency report (independent non-profit utility research institute; model output)
**URL:** https://austin-ai.org/wp-content/uploads/2026/08/EPRI_Powering-Intelligence_2026.pdf ; EPRI product page: https://esca.epri.com/products/3002034696/ ; site: https://powering-intelligence.epri.com/
**Published:** 2026-02

## Finding

EPRI's US-REGEN capacity-expansion model finds that, under current federal and state policy,
"each additional MWh of data center demand carries an emissions intensity of 0.3 to 0.4 tCO2",
which EPRI describes as similar to the 2023 grid average. Incremental supply is dominated by new
and existing gas generation: annual gas capacity builds of 6.6 to 13.7 GW per year from 2025 to
2030 across the Low to High demand scenarios, against 3.3 GW per year with no new data-centre
demand and a five-year historical average of 5.7 GW. If all data-centre load met 24/7 carbon-free
energy targets by 2030, additions shift to wind, solar, nuclear and storage. EPRI projects data
centres at 9% to 17% of US electricity by 2030, up from 4% to 5% today.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Emissions per added MWh of data-centre demand | 0.3-0.4 tCO2/MWh | model output; US-REGEN; reference policy; difference against a no-new-demand counterfactual; CO2 only as stated |
| Annual gas capacity builds, 2025-2030 | 6.6-13.7 GW/yr | reference policy; Low to High scenario |
| Gas builds with no new data-centre demand | 3.3 GW/yr | counterfactual |
| Historical gas builds | 5.7 GW/yr | average of past five years |
| Data-centre share of US electricity, 2030 | 9-17% | projection; 4-5% today |
| AI share of data-centre electricity today | 15-25% | cited from IEA (2025) and JLL (2026) |
| Change against EPRI 2024 projections | ~60% higher | driven by development activity over the past 18 months |

## Methodology

Projection from an energy-systems model. EPRI builds Low, Medium and High state-level data-centre
demand scenarios to 2030 from commercial project-development data (operational, under construction,
advanced and early planning, with different completion assumptions per scenario). These feed
US-REGEN under two policy cases: reference (on-the-books policy including the tax-credit changes
of the 2025 budget bill) and 24/7 carbon-free energy for all data-centre load by 2030. Each is
compared against a counterfactual with no new data-centre demand after 2025, which yields the
marginal generation mix and its emissions intensity. Transmission within regions is not modelled
explicitly. The report is agnostic about whether generation is grid-connected or behind the meter.

## Limitations and conflicts

EPRI is funded by member utilities. All four principal investigators are listed as EPRI staff;
John Bistline appears as a Watershed affiliate in
[community/018](../community/018-watten-2026-data-centers-lowered-rates-iv.md) and reviewed the
OpenAI methodology in [033](033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md) as Watershed's
Head of Science. The 0.3-0.4
figure is a national model result stated in one sentence; regional values, the year it applies to
and whether it includes non-CO2 gases are not given in the text retrieved. The emissions figure is
a modelled consequential intensity, not a measurement, and depends on policy, gas-price and
capital-cost assumptions. The copy retrieved is a third-party-hosted PDF; the EPRI product page
resolves.

## Relation to existing corpus

Addresses the marginal-emissions question that average-intensity attribution in
[030](030-guidi-2026-us-hyperscale-carbon-intensity.md) (314 gCO2/kWh, balancing-authority total-output
average) does not: EPRI's modelled marginal figure of 300-400 gCO2/kWh is close to Guidi's
attributed average, and the two use different methods (consequential model against plant attribution). The 2026 report
calls the tenfold query comparison in its 2024 edition
([038](038-epri-2024-powering-intelligence-chatgpt-query-10x.md)) "increasingly outdated". US
demand projections bear on [`/research/datacenters/`](../datacenters/).

---
Retrieved: 2026-12-10
Search: Serper web, "EPRI 3002028905 Powering Intelligence pdf" returned the 2026 edition; then "EPRI \"Powering Intelligence 2026\" pdf"; PDF read with pdftotext -layout (executive summary pp. 2-5; pp. 23-25)
