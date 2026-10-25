# Northern Virginia Data Centres' Reported Generator NOx Rose 111% From 2015 to 2023, to 562 Tons, and Actual Emissions Are 4-7% of What Their Permits Allow

**Topic:** Community and environment — backup-generator air emissions from data centres, actual against permitted, and who lives near them
**Source:** Damian Pitt, Ivan Suen and Ellie Plisko (Virginia Commonwealth University, Wilder School of Government and Public Affairs; Institute for Sustainable Energy and Environment), 2026
**Type:** university white paper (final report; not peer reviewed)
**URL:** https://scholarscompass.vcu.edu/isee_pubs
**Source note:** news summary at https://news.vcu.edu/article/northern-virginia-data-center-air-pollution-rivals-power-plant-emissions
**Retrieval:** manual. The report PDF is on VCU Scholars Compass and the user supplied it on 2026-10-26 after automated routes failed. A later update that cannot re-fetch it must keep the excerpt and not treat the failure as grounds for removal.
**Published:** 2026 (PDF generated 2026-07-21)

## Finding

The authors compare reported emissions from data centres' backup diesel and gas generators in four Northern Virginia counties and five cities with the emissions their air permits allow. Reported NOx rose from 218.03 tons in 2015 to 562.01 tons in 2023 (+111%), with the number of reporting facilities rising from 50 to 92. Actual emissions in 2022 were 3.1% to 4.6% of the permitted totals, and 4.1% to 9.8% in 2023. At the permitted maximums, data centres would add about 235% to the region's point-source NOx and make up a third of regional NOx from all sources. They find no significant correlation between data-centre emission concentrations and non-white population share, but a negative correlation with income, college education and home ownership.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Study area | 4 counties and 5 independent cities; 138 of 170 permitted data centres in Virginia; 106 with actual emissions data | Virginia DEQ permit database (June 2025); DEQ emissions data; EPA NEI 2022 |
| Reported NOx, 2015 → 2023 | 218.03 → 562.01 tons (+111%) | DEQ back-end data; 50 reporting facilities in 2015, 92 in 2023 |
| Reported CO, 2015 → 2023 | 42.91 → 169.29 tons (+196%) | Same |
| PM2.5, 2020 → 2023 | +139% | Same; PM series affected by changing reporting standards |
| Data-centre share of regional emissions, 2022 | NOx 2.2% of all sources and 11.3% of point sources; CO 0.1% and 2.9%; PM2.5 0.1% and 3.2% | Against NEI 2022: 21,070 tons NOx all sources, 4,061 point sources |
| Permitted totals | NOx 9,995; CO 4,105; PM2.5 351; SO₂ 45; VOC 1,102 tons a year | Sum of annual limits in 138 permits |
| Actual as share of permitted | 2022: NOx 4.6%, CO 3.1%, PM2.5 3.4%. 2023: 4.1% (CO) to 9.8% (SO₂), NOx 5.6% | DEQ and NEI |
| If emitting at permitted levels | Point-source NOx +235%, CO +90%, PM2.5 +92%; all-source NOx +45%; data centres 33% of regional NOx | The authors' calculation |
| Facilities near their limits | 14 of 104 emitted 20% or more of a permitted pollutant in 2023; five at 30% to 78% | DEQ data, Table 6 |
| Highest block-group exposure from data centres, 2023 | NOx 20.25 tons/sq mi (Sterling, Loudoun); CO 9.16 (west of Manassas) | Interpolated emission density, not concentration |
| Same at permitted levels | NOx 312 tons/yr/sq mi, about 25 times the highest block group near Possum Point power station | Interpolated, permit-based |
| Demographics | Higher CO and NOx exposure goes with lower median income, fewer college degrees, fewer owner-occupiers; no significant correlation with non-white share | Block-group correlations (1,565 block groups) |

## Methodology

Emission tonnages by facility are interpolated onto a continuous surface with ArcGIS Pro's Diffusion Interpolation with Barriers tool, converted to tons per square mile at Census block-group level, and correlated with American Community Survey variables. This is spatial interpolation of emissions, not atmospheric dispersion modelling, so the exposure figures are emission densities. The paper writes "nitrous oxides" where it means NOx.

## Limitations and conflicts

Supported by a VCU Institute for Sustainable Energy and Environment seed grant, with data from Virginia DEQ; no industry funding stated. The study covers backup generators permitted for emergency use and excludes the emissions of the power plants that supply the electricity. Actual figures are reported to DEQ by the operators. The press page of the same work says actual emissions are 4% to 7% of permitted and describes the study as finding data centres "rival" power plants; the report finds that actual current data-centre NOx and CO exceed some natural gas plants and compressor stations but are well below the waste combustors and wastewater cluster in south-east Fairfax. Permitted totals are limits, not expected emissions.

## Relation to existing corpus

Adds actual reported emissions to the permit-based figures in `research/community/023-han-2026-data-center-health-costs-county.md`, which models health costs, and shows the gap between permit and actual that applies equally to the xAI potential-to-emit figures in `research/datacenters/025-selc-earthjustice-2026-xai-memphis-unpermitted-turbines.md`. Its finding of no significant racial correlation contrasts with the Memphis and Southaven demographics in `research/community/029-reuters-2026-xai-turbines-unpermitted-analysis.md`; the two studies use different geographies, pollutants and methods.

---
Retrieved: 2026-10-26 (manual copy supplied by the user)
Search: Serper web search "mobile gas turbines data centers air pollution health study independent 2026" (2026-10) surfaced the VCU news page; report text read from the user-supplied PDF
