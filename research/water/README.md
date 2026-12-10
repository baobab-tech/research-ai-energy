# Water

Water withdrawn and consumed by AI and data centres, on site and at power plants: per-query figures, national totals, basin and utility stress, and corporate and regulatory disclosure. 34 excerpts. Excerpts 042, 043 and 046 were read from copies the user supplied.

[Full index](_index.md)

## Established figures

| Figure | Boundary | Status | Excerpt |
|---|---|---|---|
| 0.26 mL per median Gemini text prompt | On-site consumption only (measured IT energy × fleet WUE 1.15 L/kWh, "ISO WUE Category 2"); May 2025 | Measurement of energy, water derived | [017](017-google-2025-gemini-water-measurements.md) |
| 0.725 mL for the same prompt | On site plus generation water | Estimate | [027](027-sharma-2026-water-cost-of-intelligence-boundary.md) |
| 0.002 mL median, 0.97 mL mean per ChatGPT or Codex query, direct | On-site consumption; July 2026; 76% of WUE inputs are regional averages | First-party estimate from metered energy | [053](053-openai-2026-chatgpt-query-direct-indirect-water.md) |
| 0.91 mL median, 11 mL mean, indirect; 0.55 and 5.7 mL with hydropower at zero | US power plants only | First-party estimate | [053](053-openai-2026-chatgpt-query-direct-indirect-water.md) |
| About 0.32 mL per "average" ChatGPT query | Not stated | Unsupported executive statement | [047](047-altman-2025-chatgpt-query-water-claim.md) |
| 2.200 mL scope 1; 14.704 mL scope 2; 16.904 mL total per request | US average; Ireland 7.107 to Washington 47.506 | Model | [001](001-li-2023-making-ai-less-thirsty.md) |
| GPT-3 training: 5.439 million L, of which 0.708 million on site | Consumption; scope 1+2 | Estimate | [001](001-li-2023-making-ai-less-thirsty.md) |
| Global AI 2027: 4.2 to 6.6 billion m³ withdrawn, 0.38 to 0.60 billion m³ consumed | About 97% of withdrawal is off-site generation; US-average factors applied globally | Projection | [018](018-li-2025-cacm-ai-water-projections.md) |
| US data centres 2023: 66 billion L on site, about 800 billion L off site | Consumption; reservoir evaporation counted | Estimate | [029](029-shehabi-2024-lbnl-direct-vs-indirect-water.md) |
| 1,451 US data centres 2024: 15.17 billion gal on site, 22.77 off site | Consumption; hydropower excluded; 128.1 TWh | Estimate | [051](051-han-2026-every-liter-zip-code-subwatershed.md) |
| Same facilities: 0.12% of US freshwater consumption (0.49% counting hydropower); on-site 0.95% of public-supply consumption | Freshwater | Estimate | [051](051-han-2026-every-liter-zip-code-subwatershed.md) |
| Electricity-related water is 75% of operational consumption across 472 hyperscale facilities | Consumption | Estimate | [032](032-guidi-dominici-2026-scope1-scope2-water-geography.md) |
| English data centres 2024: 1,066,000 m³ metered across 208 connections; 1,879,000 m³ scaled to England, 0.2% of non-household potable use | Mains water only | Measurement (sample); estimate (England) | [048](048-wrc-mosl-2026-english-data-centre-metered-water.md) |
| Microsoft FY25: 13,266 ML withdrawn, 8,170 ML consumed, 14.2 million m³ replenished | Company-wide; replenishment delivered at 7 of 29 data-centre locations | Corporate self-report | [030](030-microsoft-2026-fy25-site-level-water.md) |
| Google 2025: 10,869 million gal consumed (+34%); replenishment 78% of freshwater, 71% of total consumption | Company-wide | Corporate self-report | [031](031-google-2026-fy2025-water-disclosure.md) |
| Meta 2025: data centres withdrew 1,145 and consumed 753 million gal; 26,101 million gal "embedded" in purchased electricity | On site; embedded figure has no stated method | Corporate self-report | [050](050-meta-2026-fy2025-water-and-embedded-electricity-water.md) |
| 697 to 1,451 MGD of new US peak public-water capacity, 2024-2030 | On site only; average peaking factor 4.5 | Projection | [049](049-han-2026-small-bottle-big-pipe-public-water-capacity.md) |
| Ceres: 3.4 trillion gal **withdrawn** for data-centre electricity in seven states, 2024 | Withdrawal; about 78% hydropower pass-through | Estimate | [028](028-ceres-2026-water-behind-the-watts.md) |

## How to read the numbers

**Withdrawal against consumption.** Withdrawal may return to the basin; consumption does not. Within one source the ratio runs from about 1.3x (Google and Meta on-site reporting) to about 63x (one scope 2 case) ([052](052-davis-2026-data-centre-water-estimates-methodological-divergence.md)). The Ceres trillions are withdrawal and mostly hydropower pass-through; the LBNL and Han billions are consumption.

