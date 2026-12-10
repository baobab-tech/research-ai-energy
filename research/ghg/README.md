# GHG Emissions

36 excerpts on the greenhouse-gas footprint of AI and data centres: training, inference, embodied
hardware, marginal emissions of added load, and the totals published by agencies and operators.

[Full index](_index.md)

## Established figures

| Quantity | Value | Boundary | Status | Source |
|---|---|---|---|---|
| Global data-centre electricity, 2025 | 485 TWh; ~950 TWh by 2030 | all data centres; AI not separable | estimate; projection | [024](024-iea-2026-key-questions-energy-ai.md) |
| Global data-centre CO2 | 180 Mt (2025 report); ~350 Mt by 2035 (2026 update, up from ~300 Mt) | electricity supply only | estimate; projection | [023](023-iea-2025-energy-and-ai-datacentre-electricity.md), [024](024-iea-2026-key-questions-energy-ai.md) |
| US data-centre electricity, 2024 | 192 TWh, 4.7% of national | LBNL bottom-up | estimate | [datacenters/016](../datacenters/016-lbnl-2026-us-dc-energy-2025-update.md) |
| AI-specific emissions, 2025 | 32.6 to 79.7 MtCO2 | operational only; AI share inferred from hardware | model output | [022](022-de-vries-gao-2025-ai-carbon-water-footprint.md) |
| US hyperscale fleet, 403 sites | 81.8 TWh, 25.7 MtCO2 central (21.2 to 31.0 Mt) | location-based, balancing-authority total-output average | estimate | [030](030-guidi-2026-us-hyperscale-carbon-intensity.md) |
| US hyperscale carbon intensity | 314 gCO2/kWh against a 348 g US average | same | estimate | [030](030-guidi-2026-us-hyperscale-carbon-intensity.md) |
| Marginal emission of added load, PJM | 0.65 to 0.69 tCO2/MWh against a 0.35 to 0.36 average | short-run, fixed 2025 fossil fleet | model output | [043](043-shi-yan-2026-pjm-directional-carbon-intensity-ramps.md) |
| Marginal emission of added load, US | 0.3 to 0.4 tCO2 per MWh | long-run capacity expansion, current policy | model output | [039](039-epri-2026-powering-intelligence-marginal-emissions.md) |
| Per-query energy, ChatGPT and Codex | 0.33 Wh median, 2.7 Wh 90th percentile, 2.9 Wh mean | July 2026; metered site IT energy allocated by tokens, idle capacity included, × PUE | measurement with allocation | [033](033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md) |
| Per-query emissions, ChatGPT and Codex | 0.15 gCO2e median, 1.5 g mean | US sites, hourly location-based; 89% lower market-based at Google sites | measurement with allocation | [033](033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md) |
| Per-query energy, modelled | 0.31 Wh median, IQR 0.16 to 0.60 | full node, 8xH100 FP8, PUE-inclusive | estimate | [026](026-oviedo-2026-per-query-inference-energy.md) |
| Per-question energy, open models | 0.058 to 4.26 Wh | single A100, device counters, no PUE | derived from measurement | [019](019-dauner-2025-energy-costs-communicating-ai.md) |
| Per response, Mistral Large 2 | 1.14 gCO2e, 400 tokens | lifecycle, location-based, user devices excluded | developer LCA | [037](037-mistral-2025-large2-lifecycle-assessment.md) |
| Agentic session, per model | 2.3 Wh (GPT-5 nano) to 88.0 Wh (Kimi K3); Fable 5 76.2, Haiku 4.5 5.3 | total facility energy; same token budget for all | estimate for closed models, measurement for open | [047](047-jegham-2026-cleer-per-session-energy-closed-models.md) |
| Embodied per TPU chip | 386 to 692 kgCO2e | cradle-to-grave, six-year life; operational 70 to 90% of lifetime | first-party LCA | [027](027-schneider-2025-tpu-lifecycle-embodied-emissions.md) |
| Embodied per GPU baseboard | 1,312 kgCO2e (HGX H100, 8 GPUs); 2,274 (HGX B200) | cradle-to-gate; no use phase or end of life | ISO 14067 PCF | [041](041-nvidia-2025-hgx-h100-b200-product-carbon-footprint.md) |
| Advanced logic wafer | ~1,600 kgCO2e per N2 wafer | industry-average grid | model output | [042](042-imec-2025-n2-wafer-carbon-footprint.md) |
| Foundry total, TSMC 2025 | 49.63 MtCO2e, 73% Scope 3; Scope 1 0.0026 tCO2e per 12-inch-equivalent wafer mask layer | company inventory, site grid factors for Scope 2 | corporate disclosure, DNV-verified | [046](046-tsmc-2026-sustainability-report-fy25-wafer-emissions.md) |
| Foundry product footprint change, 2023-2025 | −46.5% at ≤7nm fabs; −8.8% at >7nm | ISO 14067 cradle-to-gate per wafer | corporate disclosure | [046](046-tsmc-2026-sustainability-report-fy25-wafer-emissions.md) |
| Grok 4 training | 72,816 tCO2e (AI Index) to ~154,000 tCO2e (Epoch) | final run only | outside estimates | [032](032-epoch-2026-grok4-training-emissions.md) |
| Open-model training, aggregate | ~60,000 ± 24,000 tCO2e | 5,227 Hugging Face models over 5,000 downloads | estimate | [045](045-wang-2026-hugging-carbon-open-model-training-emissions.md) |

