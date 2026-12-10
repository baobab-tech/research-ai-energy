# EPRI's "ChatGPT query uses 10x a Google search" (2.9 Wh against 0.3 Wh) is a citation of de Vries 2023, not an EPRI measurement

**Topic:** GHG — per-query energy; provenance of a widely repeated comparison
**Source:** Electric Power Research Institute (EPRI), *Powering Intelligence: Analyzing Artificial Intelligence and Data Center Energy Consumption*, white paper 3002028905, 2024
**Type:** agency report (independent non-profit utility research institute; white paper)
**URL:** https://www.wpr.org/wp-content/uploads/2024/06/3002028905_Powering-Intelligence_-Analyzing-Artificial-Intelligence-and-Data-Center-Energy-Consumption.pdf ; product page: https://www.epri.com/research/products/3002028905
**Published:** 2024-05

## Finding

EPRI states that "at 2.9 watt-hours per ChatGPT request, AI queries are estimated to require 10
times the electricity of traditional Google queries, which use about 0.3 Wh each". Every figure in
that passage, and in its Figure 10, carries a single reference, [47]: de Vries (2023), "The Growing
Energy Footprint of Artificial Intelligence", *Joule*. The passage also reports 3.96 Wh per BLOOM
request, 6.9 to 8.9 Wh for a hypothetical AI-powered Google search, and SemiAnalysis's 80 GWh per
day (29.2 TWh per year) for LLMs in every Google search. EPRI's own work in the report is
state-level load scenarios to 2030; it measured nothing per query. EPRI's February 2026 update
calls the tenfold comparison "an early rule of thumb" that "is increasingly outdated".

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Electricity per ChatGPT request | 2.9 Wh | secondary; cited to de Vries 2023; boundary not stated by EPRI |
| Electricity per Google search | ~0.3 Wh | secondary; same citation |
| Ratio | ~10x | EPRI's statement; 9.7x from its own two figures |
| Electricity per BLOOM request | 3.96 Wh | secondary; same citation |
| AI-powered Google search | 6.9-8.9 Wh | secondary; New Street Research and SemiAnalysis scenarios via de Vries |
| LLMs in every Google search | 80 GWh/day, 29.2 TWh/yr (SemiAnalysis); 62.4 GWh/day, 22.8 TWh/yr (New Street Research) | hypothetical full-deployment scenarios |

## Methodology

None for these figures. They are reproduced from reference [47], de Vries, *Joule* 7, 2191-2194
(Crossref: DOI 10.1016/j.joule.2023.09.004, volume 7 issue 10, 2023; EPRI's reference list gives
"7(1)"). The de Vries commentary could not be retrieved in this pass (cell.com and the VU Amsterdam
repository returned bot-verification pages), so the derivation of 2.9 Wh and 0.3 Wh inside it is
not checked here. EPRI's report itself is a scenario analysis of US data-centre load growth to 2030
using public data and expert input.

## Limitations and conflicts

EPRI is funded by its member utilities, which have a commercial interest in load growth forecasts;
this bears on the scenarios more than on the cited per-query figures. The per-query figures carry
no system boundary, no statistic (median or mean), no model version and no date of measurement in
the EPRI text. They describe early-2023 conditions. The copy retrieved is a third-party-hosted PDF
(Wisconsin Public Radio) bearing an EPRI download watermark; the EPRI product page resolves but the
PDF sits behind its download flow.

## Relation to existing corpus

The 2.9 Wh against 0.3 Wh pair also appears secondhand in
[narrative/020](../narrative/020-ai-wastewater-treatment-limits-2025.md). OpenAI's first-party
measurement ([033](033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md)) gives a mean of
2.9 Wh and a median of 0.33 Wh per ChatGPT/Codex query in July 2026; the matching mean is a
numerical coincidence across a different boundary, period and workload. Measured and modelled
medians in [026](026-oviedo-2026-per-query-inference-energy.md) (0.31 Wh) and
[water/017](../water/017-google-2025-gemini-water-measurements.md) (0.24 Wh) sit near the 0.3 Wh
search figure. EPRI's 2026 update is [039](039-epri-2026-powering-intelligence-marginal-emissions.md).

---
Retrieved: 2026-12-10
Search: Serper web, "EPRI 3002028905 Powering Intelligence pdf"; PDF read with pdftotext -layout (pp. 15-16, references); Crossref check on 10.1016/j.joule.2023.09.004; Unpaywall and Jina on cell.com and research.vu.nl returned bot-verification pages
