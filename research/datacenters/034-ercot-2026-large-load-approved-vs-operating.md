# ERCOT has approved 9.5 GW of large loads to energise and observes 5.1 GW operating; it paused new data-centre energisation in August 2026 and conditionally classified 194 GW for Batch Zero

**Topic:** Data-centre infrastructure — energised against approved against requested capacity, Texas
**Source:** ERCOT, *Monthly Operational Overview* (June, July, August and October 2026 editions); ERCOT, *Item 14: Batch Zero Update*, Board of Directors, 14-15 September 2026 (Jeff Billo, VP Interconnection and Grid Analysis)
**Type:** grid-operator filing
**URL:** https://www.ercot.com/files/docs/2026/11/17/ERCOT-Monthly-Operational-Overview-October-2026.pdf
**Source note:** Batch Zero update https://www.ercot.com/files/docs/2026/09/11/14-Batch-Zero-Update.pdf ; earlier overviews https://www.ercot.com/files/docs/2026/07/17/ERCOT-Monthly-Operational-Overview-June-2026.pdf , https://www.ercot.com/files/docs/2026/08/17/ERCOT-Monthly-Operational-Overview-July-2026.pdf , https://www.ercot.com/files/docs/2026/09/16/ERCOT-Monthly-Operational-Overview-August-2026.pdf
**Published:** 2026-11-17 (October overview); 2026-09-11 (Batch Zero update)

## Finding

ERCOT publishes the one series in the corpus that separates energised large load from approved and requested load. Of the 9,456 MW of large loads that had received ERCOT's Approval to Energize by October 2026, ERCOT observed a non-simultaneous monthly peak of 5,115 MW in October, the sum of each load's own monthly maximum and ERCOT's measure of how much approved load is operating. That is about 54% of approved load (excerpt author's arithmetic) and about 1% of the ~474 GW of large-load requests ERCOT reported in June (017). The approved total rose from 8,926 MW in June to 9,456 MW in July and then stopped moving.

The stop follows a political decision. On 3 August 2026 Governor Abbott directed the PUC and ERCOT to verify and audit all data centres in the interconnection process before they proceed. ERCOT paused the Batch Zero study and stopped approving energisation of data centres and crypto-mining facilities of 75 MW or more. On 3 September it gave conditional classifications to 362 Batch Zero loads: 204 projects (66.4 GW) as base load and 158 (127.9 GW) as studied load, all subject to verification, with the verification report and a community impact review due at the PUC by 10 December 2026.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Approved to Energize, cumulative | 8,926 MW (June 2026); 9,456 MW (July, August and October 2026) | All large loads that ERCOT Operations has approved; not data centres only |
| Observed operating (non-simultaneous monthly peak) | 3,966 MW (June); 4,370 MW (July); 4,316 MW (August); 5,115 MW (October) | Sum of each load's maximum in the month; measured from ERCOT telemetry |
| Operating share of approved, October | ~54% | Excerpt author's arithmetic, 5,115 / 9,456 |
| Batch Zero conditional classification (3 Sept 2026) | 204 projects, 66.4 GW base; 158 projects, 127.9 GW studied; 362 loads, 194.3 GW in total | Total by excerpt author's arithmetic; final classification due December 2026 |
| Energisation pause | data centres and crypto facilities of 75 MW or more, from August 2026 | Pending verification and community impact review |
| ERCOT all-time peak demand | 91,134 MW, 22 July 2026 (unofficial) | Previous record 85,508 MW, 10 August 2023 |
| Generation interconnection queue, 31 Oct 2026 | 1,847 requests, 461,414 MW, including 95,032 MW gas (77,607 MW gas at 30 June) | Excludes inactive projects |

## Methodology

The "Observed Energized" category counts projects that have received Approval to Energize and are fully operational, represented by peak consumption measured by ERCOT. The non-simultaneous figure sums each load's own monthly peak, so it overstates the load served at any one moment; an earlier ERCOT status update also reported a simultaneous peak, slightly lower. Large loads here are all loads in ERCOT's large-load interconnection process, including crypto mining and industrial load as well as data centres; the overviews do not split the approved or operating totals by type in their text.

## Limitations and conflicts

ERCOT administers the process it is reporting on. The approved and operating totals cover all large-load types, so the data-centre share of the 5.1 GW is not stated in the text; ERCOT's June queue figures put data centres at about 90% of requests, which need not hold for operating load. The observed figure is a monthly peak, not energy, and it moved from 4.3 GW in August to 5.1 GW in October with the approved total unchanged, so it reflects ramping at already-approved sites. Batch Zero classifications are conditional and were due to be revised by the audit filed on 10 December 2026; trade press reported on 8 December that ERCOT was preparing to energise Batch Zero loads again, but no primary document on lifting the pause was retrieved. Texas only.

## Relation to existing corpus

Measures the stage that `017-ercot-2026-large-load-queue-474gw.md` could not: of ~474 GW requested in June 2026, about 9.5 GW was approved to energise and about 5 GW was operating by October. It is the first operator figure in the corpus for energised large load, and it is a stock for one grid, not GW energised per year nationally. It sits well below LBNL's implied national need of 17.4 GW a year of new interconnection capacity (`016-lbnl-2026-us-dc-energy-2025-update.md`), with the caveat that 016 is national and this is Texas.

---
Retrieved: 2026-12-10
Search: Serper "ERCOT \"Loads Approved to Energize\" \"Observed Energized\" 2026 large load status update" and "site:ercot.com batch zero results September 2026 large load allocation MW"; monthly overview PDFs located by date on ercot.com/files/docs and extracted with pdftotext
