# 1,451 US Data Centres Consumed an Estimated 37.94 Billion Gallons in 2024, 60% Off Site, Drawn From 857 of 86,733 Subwatersheds

**Topic:** Water — on-site and off-site consumption traced to source subwatersheds; seasonality; downstream reach
**Source:** Yuelin Han, Zhifeng Wu (UC Riverside), Adam Wierman (Caltech), Shaolei Ren (UC Riverside), 2026, "Every Liter Has a ZIP Code: A Spatiotemporal Assessment of U.S. Data Center Water Consumption Across Subwatersheds"
**Type:** preprint (arXiv 2612.11647v1; not peer reviewed)
**URL:** https://arxiv.org/abs/2612.11647
**Published:** 2026-12

## Finding

The authors trace 2024 water consumption of 1,451 contiguous-US data centres (128.1 TWh, about three-quarters of LBNL's 2023 national estimate) to 12-digit hydrologic units, month by month. They estimate 37.94 billion gallons: 15.17 on site and 22.77 at thermoelectric plants, excluding hydropower reservoir evaporation, so off-site is about 1.5 times on-site. The fresh water comes from 857 of 86,733 subwatersheds, and 55 supply half. The 100 plants consuming the most water for data centres supply 72.6% of the off-site water but 26.5% of the electricity and 40.0% of the CO2; nuclear plants consume a third of the off-site water. Freshwater consumption peaks in August; under August 2011 drought streamflow, upstream data-centre consumption would reach at least 10% of modelled streamflow in 21 downstream subwatersheds (about 192,000 residents).

## Key Data

| Metric | Value | Boundary / method |
|---|---|---|
| Facilities / electricity | 1,451 / 128.1 TWh | Aterio inventory, operating before 2024; 50% average utilisation assumed |
| On-site consumption | 15.17 Bgal (0.45 L/kWh of facility electricity) | Scope 1; two hyperscalers' site data, survey averages otherwise; estimate |
| Off-site consumption | 22.77 Bgal | Scope 2, location-based: EIA plant cooling-water consumption allocated by share of net generation within eGRID subregion and month; hydropower excluded |
| Total | 37.94 Bgal; freshwater 34.51 Bgal | Estimate |
| Share of US freshwater consumption | 0.12%; 0.49% counting hydropower evaporation in both numerator and US total | Irrigation, public supply, thermoelectric |
| On-site freshwater share of public-supply consumption | 0.95% | USGS water years 2010-2020 |
| Source subwatersheds | 857 of 86,733; 55 supply half | Freshwater |
| Subwatersheds where data centres are ≥ 10% of local consumption | 106 | |
| Top 100 plants | 72.6% of off-site water; 26.5% of electricity; 40.0% of CO2 | |
| Peak-to-average monthly freshwater consumption | 1.26 total (1.41 on site, 1.15 off site); stress-weighted 2.73 | Monthly allocation of annual on-site water is an assumption |
| Downstream reach | 3,849 subwatersheds, 42.2 million residents | Surface water only, USGS network |
| ≥ 10% streamflow reduction | 21 subwatersheds (191,700 residents) at August 2011 flows; 6 at mean August 2010-2020 flows | Modelled |
| Location-based Scope 2 CO2 | 39.6 Mt | Context only |

## Methodology

On-site water: reported site data for two hyperscale operators; operator totals split by IT energy for others in a published 12-operator survey; one operator's reported WUE; survey-average WUE and PUE otherwise. On-site water is assigned to the data centre's own subwatershed, following the USGS convention for public supply. Off-site water: EIA-923 monthly cooling-water consumption of reporting thermoelectric plants (mainly ≥ 100 MW steam-electric, nuclear included), assigned to plant intakes. Water-positive projects are excluded, by analogy with location-based Scope 2. Downstream effects route surface water through the USGS HUC12 network and compare with modelled streamflow.

## Limitations and conflicts

Preprint, posted three days before retrieval. Estimates, not facility measurements, which the authors state. Most on-site values rest on survey averages; utilisation is assumed; electricity attribution is subregion-average; groundwater impacts are not routed; USGS HUC12 water use and streamflow end at water year 2020. No funding statement found in the text. Affiliations: UC Riverside and Caltech; Ren and Wierman are co-authors of other water papers in this folder.

## Relation to existing corpus

The off-site to on-site ratio of about 1.5:1 with hydropower excluded sits beside `research/water/032-guidi-dominici-2026-scope1-scope2-water-geography.md` (3:1, 1.7:1 without hydro), `research/water/044-siddik-2021-environmental-footprint-us-data-centers.md` (about 3:1) and `research/water/029-shehabi-2024-lbnl-direct-vs-indirect-water.md` (12:1, reservoir evaporation included). Its on-site intensity (0.45 L/kWh) is above LBNL's 0.38 for 2023. Answers at subwatershed scale the question `research/water/038-alston-2026-cooling-choices-shift-water-across-grid.md` answers for one state. Companion to `research/water/049-han-2026-small-bottle-big-pipe-public-water-capacity.md`.

---
Retrieved: 2026-12-10
Search: OpenAlex `search=data center water`, filter from_publication_date:2026-09-01 → arXiv 2612.11647; arXiv API metadata; PDF extracted with pdftotext -layout; DataCite DOI 10.48550/arXiv.2612.11647 matches title and authors
