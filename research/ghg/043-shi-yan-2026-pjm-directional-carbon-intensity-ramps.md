# On PJM's 2025 fossil fleet, a data-centre load ramp causes 0.65 to 0.69 tCO2/MWh while location-based reporting assigns it 0.35 to 0.36, leaving 47% to 59% of the caused emission to other consumers

**Topic:** GHG — marginal (consequential) against average (attributional) emissions of added data-centre load
**Source:** Xiaoying Shi and Jinyue Yan (International Centre of Urban Energy Nexus; State Key Laboratory of Climate Resilience for Coastal Cities, Hong Kong Polytechnic University), 2026
**Type:** preprint (arXiv v1; model output on reported unit data)
**URL:** https://arxiv.org/abs/2611.12056
**Published:** 2026-11-09

## Finding

For every hour of 2025 the authors dispatch PJM's fossil fleet (682 EPA-reported units, observed
hourly commitment, measured emission rates) in merit order and compute the emission caused per MWh
by a data-centre campus ramp of 50 MW to 1 GW at Ashburn, Virginia. A 100 MW upward ramp causes a
mean 0.65 tCO2/MWh in January and 0.69 in July, against a regional average of 0.35 and 0.36. Across
2025 location-based reporting assigns the campus 47% to 59% less than the emission its ramp causes;
the difference is declared by other consumers through the regional average. The single-number
locational marginal emission rate misstates a 1 GW ramp by more than 10% in 60% to 83% of hours in
eleven months (42% in July).

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Emission caused by 100 MW upward ramp, monthly mean | 0.65 tCO2/MWh (Jan); 0.69 (Jul) | model output; merit-order dispatch of PJM fossil fleet, no transmission limits; CO2 only |
| Regional average intensity, monthly | 0.27-0.36 tCO2/MWh across 2025; 0.35 (Jan), 0.36 (Jul) | PJM average including nuclear, hydro, renewables |
| Caused vs declared, 100 MW held every hour | 48.25 kt caused vs 25.78 kt declared (Jan); 51.42 vs 26.93 kt (Jul) | location-based declaration = regional average × consumption |
| Accounting gap g | 46.58% (Jan) to 58.64% (Apr) of caused emission | full flexibility; 42.52-44.37% in ramp-limited case (Jan, Jul); near-identical from 50 MW to 1 GW |
| Hours where ramp causes more per MWh than the average | ≥99.60% | 100 MW upward ramp |
| Hours where LME misstates the ramp by >10% | 15-21% at 100 MW; 60-83% at 1 GW (42% in July) | by month |
| Units modelled | 682 fossil units | EPA-reported, 2025 |

## Methodology

A copper-plate merit-order model: each hour, committed fossil units are stacked by emission rate
with their measured monthly emission rates and heat rates, and the change in total emissions from a
finite upward or downward ramp is computed (the "directional carbon intensity"). This is compared
with the locational marginal emission rate (the derivative at zero ramp), with the hourly regional
average used for location-based Scope 2, and with PJM's published five-minute marginal emission
signal for an Ashburn node. Imports, exports and North Carolina units are omitted; nuclear and
renewables are treated as non-responding. Code and derived results are on Zenodo
(doi 10.5281/zenodo.24074188).

## Limitations and conflicts

Preprint, not peer reviewed. Funded by Hong Kong Polytechnic University and the Hong Kong Research
Grants Council; authors declare no competing interests and state that Claude (Anthropic) was used to
draft and edit the manuscript. No transmission network: the authors say the model cannot reproduce
the negative and intermediate marginal rates in 20.67% to 28.72% of PJM's published intervals, and it
places 45-49% of hours in a coal-marginal state against PJM's 21-28%, so absolute shares are those of
a merit-order fleet, not of PJM's dispatch. Short-run only: it holds the fleet fixed, so it does not
capture new generation built for data-centre load (the long-run question EPRI addresses in 039). One
emission rate per unit per month. One year, one interconnection. Not specific to AI load.

## Relation to existing corpus

Quantifies the short-run consequential side of the README gap on marginal emissions. EPRI's
capacity-expansion estimate of 0.3-0.4 tCO2/MWh for added US data-centre demand (039) is a long-run
national model; this paper's 0.65-0.69 tCO2/MWh is a short-run, fixed-fleet, PJM-only figure, so the
two differ by boundary and time horizon, not necessarily in substance. Guidi et al.'s 314 gCO2/kWh
(030) is an attributional balancing-authority average for hyperscale sites, a third quantity. The
under-declaration found here applies equally to location-based totals in corporate reports (028,
029).

---
Retrieved: 2026-12-10
Search: arXiv API search_query=abs:"data center" AND abs:"marginal emissions", sortBy=submittedDate (returned 2611.12056 among 5 results); PDF v1 extracted with pdftotext -layout
