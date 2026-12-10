# Mississippi's Agreed Order Records 69 Temporary Turbines at Southaven, 1,775.7 MW Nameplate, Only 14 With Catalytic NOx Controls; SpaceX's S-1 Says It Relies "Significantly" on Gas Turbines

**Topic:** Data-centre infrastructure — the regulator's and the owner's own record of the on-site gas fleet behind SpaceXAI's Colossus 2
**Source:** Mississippi Commission on Environmental Quality, Agreed Order No. 7739-26 (MZX Tech LLC), July 2026; Space Exploration Technologies Corp., Form S-1, filed 2026-05-20
**Type:** regulatory order and securities filing (primary documents from the regulator and the company)
**URL:** https://earthjustice.org/wp-content/uploads/2026/07/agreedorder.pdf
**Source note:** the Agreed Order PDF is hosted by Earthjustice, a party to the NAACP litigation; no copy on an MDEQ page was found, and the document carries the commission's caption and signatures. The S-1 is at https://www.sec.gov/Archives/edgar/data/1181412/000162828026036936/spaceexplorationtechnologi.htm
**Published:** 2026-07 (order); 2026-05-20 (S-1)

## Finding

The order, between the Mississippi Commission on Environmental Quality and MZX Tech LLC, lists 69 portable gas turbines at 2875 Stanton Road, Southaven, with 1,775.72 MW nameplate and 1,702 MW expected output (sum of Appendix A). Fourteen Solar SMT-130 units (230.7 MW) have selective catalytic reduction and oxidation catalysts; the other 55 (1,545 MW) rely on demineralised-water injection. MDEQ treats units that stay on site 12 months or less as "mobile sources" outside stationary-source permitting, and the order finds no permitting violation. The S-1 states that SpaceX "currently rel[ies] significantly on natural gas and gas turbine technology", and discloses lawsuits alleging unpermitted turbines at Southaven.

## Key Data

| Metric | Value | Source / method |
|--------|-------|-----------------|
| Mobile turbines at the site | 69 | Agreed Order, paragraph 1 and Appendix A |
| Nameplate / expected output | 1,775.72 MW / 1,702 MW | Appendix A, summed by the excerpt author |
| With SCR + oxidation catalyst | 14 (all SMT-130), 230.7 MW | Appendix A |
| Water injection only | 55 (21 Mitsubishi FT8, 34 TM2500 of Gen 4 to 8), 1,545 MW | Appendix A |
| Added in 2026 | 43 | Appendix A "date added" column |
| Cap on additions | None after 2026-07-15 | MZX agreement |
| Retirement | Each unit within 12 months of arrival; 13 of 14 SMT-130 may run to 2026-12-31 until the permanent plant is built | Order, Appendix A |
| Required testing | Emissions testing of the 14 SMT-130 units within 60 days of execution | Order, section F |
| Permanent plant | PSD permit 0680-00119 issued 2026-03-11 for 41 stationary turbines | Order, paragraph on the permit |
| Nameplate compute draw | 1.0 GW at 2026-03-31 | S-1 |
| SpaceX–xAI merger | xAI acquired by SpaceX effective 2026-02-02 | S-1 |
| Turbine purchases | $805 million (March 2026, through 2029); about $2,000 million for mobile gas turbines (agreement 2026-04-30) | S-1; the sum, $2,805 million, matches a "$2.8 billion" figure reported by Wired (arithmetic by the excerpt author; Wired not read) |
| Compute customer | Anthropic PBC, $1.25 billion a month through May 2029, across Colossus and Colossus II | S-1 |
| Litigation disclosed | NAACP suit alleging the mobile turbines are unpermitted stationary sources; preliminary injunction motion filed 2026-05-06 | S-1 |

## Methodology

Appendix A was parsed and summed line by line: 69 rows, 1,775.72 MW nameplate, 1,702 MW output, 14 SCR units. The S-1 was searched for the turbine, permit and Colossus passages.

## Limitations and conflicts

The order is an agreement between the regulator and the operator, and its premise that temporary units are not stationary sources is the legal question in the NAACP suit. Nameplate capacity is not output, and the order gives no run hours or emissions. The nameplate differs from other figures in circulation (for example about 1,445 MW in a company declaration cited in a congressional letter, not retrieved). Anthropic, whose model assists in maintaining this repository, is named in the S-1 as a compute customer; readers should weigh that interest. The S-1 is the issuer's own document. The order and the S-1's risk-factor language do not state emissions.

## Relation to existing corpus

Gives the current fleet size and controls behind `research/datacenters/025-selc-earthjustice-2026-xai-memphis-unpermitted-turbines.md` and `research/community/022-naacp-xai-2026-memphis-turbines-clean-air-act.md`, whose turbine counts date from February to April 2026. The measured emissions from this fleet are in `research/datacenters/026-gauld-2026-satellite-nox-colossus-2-southaven.md`. In October 2026 the federal court in the NAACP suit held that the plant is not a mobile source and is not exempt from Clean Air Act permitting (`025-selc-earthjustice-2026-xai-memphis-unpermitted-turbines.md`), which rejects the premise this order rests on.

---
Retrieved: 2026-12-10
Search: order PDF re-fetched and Appendix A re-summed (69 rows, 1,775.72 MW nameplate, 1,702 MW output, 14 SCR units); S-1 re-fetched from SEC EDGAR and passages re-checked
