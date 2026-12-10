# In EPRI's US model, the same corporate clean-electricity demand cuts 10.7 Mt CO2 a year under today's annual national matching and 76.4 Mt under hourly matching in fine grid zones

**Topic:** Greenwashing evidence — consequential effect of annual versus hourly and deliverable matching of energy attribute certificates
**Source:** Daniel Livengood, Arin Kaye, Nils Johnson, John Bistline, Aranya Venkatesh, Bailie Neary, Adam Diamant, "Evaluating Proposed Spatiotemporal Matching for Scope 2 Market-based Accounting: emissions, cost, and policy tradeoffs for hourly matching and tighter geographic constraints", arXiv 2610.22022 (v1)
**Type:** preprint
**URL:** https://arxiv.org/abs/2610.22022
**Published:** 2026-10

## Finding

EPRI researchers used the US-REGEN capacity-expansion model to compare voluntary clean-electricity procurement equal to 10% of commercial and industrial load in every region from 2030, under five accounting designs, against a counterfactual with the same total demand and no procurement. Under the current GHG Protocol design (national boundary, annual volumetric matching), the procurement reduces US power-sector CO2 by 10.7 Mt a year in 2035 in the Reference Technology case. Under hourly matching it reduces emissions by 36.0 Mt with interconnection-wide zones, 64.3 Mt with six ISO-level zones and 76.4 Mt with 16 fine grid zones. Broadening zones from Fine to Broad cuts the consequential reduction by 16% and the certificate price by nearly 50%; moving to interconnections cuts the reduction by 53% and the price by 74%. The same certificate volume therefore delivers roughly seven times the modelled system-level abatement under the strictest design as under the current rules.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Consequential CO2 change, current GHGP design (national, annual) | −10.7 Mt/yr | US, 2035, Reference Technology, model output |
| Hourly, Interconnection zones | −36.0 Mt/yr | same |
| Hourly, Broad (6 ISO-level zones) | −64.3 Mt/yr | same |
| Hourly, Fine (16 grid regions) | −76.4 Mt/yr | same |
| Limited Technology (no CCS), current design → Fine | −6.1 → −69.1 Mt/yr | US, 2035, model output |
| Fine → Broad zones | consequential reduction −16%; EAC price nearly −50% | national, Reference Technology |
| Fine → Interconnection zones | consequential reduction −53%; EAC price −74% | national, Reference Technology |
| National EAC price range | $20/MWh (Fine, Reference) to $38/MWh (Fine, Limited Technology) | model output |
| Procurement level | 10% of annual C&I load per region from 2030 | scenario assumption; existing procurement assumed met by existing resources |
| Ratio, Fine hourly to current design | ~7.1x | this excerpt's arithmetic, 76.4 ÷ 10.7 |

## Methodology

Model output, not measurement. US-REGEN co-optimises capacity expansion and dispatch over 120 representative hours that preserve chronology. Scenarios vary spatial boundary (national, interconnection, six broad zones, 16 fine zones), temporal matching (annual only for the national case, hourly for the rest) and technology costs (Reference, Limited without CCS, Optimistic). Consequential impact is the difference in system generation and emissions against a counterfactual with equal total demand and no voluntary procurement. The authors show how annual, wide-area matching lets procurement claim clean generation that state policies would build anyway, which counts as an attributed reduction but not a consequential one. In the Reference case the model meets new clean-electricity demand largely with natural gas with CCS.

## Limitations and conflicts

Funding: "This work was made possible through an unrestricted gift from Amazon," with the authors stating they retained full editorial independence. Amazon opposed mandatory hourly matching in the GHG Protocol consultation (`research/washing/024-influencemap-2026-ghgp-scope2-lobbying.md`); the results nonetheless favour stricter matching on emissions grounds. Six authors are at EPRI and one (Bistline) at Watershed Technology, which sells carbon-accounting services. The study holds certificate demand fixed and does not model demand response to higher prices, which the authors name as the main omission: if buyers exit at higher prices, the abatement advantage of strict rules shrinks. It treats CCS-equipped gas as qualifying clean electricity. Results are for one modelled year and US regions only. Preprint, not peer-reviewed; arXiv v1 confirmed via DataCite.

## Relation to existing corpus

Provides a system-level counterpart to WattTime's single-company consequential estimate for Meta (`research/washing/021-watttime-2025-meta-carbon-matching.md`) and to the attributional recomputation in `research/washing/025-bjorn-2025-stricter-scope2-rules.md`. Bears on the GHG Protocol's choice between Method 1 and Method 2 (`research/washing/029-ghgp-2026-scope2-dual-method-direction.md`). Bistline is also lead author of the Watershed framework in `research/washing/031-watershed-2026-ai-emissions-framework-dual-reporting.md`.

---
Retrieved: 2026-12-10
Search: OpenAlex search "scope 2 market-based location-based data center", filter from_publication_date:2026-08-01; PDF https://arxiv.org/pdf/2610.22022 text-extracted; DataCite record 10.48550/arxiv.2610.22022 confirmed title and authors
