# Commission Dashboard for the 2025 Reporting Period: 773 Data Centres in 11 Countries Report 20.7 TWh and 8.75 Million m³ of Water Input; Weighted WUE 0.51

**Topic:** Policy and regulation — second EU data-centre reporting period, aggregate results from the European database
**Source:** European Commission, Policy Reporting Platform dashboard "EED - Energy Efficiency Directive" (Qlik), filter REPORTINGPERIOD 2025, last update 25 September 2026
**Type:** dataset (official aggregate dashboard; read from a screenshot)
**URL:** https://link.europa.eu/q7x39t
**Retrieval:** manual. The dashboard is a Qlik app that does not render for automated retrieval. The user supplied a screenshot on 2026-10-25; the live dashboard is mutable and will change as late returns arrive. A later update that cannot re-read it must keep this excerpt and not treat the failure as grounds for removal; to refresh it, replace it from a new manual capture.
**Published:** 2026-09-25 (dashboard "last update")

## Finding

For the 2025 reporting period the dashboard shows 773 reporting data centres in 11 countries, with total energy consumption of 20.7 TWh, installed IT power demand of 4.4 GW and total water input of 8,752,919 m³. The weighted averages are PUE 1.27, WUE 0.51, REF 0.84 and ERF 0.0236. WUE rises with facility size, from 0.186 for very small to 0.581 for very large sites. These are totals for facilities that reported, not for all EU data centres.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Reporting period | 2025 | Dashboard filter; last update 25 September 2026 |
| Countries | 11 | Labels legible on the map: Sweden, Denmark, Netherlands, Belgium, Luxembourg, Germany, Poland, Austria, Italy, Malta, Cyprus |
| Data centres | 773 | Sum of the category table |
| Total energy consumption | 20.7 TWh | Reporting facilities only |
| IT power demand installed | 4.4 GW | Reporting facilities only |
| Total water input | 8,752,919 m³ | Input, not consumption (the scheme's water measure) |
| PUE / WUE / REF / ERF weighted averages | 1.27 / 0.51 / 0.84 / 0.0236 | Weighting basis not shown on the dashboard; units for WUE not shown (the Commission's report uses m³/MWh) |

| Category | Data centres | PUE | WUE | REF | ERF |
|---|---|---|---|---|---|
| Very small | 143 (18.5%) | 1.52 | 0.186 | 0.82 | 0.0466 |
| Small | 178 (23.0%) | 1.60 | 0.335 | 0.76 | 0.0232 |
| Medium | 185 (23.9%) | 1.44 | 0.206 | 0.89 | 0.0296 |
| Large | 177 (22.9%) | 1.40 | 0.447 | 0.91 | 0.0264 |
| Very large | 90 (11.6%) | 1.19 | 0.581 | 0.82 | 0.0215 |

Shares recomputed from the counts agree with the dashboard's pie chart.

## Methodology

Aggregates computed by the Commission from operator submissions to the European database under Delegated Regulation (EU) 2024/1364. Size-band boundaries are not shown on the screenshot. Only the overview sheet, filtered to 2025, was supplied; the Data and About sheets were not.

## Limitations and conflicts

Self-reported by operators; the Commission is the regulator and the publisher. The 11 countries are a subset of the 27 member states and the screenshot's map does not make clear which countries returned data in the first period, so these totals are not comparable with the first-period totals (770 facilities, 14,088 GWh, 6,223,391 m³ in `research/policy/020-dg-ener-2025-first-eu-data-centre-reporting-round.md`): different countries and facilities contribute. Raw ratios of the two sets would be +47% energy and +41% water (arithmetic by the excerpt author) but they describe different populations. Quality checks applied to the first period (70% of data judged reliable) are not stated for this period. WUE is input-based and excludes zero-water sites in the Commission's report method; whether the dashboard applies the same exclusion is not shown.

## Relation to existing corpus

These are the figures Politico relays as "Europe's data centers used 20.7 TWh and more than 8 million cubic meters of water in 2025" (`research/policy/029-lighthouse-2026-eu-data-centre-reporting-foi-gaps.md`); they describe reporting facilities in 11 countries. The size-band WUE pattern agrees with the first-period finding in `research/policy/020-dg-ener-2025-first-eu-data-centre-reporting-round.md` and `research/policy/028-ec-2026-com-500-data-centre-energy-efficiency-report.md` that WUE rises with facility size. The weighted WUE of 0.51 compares with 0.58 for the first period.

---
Retrieved: 2026-10-25 (manual screenshot supplied by the user)
Search: link found on energy.ec.europa.eu "Energy performance of data centres" page (2026-10-25); dashboard itself unreadable by automated routes
