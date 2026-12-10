# GHG Emissions Index

34 excerpts. Summary in [README.md](README.md).

| # | Source | Finding |
|---|--------|---------|
| 001 | [Jiang et al., 2024](001-jiang-2024-llm-chatbot-lifecycle-footprint.md) | Eight-phase lifecycle framing for chatbots, with ChatGPT service electricity modelled at up to 7.128 TWh/year |
| 006 | [Berthelot et al., 2025](006-berthelot-2025-environmental-impact-genai-services.md) | Full-service LCA puts one year of Stable Diffusion at 463 t CO2e, with terminals and networks at 45% of it |
| 007 | [Istrate et al., 2024](007-istrate-2024-digital-content-environmental-sustainability.md) | A full-boundary LCA puts data-centre operation at 20-30% of the climate impact of consumer digital services, behind end-user device manufacturing at 32% |
| 012 | [Li et al., 2023](012-li-2023-making-ai-less-thirsty-water-numbers.md) | Carbon-optimal and water-optimal training schedules conflict: siting LaMDA where solar is abundant minimises CO2e and maximises evaporation |
| 013 | [Tomlinson et al., 2024](013-tomlinson-2024-ai-vs-human-emissions-comparison.md) | AI writing emits 130-1500x less CO2e per page than a human, against a baseline that charges the writer a pro-rata share of their entire annual lifestyle footprint |
| 014 | [Chien et al., 2023](014-chien-2023-genai-inference-carbon-reduction.md) | ChatGPT-scale inference modelled at 25x the training emissions of GPT-3, with carbon-aware routing cutting 35% |
| 015 | [Jouppi et al., 2023](015-tpu-v4-energy-efficiency-numbers.md) | TPU v4 in Google Cloud: 2.85x less energy and 18.3x less operational CO2e than a hypothetical on-premise accelerator, with 6.4x of that ratio coming from market-based electricity accounting |
| 016 | [Verdecchia et al., 2023](016-verdecchia-2023-green-ai-systematic-review-savings.md) | Green AI savings across 98 studies: only 27 report a number at all, median 53%, and the often-quoted 115% is a single unexplained outlier |
| 017 | [Wang et al., 2023](017-wang-2023-bert-finetuning-energy-carbon.md) | One BERT pre-training run costs 368 kWh, equal to between 392 and 45,109 fine-tuning runs depending on the task |
| 019 | [Dauner & Socher, 2025](019-dauner-2025-energy-costs-communicating-ai.md) | Measured on one A100: 14 open-weight LLMs span 27.7 to 2,042 gCO2e for the same 1,000 questions, a 74x spread driven by reasoning token output rather than parameter count |
| 020 | [Różycki et al., 2025](020-rozycki-2025-energy-aware-ml-models-review.md) | A narrative review whose claim that embodied emissions "eclipse" operational rests on a single cross-boundary comparison: all IT equipment manufactured worldwide versus ML operations, training and inference |
| 022 | [de Vries-Gao, 2025](022-de-vries-gao-2025-ai-carbon-water-footprint.md) | AI data centres emitted 32.6-79.7 MtCO2 in 2025 — the origin of the "80 million tonnes" figure |
| 023 | [IEA, 2025](023-iea-2025-energy-and-ai-datacentre-electricity.md) | IEA baseline: data centres used 415 TWh in 2024 (1.5% of global electricity), projected to ~945 TWh by 2030 |
| 024 | [IEA, 2026](024-iea-2026-key-questions-energy-ai.md) | IEA 2026 update: data centres consumed 485 TWh in 2025, on track to ~950 TWh by 2030, with CO2 doubling to ~350 Mt by 2035 |
| 026 | [Oviedo et al., 2026](026-oviedo-2026-per-query-inference-energy.md) | Microsoft authors estimate 0.31 Wh per frontier-model query (IQR 0.16-0.60), full-node and PUE-inclusive, and claim public figures are 4-20x too high |
| 027 | [Schneider et al., 2025](027-schneider-2025-tpu-lifecycle-embodied-emissions.md) | First published manufacturing emissions for an AI accelerator: 386-692 kgCO2e embodied per TPU chip over six years; operational still dominates at 70-90% |
| 028 | [Google, 2026](028-google-2026-environmental-report-accounting-gap.md) | Google's reported 2025 footprint is 14.5 MtCO2e, but its location-based Scope 2 alone is 15.1 Mt — the accounting choice hides 12.3 Mt |
| 029 | [Microsoft, 2026](029-microsoft-2026-sustainability-report-fy25.md) | Microsoft FY2025 emissions rose 26% to 21.1 MtCO2e; Scope 2 market-based jumped 10x after it stopped buying unbundled RECs |
| 030 | [Guidi et al., 2026](030-guidi-2026-us-hyperscale-carbon-intensity.md) | 403 US hyperscale data centres drew 68-99 TWh and were attributed 21-31 MtCO2 in one year, at 314 gCO2/kWh against a US average of 348 |
| 031 | [EIA, 2026](031-eia-2026-data-center-electricity-outlook.md) | EIA now models data-centre servers separately: ~7% of US commercial electricity in 2025, rising to 22-33% by 2050 |
| 032 | [Epoch AI / Stanford AI Index, 2026](032-epoch-2026-grok4-training-emissions.md) | Two credible estimates of Grok 4's training emissions differ by 2x (72,816 vs 154,000 tCO2e), and both are 14-30x GPT-4 |
| 033 | [Jegham et al. / Sustainable AI Group, 2026](033-jegham-2026-cleer-per-session-energy-closed-models.md) | CLEER estimates per-session energy for 51 named models: Claude Fable 5 at 76.2 Wh per agentic session, Claude Haiku 4.5 at 5.3 Wh, on an estimate the authors rate "extrapolated" |
| 034 | [Vals AI, 2026](034-vals-2026-open-model-task-footprint-ecologits.md) | Vals estimates a 10-turn chat at 169.5 Wh on Kimi K3 and 10.5 Wh on DeepSeek V4 Flash, using EcoLogits on an assumed H100 16-bit stack |
| 035 | [Meta, 2026](035-meta-2026-sustainability-report-fy25-emissions.md) | Meta's 2025 net emissions rose 45% to 11.8 MtCO2e, 74% of it capital goods; location-based total 21.7 MtCO2e; net-zero 2030 timeframe under re-evaluation |
| 036 | [OpenAI (Chun et al.), 2026](036-openai-2026-chatgpt-codex-per-query-energy-emissions.md) | OpenAI measures a median ChatGPT/Codex query at 0.33 Wh and 0.15 gCO2e, mean 2.9 Wh and 1.5 gCO2e, at a full-site, PUE-inclusive boundary |
| 037 | [Mistral AI, Carbone 4 & ADEME, 2025](037-mistral-2025-large2-lifecycle-assessment.md) | Mistral Large 2 lifecycle: 20.4 ktCO2e reported for training to January 2025 after 18 months of use; 1.14 gCO2e per 400-token Le Chat response |
| 038 | [EPRI, 2024](038-epri-2024-powering-intelligence-chatgpt-query-10x.md) | EPRI's "ChatGPT query uses 10x a Google search" (2.9 Wh against 0.3 Wh) is a citation of de Vries 2023, not an EPRI measurement |
| 039 | [EPRI, 2026](039-epri-2026-powering-intelligence-marginal-emissions.md) | EPRI models each added MWh of US data-centre demand at 0.3 to 0.4 tCO2 under current policy, met mainly by gas |
| 040 | [Watershed (Bistline et al.), 2026](040-watershed-2026-ai-emissions-framework-tiers.md) | One company's $100,000 of frontier-model API use comes to 13.4 tCO2e by spend, 3.6 to 5.2 by tokens and 2.8 to 4.5 from provider data in Watershed's AI emissions framework |
| 041 | [NVIDIA, 2025](041-nvidia-2025-hgx-h100-b200-product-carbon-footprint.md) | One eight-GPU NVIDIA HGX H100 baseboard carries 1,312 kgCO2e cradle-to-gate and an HGX B200 2,274 kgCO2e, with HBM memory the largest share |
| 042 | [imec, 2025](042-imec-2025-n2-wafer-carbon-footprint.md) | imec models an advanced N2 logic wafer at about 1,600 kgCO2e, with electricity (Scope 2) up to 60% of it |
| 043 | [Shi & Yan, 2026](043-shi-yan-2026-pjm-directional-carbon-intensity-ramps.md) | On PJM's 2025 fossil fleet, a data-centre load ramp causes 0.65 to 0.69 tCO2/MWh while location-based reporting assigns it 0.35 to 0.36, leaving 47% to 59% of the caused emission to other consumers |
| 044 | [Wang, Fang & Liu, 2026](044-wang-fang-liu-2026-china-ai-data-centre-operational-emissions.md) | A China panel of 1,090 data centres reports operational emissions rising from 20.5 to 86.2 MtCO2 over 2015-2024 and associates a regional AI index with higher emissions; its electricity and effect-size figures do not reconcile |
| 045 | [Wang et al., 2026](045-wang-2026-hugging-carbon-open-model-training-emissions.md) | Training the 5,227 Hugging Face models with more than 5,000 downloads emitted an estimated 60,000 ± 24,000 tCO2e, with fewer than 0.2% of repositories disclosing any footprint |
