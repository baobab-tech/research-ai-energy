# ERCOT holds 474 GW of large-load interconnection requests, ~90% data centres, but only ~205 GW clears the first eligibility screen

**Topic:** Data-centre infrastructure — the gap between announced and studied capacity in a single grid region
**Source:** Pablo Vegas / ERCOT, presentation to the Texas Senate Committee on Business & Commerce, 2026
**Type:** grid-operator filing (public legislative testimony deck)
**URL:** https://www.ercot.com/files/docs/2026/07/29/ERCOT-Senate-July-29-Panel-1-Assessing-The-Grid.pdf
**Published:** 2026-07-29 (queue data as of June 2026; Batch Zero eligibility data as of 2026-07-28)

## Finding

ERCOT is tracking approximately 474 GW of large loads seeking interconnection as of June 2026, of which about 90% are data centres. ERCOT's monthly operational overview for July 2026 records an unofficial all-time peak of 91,134 MW on 22 July 2026, so requested large-load capacity is about five times the entire system peak (excerpt author's arithmetic; the deck itself states no peak). The same deck quantifies the attrition: under the Senate Bill 6 "Batch Zero" process, only about 205 GW of that was preliminarily eligible for the first batch study. 274 GW of requests (315 projects) had no qualifying interconnection study at all, and a further 20 GW (47 projects) were removed for failing to submit dynamic model data by the 10 July 2026 deadline. This is a grid operator's own arithmetic on the difference between a request and a project — before construction, before energisation, and before any electron is delivered.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Large loads seeking interconnection, ERCOT | ~474 GW | As of June 2026; ~90% data centres |
| Preliminarily eligible for Batch Zero | ~205 GW | As of 2026-07-28; ERCOT final determination due 2026-08-07, results 2026-09-02 |
| Excluded — no qualifying study | 274 GW (315 projects) | Had no existing study qualifying them for Batch Zero |
| Excluded — no dynamic model submitted | 20 GW (47 projects) | Deadline 2026-07-10, no extensions under PGRR 145 |
| Eligible categories (GW, three bars) | 114 / 25 / 65 GW | Split across "allocated load" (127 projects), "base or allocated TBD" (49), "base load" (150) |
| Financial security required | $50,000/MW | Posted via the transmission/distribution service provider |
| MW allocation years covered by Batch Study | 2028–2032 | Year-by-year allocation formalised in a Load Commissioning Plan |
| Generation interconnection queue | 1,949 requests, 462,785 MW | As of 2026-06-30, excluding Inactive projects |
| — solar | 161,554 MW (34.9%) | |
| — energy storage | 170,945 MW / 410 GWh (36.9%) | Energy rating estimated from RFI design durations |
| — gas | 77,607 MW (16.8%) | |
| — wind | 47,991 MW (10.4%) | |
| Solar + storage share of generation queue | ~72% | |

## Methodology

Administrative counts from ERCOT's own interconnection processes, not estimates or models. Large-load figures are the aggregate of requests submitted by Interconnecting Large Load Entities through transmission/distribution service providers. The Batch Zero eligibility split is ERCOT's preliminary classification pending final determination. ERCOT states it will conduct verification of a sample of applicants between 2026-07-10 and 2027-04-09, requiring documentary proof of attestations — purchase orders for long-lead equipment, real estate agreements, land-use approvals, end-user agreements and construction agreements — and that loads failing to demonstrate eligibility will be disqualified. That verification step is the mechanism by which the 205 GW figure should be expected to fall further.

## Limitations and conflicts

ERCOT is the counterparty to every number here and has an institutional interest in demonstrating that SB6 is working. The 474 GW figure is a count of requests, and a single project may appear in multiple interconnection requests across sites or developers; ERCOT does not publish a de-duplication factor. The 205 GW eligibility figure is explicitly labelled preliminary. The three eligible-category GW values (114/25/65) are read from a stacked bar chart, and the deck does not label which value maps to which project category, so only their sum (~205 GW) should be treated as firm. Nothing in the deck reports how much large load is *energised*. ERCOT's monthly operational overviews do: see `034-ercot-2026-large-load-approved-vs-operating.md`, which also records the Batch Zero conditional classification of September 2026 and the energisation pause that followed the Governor's August directive. Texas-only; ERCOT's energy-only market and fast interconnection make it the most permissive large-load queue in the US, so the ratio here is an upper bound on speculative requests, not a national average.

## Relation to existing corpus

Provides the empirical counterweight to `016-lbnl-2026-us-dc-energy-2025-update.md`, whose bottom-up model implies 148 GW of *national* interconnection capacity for 2030 against 474 GW of requests in Texas alone.

---
Retrieved: 2026-12-10
Search: ERCOT.com PDF re-fetched and extracted with pdftotext; system peak from ERCOT Monthly Operational Overview, July 2026 (https://www.ercot.com/files/docs/2026/08/17/ERCOT-Monthly-Operational-Overview-July-2026.pdf)
