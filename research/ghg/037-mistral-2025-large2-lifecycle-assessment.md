# Mistral Large 2 lifecycle: 20.4 ktCO2e reported for training to January 2025 after 18 months of use; 1.14 gCO2e per 400-token Le Chat response

**Topic:** GHG — model lifecycle assessment; training totals; per-response inference; embodied hardware share
**Source:** Mistral AI, with Carbone 4 (LCA consultancy) and ADEME (French ecological transition agency); peer review by Resilio and Hubblo, 2025
**Type:** corporate disclosure (summary of a commissioned LCA; full report not public)
**URL:** https://mistral.ai/news/our-contribution-to-a-global-environmental-standard-for-ai/ ; Carbone 4 note and infographic: https://carbone4.com/en/news/ia-generative-mission-mistral-ai
**Published:** 2025-07

## Finding

Mistral reports, under the heading "the environmental footprint of training Mistral Large 2", that
as of January 2025 "and after 18 months of usage" the model had generated 20.4 ktCO2e, 281,000 m3 of water consumed and 660 kg Sb eq of abiotic resource depletion. The
marginal inference impact of a 400-token Le Chat response, excluding user terminals, is 1.14
gCO2e, 45 mL of water and 0.16 mg Sb eq. Across the lifecycle, "model training & inference"
(electricity and water use of servers and support equipment) accounts for 85.5% of GHG emissions
and 91% of water; hardware embodied impacts account for 11% of GHG and 61% of materials depletion.
The LCA uses a location-based electricity method.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| GHG, Large 2, labelled "training" | 20.4 ktCO2e | to January 2025, after 18 months of use; whether inference is included is not stated; GWP100; location-based electricity |
| Lifecycle water, Large 2 | 281,000 m3 | Water Consumption Potential (consumption) |
| Lifecycle resource depletion | 660 kg Sb eq | ADP |
| GHG per 400-token Le Chat response | 1.14 gCO2e | marginal inference; includes upstream hardware share; excludes user devices |
| Water per 400-token response | 45 mL | as above |
| Share of GHG: training and inference electricity | 85.5% | lifecycle phase split (infographic) |
| Share of GHG: hardware embodied | 11% | server manufacture, transport, end of life |
| Share of GHG: end-user equipment | 3% | phase 6 |
| Share of GHG: model conception, DC construction, network | <1% each | phases 1, 2, 5 |
| Share of water: training and inference | 91% | hardware embodied 5% |
| Share of materials: hardware embodied | 61% | training and inference 29% |
| Per-query electricity | not reported | — |

## Methodology

Lifecycle assessment carried out by Carbone 4 for Mistral with ADEME support, following AFNOR's
Frugal AI methodology and stated as compliant with the GHG Protocol Product Standard and ISO
14040/44. Seven phases are assessed: model conception, data-centre construction, hardware embodied
impacts, training and inference electricity and water, network traffic, end-user equipment, and
downstream enabled impacts (not assessed). Indicators are GWP100, Water Consumption Potential and
Abiotic Depletion Potential. Electricity emissions use a location-based approach and include
non-GPU loads (CPUs, cooling). The 400-token figure is described as the "marginal impacts of
inference". Mistral states GPU embodied impacts "had to be approximated" because no reliable GPU
life-cycle inventory exists. Resilio and Hubblo peer-reviewed the study.

## Limitations and conflicts

Commissioned and published by the model developer; the consultancy was paid by Mistral. The full
LCA report, inventory data, data-centre locations, PUE, grid factors, inference volumes and
per-query energy are not published, so no figure can be recomputed. The 20.4 ktCO2e is labelled as training
but dated "after 18 months of usage"; the summary does not say whether inference over that period
is inside it. The phase shares come from the infographic and are not split
between training and inference. GPU embodied emissions are estimated, not supplier data; Carbone 4
names NVIDIA's lack of disclosure as the limit. The claim that impacts scale roughly with model
size ("10 times bigger" giving an order of magnitude more) is stated without the benchmark data.

## Relation to existing corpus

The only developer-published model LCA held. Its 11% embodied share sits inside the 10-30% implied
by Google's TPU LCA ([027](027-schneider-2025-tpu-lifecycle-embodied-emissions.md)), which puts
operational at 70-90%. Its 1.14 gCO2e per response is location-based and includes embodied share,
against OpenAI's location-based, electricity-only 0.15 gCO2e median query
([033](033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md)) and Google's market-based
0.03 gCO2e ([water/017](../water/017-google-2025-gemini-water-measurements.md)). The 45 mL figure
is cited secondhand in [water/027](../water/027-sharma-2026-water-cost-of-intelligence-boundary.md).

---
Retrieved: 2026-12-10
Search: Serper web, "Mistral AI lifecycle analysis Large 2 Carbone 4 ADEME" and "mistral.ai our contribution to a global environmental standard for AI"; page fetched via Jina; infographic image downloaded from carbone4.com and read
