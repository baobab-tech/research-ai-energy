# 25% of 9,347 Mapped Data Centres Sit in Grid Cells Where Water Demand Exceeded Supply for at Least One Month a Year; the Share Rises to 33% at +3 °C

**Topic:** Water — global siting exposure of data centres to local water scarcity; colocation with other water users
**Source:** Rosa, Sangiorgio, Scanlon, Mazzotti, Berry, Michalak (Carnegie Institution for Science, Stanford University, Politecnico di Milano, University of Texas at Austin, ETH Zurich), 2026
**Type:** peer-reviewed (*Environmental Science & Technology* 60(39):27780-27791; open access, CC BY-NC-ND)
**URL:** https://doi.org/10.1021/acs.est.6c08088
**Source note:** pubs.acs.org serves a Cloudflare interstitial to automated requests; full text retrieved from the PubMed Central copy, https://pmc.ncbi.nlm.nih.gov/articles/PMC13648243/ (HTML, via Jina Reader). The PMC PDF route sits behind a proof-of-work gate and was not used.
**Published:** 2026-09

## Finding

The authors overlay 9,347 operational data-centre locations on a monthly global water balance and count the months per year in which renewable water availability (net of environmental flows) falls below consumption. Under 2001-2010 hydrology, 2,315 facilities (25%) are in a cell with at least one such month and 523 (5.6%) have 9 to 12. Under a +3 °C scenario the count is 3,045 (33%). The study measures where data centres sit relative to scarcity; it does not estimate how much water they consume, and it does not show that they cause the scarcity.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Facilities analysed | 9,347 | Proprietary compilation from Saoradh Enterprise Partners LLC; coordinates only; likely undercounts small and new sites |
| Baseline, ≥1 month of water gap | 2,315 (25%) | 2001-2010 hydrology, 0.5° cells (~50 km) |
| Baseline, months per year | 0: 7,032; 1-4: 961; 5-8: 831; 9-12: 523 | Sums to 9,347 |
| +3 °C, ≥1 month of water gap | 3,045 (33%); 730 additional | Mean of five CMIP6 models, SSP5-8.5, time windows 2035-2073 depending on model |
| +3 °C, months per year | 0: 6,302; 1-4: 1,517; 5-8: 994; 9-12: 534 | Sums to 9,347 |
| United States | 3,619 facilities (39% of global); baseline 764 exposed (21%); +3 °C 1,269 (35%) | Western and southern states 4-8 months; eastern clusters mostly none |
| Other national shares exposed, baseline | India 73% (173); UAE 93% (50); Spain 64% (95); China 42%; Italy 28% (49); Canada 35% (95) | Spain rises to 80% (119), China to 51% (177) at +3 °C |
| Dominant water sector in the host cell | Municipal 41% (3,852); irrigation 28% (2,573); manufacturing 18% (1,729); power generation 8% (765); livestock 4% (372); mining <1% (56) | Largest consumer by cell; US: municipal 54% (1,961) |
| Facility distribution | North America 43%; Europe 30%; Asia 18%; South America 4%; Oceania 3%; Africa 2% | Same database |

## Methodology

A monthly water balance at 30 arcminutes. Baseline runoff is from PCR-GLOBWB 2.0 and sectoral consumption (irrigation, livestock, electricity, domestic, mining, manufacturing) from Huang et al., which aggregates four hydrological models. Future runoff and irrigation come from H08 driven by five CMIP6 models, applied as changes to the baseline; consumption in the other sectors is held constant. Environmental flow requirements are subtracted using the variable monthly flow method. A "water gap" is a month in which availability is below consumption. Data-centre water use is not added to the balance, and the paper does not distinguish cooling technologies or water sources.

## Limitations and conflicts

No funding statement appears in the text; the acknowledgement thanks Saoradh Enterprise Partners LLC for the facility dataset, which is proprietary and not available for audit. The authors state that the gaps are an upper bound because interbasin transfers, desalination, aquifer recharge and reservoir operations are not represented, and that the analysis is "not specific to AI data centers". The baseline decade (2001-2010) predates the current build-out, a 50 km cell can hide sub-cell variation in supply, and the +3 °C results rest on SSP5-8.5 forcing with five models. The authors note that water gaps "rarely prevent continued operation" and that data centres usually have the financial capacity to secure supply, so the primary risk may fall on other users in the basin. The introduction gives 313 to 764 billion litres per year as current direct data-centre consumption, citing de Vries-Gao; the held excerpt of that source (`research/ghg/022-de-vries-gao-2025-ai-carbon-water-footprint.md`) gives 312.5 to 764.6 billion litres as the 2025 AI water footprint, built from 0.59 L/kWh direct plus 3.4 L/kWh indirect, so the range includes generation water and the "direct" label does not match its boundary.

## Relation to existing corpus

Supplies the global siting layer the corpus lacked. Counts facilities, where `research/water/033-akinade-2026-water-consumption-impact-utility-burden.md` measures a single facility's peak-day demand against its utility and `research/water/034-crs-2026-data-centers-water-faq.md` gives the national consumptive share. The IEA's 34% figure in `research/water/039-iea-2026-powering-ai-wue-measures-water-stress.md` weights AI-dedicated capacity by Aqueduct baseline stress, which is a different indicator and population from facility counts by water gap.

---
Retrieved: 2026-10-25
Search: OpenAlex title_and_abstract.search "data centers water stress" from 2026-08-20; record confirmed against Crossref (authors, volume, pages); OA location from Unpaywall; ACS press release (acs.org/pressroom/presspacs/2026/october) read for the plain-language summary only
