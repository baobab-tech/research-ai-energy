# A China panel of 1,090 data centres reports operational emissions rising from 20.5 to 86.2 MtCO2 over 2015-2024 and associates a regional AI index with higher emissions; its electricity and effect-size figures do not reconcile

**Topic:** GHG — operational (Scope 2) emissions of China's data centres and their statistical association with AI development
**Source:** Yajie Wang, Siqi Fang, Haibin Liu, 2026, "Artificial intelligence raises operational carbon emissions from data centers", *Environmental Science and Ecotechnology* 34, 100789. Affiliations not given in the retrieved text or Crossref; the funding line names a China University of Mining and Technology-Beijing doctoral fund
**Type:** peer-reviewed
**URL:** https://doi.org/10.1016/j.ese.2026.100789 ; full text: https://pmc.ncbi.nlm.nih.gov/articles/PMC13783251/
**Published:** 2026-11

## Finding

The authors estimate purchased-electricity emissions bottom-up for 1,090 Chinese data centres in 162
cities from racks, rack power, IT load rate, PUE and identifiable renewable share, apply provincial
average grid factors, and report national operational electricity rising from 284.74 to 1,327.44
billion kWh and emissions from 20.50 to 86.23 MtCO2 between 2015 and 2024. A double-machine-learning
panel regression then finds a positive association between a composite city AI index and these
emissions, stated as 68.82 Mt per one-standard-deviation increase in the index. The paper's own
figures do not reconcile (see Limitations), so neither the national totals nor the effect size can
be used without the authors' correction.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Operational electricity, national computing infrastructure | 284.74 bn kWh (2015) → 1,327.44 bn kWh (2024) | estimate; rack-based bottom-up from 1,090-centre sample, scenario baseline |
| Operational CO2 (OCECI) | 20.50 Mt (2015) → 86.23 Mt (2024) | modified location-based Scope 2: provincial average grid factors applied after deducting identifiable facility renewable use; excludes on-site fuel, refrigerants, embodied |
| Implied intensity | ~0.065 kgCO2/kWh in both years | my arithmetic: 86.23 Mt ÷ 1,327.44 TWh; 20.50 ÷ 284.74 = 0.072 |
| AI effect, levels | coefficient 1,343.2; 1 SD of AI index ↔ +68.82 Mt; 25th→75th percentile ↔ +14.78 Mt | statistical association, city-year panel, 1,620 observations |
| AI effect, logs | elasticity 0.7982 | 1% higher AI index ↔ 0.80% higher OCECI |
| Spatial spillover | negative at ~150-650 km, positive beyond | spatial regression |
| Sample | 1,090 data centres, 162 prefecture-level cities, 29 provinces | 2015-2024 |

## Methodology

Step 1 multiplies racks × rated rack power × IT load rate × PUE × 8,760 h, minus identifiable
renewable electricity, per facility; step 2 applies the provincial average grid factor from China's
Ministry of Ecology and Environment; step 3 aggregates to cities. Parameters come from provincial
energy-saving assessment reports, operator websites, China IDC Circle and MIIT; low, medium and high
scenarios vary rack power, PUE, load rate, grid factor and supply mix. The AI index is an
entropy-weighted composite of AI enterprise counts, output, R&D, Baidu search indices, industrial
robots and annual-report text. Causal identification uses double machine learning, city and year
fixed effects, and a 1984 fixed-telephone-density instrument.

## Limitations and conflicts

Funded by the Beijing Natural Science Foundation and the Fundamental Research Funds for the Central
Universities (CUMTB doctoral fund); authors declare no competing interests. Internal inconsistencies
found by arithmetic on the paper's figures: (1) 86.23 Mt over 1,327.44 TWh implies ~0.065 kgCO2/kWh,
roughly one-ninth of China's national average grid factor (0.57 kgCO2/kWh for 2022 from the Ministry
of Ecology and Environment; outside this corpus), although the paper applies provincial average
factors; one of the two series is likely off by about a factor of ten. (2) 1,327 TWh would be about
13% of China's 2024 electricity consumption (outside this corpus), far above other estimates of
Chinese data-centre load. (3) The 68.82 Mt per standard deviation is a city-level effect, yet it is
80% of the national total across all 162 cities; a units error in the dependent variable is likely.
The AI index is a socio-economic proxy (enterprise counts, search interest, robots), not compute or
AI workload, so the regression cannot separate AI load from general digital growth; the authors note
the index cannot capture large-model training or intelligent-computing demand. Rack-based estimates
rest on rated power and assumed load rates, not metered consumption.

## Relation to existing corpus

No other China facility panel is held. The direction (AI-linked growth raising data-centre
emissions) agrees with IEA (023, 024), but the levels here are not comparable with IEA's
country estimates until the unit problem is resolved. A macro panel with a proxy AI index has the
weaknesses listed under "Macro panel presented as causal" in `skills/verification.md`.

---
Retrieved: 2026-12-10
Search: OpenAlex search="AI carbon emissions data center", filter from_publication_date:2026-09-01 (returned this paper); Crossref record for 10.1016/j.ese.2026.100789 confirmed title and authors (Yajie Wang; Siqi Fang; Haibin Liu); full text via PMC13783251 (Unpaywall repository location) fetched with r.jina.ai