**WUE has no single numerator.** Google's counts consumption. The IEA classes Microsoft, AWS and Meta as withdrawal-based, and gives AWS's conversion of an industry consumption WUE of 0.56 L/kWh to a withdrawal value of 0.84 ([039](039-iea-2026-powering-ai-wue-measures-water-stress.md)). Meta's 2026 report defines WUE as consumption per kWh while printing the same 2021-2024 values its 2025 index defined as withdrawal ([050](050-meta-2026-fy2025-water-and-embedded-electricity-water.md)).

**Per-query figures, like for like.** Google's 0.26 mL is scope 1 at the median; Li's 2.200 mL is scope 1 from a model, a factor of about 8.5. The 40x to 100x gap quoted elsewhere sets a scope 1 figure against a scope 1+2 total. OpenAI's direct median of 0.002 mL comes from a query the authors suspect ran at a site without evaporative cooling; its mean is 0.97 mL. OpenAI's indirect figures are US only while its direct figures cover all sampled sites. The "10 to 25 mL per query" figure appears in no version of Li et al. Altman's 0.32 mL states no boundary and cannot be placed against any of these.

**The off-site multiplier is unsettled.** Off-site (scope 2) water against on-site:

| Source | Ratio | Basis |
|---|---|---|
| [LBNL 2024](029-shehabi-2024-lbnl-direct-vs-indirect-water.md) | About 12:1 | 2023; reservoir evaporation counted |
| [Guidi & Dominici 2026](032-guidi-dominici-2026-scope1-scope2-water-geography.md) | 3:1; 1.7:1 without hydropower | 472 hyperscale facilities |
| [Siddik et al. 2021](044-siddik-2021-environmental-footprint-us-data-centers.md) | About 3:1 | 2018; reservoir evaporation assigned by dam primary purpose |
| [Han et al. 2026](051-han-2026-every-liter-zip-code-subwatershed.md) | About 1.5:1 | 2024, 1,451 facilities; hydropower excluded |
| [UT Austin BEG 2025](045-beg-2025-texas-data-centre-water-white-paper.md) | About 1.5:1 | Texas scenarios; indirect 60% to 61% |
| [CRS / IEA 2026](034-crs-2026-data-centers-water-faq.md) | 1.5:1 | 40% direct, 60% indirect |
| [IEA 2026](039-iea-2026-powering-ai-wue-measures-water-stress.md) | About 2.7:1 | Two-thirds electricity and primary energy, one-quarter direct, remainder chip manufacturing |
| [Meta 2026](050-meta-2026-fy2025-water-and-embedded-electricity-water.md) | About 33:1 | Company embedded water against company on-site consumption; method not stated |

Across six sources that report both, scope 2 runs 2 to 12 times scope 1 ([052](052-davis-2026-data-centre-water-estimates-methodological-divergence.md)). The spread turns largely on hydropower: of 31 studies rated by Masanet, 85% of those with indirect estimates do not state their hydropower accounting ([037](037-masanet-2026-estimating-data-center-water-use-best-practices.md)). OpenAI reports both treatments and puts the true value between them ([053](053-openai-2026-chatgpt-query-direct-indirect-water.md)). Every independent estimate puts off-site water at or above on-site by volume. Weighted by scarcity, on-site water is over 40% of the 2018 national footprint though a quarter of the volume ([044](044-siddik-2021-environmental-footprint-us-data-centers.md)).

**Totals diverge by construction.** Combining the highest and lowest published inputs for one US 2030 scenario gives a 24-fold span ([037](037-masanet-2026-estimating-data-center-water-use-best-practices.md)). Published annual values span about six orders of magnitude and intensities 0.12 to 7.1 L/kWh; 1 of 28 self-reported estimates states it was metered ([052](052-davis-2026-data-centre-water-estimates-methodological-divergence.md)).

**National share is small; local load is not.** The 1,451 facilities consume 0.12% of US freshwater, drawn from 857 of 86,733 subwatersheds, with 55 supplying half; consumption peaks in August, and under August 2011 drought flows it would reach 10% of streamflow in 21 downstream subwatersheds ([051](051-han-2026-every-liter-zip-code-subwatershed.md)). Peak days set the constraint: one Meta campus's modelled peak demand is 134% of its host utility's capacity, and burden across ten sites spans 0.002 to 1.34 ([033](033-akinade-2026-water-consumption-impact-utility-burden.md)); consumptive ratios are about 0.77 against 12% for public supply ([049](049-han-2026-small-bottle-big-pipe-public-water-capacity.md)). In England two-thirds of metered sites use under 1,000 m³ a year and six take 65% of the total ([048](048-wrc-mosl-2026-english-data-centre-metered-water.md)). Thames Water's statement that a large site "might use" 4 to 19 million litres a day gives no method; the largest English metered site averages about 0.75 million litres a day (excerpt author's arithmetic, in 048).

