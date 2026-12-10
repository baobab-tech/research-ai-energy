# Census tracts within 5 km of data centres in ten states score higher on racial and ethnic minority status in all ten, but have higher incomes in nine; the income gap predates the build-out

**Topic:** Siting and environmental justice: who lives near US data centres, by census tract, against race, ethnicity and income
**Source:** Lina Montoya Restrepo (Lehman College), Alex de Sherbinin, Kytt MacManus, Juan Martinez, Greg Yetman (Columbia University), 2026
**Type:** preprint (Research Square, not peer-reviewed; under revision at npj Environmental Social Sciences)
**URL:** https://www.researchsquare.com/article/rs-10695173/v1
**Source note:** DOI https://doi.org/10.21203/rs.3.rs-10695173/v1 (Crossref title and five authors match); PDF: https://www.researchsquare.com/article/rs-10695173/v1.pdf
**Published:** 2026-09 (version 1 posted 29 September 2026)

## Finding

Using 1,071 operating facilities from the DOE-funded IM3 Open Source Data Center Atlas in the ten states with the most data centres (Arizona, California, Illinois, Iowa, New Jersey, Ohio, Oregon, Texas, Virginia, Washington), the authors compare 2020 census tracts intersecting a 5 km buffer around each facility with the rest of the state. The overall Social Vulnerability Index shows no consistent direction: lower near data centres in seven states, higher in three (Iowa, New Jersey, Ohio). The racial and ethnic minority theme of the SVI is higher near data centres in all ten states, significantly so in eight (not Arizona or Texas). Median household income is higher near data centres in nine states, from +$3,993 in Ohio to +$45,625 in Virginia, with New Jersey the exception at -$8,070. In Virginia and New Jersey these income gaps already existed in 2000. The authors attribute the pattern largely to urban and suburban siting (88% of facilities). Home-value growth in host ZIP codes from 2010 to 2025 did not differ significantly from comparison ZIP codes in the same metro area in nine states; Iowa host ZIP codes grew 32.1 points less.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Facilities | 1,071 operating, ten states (~73% of Atlas facilities); Virginia 319 | IM3 Open Source Data Center Atlas |
| Proximity zone | Tracts intersecting a 5 km buffer; 1 km grid-cell check; sensitivity at 1, 2, 10 km | 2020 census tracts; Mann-Whitney U tests |
| Aggregate SVI, inside minus outside | Lower in 7 states; higher in IA, NJ, OH; range -0.129 (VA) to +0.131 (NJ) | State-ranked percentiles, CDC/ATSDR SVI 2020 |
| SVI Theme 3 (racial and ethnic minority status) | Higher inside in all 10; +0.002 (AZ) to +0.235 (IA); significant in 8 | |
| White share | Lower inside in all 10 states | ACS 2016-2020 |
| Asian share | Higher inside in all 10; +2.2 points (OR) to +10.8 (VA) | |
| Black share | Higher inside in 8; largest OH +8.1, NJ +5.6; lower in VA (-10.0) and IL (-1.1) | |
| Hispanic share | Higher inside in 6 (NJ +12.1); lower in AZ, CA, TX, WA; significant only CA -5.2, TX -4.7 | |
| Median household income | Higher inside in 9; +$3,993 (OH) to +$45,625 (VA); NJ -$8,070 | Average of tract medians; significant except OH |
| Pre-existing gap | VA +$40,629 in 2000 (2020 dollars), +$45,666 in 2020; NJ -$12,993 in 2000, -$8,070 in 2020 | Tracts at 2000, 2010, 2015, 2020 |
| Siting context | 64.1% urban, 24.2% suburban | |
| Residential minus industrial rate gap | Larger at data-centre-serving utilities in 9 of 10 states; NJ 12.3 vs 5.6 ¢/kWh, CA 11.2 vs 4.3, IL 10.0 vs 4.1 | EIA utility data, 2024; county-level utility assignment |
| Home values 2010-2025 | No significant difference vs same-metro ZIP codes in 9 states; IA hosts -32.1 points (P=0.003, 11 ZIPs) | Zillow Home Value Index |

## Methodology

A cross-sectional proximity comparison, not a siting model. Tracts touching a 5 km buffer are "inside" even if most of the tract lies outside; the gridded 1 km analysis from the 2020 US Census Grids reproduced the direction of the race results. Comparisons are within each state, so the reference population differs by state. The rate analysis assigns each tract its county's dominant utility and compares residential-industrial rate gaps; it does not identify data centres' effect on rates. Housing compares host ZIP codes with ZIP codes at least 5 km from any facility in the same metro area, with Bonferroni correction across ten tests.

## Limitations and conflicts

Funded by Columbia University's Research Stabilization Fund; no competing interests declared. Not peer-reviewed; the code is to be released on acceptance. The study tests co-location, not causation: it does not model where data centres could have gone, and the authors call the environmental results "largely inferential." A 5 km buffer around urban facilities captures large and mixed populations, which dilutes neighbourhood-scale contrasts; exposure is not modelled. Operating facilities only, so the current wave of rural, gas-powered campuses is underweighted. The rate-gap comparison is descriptive and the authors do not attribute it to data centres.

## Relation to existing corpus

The first tract-level siting study against race and income in the corpus. Its income finding differs from the gas-plant buffer analysis in /Users/olivier/DEV/research-ai-energy/research/community/024-environmental-integrity-2026-gas-plants-for-data-centers.md (40% low-income within 3 miles of proposed plants), which covers dedicated generation, not the data centres. The Virginia pattern matches the most-exposed tracts around one facility in /Users/olivier/DEV/research-ai-energy/research/community/030-empower-pec-2026-vantage-va2-health-damages.md (more Asian and Hispanic, higher income). The housing result bears on /Users/olivier/DEV/research-ai-energy/research/community/027-property-values-2026-null-findings-thin-evidence.md and is the only within-metro comparison held.

---
Retrieved: 2026-12-10
Search: Serper scholar "data centers siting census tract demographics race income environmental justice 2026" -> Research Square rs-10695173; OpenAlex search "data center siting census tract race income environmental justice" from 2025-01-01 (no peer-reviewed tract-level study found)
