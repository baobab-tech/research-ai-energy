# A Satellite Study Finds the Southaven Gas Plant Emitting NOx at 870 kg/h, About 19 Times the Rate Its Permit Implies

**Topic:** Data-centre infrastructure — measured emissions from on-site gas power for an AI campus
**Source:** Kevin D. Gauld, Daniel J. Varon (MIT, Department of Aeronautics and Astronautics; Institute for Data, Systems, and Society), Nicholas Balasus and Daniel H. Cusworth (Carbon Mapper), 2026
**Type:** preprint (arXiv 2608.22153, v6 2026-12-09; not peer reviewed)
**URL:** https://arxiv.org/abs/2608.22153
**PDF:** https://arxiv.org/pdf/2608.22153
**Published:** 2026-08 (v1 2026-08-23; v6 2026-12-09)

## Finding

Using NASA's geostationary TEMPO instrument, the authors detect nitrogen dioxide from the power plant serving SpaceXAI's Colossus 2 data centre in Southaven, Mississippi, and estimate its NOx emission rate from August 2025 to August 2026. NOx was first detected in December 2025 at 530 ± 220 kg/h and averaged 870 ± 165 kg/h after February 2026, peaking near 1,250 kg/h in August. That is about 19 ± 4 times the roughly 47 kg/h implied by the March 2026 permit for 41 turbines under best available control technology. The 95% confidence interval on the ratio is 11 to 26. Over the same period the nearby TVA Southaven combined-cycle plant averaged 21 ± 3 kg/h on its own continuous monitors. The paper describes Colossus 2 as the largest operational US data centre, with roughly 770,000 GPUs and nearly 1 GW of computing power demand as of July 2026, citing Epoch AI. It is the first measurement of this plant's emissions; earlier figures in the corpus are permit-based potential to emit.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| First detection | 530 ± 220 kg NOx/h, December 2025 | Two-week averages from TEMPO NO₂ columns |
| Average after February 2026 | 870 ± 165 kg NOx/h | Calibrated against continuous emission monitors (CEMS) at US power plants |
| Peak | ~1,250 ± 235 kg/h, August 2026 | Stated in the text |
| Permit-implied rate | About 47 kg/h | March 2026 permit, 41 permanent turbines, best available control technology |
| Ratio | 19 ± 4 (95% CI 11 to 26) | Measured average over permit-implied |
| Comparator: TVA Southaven plant | 21 ± 3 kg/h monthly average, peak 25 kg/h | CEMS data, same period |
| Calibration slope | 1.78 ± 0.14 (range 1.44 to 1.89 by site) | The satellite retrieval underestimates CEMS NOx; the authors correct for it |
| Inferred intensity, turbines without SCR | 0.93 ± 0.18 g NOx/kWh | Using the turbine deployment history |
| Fleet by August 2026 | 69 trailer-mounted turbines, 14 with selective catalytic reduction (SCR) | Mississippi Agreed Order 7739-26 and MDEQ permit 0680-00119 |
| Installed capacity | 1,770.72 MW; 1,540 MW without SCR | Same records, as cited by the authors |
| Annualised, excerpt author's arithmetic | 870 kg/h × 8,760 h ≈ 7,600 t/yr | Only if sustained; the paper states no NO₂-equivalent mass basis |

## Methodology

The cross-sectional flux method applied to TEMPO NO₂ columns at 2 × 4.5 km² resolution, with the source rate calibrated to CEMS NOx at seven US power plants through a regression. The authors state that emissions at the permit-implied rate would be undetectable by this analysis. Turbine counts and controls come from the Mississippi order and permit.

## Limitations and conflicts

Preprint; the v6 PDF carries no funding or acknowledgements section. Carbon Mapper is a non-profit that publishes emissions observations; the MIT authors are academic. A single site and a single instrument, with a calibration factor of 1.78 applied to correct a systematic low bias, and uncertainty reported at 1σ. Satellite-derived rates are two-week means and cannot resolve which turbines ran. The comparison with the permit uses the permanent 41-turbine permit, while most of the fleet during the study was temporary units operated as "mobile sources" outside that permit (see `research/datacenters/027-mdeq-spacex-2026-southaven-69-turbines-agreed-order-s1.md`), so the 19x ratio compares an operating fleet with a different, planned one.

## Relation to existing corpus

Adds measurement to `research/datacenters/025-selc-earthjustice-2026-xai-memphis-unpermitted-turbines.md` and `research/community/022-naacp-xai-2026-memphis-turbines-clean-air-act.md`, which hold potential-to-emit figures from litigants. Potential to emit and measured emissions are different quantities and are not summed or compared in the corpus tables. Satellite attribution is the only independent measurement found of an AI campus's on-site gas emissions.

---
Retrieved: 2026-12-10
Search: arXiv abs page submission history (v1 to v6) and PDF v6 extracted with pdftotext; arXiv API id_list=2608.22153 for title and authors