## Reading these numbers

**Average and marginal intensity answer different questions.** Guidi et al. attribute US hyperscale
load the average output of its balancing authorities, 314 gCO2/kWh, slightly below the national
average ([030](030-guidi-2026-us-hyperscale-carbon-intensity.md)). Cite the published version: the
arXiv preprint's higher intensity and totals came from code that used combustion plants only,
which the published Peer Review File documents and the authors withdrew. Added load in PJM causes
roughly twice the regional average ([043](043-shi-yan-2026-pjm-directional-carbon-intensity-ramps.md)),
and EPRI's national model puts it at 0.3 to 0.4 t/MWh
([039](039-epri-2026-powering-intelligence-marginal-emissions.md)). The three figures differ by
method and horizon.

**No operator discloses AI-specific emissions.** The 2025 AI estimate is built on the IEA's
hardware-based model, which rests on proprietary datasets; its floor is 2.4x below its ceiling,
and the "80 million tonnes" in circulation is the ceiling
([022](022-de-vries-gao-2025-ai-carbon-water-footprint.md)).

**Corporate totals depend on the Scope 2 method.** Google reports 14.5 MtCO2e for 2025 while its
location-based Scope 2 alone is 15.1 Mt ([028](028-google-2026-environmental-report-accounting-gap.md)).
Microsoft's FY25 total of 21.1 Mt rose 26%, largely because it stopped buying short-term unbundled
certificates from existing projects ([029](029-microsoft-2026-sustainability-report-fy25.md)).
Meta's net 11.8 Mt rose 45%, 74% of it capital goods; on location-based Scope 2 the total is 21.7 Mt
([035](035-meta-2026-sustainability-report-fy25-emissions.md)). Company comparison is in
[`/research/washing/`](../washing/).

**A median hides the tail.** OpenAI's mean query, 2.9 Wh, is about nine times its median and
above its 90th percentile ([033](033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md)).
The report publishes three points of the distribution and no breakdown by model or task. The
Sustainable AI Group fits a log-normal curve through the median and 90th percentile and finds the
top tenth of queries would average about 24 Wh and carry 84% of energy
([034](034-saig-2026-openai-report-median-skew-cleer.md)). That is a model output; it reproduces
from SAIG's stated assumption. Whatever the shape, OpenAI's three figures alone give the top tenth
at least 57% of energy: the lightest 90% can contribute no more than 0.5 × 0.33 + 0.4 × 2.7 =
1.25 Wh of the 2.9 Wh mean (arithmetic done here). SAIG's comparison of its own CLEER estimates
with OpenAI rests on an IT median of 0.28 Wh that the report does not contain; the report gives
0.25 Wh.

**Per-query figures do not share a boundary.** OpenAI's 0.33 Wh covers every inference request
behind one interaction, multimodal work and all idle capacity at the site
([033](033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md)). The 0.31 Wh of
[026](026-oviedo-2026-per-query-inference-energy.md) models one text request on 8xH100; OpenAI
states the two are not directly comparable. Dauner's range excludes PUE
([019](019-dauner-2025-energy-costs-communicating-ai.md)). EPRI's "10x a Google search" (2.9 Wh
against 0.3 Wh) is a citation of a 2023 estimate, not an EPRI measurement
([038](038-epri-2024-powering-intelligence-chatgpt-query-10x.md)). Google's 2026 report restates
its May 2025 Gemini median (0.24 Wh) without new data
([028](028-google-2026-environmental-report-accounting-gap.md); figures at
[water/017](../water/017-google-2025-gemini-water-measurements.md)). Per-query energy at OpenAI fell
27% from March to July 2026 while no fleet total was published, so the decline says nothing about
absolute consumption.

