# xAI's permitted 41-turbine plant at Southaven is modelled at $30-44 million a year in health damages, concentrated in tracts that are 73% Black

**Topic:** Environmental justice and health: the permanent gas plant for xAI's Colossus 2, modelled at its permit limits, and who is downwind
**Source:** Michael Cork and Francesca Dominici, EmPower Analytics Group LLC, prepared for the Southern Environmental Law Center, 2026
**Type:** commissioned modelling report (non-peer-reviewed)
**URL:** https://static1.squarespace.com/static/602aef80ede5cc16ae73697b/t/699d284da23b490a4d1afaf8/1771907149789/Health+Impacts+Report+MZX+Tech.pdf
**Source note:** SELC press release, 16 February 2026 (links the same study on SELC's ShareFile): https://www.selc.org/press-release/new-study-finds-proposed-xai-gas-plant-could-worsen-regional-air-pollution-cause-millions-of-dollars-in-annual-health-damages/ ; author's slides to the Memphis City Council Planning and Zoning Committee, 6 October 2026: https://memphistn.gov/wp-content/uploads/2026/10/EXEC-Memphis-City-Council-Data-Centers-Air-Pollution-and-Health-FINAL.pdf
**Published:** 2026-02 (report dated 13 February 2026)

## Finding

MZX Tech's PSD permit application for a permanent plant at Southaven, Mississippi, to power xAI's Colossus 2 data centre covers 41 simple-cycle gas turbines of about 1.2 GW. Taking the permit's annual emission limits as input, EmPower estimates $30-44 million a year in health damages with EPA's COBRA model, of which about $19 million is from ozone and $11-25 million from PM2.5, and 1.9 to 2.8 premature deaths a year. Annual-average PM2.5 rises by more than 0.5 µg/m³ in South Memphis neighbourhoods including Whitehaven and Westwood, and by up to 0.29 µg/m³ as a county average in DeSoto County. The 89,200 people in tracts above 0.5 µg/m³ are 73% Black against 37.2% in Mississippi and 12.5% nationally, with a median household income of $49,000 and an SVI score of 75.8. Shelby County, Tennessee, across the state line from the plant, carries 63.8% of the population exposure.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Plant | 41 simple-cycle turbines: 17 Solar PGM-130 (16.5 MW), 16 Solar Titan 350 (35 MW), 8 ProEnergy 6000PE (50 MW); ~1.2 GW | MZX Tech PSD permit application |
| Emission input | 19.56 tpy PM2.5; 423.39 tpy NOx; 156.53 tpy SO2; 417.40 tpy VOC; ~485.5 tpy NH3 (implied from per-turbine limits) | Permit annual limits, including startup and shutdown |
| Annual health damages | $30-44 million | COBRA, 2023 dollars; low/high are two mortality concentration-response functions |
| Of which ozone / PM2.5 | ~$19 million / $11-25 million | COBRA |
| Premature deaths | 1.9-2.8 a year, $27-41 million | COBRA; exceeds the PM2.5 subtotal, so appears to include ozone mortality |
| Cumulative, 30 years | $900 million-$1.32 billion undiscounted; $588-862 million at 3% | Constant annual damages |
| Largest neighbourhood increase | >0.5 µg/m³ annual PM2.5: Whitehaven, Westwood (Shelby Co., TN); Horn Lake (DeSoto Co., MS) | InMAP |
| County average increase | Up to 0.29 µg/m³, DeSoto County | |
| Share of population exposure | Shelby County, TN, 63.8% | |
| Tracts >0.5 µg/m³ vs Mississippi | 89,200 people; Black 73% vs 37.2%; poverty 22.6% vs 19.5%; median household income $49,000 vs $56,500; SVI 75.8 vs 58.9; adult asthma 12.6% vs 10.5% | Table 4; ACS, CDC PLACES, CDC/ATSDR SVI |
| Tracts >0.01 µg/m³ | 1,502,600 people; Black 46.1% | Table 4 |

## Methodology

Same framework as the Vantage study: permit-maximum annual emissions; InMAP for dispersion and secondary PM2.5, giving the tract maps and the demographic overlay; a separate COBRA run for monetised health effects, which uses COBRA's own county-level source-receptor matrix. The report states it "does not attempt to predict typical operating conditions." Ammonia is included here at its implied permit maximum as a bounding case, unlike the Vantage study. The author's October 2026 slides to the Memphis City Council restate the same results.

## Limitations and conflicts

Commissioned by the Southern Environmental Law Center, which represents the NAACP in its Clean Air Act suit against xAI and MZX Tech; the study was released the day before MDEQ's public hearing on the draft permit. Cork is EmPower's principal and lists a Harvard T.H. Chan School affiliation; Dominici is a Harvard biostatistics professor and senior scientific advisor. Not peer-reviewed.

The study covers only the 41 permanent turbines. It excludes the temporary turbines that ran before and alongside them (27 by April 2026 and 69 by July 2026, per /Users/olivier/DEV/research-ai-energy/research/community/022-naacp-xai-2026-memphis-turbines-clean-air-act.md and the datacenters folder), so it understates the site's total. Permit-maximum inputs overstate a plant that runs below its limits; including ammonia at its implied maximum raises secondary PM2.5. The damages split is hard to reconcile: monetised mortality ($27-41 million) is larger than the stated PM2.5 subtotal ($11-25 million), and the report does not explain how ozone deaths are counted. The demographic comparison uses Mississippi as the reference while most exposed residents live in Tennessee.

## Relation to existing corpus

The health counterpart to the permitting litigation in /Users/olivier/DEV/research-ai-energy/research/community/022-naacp-xai-2026-memphis-turbines-clean-air-act.md and the Reuters demographic analysis in /Users/olivier/DEV/research-ai-energy/research/community/029-reuters-2026-xai-turbines-unpermitted-analysis.md (about 94% Black within five miles on the Tennessee side). EIP's appendix lists the plant at 1,240 MW and 6.41 Mt CO2e/yr (/Users/olivier/DEV/research-ai-energy/research/community/024-environmental-integrity-2026-gas-plants-for-data-centers.md). Same authors and method as /Users/olivier/DEV/research-ai-energy/research/community/030-empower-pec-2026-vantage-va2-health-damages.md.

---
Retrieved: 2026-12-10
Search: Serper "EmPower Analytics xAI turbines health damages study SELC" -> SELC press release (study on ShareFile, not fetched); Serper "EmPower Analytics Group MZX Tech health impact report pdf Southaven 41 turbines" -> report PDF on EmPower's squarespace site
