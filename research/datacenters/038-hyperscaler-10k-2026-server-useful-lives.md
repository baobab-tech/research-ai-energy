# Hyperscaler filings depreciate servers over five to six years; Amazon shortened part of its fleet to five years citing the pace of AI, while Meta lengthened most of its fleet to 5.5 years

**Topic:** Data-centre infrastructure — accelerator and server depreciation schedules as disclosed in annual reports
**Source:** Form 10-K annual reports: Amazon.com, Inc. (FY2025, filed 2026-02-06); Alphabet Inc. (FY2025, filed 2026-02-05); Meta Platforms, Inc. (FY2025, filed 2026-01-29); Microsoft Corporation (FY ending 2026-06-30, filed 2026-07-29); Oracle Corporation (FY ending 2026-05-31, filed 2026-06-22)
**Type:** corporate disclosure (securities filings)
**URL:** https://www.sec.gov/Archives/edgar/data/1018724/000101872426000004/amzn-20251231.htm
**Source note:** other filings: Alphabet https://www.sec.gov/Archives/edgar/data/1652044/000165204426000018/goog-20251231.htm ; Meta https://www.sec.gov/Archives/edgar/data/1326801/000162828026003942/meta-20251231.htm ; Microsoft https://www.sec.gov/Archives/edgar/data/789019/000119312526323660/msft-20260630.htm ; Oracle https://www.sec.gov/Archives/edgar/data/1341439/000119312526277521/orcl-20260531.htm . Third-quarter 2026 10-Qs for Amazon, Alphabet and Meta were also checked and disclose no further change.
**Published:** 2026-01 to 2026-07

## Finding

The five largest US cloud and AI infrastructure operators depreciate servers and network equipment over five to six years in their most recent annual reports. Amazon moved from five to six years in 2024 and then, effective 1 January 2025, cut a subset of its servers and networking equipment back to five years, citing "the increased pace of technology development, particularly in the area of artificial intelligence and machine learning"; the change raised 2025 depreciation by $1.4 billion. Meta moved the other way, extending most servers and network assets to 5.5 years from 1 January 2025, which cut 2025 depreciation by $2.92 billion. Alphabet depreciates servers and network equipment "generally over a period of six years", Oracle states six years, and Microsoft gives a range of two to six years. None of the filings gives a separate life for GPUs or other AI accelerators.

## Key Data

| Company (filing) | Servers and network equipment useful life | Change disclosed | Effect |
|--------|-------|-------------------|--------|
| Amazon (10-K FY2025) | five to six years | six → five years for a subset, effective 2025-01-01; five → six years effective 2024-01-01 | +$1.4 billion depreciation and −$1.0 billion net income in 2025 |
| Meta (10-K FY2025) | five to 5.5 years | most servers and network assets extended to 5.5 years, effective 2025-01-01 | −$2.92 billion depreciation and +$2.59 billion net income in 2025 |
| Alphabet (10-K FY2025) | generally six years | none in the period | — |
| Microsoft (10-K FY2026) | two to six years | none stated in the passage read | — |
| Oracle (10-K FY2026) | six years (computer, network, machinery and equipment, 1 to 6 years) | none stated | Depreciation $7.6 billion in FY2026, up from $3.9 billion |

## Methodology

The annual reports were retrieved from SEC EDGAR and searched for useful-life disclosures in the property and equipment notes and the change-in-estimate disclosures. These are accounting estimates set by management and reviewed by auditors; they describe how cost is spread, not how long hardware physically runs.

## Limitations and conflicts

Each company sets its own estimate, and a longer life raises reported profit, as Meta's $2.59 billion shows. The disclosures group servers with network equipment and give no accelerator-specific life, so the depreciation life of AI GPUs is not established by any filing here. Amazon's shortening applies to an unspecified "subset". Useful life for accounting is not operating life or retirement age, so these figures cannot be used directly as hardware lifetimes in an embodied-emissions calculation.

## Relation to existing corpus

Gives the filed schedules behind the depreciation question raised in `024-cbre-2026-vacancy-1-4-percent-preleasing.md`. LBNL's Low Accelerator Lifetime sensitivity, which cuts 2030 US data-centre electricity by 9.1% (`016-lbnl-2026-us-dc-energy-2025-update.md`), is the energy-model counterpart: how long accelerators stay in service changes both the stock that draws power and the embodied emissions per year of use.

---
Retrieved: 2026-12-10
Search: SEC EDGAR submissions API for the latest 10-K and 10-Q of each company; filings fetched from sec.gov/Archives and searched for "useful li"; EDGAR full-text search "useful lives of our servers" (2026 10-K/10-Q)