**Per-model session figures are estimates.** CLEER
([047](047-jegham-2026-cleer-per-session-energy-closed-models.md)) gives 76.2 Wh for a Claude Fable 5
agentic session, 14x Claude Haiku 4.5; Fable 5's match confidence is 0.133, in the schema's
"extrapolated" band, and nearly two-thirds of its proxy weight is Kimi K3. Closed models are
projected from latency; open models are measured at batch 384 on chosen GPUs. The carbon default
of 640 gCO2e/kWh assumes behind-the-meter gas; the December 2026 accounting document sets its grid
default at 0.43 kgCO2e/kWh. Vals ([048](048-vals-2026-open-model-task-footprint-ecologits.md)) gives
169.5 Wh for a 10-turn Kimi K3 conversation on an assumed H100 16-bit stack, against CLEER's 2.25 Wh
for a short chat session; the workloads and hardware differ, so the levels are not comparable. The
two agree on the Kimi K3 to GLM-5.2 ratio (3.4x against 3.0x).

**Efficiency ratios carry an electricity-accounting term.** TPU v4's 18.3x lower CO2e decomposes
as 2.85x energy times a 6.4x ratio between the IEA global grid average and Google's market-based
Oklahoma factor ([015](015-tpu-v4-energy-efficiency-numbers.md)).

**Training figures for undisclosed runs disagree by 2x.** The AI Index does not publish its Grok 4
derivation, so the gap with Epoch cannot be located ([032](032-epoch-2026-grok4-training-emissions.md)).
Mistral's 20.4 ktCO2e for Large 2 is dated after 18 months of use, and the source does not say
whether inference is inside it ([037](037-mistral-2025-large2-lifecycle-assessment.md)). OpenAI's
amortised pretraining figure, 2.43 Wh per query for one model, is unfinished and the authors
advise against adding it to inference ([033](033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md)).

**China's data-centre totals are not usable.** The 1,090-site panel's emissions and electricity
imply 0.065 kgCO2/kWh, and its city-level AI effect is 80% of the national total
([044](044-wang-fang-liu-2026-china-ai-data-centre-operational-emissions.md)).

## Comparisons that need their counterfactual read

The claim that AI emits 130 to 1,500x less CO2e per page than a human
([013](013-tomlinson-2024-ai-vs-human-emissions-comparison.md)) charges the writer a pro-rata share
of a national per-capita footprint across all 8,760 hours of the year; the writer emits the same
whether writing or not. The paper's own inputs yield 82x to 875x.

Reported Green AI savings of 13% to 115% ([016](016-verdecchia-2023-green-ai-systematic-review-savings.md))
come from 27 of 98 studies, each against its own baseline; the median is 53% and 115% is one outlier.

## Embodied against operational

Google's TPU LCA puts operational at 70 to 90% of lifetime emissions
([027](027-schneider-2025-tpu-lifecycle-embodied-emissions.md)). NVIDIA's HGX H100 baseboard is
1,312 kgCO2e cradle-to-gate, about 164 kg per GPU if divided evenly, with HBM the largest share
([041](041-nvidia-2025-hgx-h100-b200-product-carbon-footprint.md)); it gives no use phase, so no
embodied-against-operational split. The claim that embodied emissions "eclipse" operational
([020](020-rozycki-2025-energy-aware-ml-models-review.md)) inherits Patterson et al.'s ballpark
comparison of all smartphones, PCs and servers shipped in 2021 (about 1.35 billion smartphones)
against operational ML, training and inference; it does not bear on data-centre accelerators.
User terminals and networks carry 45% of the carbon of Stable Diffusion run as a service
([006](006-berthelot-2025-environmental-impact-genai-services.md)).

Pre-training BERT-base cost 368.0 kWh, equal to 392 MNLI-scale or 45,109 RTE-scale fine-tunings
([017](017-wang-2023-bert-finetuning-energy-carbon.md)); the source gives no count of fine-tunings,
so it supports no aggregate claim.

## Gaps

- Foundry-disclosed carbon footprint per wafer by node. TSMC publishes ISO 14067 per-wafer figures by node ([046](046-tsmc-2026-sustainability-report-fy25-wafer-emissions.md)), but the extracted chart cannot be read node by node; the per-node figure held is imec's model ([042](042-imec-2025-n2-wafer-carbon-footprint.md)). Samsung reports intensity per sales only.
- Full lifecycle of a GPU accelerator, including use phase and end of life. NVIDIA publishes cradle-to-gate only.
- Measured agentic and multi-turn energy on a production system. The session figures in [047](047-jegham-2026-cleer-per-session-energy-closed-models.md) and [048](048-vals-2026-open-model-task-footprint-ecologits.md) are modelled, and OpenAI's query measurement gives no breakdown by task.
- Provider measurements exist for Gemini and ChatGPT only; every other closed-model figure is a third-party estimate. OpenAI publishes three points of its distribution and no fleet total.
- A measured marginal emission factor for data-centre load. Both marginal figures held are model outputs.
- AI-specific emissions from any operator.
- Water per session in CLEER, and Vals' hardware and grid inputs.
