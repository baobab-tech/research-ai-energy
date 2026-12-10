# Permitted on-site power at Vantage's Sterling, Virginia data centre is modelled at $53-99 million a year in health damages and 3.4-6.5 premature deaths, at maximum permitted emissions

**Topic:** Local air quality and health: on-site gas turbines and diesel generators at a Northern Virginia data centre, and who is exposed
**Source:** Michael Cork and Francesca Dominici, EmPower Analytics Group LLC, prepared for the Piedmont Environmental Council, 2026
**Type:** commissioned modelling report (non-peer-reviewed)
**URL:** https://www.pecva.org/wp-content/uploads/Health-Impacts-Vantage-Data-Center-Report-2.pdf
**Source note:** PEC press release, 4 March 2026: https://www.pecva.org/resources/press/press-release-new-study-finds-on-site-power-at-virginia-data-center-could-result-in-53-million-99-million-in-annual-health-damages/
**Published:** 2026-02 (report dated 27 February 2026)

## Finding

Virginia DEQ air permit Registration No. 74242 authorises the Vantage data centre at 22318 Glenn Drive, Sterling (VA2) to run eight natural-gas simple-cycle turbines and 51 diesel generator sets. Taking the permit's facility-wide annual limits as the emission input, EmPower estimates $53-99 million a year in health damages, driven by 3.4 to 6.5 premature deaths a year, using EPA's COBRA screening model. Ozone from NOx accounts for about $12 million of that and PM2.5 for $41-87 million. The largest tract-level increases in annual PM2.5 (0.137 µg/m³ in Sterling) fall in tracts that are 39.8% Hispanic against 10% statewide, with higher social vulnerability scores but median household incomes above the state average. The estimate is a ceiling: it assumes the plant emits its full permitted annual tonnage.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Permitted sources | 8 simple-cycle gas turbines; 51 diesel generator sets (49 emergency, 2 black-start) | VA DEQ permit Registration No. 74242 |
| Emission input | 56.51 tpy PM2.5; 95.00 tpy NOx; 19.21 tpy SO2; 42.87 tpy VOC | Facility-wide annual permit limits; NH3 not modelled (no permit limit) |
| Annual health damages | $53-99 million | COBRA, 2023 dollars; low/high reflect two mortality concentration-response functions |
| Of which PM2.5 / ozone | $41-87 million / ~$12 million | COBRA |
| Premature deaths | 3.4-6.5 a year | COBRA; the report does not state whether the count includes ozone mortality |
| Cumulative damages | $265-495 million over 5 years; $1.59-2.97 billion over 30 years | Undiscounted, constant annual damages |
| Peak tract-level PM2.5 increase | Sterling 0.137 µg/m³; Dulles Town Center 0.117; Oak Grove 0.115; Dranesville 0.108 | InMAP reduced-complexity model, annual average |
| County with largest increase | Loudoun, 0.034 µg/m³ county average | |
| Share of population exposure | Fairfax 37.7%, Loudoun 16.7%; Virginia 67.5%, Maryland 23.2%, DC 8.7% | Population-weighted exposure burden |
| Population in tracts above thresholds | 2.50 million >0.01 µg/m³; 247,100 >0.05; 54,700 >0.1 | |
| Tracts >0.1 µg/m³ vs Virginia | Hispanic 39.8% vs 10%; Asian 15.7% vs 6.9%; Black 7% vs 18.9%; poverty 6.5% vs 10.2%; median household income $136,000 vs $100,600; SVI 47.8 | Table 4, ACS and CDC/ATSDR SVI |

## Methodology

Emissions are the permit's annual caps for all units combined, not measured or reported actual emissions; the report says the analysis "does not attempt to predict typical operating conditions." Dispersion and secondary PM2.5 formation are modelled with InMAP using stack parameters from the DEQ-approved turbine stack test, which gives the tract-level maps and the demographic overlay. Health damages come from a separate COBRA run that places the same tonnage in Loudoun County and applies COBRA's own county source-receptor matrix and concentration-response functions (Di et al. and Wu et al. Medicare cohort estimates for mortality). The dollar figures therefore do not flow from the InMAP exposure surface. Environmental-justice context uses Virginia's 2020 Environmental Justice Act block-group designations, mapped against tract-level exposure.

## Limitations and conflicts

Commissioned by the Piedmont Environmental Council, a conservation group campaigning on Northern Virginia data-centre siting; the authors describe themselves as independent of the project proponent and the permitting agency. Cork is EmPower's principal and lists a Harvard T.H. Chan School affiliation; Dominici is a Harvard biostatistics professor and the firm's senior scientific advisor. Not peer-reviewed.

The permit-maximum input is the main source of upward bias: diesel generators at data centres normally run far below permitted hours (in /Users/olivier/DEV/research-ai-energy/research/community/028-vcu-2026-northern-virginia-data-centre-generator-emissions.md actual reported generator emissions were 4.1-9.8% of permitted in 2023 and 3.1-4.6% in 2022). Ammonia slip from the turbines' SCR systems is excluded, which biases secondary PM2.5 down. The monetised mortality range ($49-95 million) exceeds the stated PM2.5 subtotal ($41-87 million), which implies the death counts include ozone mortality; the report does not say so. The demographic finding is mixed: the most-exposed tracts are more Hispanic and more socially vulnerable than the state but richer, and the report notes statewide comparisons understate Northern Virginia's relative position.

## Relation to existing corpus

A single-facility, permit-based counterpart to the national county-level estimate in /Users/olivier/DEV/research-ai-energy/research/community/023-han-2026-data-center-health-costs-county.md, which uses the same COBRA tool and assumes generators emit 10% of permitted levels. Same authors and method as /Users/olivier/DEV/research-ai-energy/research/community/031-empower-selc-2026-mzx-tech-41-turbines-health.md. Exposure demographics here (more Hispanic and Asian, higher income) match the tract-level pattern in /Users/olivier/DEV/research-ai-energy/research/community/035-montoya-restrepo-2026-tract-demographics-near-data-centers.md for Virginia.

---
Retrieved: 2026-12-10
Search: Serper "Piedmont Environmental Council EmPower Analytics COBRA Vantage VA2 Sterling health" -> pecva.org report PDF
