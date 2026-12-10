# OpenAI measures a median ChatGPT/Codex query at 0.33 Wh and 0.15 gCO2e, mean 2.9 Wh and 1.5 gCO2e, at a full-site, PUE-inclusive boundary

**Topic:** GHG — per-query inference energy and emissions; first-party provider measurement of a closed model
**Source:** Steven Chun, Robert Donnelly, Ali Mohammad, Renaud Gaubert (OpenAI), 2026, *Inference Water and Energy Use* (white paper)
**Type:** corporate disclosure (technical white paper; not peer reviewed)
**URL:** https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf ; summary page: https://openai.com/index/how-much-water-and-electricity-does-ai-use/
**Published:** 2026-12

## Finding

OpenAI reports that in July 2026 the median ChatGPT or Codex query used 0.33 Wh of total facility
energy (0.25 Wh IT) and emitted 0.15 gCO2e location-based; the mean query used 2.9 Wh and emitted
1.5 gCO2e. The distribution is skewed by heavy users: the mean is 8.8x the median and exceeds the
90th percentile (2.7 Wh). The boundary allocates all metered IT energy at the sampled inference
sites, including idle, spare and under-repair capacity, then applies PUE. Amortised pretraining for
one recent flagship model adds 2.43 Wh per query as of 2026-10-07, a figure OpenAI says is still
falling and should not be added to inference.

## Key Data

| Metric | Median | 90th pct | Mean | Boundary / method |
|--------|--------|----------|------|-------------------|
| Total energy per query | 0.33 Wh | 2.7 Wh | 2.9 Wh | site IT energy allocated to queries x PUE; July 2026 |
| IT energy per query | 0.25 Wh | 2.5 Wh | 2.5 Wh | before PUE |
| Emissions per query | 0.15 gCO2e | 1.5 gCO2e | 1.5 gCO2e | location-based, hourly Electricity Maps factors; US sites only; grid electricity only |
| Direct (onsite) water | 0.002 mL | 1.0 mL | 0.97 mL | consumption; WUE x IT energy |
| Indirect water | 0.91 mL | 11 mL | 11 mL | US only; gross hydro evaporation; 0.55 / 4.9 / 5.7 mL with hydro at zero |
| Amortised pretraining energy | — | — | 2.43 Wh per query | one flagship model, metered, divided by lifetime queries to 2026-10-07; declining 34% month on month |
| Market-based vs location-based | — | — | 89% lower | Google Cloud sites only, per Google's customer reporting |
| Change in mean energy per query, Mar to Jul 2026 | — | — | -27% | same CSP reporting; mean IT energy also -27% |
| Fleet coverage | — | — | >27% of inference capacity | three CSPs: Google Cloud, Azure, CoreWeave |

## Methodology

Measurement with allocation. OpenAI sampled 0.1% of July 2026 ChatGPT and Codex queries (text,
image and audio), linked each to its inference requests, and allocated each engine's hourly metered
GPU energy to requests in proportion to "active tokens" (uncached input plus generated tokens); a
regression of GPU energy on active tokens explains 86% of variance after model-family and GPU-count
controls. GPU energy is scaled to monthly site IT energy reported by the cloud providers, which
assigns idle and unavailable capacity to served requests, then multiplied by site-specific or
provider-regional PUE. Emissions use hourly average location-based intensities per balancing
authority. Codex is upweighted to match its fleet-wide traffic share. API traffic (under 10% of
tokens) is excluded, as are post-training and fine-tuning. A Watershed scientist reviewed the
methodology without access to data or code; the paper states this was not independent verification.

## Limitations and conflicts

Authored by OpenAI about its own products; self-reported and unaudited, and the underlying records
were not shared with the reviewer. Coverage is 27% of fleet capacity; 76% of water data uses
regional averages. Emissions exclude onsite and behind-the-meter generation, which the paper
assumes is small by analogy to Google's 0.25% onsite share, and exclude all embodied emissions
(servers, construction, end-user devices). Emissions and indirect water cover US sites only. The
pretraining figure is one unnamed model with an unfinished amortisation and an undisclosed query
count. A "query" can include several model calls and multimodal requests, so it is broader than
the single text prompt of other providers. One month (July 2026) is analysed; seasonal variation
is not captured. No absolute fleet electricity or emissions total is given.

## Relation to existing corpus

The second first-party provider measurement of a closed model, after Google's Gemini median of
0.24 Wh ([water/017](../water/017-google-2025-gemini-water-measurements.md)). OpenAI's boundary is
wider (whole-site IT including non-inference idle capacity) and its emissions are location-based
where Google's 0.03 gCO2e is market-based, so the 5x emissions gap is mostly accounting. Its
median sits beside Oviedo's modelled 0.31 Wh ([026](026-oviedo-2026-per-query-inference-energy.md)).
Its mean of 2.9 Wh matches the 2.9 Wh per ChatGPT request EPRI took from de Vries 2023
([038](038-epri-2024-powering-intelligence-chatgpt-query-10x.md)); the coincidence is in the
number only, since that figure was an early-2023 estimate, not a measured mean. The third-party
estimates for GPT models in CLEER ([033](033-jegham-2026-cleer-per-session-energy-closed-models.md))
can now be checked against a first-party distribution, though CLEER's sessions are not single
queries. The water figures from the same paper are held at [water/053](../water/053-openai-2026-chatgpt-query-direct-indirect-water.md); this file holds energy and emissions.

---
Retrieved: 2026-12-10
Search: Serper web, "OpenAI emissions disclosure 2026 scope 2" (past year) returned Watershed blog 2026-12-09, which linked https://openai.com/index/how-much-water-and-electricity-does-ai-use/ (fetched via Jina), which linked the PDF; PDF read in full with pdftotext -layout
