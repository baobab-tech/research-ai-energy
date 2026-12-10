# Watershed's AI emissions framework recommends location- and market-based figures for every AI workload, and warns that selective allocation of clean-energy claims can drive a product's reported emissions to zero

**Topic:** Greenwashing evidence — how AI providers pass Scope 2 accounting to customers; product-level market-based claims
**Source:** John Bistline (lead), Shaena Ulissi, Steven J. Davis, Jonathan Glidden, James Joyce, Mo Li, Jackson Mohsenin, Sangwon Suh; Watershed, "Estimating GHG Emissions from AI Use: Framework for Corporate-Level Measurement"
**Type:** corporate methodology white paper
**URL:** https://cdn.sanity.io/files/3ogo9b9g/production/a5c1f64ca5864e61b47e6384ee4d0ed31bc861f4.pdf
**Published:** 2026-07

## Finding

Watershed's framework states that "no convention exists for how a model provider passes" location- or market-based Scope 2 to an enterprise customer "that is auditably linked to the customer's usage," and recommends that customers report AI emissions on both bases, even though AI use sits in the customer's Scope 3 where the GHG Protocol does not formally endorse market-based accounting. It warns that a credible market-based figure requires clean-electricity claims to be allocated across a provider's workloads "in proportion to consumption rather than selectively assigning to specific products, which could drive a workload's reported emissions toward zero without procuring additional low-emitting resources," and asks providers reporting per-workload market-based factors to disclose the allocation basis. The paper's own example of a dual disclosure is Meta's Llama 3.3 model card: 11,390 tCO2e location-based and 0 tCO2e market-based for training, alongside 7.0 million GPU hours.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Recommended reporting | location-based and market-based, with an optional long-run marginal figure | AI use in customer Scope 3 |
| Llama 3.3 training emissions, location-based / market-based | 11,390 / 0 tCO2e | Meta model card as cited by Watershed; 7.0M GPU hours |
| Illustrative company AI emissions, common benchmark vs most granular tier | 54 vs 3 to 4 tCO2e/yr | Watershed's illustrative calculation |
| Benchmark overstatement of inference energy | 4 to 20x | Watershed citing Oviedo et al. (2026) |
| Training share of a model's footprint | 32% to 56% | depends on training energy and lifetime-usage assumptions |
| Default PUE, unknown provider / hyperscaler | 1.56 / 1.10 | framework defaults; worked examples use US average 1.45 (LBNL 2024) |
| Default grid intensity, unknown region | 341 gCO2e/kWh | US national average |
| Planned US data-centre capacity with behind-the-meter generation | roughly 30%, nearly 75% of it gas | Watershed citing Cleanview (2025) |

## Methodology

A methodology proposal with a comprehensive boundary (inference compute, training, data-centre overhead, host systems, idle and reserved capacity, amortised embodied emissions), a functional unit of kgCO2e per million tokens, and three calculation tiers matched to data availability. The Scope 2 recommendation rests on existing GHG Protocol dual-reporting guidance. The paper notes that behind-the-meter generation, often gas-fired, falls outside grid-average location-based factors, and that its Scope 2 treatment for customers is unsettled. Figures cited from other sources are reported here as Watershed cites them and were not re-pulled.

## Limitations and conflicts

Watershed sells carbon-accounting software and services; the framework was developed with Watershed customers Block and Okta and the non-profit BC3, and with academic contributors from Stanford and Tsinghua. No funding statement appears beyond that authorship. The framework is a proposal, not a standard, and its tier-3 estimates depend on provider disclosure that does not yet exist for most models. The allocation warning is stated as a principle; the paper does not document a case of selective allocation by a named provider. Bistline is also an author of the Amazon-funded EPRI study in `research/washing/030-livengood-2026-spatiotemporal-matching-consequential.md`.

## Relation to existing corpus

Extends the company-level location-versus-market gaps in `research/washing/017` to `022` down to the model and workload level, where a market-based figure of zero is possible. The per-query and per-model energy material it builds on is in `research/ghg/`; Oviedo et al. (2026) is held at `research/frugal/017` and `research/ghg/026`.

---
Retrieved: 2026-12-10
Search: Serper "Watershed AI emissions accounting framework methodology PUE 1.45" → https://watershed.com/blog/ai-emissions-framework (Jina Reader) → white paper PDF, text-extracted
