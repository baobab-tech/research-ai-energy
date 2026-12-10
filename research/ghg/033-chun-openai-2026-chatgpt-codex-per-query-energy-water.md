# OpenAI reports 0.33 Wh, 0.002 mL on-site water and 0.15 gCO2e for the median ChatGPT or Codex query in July 2026, with a mean of 2.9 Wh that sits above the 90th percentile

**Topic:** GHG emissions; per-query inference energy, direct and indirect water, and emissions from a frontier provider's own fleet data
**Source:** Steven Chun, Robert Donnelly, Ali Mohammad, Renaud Gaubert (OpenAI), *Inference Water and Energy Use*, 2026
**Type:** corporate disclosure (company technical report; not peer reviewed)
**URL:** https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf
**Source note:** summary post: https://openai.com/index/how-much-water-and-electricity-does-ai-use/
**Published:** 2026-12

## Finding

OpenAI sampled 0.1% of ChatGPT and Codex queries from July 2026 and allocated metered site energy
to them. The median query used 0.33 Wh in total, of which 0.25 Wh was IT energy; the mean was
2.9 Wh and the 90th percentile 2.7 Wh. On-site water consumption was 0.002 mL at the median and
0.97 mL at the mean. For US sites, generating the electricity consumed a median 0.91 mL of water
(0.55 mL with hydropower assigned no water) and emitted a median 0.15 gCO2e, location-based. The
report states that power users "working on longer and harder tasks" pull the mean above the 90th
percentile, and that the median is "most representative of most users".

## Key Data

| Metric | Median | 90th pct | Mean | Boundary / method |
|--------|--------|----------|------|-------------------|
| Total energy per query | 0.33 Wh | 2.7 Wh | 2.9 Wh | Site IT energy × site or regional PUE; includes CPUs, memory, networking, spare capacity and machines under validation or repair |
| IT energy per query | 0.25 Wh | 2.5 Wh | 2.5 Wh | Monthly site IT energy, allocated by GPU energy share, then by active tokens |
| Direct (on-site) water | 0.002 mL | 1.0 mL | 0.97 mL | Consumptive; IT energy × WUE or utility bills; all sites |
| Indirect water, hydro allocated | 0.91 mL | 11 mL | 11 mL | US sites only; Water IMPACT hourly factors by balancing authority |
| Indirect water, hydro at zero | 0.55 mL | 4.9 mL | 5.7 mL | Same, with no water assigned to hydropower |
| Emissions | 0.15 g CO2e | 1.5 g | 1.5 g | US sites only; hourly location-based factors from Electricity Maps |

| Other metric | Value | Boundary / method |
|--------|-------|-------------------|
| Market-based against location-based emissions | 89% lower | Google Cloud sites only, from Google's customer reporting |
| Indirect against direct water | "roughly five to nine times larger" | US sites only; the table's all-site direct figures cannot reproduce the ratio |
| Pretraining, amortised | 2.43 Wh per query as of 2026-10-07 | One recent flagship model; metered energy ÷ lifetime ChatGPT, Codex and API queries so far; falling 34% month on month |
| Pretraining water | "functionally zero" | Closed-loop site |
| Change, March to July 2026 | mean total energy −27%, mean IT energy −27%, mean on-site water −49% | Same CSP reporting; tokens per query rose over the period |
| Token-energy fit | 86% of variance in GPU energy explained by active tokens | Regression controlling for model family and GPU count |
| Coverage | over 27% of inference capacity | Three providers: Google Cloud, Azure, CoreWeave |
| Site-specific WUE | 24% of data by compute capacity | The other 76% uses cloud-region averages |
| Excluded API traffic | under 10% of token volume | By token share |

The ratio of median total to median IT energy is 1.32. That is arithmetic done here. The two
medians come from separate distributions and need not describe the same query, so 1.32 is not a
fleet PUE; the report gives none.

## Methodology

