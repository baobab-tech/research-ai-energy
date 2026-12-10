# 403 US hyperscale data centres drew 68-99 TWh and were attributed 21-31 MtCO2 in one year, at 314 gCO2/kWh against a US average of 348

**Topic:** GHG emissions — facility-level US hyperscale emissions and the carbon intensity of the grids that supply them
**Source:** Guidi, Dominici, Squartini, Sprinkle, Gilmour, Butler, Bell, Delaney, Bargagli-Stoffi — Harvard T.H. Chan School of Public Health, University of Pisa, IMT Lucca, Aurora Energy Research, Esri, Baxtel, UCLA, 2026
**Type:** peer-reviewed (Nature Sustainability, Analysis); open preprint arXiv 2606.05420 v1
**URL:** https://doi.org/10.1038/s41893-026-01985-7
**Published:** 2026-11-16 (version of record); preprint 2026-06-03

## Finding

Facility-level attribution rather than top-down modelling. The authors identified 403 US hyperscale
data centres operating May 2024 to April 2025, assigned each to its balancing authority, and
attributed emissions using EPA eGRID2023 Revision 2 plant-level data. Across four facility-load
scenarios the facilities consumed 67.7-98.7 TWh and were attributed 21.2-31.0 MtCO2; the central
scenario gives 81.8 TWh (about 1.8% of US electricity) and 25.7 MtCO2. The electricity-weighted
total-output carbon intensity is about 314 gCO2/kWh, against an eGRID2023 US total-output average of
about 348 gCO2/kWh, so on this method the hyperscale fleet sits on grids slightly cleaner than the
national average. Roughly 54% of attributed generation is fossil (53.9% fossil, 20.9% nuclear, 25.3%
renewable).

The open arXiv v1 preprint reports a different result: about 545 gCO2/kWh, 48% above a ~370 g
national average, and 37-54 MtCO2. The published Peer Review File shows why. A reviewer found the
public code computed each balancing authority's intensity from combustion plants only, while
applying it to total data-centre demand; recomputing on the total-output basis the paper describes
gave 307 gCO2/kWh. The authors agreed the implementation was "inconsistent with the total-output
attribution method", corrected it, and removed the claim that hyperscale electricity is more carbon
intensive than the national grid. The combustion-output value (about 543 g) is retained only as a
diagnostic. The arXiv copy had not been revised as of retrieval.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Facilities | 403 | Contiguous US, operating May 2024-Apr 2025; identified from commercial data and manually reviewed against satellite and aerial imagery |
| Electricity by scenario | 67.7 / 81.8 / 93.5 / 98.7 TWh | Facility load factor u = 0.48 / 0.58 (central) / 0.663 / 0.70 applied to facility electrical capacity (IT plus cooling and electrical overhead) × 8,760 h |
| CO2 by scenario | 21.2 / 25.7 / 29.3 / 31.0 Mt | Location-based, total-output balancing-authority attribution, eGRID2023 Rev. 2 (year-2023 plant data); PPAs and RECs not allocated |
| Share of US electricity, central | ~1.8% | Abstract |
| HDC electricity-weighted carbon intensity | ~314 gCO2/kWh | Total CO2 ÷ total net generation in each balancing authority, weighted by HDC demand |
| US comparator | ~348 gCO2/kWh | eGRID2023 total-output national average |
| Combustion-output diagnostic | ~543 gCO2/kWh | Combustion plants only in the denominator; the basis of the preprint's 545 |
| Attributed fuel mix | 53.9% fossil, 20.9% nuclear, 25.3% renewable | Generation-share weighted; unchanged between preprint and published version |
| Virginia, central | 142 HDCs, 21.40 TWh, 6.95 MtCO2, 325 gCO2/kWh | SI Table S.3.2 |
| Oregon, central | 56 HDCs, 11.13 TWh, 1.33 MtCO2, 119 gCO2/kWh | SI Table S.3.2 |
| Ohio / Iowa, central | 8.84 TWh at 325 g / 7.17 TWh at 445 g | SI Table S.3.2 |
| Washington, central | 23 HDCs, 2.53 TWh, 10 gCO2/kWh | SI Table S.3.2; hydro-dominated |
| Wyoming / Utah, central | 848 / 640 gCO2/kWh | SI Table S.3.2; highest-intensity states, 1.23 and 1.27 TWh |

## Methodology

Facility capacity comes from commercial data (Baxtel), with six missing values imputed by a
gradient-boosted model on building area, climate and balancing authority (held-out R² 0.807).
Annual electricity is capacity × 8,760 h × u, so the 68-99 TWh spread is a utilisation-scenario
range, not a confidence interval. The central u = 0.58 is informed by a bottom-up power-flow model
and an independent PUE-implied check. Emissions allocate each balancing authority's demand across
its plants in proportion to annual net generation. This is attributional, location-based
accounting: an average, not a marginal emission factor, as the authors state in the review
response.

## Limitations and conflicts

Funded by NIEHS (P30ES000002, R01ES034373) and the National Institute on Aging (R01AG066793).
Two co-authors are commercially employed: one by Esri, one by Baxtel, which supplied the facility
data. The main article is paywalled; the figures above come from the published abstract, the
Supplementary Information and the Peer Review File, all open on the publisher's site. Facility
capacity is self-described or vendor-compiled and the load factor is not observed, which is the
largest uncertainty. eGRID2023 plant data lag the study period by one to two years. Covers
hyperscale only, excluding small and midsize facilities. The headline reversed between preprint
and publication on a code error, so any citation of 545 gCO2/kWh, 48% above the grid, or 37-54 Mt
rests on a calculation the authors withdrew.

## Relation to existing corpus

The location-based intensity here (314 g) can be set against the market-based factors operators
report in `research/ghg/028-google-2026-environmental-report-accounting-gap.md` and
`research/ghg/029-microsoft-2026-sustainability-report-fy25.md`, and against the 74 g market-based
Oklahoma factor Google applied to itself in `research/ghg/015-tpu-v4-energy-efficiency-numbers.md`.
It is an average, not a marginal, intensity; `research/ghg/043-shi-yan-2026-pjm-directional-carbon-intensity-ramps.md`
models the marginal emission of added load in PJM at roughly twice the regional average. The 81.8
TWh sits inside the LBNL US total of 192 TWh for 2024 in
`research/datacenters/016-lbnl-2026-us-dc-energy-2025-update.md`. Complements
`research/datacenters/012-lei-2025-us-small-midsize-dc-cbecs.md` on the non-hyperscale remainder.

---
Retrieved: 2026-12-10
Search: arXiv API id_list 2606.05420 (journal_ref Nat. Sustain. 2026, doi 10.1038/s41893-026-01985-7); Crossref DOI check; nature.com article page, Supplementary Information (MOESM1) and Peer Review File (MOESM3) PDFs extracted locally
