# Oracle Is Reported Trucking Compressed Natural Gas to Data Centres in Utah and Texas, and Project Jupiter's Permit Trail Shows the Gas Plan Changing From Turbines to Fuel Cells

**Topic:** Data-centre infrastructure — trucked ("virtual pipeline") gas as bridge power; air-permit record for New Mexico's Project Jupiter
**Source:** Bloomberg (via TT News, 2026-10-08/09); New Mexico Environment Department (NMED) legal notice for Permit 10883 (June 2026); Source NM (2025-12-05); Searchlight New Mexico (2026-10)
**Type:** journalism (anonymous-source report) with permit documents (a regulator's public notice, applicant filings quoted by newsrooms)
**URL:** https://www.ttnews.com/articles/oracle-moves-gas-trucks
**Source note:** the Bloomberg original (bloomberg.com/news/articles/2026-10-08/oracle-moves-gas-by-trucks-to-avoid-data-center-power-delays) is paywalled; read from the TT News copy. NMED notice: https://www.donaana.gov/Documents/Departments/Administration/Economic%20Development/Project%20Jupiter%20Compliance/Revised%20Preliminary%20for%20Air%20Quality%20Permit.pdf ; Source NM: https://sourcenm.com/2025/12/05/data-center-project-jupiters-greenhouse-gas-emissions-could-rival-nms-largest-cities/ ; Searchlight NM: https://searchlightnm.org/environment-department-emails-raise-questions-about-project-jupiter-emissions/
**Published:** 2026-10-08 (Bloomberg); TT News copy dated 2026-10-09

## Finding

Bloomberg reports, from people familiar with the work, that Oracle trucked compressed natural gas (CNG) to a data centre near Salt Lake City for more than a year while a pipeline was built, and is using the approach at a campus being built for OpenAI in Shackelford County, Texas. It reports Oracle is considering the same for New Mexico's Project Jupiter. The named suppliers are Certarus (Superior Plus) for Utah and VoltaGrid for Texas; Oracle's own post thanks VoltaGrid. No permit or filing found gives truck numbers, gas volumes or emissions for trucked supply. No document found shows trucked gas at an AWS or Amazon site.

## Key Data

| Metric | Value | Source |
|--------|-------|--------|
| Delivered cost of trucked CNG | About four times the pipeline-hub gas price | East Daley Analytics, quoted by Bloomberg |
| Scale at Project Jupiter | 100 MW on CNG is about 4% of a 2.45 GW footprint; each large trailer gives about 40 minutes of electricity; "dozens of truck deliveries a day" | Ellie Holbrook, SemiAnalysis, quoted by Bloomberg (estimate, not a filing) |
| Utah site | Gas deliveries by Certarus for more than a year | Anonymous sources, Bloomberg |
| Texas site | Deliveries by VoltaGrid | Anonymous sources; Oracle's post |
| Project Jupiter original filings (Dec 2025) | Two microgrid applications at 249.97 and 248.9 tons NOx a year, just under the 250-ton major-source threshold; over 14 million tons of greenhouse gases a year; 41 turbines | Applications as reported by Source NM |
| Project Jupiter revised notice (June 2026) | Bloom Energy solid-oxide fuel cells burning natural gas: NOx 37.2, CO 161.2, VOC 124.0, PM2.5 75.4 tons a year; CO₂e ">75,000" tons a year | NMED public notice for Permit 10883 (estimates that "could change"; potential emissions, not measurements) |
| NMED review | Newest dispersion modelling shows pollutant concentrations about doubled, still under the standards; NMED asks for updated modelling; decision deadline 23 November 2026 | NMED emails to the applicant, published by Searchlight NM (October 2026) |
| Pipeline | Energy Transfer rerouted the pipeline after regulators rejected the route; in-service now next year | Bloomberg |

## Methodology

The trucking report rests on unnamed sources and Oracle's social-media post. The permit figures are applicants' estimates in air-permit applications and a regulator's preliminary notice; potential-to-emit estimates are not emissions measurements.

## Limitations and conflicts

Bloomberg's account was read second-hand and none of Oracle, VoltaGrid or Certarus commented on the specific deals. The trucked-gas volumes at Jupiter are a plan under consideration, not an operation. The Jupiter permit documents cover a fuel-cell microgrid and the earlier turbine plan; they do not mention trucks. The 4x cost and "40 minutes per trailer" figures come from analysts. Whether the 41-turbine count (Source NM) and the SemiAnalysis count of 54 turbines in one application reflect different filings was not reconciled. Amazon-linked on-site gas appears in two other places, a Pecos County, Texas, turbine plant tied to an Amazon campus and Bloom fuel cells at Hilliard, Ohio; both were seen only through secondary pages and are not held here.

## Relation to existing corpus

The delivered-gas and permit routes are the on-site generation context of `research/datacenters/013-rollinson-2025-offgrid-hyperscale-feasibility.md` and the xAI cases in `research/datacenters/027-mdeq-spacex-2026-southaven-69-turbines-agreed-order-s1.md`. The plants proposed for data centres are tallied in `research/community/024-environmental-integrity-2026-gas-plants-for-data-centers.md`; whether it includes Project Jupiter was not checked.

The SemiAnalysis analyst quoted on trucking scale is the lead author of the behind-the-meter tracker report in `033-holbrook-2026-semianalysis-btm-75gw-orders.md`.

---
Retrieved: 2026-12-10
Search: TT News, NMED notice, Source NM and Searchlight NM pages re-fetched via Jina Reader; figures re-checked