Measured site totals, allocated by model. Each provider reported monthly site-level IT energy
from facility meters, with site-specific or provider-regional PUE and WUE. OpenAI observed hourly
GPU energy for each inference engine and split it across the requests that engine served in that
hour, in proportion to active tokens (uncached context tokens plus generated tokens, reasoning
included). Each request's GPU energy was scaled up by the site's ratio of IT energy to active GPU
energy, which assigns all idle and unavailable capacity at the site to the requests served there.
A query is one user interaction and every inference request made to answer it, across text, image
and audio models. Codex queries were under-represented in the sample and were upweighted to their
share of overall traffic.

Indirect water applies hourly balancing-authority factors built from 2024 EIA plant data and July
2026 EIA-930 generation and interchange, following Siddik et al. (2024). Emissions apply hourly
location-based factors. Both cover US sites only. The pretraining figure divides metered energy
for one pretraining run by the queries the model has served so far.

## Limitations and conflicts

All four authors work for OpenAI, which ran the analysis on its own product, and the paper
carries no funding statement. The underlying data, query sample and code are not released. Dr
John Bistline of Watershed reviewed the method; the report states he did not see the data or code
and did not verify the results. Energy and water figures come from the cloud providers, so OpenAI
reports their meters, PUE and WUE without independent check.

The headline statistic is the median of a distribution the report states is heavily skewed. Only
three points of it are published. There is no breakdown by model, modality, task or plan, and no
fleet total or query count, so the per-query figures cannot be scaled to OpenAI's total
consumption. The blog post notes that "total use can still grow" while per-query use falls.

The 0.002 mL direct-water median may not be cooling water: footnote 3 states the median query may
have run at a non-evaporative site that reports domestic withdrawals, treated here as
consumption. Where only regional WUE was available, the authors expect an upward bias.

Exclusions: API traffic; post-training and fine-tuning; embodied emissions and water from
servers, chips and construction; on-site and behind-the-meter generation; end-user devices; water
and emissions outside the US. The pretraining figure is an unfinished amortisation over a
denominator that includes API queries, which the inference figures exclude; the authors advise
against adding it to inference. The data cover one month, July, and the authors state they do not
account for seasonal variation.

## Relation to existing corpus

Same order of magnitude as the modelled 0.31 Wh median in
[026](026-oviedo-2026-per-query-inference-energy.md) and Google's 0.24 Wh and 0.26 mL in
[water/017](../water/017-google-2025-gemini-water-measurements.md). The report itself states its
figures are not directly comparable to either: its boundary includes idle compute not deployed
for inference, and its queries include multimodal and multi-request work, where Oviedo et al.
model a single text request. The on-site water medians differ by construction: Google applies a
fleet-average WUE to median energy, while OpenAI takes the median of a per-query distribution
across sites with and without evaporative cooling.

The five-to-nine-fold indirect multiple falls inside the 1.5:1 to 12:1 spread held in the water
folder ([water/README](../water/README.md)), and the drop when hydropower is set to zero matches
the direction in [water/032](../water/032-guidi-dominici-2026-scope1-scope2-water-geography.md).

The mean-to-median gap bears on the test-time scaling estimates in
[frugal/017](../frugal/017-oviedo-2026-production-inference-energy-test-time-scaling.md). A
commentary on this report by the Sustainable AI Group is held at
[034](034-saig-2026-openai-report-median-skew-cleer.md); the same group's model estimates for
closed models, including the GPT-5.5 and GPT-5.6 family, are at
[047](047-jegham-2026-cleer-per-session-energy-closed-models.md), on a per-session boundary for one
model at a time, and an open-model estimate on an assumed H100 stack is at
[048](048-vals-2026-open-model-task-footprint-ecologits.md). The water figures in this report are
also held at [water/053](../water/053-openai-2026-chatgpt-query-direct-indirect-water.md).

---
Retrieved: 2026-12-10
Search: link from https://sustainableaigroup.com/openai-dec2026 (supplied by the user); PDF
downloaded and extracted with `pdftotext -layout`; summary post read via Jina Reader
