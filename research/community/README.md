# Grid and Community Impact

20 excerpts on electricity prices and cost allocation, local air quality and health, permitting of on-site generation, siting and environmental justice, opposition, and water supply. Files 016 onward; 028 and 029 were read from copies the user supplied.

[Full index](_index.md)

## Established figures

| Figure | Boundary | Status | Excerpt |
|---|---|---|---|
| Data-centre load raised PJM 2027/28 capacity revenues by $6.50bn (+65.5%); $23.10bn across three auctions | Capacity-market revenue, not retail bills; 13,018 of 17,071 MW is forecast load | Model: counterfactual auction re-clearing | [016](016-monitoring-analytics-2026-pjm-capacity-data-center.md) |
| PJM 2028/29 cleared at the $325/MW-day cap, 6,831 MW short of the reliability requirement; 317.1 MW new generation and 207.6 MW uprates cleared | RTO auction, UCAP | Auction settlement data | [017](017-pjm-2026-bra-2028-2029-shortfall.md) |
| 10% more data-centre capacity lowered residential rates ~0.4% (elasticity -0.035), 2015-2024 | State average retail rates, US | Estimate: IV regression, first-stage F 7.9 | [018](018-watten-2026-data-centers-lowered-rates-iv.md) |
| Pennsylvania model tariff: loads >50 MW pay "but-for" upgrade costs; 80% minimum demand; 5-year minimum initial term; 48-month exit notice | Guidance; each utility's tariff needs approval | Regulatory order | [019](019-pa-puc-2026-large-load-but-for-tariff.md) |
| Oregon Order 26-154: 90% minimum generation and transmission demand; contracts 10 years at 20 MW rising to 30 years at 220 MW; 1¢/kWh surcharge at 100 MW and above | PGE Schedule 96 | Regulatory order | [policy/026](../policy/026-oregon-puc-2026-power-act-large-load.md) |
| Large-load tariffs: 104 in July 2026, from 41 a year earlier; ~80% average minimum bill | Count of filings; minimum bill across the 33 of 77 filings that state one | Dataset | [020](020-sepa-nccetc-2026-delta-large-load-tariffs.md) |
| US data-centre air-pollution health costs $6.67bn and 433 deaths (2023); $20.90bn and 1,262 deaths (2028 high) | Scope 1 + 2; ~92% scope 2 (computed from the paper's table) | Model: EPA COBRA | [023](023-han-2026-data-center-health-costs-county.md) |
| Vantage VA2, Sterling: $53-99M a year, 3.4-6.5 deaths | One facility at permitted maximum emissions | Model: InMAP + COBRA, commissioned by PEC | [030](030-empower-pec-2026-vantage-va2-health-damages.md) |
| xAI/MZX 41 permanent turbines, Southaven: $30-44M a year; most-exposed tracts 73% Black | One plant at permit limits; excludes temporary turbines | Model: InMAP + COBRA, commissioned by SELC | [031](031-empower-selc-2026-mzx-tech-41-turbines-health.md) |
| xAI Southaven turbines: 27 (Apr 2026), 33 (May), 59 (Reuters, Jul), 69 (MDEQ order, Jul); 2,508 tons/yr NOx potential for 33, against 743 tons for the next-largest industrial source in the Memphis area (2020 NEI, as cited by plaintiffs) | Potential to emit at full operation | Plaintiffs' and Reuters' calculations | [022](022-naacp-xai-2026-memphis-turbines-clean-air-act.md), [029](029-reuters-2026-xai-turbines-unpermitted-analysis.md), [datacenters/027](../datacenters/027-mdeq-spacex-2026-southaven-69-turbines-agreed-order-s1.md) |
| Court ruling, 30 Oct 2026: trailer-mounted turbines above 10 MMBtu/h are stationary sources under NSPS, not mobile sources | Motion-to-dismiss stage | Court decision | [022](022-naacp-xai-2026-memphis-turbines-clean-air-act.md) |
| EPA temporary-turbine subcategory: up to 850 MMBtu/h, 24 months on one site, 25 ppm NOx, one test per 5 years | Federal NSPS, not a permit | Federal rule | [032](032-epa-2026-nsps-kkkka-temporary-turbines.md) |
| 74 gas plants proposed for data centres: 143 GW, 662 Mt CO2e/yr, 44,281 tons NOx/yr | 385.5 Mt from 43 projects with no permit application, estimated by EIP | Permit ceilings plus EIP estimates | [024](024-environmental-integrity-2026-gas-plants-for-data-centers.md) |
| Texas: 32 of those plants; 29 with figures sum to ~287 Mt CO2e/yr | Summed from EIP's appendix | Derived | [024](024-environmental-integrity-2026-gas-plants-for-data-centers.md) |
| GW Ranch, Pecos County: 5,000 MW off-grid; 33.2 Mt CO2e and 2,830 tons NOx a year allowed; 2.5 ppm NOx with SCR | Permit ceilings at 8,760 h/yr | State permit | [033](033-tceq-2026-gw-ranch-pecos-county-permit.md) |
| Northern Virginia generator NOx 218 tons (2015) to 562 tons (2023); actual 4.1-9.8% of permitted in 2023 | Backup generators only | Reported to DEQ | [028](028-vcu-2026-northern-virginia-data-centre-generator-emissions.md) |
| Coal retired 2.6 GW in 2025, least since 2010; 4.8 GW of planned retirements delayed | US fleet | Administrative data (EIA-860M) | [025](025-eia-rmi-2026-retirement-delays-data-center-load.md) |
| ~97% of data-centre on-site water from public systems; rates and agreements largely non-public | US | Agency synthesis citing one source | [026](026-crs-2026-data-centers-water-municipal-supply.md) |
| Opposition: 833 groups (Mar 2026); ≥75 projects ~$130bn (Q1 2026) and ≥45 projects ~$68bn (Q2 2026) blocked or delayed | Announced project values | Vendor-run tracker | [021](021-data-center-watch-2026-opposition-tracking.md) |

## How to read these numbers

**Prices.** [016](016-monitoring-analytics-2026-pjm-capacity-data-center.md) and [018](018-watten-2026-data-centers-lowered-rates-iv.md) point in opposite directions and do not conflict on the economics. The monitor measures one capacity market in 2025-2027 under scarcity; the EPRI study measures average retail rates nationally through 2024, when capacity was slack. Its own authors name supply constraints and load that fails to materialise as the conditions that reverse the sign. Both now hold in PJM. Two of the three EPRI authors work for an industry-funded institute, and the instrument is weak.

**Cost allocation.** State tariffs ([019](019-pa-puc-2026-large-load-but-for-tariff.md), [020](020-sepa-nccetc-2026-delta-large-load-tariffs.md), [policy/026](../policy/026-oregon-puc-2026-power-act-large-load.md)) address interconnection and stranded-asset risk at the utility. They do not reach the wholesale capacity cost in [016](016-monitoring-analytics-2026-pjm-capacity-data-center.md), which is federally regulated. Terms differ widely: Pennsylvania sets an 80% minimum and a 5-year initial term, Oregon 90% and 10 to 30 years.

**Air emissions are mostly ceilings.** Potential to emit, permit maxima and EIP's full-load estimates ([022](022-naacp-xai-2026-memphis-turbines-clean-air-act.md), [024](024-environmental-integrity-2026-gas-plants-for-data-centers.md), [029](029-reuters-2026-xai-turbines-unpermitted-analysis.md), [030](030-empower-pec-2026-vantage-va2-health-damages.md), [031](031-empower-selc-2026-mzx-tech-41-turbines-health.md), [033](033-tceq-2026-gw-ranch-pecos-county-permit.md)) assume full operation. The one measured comparison, for backup generators, puts actual emissions at 3-10% of permitted ([028](028-vcu-2026-northern-virginia-data-centre-generator-emissions.md)). Turbines serving as primary power run far closer to capacity than standby diesels, so that ratio does not transfer to them.

**Health models.** [023](023-han-2026-data-center-health-costs-county.md), [030](030-empower-pec-2026-vantage-va2-health-damages.md) and [031](031-empower-selc-2026-mzx-tech-41-turbines-health.md) all use EPA's COBRA screening model. The national study puts most damage at the power plants supplying grid electricity, away from host communities. The facility studies cover on-site generation, where damage is local. In both facility studies the monetised deaths exceed the stated PM2.5 subtotal, so the death counts appear to include ozone; the reports do not say.

**Who lives nearby.** The pattern depends on what is sited. Census tracts near operating data centres score higher on minority status in all ten states studied but have higher incomes in nine, and the income gap predates the build-out ([035](035-montoya-restrepo-2026-tract-demographics-near-data-centers.md), a preprint). Proposed dedicated gas plants sit where 40% of nearby residents are low-income, and 62 of 70 are in counties with below-average life expectancy ([024](024-environmental-integrity-2026-gas-plants-for-data-centers.md)). Around xAI's plant, the most-exposed tracts are 73% Black ([031](031-empower-selc-2026-mzx-tech-41-turbines-health.md)). Northern Virginia generator exposure tracks income, not race ([028](028-vcu-2026-northern-virginia-data-centre-generator-emissions.md)). All of these are co-location findings; none models where facilities could otherwise have gone.

**Permitting varies by route.** GW Ranch went through full federal and state permitting review with SCR and dispersion modelling ([033](033-tceq-2026-gw-ranch-pecos-county-permit.md)). Hilliard's fuel cells fell below Ohio's modelling threshold, and state law removed local authority ([034](034-hilliard-2026-amazon-fuel-cells-local-authority.md)). xAI's turbines ran under a state "mobile source" letter that the court found does not exempt them ([022](022-naacp-xai-2026-memphis-turbines-clean-air-act.md)). EPA's temporary subcategory allows 25 ppm NOx against 2.5 ppm at GW Ranch ([032](032-epa-2026-nsps-kkkka-temporary-turbines.md)).

**Coal retirements.** The delay is measured; the link to data centres is not. EIA attributes it to DOE emergency orders and operator decisions. The data-centre link comes from utility resource plans, which are self-reported ([025](025-eia-rmi-2026-retirement-delays-data-center-load.md)).

## Claims that do not hold up

- **"Cancellations quadrupled in 2025."** The claim traces to an unpublished Baird equity note with no stated method. The main opposition tracker has no denominator and is run by a vendor to AI companies ([021](021-data-center-watch-2026-opposition-tracking.md)).
- **Property-value effects in either direction.** The GMU study is a single-year hedonic cross-section in which homes nearer data centres sold for more. The Indiana study is a developer-commissioned comparison of 80 homes ([027](027-property-values-2026-null-findings-thin-evidence.md)). A within-metro ZIP comparison finds no significant difference in 9 of 10 states, with Iowa host ZIPs appreciating 32 points less ([035](035-montoya-restrepo-2026-tract-demographics-near-data-centers.md)). None of these has a credible identification strategy.

## Gaps

- No measured (as opposed to permitted) emissions for any data-centre turbine plant.
- No peer-reviewed census-tract siting study. [035](035-montoya-restrepo-2026-tract-demographics-near-data-centers.md) is a preprint and covers operating facilities only.
- Water cost-shifting cannot be verified. Rates and service agreements are largely not public, and some agreements bar disclosure ([026](026-crs-2026-data-centers-water-municipal-supply.md)).
- No independent modelling of nitrogen oxides, carbon monoxide or volatile organic compounds from the Hilliard fuel cells, and the Ohio EPA permit was not retrieved.
- The content of EPA's nonroad turbine proposal (sent to the White House in October 2026) is not public.
- Not retrieved: New York's July 2026 statewide moratorium order (Executive Order 62), the Texas data-centre audit directive, the Sierra Club's November 2026 permit-based report, and DELTa's Q3 2026 update.
- No source establishes EIP's Texas NOx subtotal; per-plant NOx is not in the report PDF.
