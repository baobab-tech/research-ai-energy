# OpenAI Estimates a Median ChatGPT or Codex Query Consumed 0.002 mL On Site and 0.91 mL at Power Plants in July 2026; Means Are 0.97 mL and 11 mL

**Topic:** Water — per-query direct and indirect water, first-party estimate; hydropower allocation
**Source:** Steven Chun, Robert Donnelly, Ali Mohammad, Renaud Gaubert (OpenAI), 2026, *Inference Water and Energy Use* (white paper, dated 9 December 2026)
**Type:** corporate disclosure (technical white paper; not peer reviewed)
**URL:** https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf
**Published:** 2026-12

## Finding

OpenAI estimates per-query water consumption for ChatGPT and Codex in July 2026, reporting median, 90th percentile and mean. Direct (on-site) consumption is 0.002 mL at the median and 0.97 mL at the mean. Indirect water at US power plants is 0.91 mL median and 11 mL mean with gross reservoir evaporation assigned to hydropower, and 0.55 mL median and 5.7 mL mean with hydropower at zero; OpenAI states the true value likely lies between. The authors suspect the 0.002 mL median query ran at a site without evaporative cooling whose reported figure includes domestic water, but count it as consumption.

## Key Data

| Metric | Median | 90th pct | Mean | Boundary / method |
|---|---|---|---|---|
| Direct water | 0.002 mL | 1.0 mL | 0.97 mL | Consumption; request IT energy × site or regional WUE from cloud providers; where consumption against withdrawal could not be verified, the whole amount treated as consumption |
| Indirect water, hydropower gross evaporation | 0.91 mL | 11 mL | 11 mL | US sites only; Water IMPACT method (Siddik et al. 2024), hourly balancing-authority factors from 2024 EIA data applied to July 2026 generation and interchange |
| Indirect water, hydropower at zero | 0.55 mL | 4.9 mL | 5.7 mL | As above |
| Energy per query | 0.33 Wh | 2.7 Wh | 2.9 Wh | Site IT energy including idle capacity × PUE |
| WUE coverage | 24% site-specific monthly; 76% cloud-region averages | | | Weighted by compute capacity; OpenAI expects regional averages bias water upward |
| Fleet coverage | > 27% of inference capacity | | | Three cloud providers (Google Cloud, Azure, CoreWeave) |

## Methodology

A 0.1% sample of July 2026 ChatGPT and Codex queries (text, image, audio) is linked to inference requests; hourly metered GPU energy per engine is allocated to requests by active tokens and scaled to provider-reported monthly site IT energy, then multiplied by PUE (energy) and WUE (direct water). Indirect water applies balancing-authority water factors to each request's hour and region. The paper defines all water figures as consumptive use under the USGS definition. Construction, server manufacturing, end-user devices and API traffic are outside the boundary.

## Limitations and conflicts

Authored by OpenAI about its own product; unaudited. A Watershed scientist reviewed the method without access to data or code, which the paper states was not independent verification. Indirect water covers US sites only while direct water covers all sampled sites, so the two do not share a geographic boundary. One month, July, the peak cooling season in the northern hemisphere. A "query" may include several model calls. Most WUE values are regional averages, and some may be withdrawal. The paper does not mention Altman's June 2025 figure.

## Relation to existing corpus

The energy and emissions findings of the same paper are in `research/ghg/033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md`; this file carries the water findings only. Gives the boundaries that `research/water/047-altman-2025-chatgpt-query-water-claim.md` lacks; the two are for different periods and are not reconciled by OpenAI. Its direct median (0.002 mL) sits far below and its direct mean (0.97 mL) about four times above Google's 0.26 mL on-site median (`research/water/017-google-2025-gemini-water-measurements.md`); Google publishes no mean. Its combined mean (about 12 mL gross hydro) is near Li et al.'s 16.904 mL scope 1+2 US average (`research/water/001-li-2023-making-ai-less-thirsty.md`), which was modelled. Its gross-against-zero hydropower pair repeats the allocation split documented in `research/water/037-masanet-2026-estimating-data-center-water-use-best-practices.md`.

---
Retrieved: 2026-12-10
Search: grep of concurrent corpus files for OpenAI water (research/ghg/033 cites the paper); PDF downloaded from cdn.openai.com and extracted with pdftotext -layout
