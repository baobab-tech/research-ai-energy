# Two 2026 analyses find no measurable data-centre penalty on nearby house prices; both have small samples, one was commissioned by a developer seeking approval, and neither is peer-reviewed

**Topic:** Property values and noise — what has actually been measured, and how weak the evidence base is
**Source:** Keith Waters and Terry Clower, Center for Regional Analysis, George Mason University (August 2025); Integra Realty Resources (commissioned by Sabey Data Centers, January 2026)
**Type:** university research note (primary) and consultancy analysis (reported via public media)
**URL:** https://cra.gmu.edu/wp-content/uploads/2025/08/NoVa_DataCenters.pdf
**Source note:** Integra findings as reported: https://www.ipm.org/news/2026-04-13/will-data-centers-impact-property-values-depends-on-who-you-ask (Mirror Indy/WFYI) and https://www.bisnow.com/national/news/data-center-community-relations/data-centers-may-not-be-a-drag-on-nearby-home-prices-135084 ; the Integra report itself was not retrieved
**Published:** 2025-08 (GMU); 2026-04-13 (IPM) and 2026-06-18 (Bisnow)

## Finding

Property-value loss is among the most frequently cited grounds for opposing data centres, and it is the least evidenced. The two analyses circulating in 2026 both return null or positive results. George Mason University's Center for Regional Analysis ran a hedonic regression on 2023 Northern Virginia home sales from BrightMLS, controlling for house characteristics and distance to roads, Metro, Dulles airport, downtown DC, office land, industrial land and the Potomac (R² 0.867); the distance-to-data-centre coefficient was negative (-15,886, closer homes sold for more), and the note concludes that the analysis "fails to demonstrate statistical evidence that proximity to a data center negatively impacts housing values." Integra Realty Resources, commissioned by Sabey Data Centers while Sabey was seeking approval for an Indiana project, compared 80 homes within 1.5 miles of four Indiana data centres against local markets over 2021-2026: 42 percent appreciation near the facilities versus 41 percent locally. The county-level breakdown undercuts the headline — three of four counties showed homes near data centres gaining 1-9 percentage points *less* than their county average.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| GMU sample | 2023 home sales, Northern Virginia, single year, BrightMLS listings | Robust regression, 13 covariates, R² 0.8672; sample size not stated in the note |
| GMU result | Distance-to-data-centre coefficient -15,886 (t 31.1), i.e. higher values nearer data centres; -9,745 with industrial-land distance dropped | One-tailed test for a positive coefficient; "fails to demonstrate statistical evidence" of a negative effect |
| IRR sample | 80 single-family homes within 1.5 miles of four data centres, St. Joseph, LaPorte, Clark and Allen counties, Indiana | Zillow values, 2021-2026 |
| IRR headline | +42% near data centres vs +41% surrounding areas | Pooled across four sites |
| IRR by county | St. Joseph +49% vs +32% county; Allen, LaPorte and Clark below county average by 1, 6 and 9 points | Bisnow; IPM chart: Allen 47 vs 48, LaPorte 42 vs 48, Clark 28 vs 37 |
| Facility status at publication | 2 of 4 partially operational, 1 under construction, 1 in planning | So most of the price series predates any operating facility |

## Methodology

Neither has a credible identification strategy. The GMU analysis is a hedonic regression on a single cross-section of one year in one market, a five-page research note with no sample size, no pool or condition variables, and no peer review; the IRR analysis is a before-and-after comparison of appreciation rates with n=80 and no controls for house characteristics, and its window largely predates operation of the facilities it is meant to evaluate. Neither uses a quasi-experimental design of the kind used for airport noise (exogenous changes in exposure).

Waters himself supplies the key caveat: Northern Virginia's constrained housing supply may mask a penalty that would appear in markets with more inventory. Terry Clower, also of GMU, warned against generalising: anyone wanting to apply the findings elsewhere should "do so with caution."

## Limitations and conflicts

The IRR analysis was commissioned by a developer for use in a permitting proceeding; its author was unavailable for interview. Both analyses were presented publicly by Sabey Data Centers. The GMU note names no sponsor; the Center for Regional Analysis states that it provides research to local governments and businesses in the Washington region and solicits donations. That does not make the null result false — a null is a null — but it means no independent party has tried to falsify it, and the absence of any study finding a penalty may reflect who is paying for studies rather than what is true.

Two structural problems with the null results: data centres are often sited in areas that are simultaneously experiencing the growth that raises prices, so a naive comparison is confounded upward; and announcement effects, litigation and rezoning fights occur years before operation, so a 2021-2026 window on facilities not yet running measures nothing about living next to an operating facility.

Conclusion for the corpus: there is currently no reliable evidence either way on data-centre effects on property values. Claims in either direction should be treated as unsupported.

## Relation to existing corpus

Addresses one of the opposition motivations catalogued in /Users/olivier/DEV/research-ai-energy/research/community/021-data-center-watch-2026-opposition-tracking.md and finds it the least supported. The tract-level preprint in /Users/olivier/DEV/research-ai-energy/research/community/035-montoya-restrepo-2026-tract-demographics-near-data-centers.md finds that, in Virginia, the higher incomes near data centres were already present in 2000, which bears on the GMU cross-section.

---
Retrieved: 2026-12-10
Search: WebSearch "2026 study data center proximity home property values decline hedonic noise complaints measured decibels"; GMU note reached from the Bisnow article link