**Exposure is not consumption.** 25% of 9,347 mapped facilities sit where demand exceeded supply at least one month a year, 33% at +3 °C ([036](036-rosa-2026-global-data-centres-water-gap-exposure.md)). The IEA puts 34% of AI-dedicated capacity in high or extremely high baseline stress; its summary says nearly 40% ([039](039-iea-2026-powering-ai-wue-measures-water-stress.md)). Water-minimising load balancing still leaves the worst site at 1.62x the fleet average and is worst for carbon at 2.18x ([019](019-li-2023-environmental-equity-regional-water.md)).

**Cooling moves water; it does not remove it.** In a Michigan grid model an air-cooled chiller cut a 200 MW site's total water 44% and direct water 97%, raised generator water 32%, and left 96.6% of the footprint off site; a 4,625 MW build-out puts 53.41 million m³ a year at generators ([038](038-alston-2026-cooling-choices-shift-water-across-grid.md)). Midsize US data centres raised WUE from 0.52-0.86 to 0.56-0.96 L/kWh while PUE fell, by adopting water-cooled chillers; both figures are modelled ([022](022-lei-2025-us-midsize-data-centers-wue.md)). In a modelled 100 MW facility, sealed closed-loop cooling trades water for a median 33% cooling-carbon penalty against an evaporative baseline set at about 1.8 L/kWh, while direct-to-chip and immersion improve both ([054](054-kordani-2026-cooling-water-carbon-circularity-model.md)). At power plants dry cooling cuts water by more than 90% for a 1 to 1.5% output penalty ([035](035-gaster-itif-2026-cooling-technology-water-energy-tradeoff.md)); ITIF, which argues indirect water is overstated, is funded by Alphabet, Amazon, Meta, Microsoft and others.

**Pledges are global sums.** Microsoft's replenishment exceeds withdrawal company-wide but is delivered at 7 of 29 locations, concentrated where withdrawal is small ([030](030-microsoft-2026-fy25-site-level-water.md)). Google's replenishment denominator excludes reclaimed water ([031](031-google-2026-fy2025-water-disclosure.md)). Meta labels 22,605 million gal of its embedded electricity water "avoided" because it is not attributed to contracted renewables, a market-based treatment with no stated method ([050](050-meta-2026-fy2025-water-and-embedded-electricity-water.md)).

**Regulators see little.** Texas surveyed 329 data centres for 2025 and about 30% responded; 233 of 334 identified for 2020-2025 never returned a survey ([041](041-twdb-2026-texas-data-centre-water-survey-compliance.md)). The Delaware River Basin Commission counts about 65 operating data centres and has an application from none, because all buy public supply ([040](040-drbc-2026-delaware-basin-data-centre-tracking.md)). CRS states no federal agency has systematically assessed data-centre water use and gives no percentage for its share of US consumption ([034](034-crs-2026-data-centers-water-faq.md)). Fewer than one-third of operators track WUE ([046](046-privette-2026-data-centers-water-footprint-transparency.md)). Central Asia has no mandatory reporting ([043](043-unece-2026-sustainable-data-centres-central-asia.md)). The EU dashboard for 2025 shows 773 facilities reporting 8,752,919 m³ of water input and a weighted WUE of 0.51 ([policy 030](../policy/030-ec-2026-eed-dashboard-2025-reporting-period.md)); California's new statutes are in [policy 027](../policy/027-ncsl-california-2026-state-data-centre-water-laws.md).

**Siting conflict.** Google's Cerrillos facility was permitted for 169 L/s in a drought-stricken Santiago district; a non-binding referendum returned 38% approve and 49% reject ([002](002-lehuede-2024-elemental-ethics.md)).

## Gaps

- No independent verification of any per-query water figure. Google's 0.26 mL and OpenAI's 0.002 mL and 0.91 mL are first-party estimates; OpenAI's external reviewer saw no data.
- No independent assessment of water-positive delivery at watershed level. Microsoft, Google and Meta report global sums; Meta's 2024 restoration volume was revised after publication.
- No published method for Meta's embedded electricity water or its "avoided" figure.
- No measured water consumption at a liquid- or immersion-cooled site. Meta states its AI design uses no operational cooling water but publishes no site figure; the review in 042 finds the direct-liquid-cooling evidence rests on simulation and vendor data. A Monte Carlo model of a hypothetical 100 MW facility assumes 0 to 0.20 L/kWh for these designs and finds embodied fabrication water about 55% of their total ([054](054-kordani-2026-cooling-water-carbon-circularity-model.md)); it is not a measurement.
- No facility-level consumption for most US data centres. England has anonymised metered mains data (048) and Meta reports by campus (050); Texas's survey reached about 30% of facilities, and the Delaware basin regulator sees none.
- No published primary for Thames Water's 30 and 270 million litres a day data-centre demand scenarios quoted by Global Action Plan.
