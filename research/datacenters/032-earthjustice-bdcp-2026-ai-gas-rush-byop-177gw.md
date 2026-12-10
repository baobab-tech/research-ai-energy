# Advocacy groups count 177 GW of gas contracted to specific US data-centre projects, 52% of disclosed capacity in engines and simple-cycle turbines, and estimate 400 Mt CO2e a year if it runs at 60%

**Topic:** Data-centre infrastructure — "bring your own power" gas generation: scale, technology mix, configuration, modelled emissions
**Source:** Bangsund, J. and Casomar, C. (Better Data Center Project); DeRoche, M. and Rabinovitz, C. (Earthjustice), *The AI Gas Rush: Risks and Implications of "Bring Your Own Power"*, October 2026
**Type:** NGO report with project dataset (advocacy organisations; estimates, not measurements)
**URL:** https://www.earthjustice.org/byop
**Source note:** full report PDF https://betterdatacenterproject.com/wp-content/uploads/2026/10/The-AI-Gas-Rush-Risks-of-BYOP_Full-Report.pdf (105 pages) and executive summary https://earthjustice.org/wp-content/uploads/2026/10/the-ai-gas-rush-risks-of-byop_exec-summary.pdf, both extracted with pdftotext
**Published:** 2026-10

## Finding

The report counts 177 GW of gas generation explicitly contracted to power specific US data-centre projects starting operation in 2024 or later, with announcements through August 2026. About 121 GW is configured behind the meter, at least initially, 27 GW delivers through the grid, and 29 GW is behind the meter plus grid or unclear. Where technology is disclosed (about 75% of projects), the mix is 27% reciprocating engines, 25% simple-cycle turbines, 42% combined cycle and 6% fuel cells, so more than half is technology normally run as grid peakers, here proposed to run almost continuously. Comparing gas with the renewable projects and PPAs that data-centre developers disclose, the authors estimate gas will supply about 80% of the energy from these projects coming online in the next five years.

At an assumed 60% capacity factor, the 129 gas plants identified would emit about 400 million tCO2e a year, 23% of 2025 US power-sector emissions, and cause 330 to 580 premature deaths and $5 to 10 billion of monetised health damages a year. These are scenario estimates on a pipeline, not emissions from operating plants.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Gas contracted to specific data-centre projects | 177 GW | US projects starting 2024 or later; announcements through August 2026; includes front-of-meter plants with a named data-centre contract |
| Configuration | ~121 GW behind the meter; 27 GW front of meter; 29 GW BTM + grid or unclear | Authors' classification, "approximate and likely to change" |
| Technology mix, disclosed capacity | 27% RICE, 25% simple-cycle, 42% combined cycle, 6% fuel cells | ~75% of projects disclose technology |
| Gas share of BYOP energy, next five years | about 80% | Gas against all disclosed renewable projects and PPAs, which the authors call a generous count of clean supply |
| Plants | 129 | Gas BYOP plants identified |
| Projects of 4.5 GW or more | 9 (as of August 2026) | If all built, nine of the ten largest US power plants |
| Emissions if built | ~400 Mt CO2e/yr; +23% on 2025 US power-sector emissions | 60% capacity factor assumed for CCGT, SCGT and RICE |
| Health impact if built | 330 to 580 premature deaths/yr; $5-10 billion/yr | EPA COBRA, 2023 dollars |
| Operating BTM plant, Vantage VA2 (Ashburn, VA) | 132 MW SCGT; capacity factor est. 68-73% (2025); 69% of permitted PM2.5, 47% of permitted NOx | Authors' estimate from Virginia DEQ Stationary Source Assessment tables (2026), not retrieved here |
| Clean BYOP proposed | 63 GW solar, 8 GW wind, 164 GWh batteries; 4 GW geothermal by 2033; 22 GW nuclear by 2040 | Includes grid-connected PPAs |
| Other counts, as cited | Cleanview ~90 GW BTM gas (June 2026); EIP 143 GW (July 2026); GEM 189 GW (August 2026) | Different definitions and dates |
| US data-centre capacity | over 300 GW planned or under construction; 25-57 GW operational (mid-2026) | Compiled from FracTracker, Cleanview and Aterio trackers |

## Methodology

The authors compiled projects from the EIP, GEM and Cleanview datasets and FracTracker's data-centre tracker, added projects from searches of state permit portals (Texas TCEQ, Ohio Power Siting Board, Utah DEQ, Wyoming OpenAir), and kept any gas project explicitly contracted to one or more named data-centre projects. Utility plants built for generic demand growth are excluded. Emissions apply technology-specific emission factors at a technology-agnostic 60% capacity factor, derived as roughly 75% non-redundant capacity times 80% power utilisation; health damages use EPA's COBRA model. The authors support the 60% figure with two operating plants: the Vantage VA2 data-centre plant in Ashburn, Virginia (132 MW of simple-cycle turbines), whose capacity factor they estimate at 68 to 73% in 2025 from emissions reported by Virginia DEQ, at 69% of its permitted PM2.5 and 47% of its permitted NOx; and Greenidge, a 106 MW gas plant at a New York crypto-mining site, at 52 to 78% from EPA CAMPD data for 2021 to 2025. Methodology and the dataset are in the full report's appendix.

## Limitations and conflicts

Earthjustice is counsel for the plaintiffs in the xAI litigation (025), and both organisations campaign against gas build-out for data centres. No funding statement for the report was found; the acknowledgements list reviewers from NGOs, universities and GEM. The 177 GW is a pipeline of proposals, not built or operating capacity, and the emissions and health figures assume all of it is built and runs at 60%; the authors note capacity factors may be lower for inference-heavy sites. The 80% gas share compares gas proposals with a deliberately generous count of clean proposals, which favours a lower gas share, but its denominator mixes on-site supply with grid PPAs. The 400 Mt figure excludes methane leaks and upstream extraction and transport, which the authors say could add over 25%.

## Relation to existing corpus

Reconciles the pipeline counts in the folder: GEM's 189 GW in `030-gem-2026-us-gas-data-center-189gw.md` (which includes some grid plants), SemiAnalysis's 75 GW of firm orders in `033-holbrook-2026-semianalysis-btm-75gw-orders.md`, and the IEA's ~180 GW in `031-iea-2026-weo-data-centre-electricity-capacity.md`. The EIP count it cites is held as `../community/024-environmental-integrity-2026-gas-plants-for-data-centers.md`. Its technology mix (27/25/42/6) is the planned-capacity sensitivity used in the CLEER accounting document behind `../ghg/033-jegham-2026-cleer-per-session-energy-closed-models.md`. The 60% capacity-factor derivation rests on the same ~80% power-utilisation idea that LBNL treats as poorly documented in `016-lbnl-2026-us-dc-energy-2025-update.md`.

---
Retrieved: 2026-12-10
Search: lead from the CLEER accounting document reference "Bangsund et al. 2026"; earthjustice.org/byop via Jina Reader; full report PDF from betterdatacenterproject.com/resources/BYOP-report
