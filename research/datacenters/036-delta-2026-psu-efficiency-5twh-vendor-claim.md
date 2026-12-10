# Delta Electronics claims a 0.5-point gain in power-supply efficiency would save about 5 TWh and 2 Mt CO2 a year; the figure applies the gain to all of the IEA's projected 2030 data-centre electricity

**Topic:** Data-centre infrastructure — vendor efficiency claims, power conversion
**Source:** Liu, A. (ESG Manager, Americas), Delta Electronics, "Energy Efficiency Frees Up Compute Capacity and Saves Money — and Maybe the Planet", 2026
**Type:** corporate disclosure (vendor marketing article)
**URL:** https://www.delta-americas.com/en-US/news/energy-efficiency-frees-up-compute-capacity-and-saves-money-and-maybe-the-planet
**Published:** 2026-08-21

## Finding

Delta states that if average power-supply efficiency rose 0.5 percentage points, from 94.0% to 94.5%, data-centre electricity would fall by "roughly 5 TWh per year," cutting "about 2 million metric tons" of CO2 a year. The article gives no calculation. The numbers reproduce if the gain is applied to the whole 945 TWh of global data-centre electricity the article quotes for 2030: 945 × (1 − 94.0/94.5) ≈ 5.0 TWh, and 2 Mt / 5 TWh implies 0.4 kgCO2/kWh (both the excerpt author's arithmetic). The claim is therefore a 2030 projection, not a present saving, and it treats all facility electricity, including cooling and other non-IT load, as passing through the power supplies being improved.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Efficiency change | 94.0% → 94.5% average power-supply efficiency | Vendor scenario |
| Electricity saved | ~5 TWh/yr | Vendor claim; no calculation shown |
| CO2 avoided | ~2 Mt/yr | Vendor claim; emission factor not stated |
| Implied base | 945 TWh (2030 global data-centre electricity, quoted in the article) | Matches the IEA *Energy and AI* 2030 base case, not attributed in the article |
| Implied emission factor | 0.4 kgCO2/kWh | Excerpt author's arithmetic |
| Delta's own customer savings | "more than 6.5 TWh of energy in a single year" | Vendor claim; no year, boundary or method |

## Methodology

None stated. The reconstruction above is the excerpt author's and shows the published figures are arithmetically consistent with applying the efficiency gain to total 2030 consumption.

## Limitations and conflicts

Delta sells power supplies and power infrastructure for data centres; the article closes with a sales pitch. Three things inflate the figure relative to what a power-supply upgrade could save. Only IT and power-distribution load passes through the relevant conversion stages, while cooling and other facility load (31% of US data-centre electricity in 2024 per `016-lbnl-2026-us-dc-energy-2025-update.md`) does not. The base is a 2030 projection roughly double current consumption. And a 0.5-point gain at one stage applied fleet-wide assumes every installed supply is replaced. The 6.5 TWh customer-savings claim has no counterfactual or boundary. The article's other statements (New York's moratorium, Utah concerns) are context, not data.

## Relation to existing corpus

A vendor efficiency claim of the kind the folder treats with the same caution as `023-verrus-2026-pue-critique-pux.md`: the arithmetic holds on its own assumptions, and the assumptions carry the result. The 945 TWh base is the IEA's 2030 figure in `../ghg/023-iea-2025-energy-and-ai-datacentre-electricity.md`; the IEA's 2026 outlook raises it to 1,000 TWh (`031-iea-2026-weo-data-centre-electricity-capacity.md`).

---
Retrieved: 2026-12-10
Search: named lead; Serper "Delta Electronics \"5 billion kWh\" OR \"5 TWh\" power efficiency data center 0.5 percentage point" → delta-americas.com article, read via Jina Reader
