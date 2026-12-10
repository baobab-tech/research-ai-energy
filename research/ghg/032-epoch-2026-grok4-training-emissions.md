# Two credible estimates of Grok 4's training emissions differ by 2x (72,816 vs 154,000 tCO2e), and both are 14-30x GPT-4

**Topic:** GHG emissions — training-run emissions for 2025-2026 frontier models and the dispersion between estimates
**Source:** Epoch AI, "What did it take to train Grok 4?"; Stanford HAI, *AI Index Report 2026*
**Type:** dataset / analysis (Epoch); agency-style index report (Stanford HAI)
**URL:** https://epoch.ai/data-insights/grok-4-training-resources
**Source note:** https://spectrum.ieee.org/state-of-ai-index-2026
**Published:** 2025-09-12 (Epoch data insight); 2026-04 (AI Index 2026)

## Finding

No 2025-2026 frontier training run has disclosed emissions, so every figure is an outside estimate, and the two most credible ones for xAI's Grok 4 disagree by a factor of two: Stanford's AI Index puts it at 72,816 tCO2e, Epoch AI at ~154,000 tCO2e (Epoch's own comparison table rounds it to 140,000 t, the figure the AI Index co-director cites). The AI Index does not publish its derivation, so the source of the gap cannot be located. Epoch applies the IPCC AR5 lifecycle factor for natural gas, 0.49 kgCO2e/kWh, on the ground that Colossus "appears to have primarily been powered by mobile natural gas turbine generators" during training. Either figure is an order of magnitude above GPT-4 (5,184 tCO2e) and Llama 3.1 405B (8,930 tCO2e) as estimated in the same AI Index.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Grok 4 compute | 246 million H100-hours | Epoch, from xAI public statements |
| Grok 4 electricity | 310 GWh | 700 W peak x 75% utilisation x 2.03 non-GPU multiplier x 1.2 cooling/power multiplier |
| Grok 4 CO2e — Epoch | ~154,000 t | 310 GWh x 0.49 kgCO2e/kWh (on-site natural gas) |
| Grok 4 CO2e — Stanford AI Index | 72,816 t | Derivation not published |
| Grok 4 water | 750 million L | 158 gal/MWh generation + 1.8 L/kWh data centre |
| Grok 4 cost | ~USD 490 m | H100 rental $1.90-2.20/hr, or depreciation + $0.08-0.20/kWh |
| GPT-4 training | 5,184 tCO2e | AI Index |
| Llama 3.1 405B training | 8,930 tCO2e | AI Index |
| Grok 4 / GPT-4 ratio | 14x (AI Index) to 30x (Epoch) | |
| Emission factor applied by Epoch | 0.49 kgCO2e/kWh | IPCC AR5 lifecycle median for natural gas generation; not a measured Colossus figure |

## Methodology

Epoch's chain is: public xAI statements -> GPU-hours -> peak power at 700 W -> derate to 75% of peak -> multiply 2.03x for non-GPU hardware -> multiply 1.2x for power and cooling overhead -> multiply by an emission factor. Every step is an assumption; none is measured. Epoch propagates uncertainty using log-normal distributions with 90% confidence intervals rather than point estimates, and states that "significant uncertainty" around the GPU-hour input cascades through everything downstream. This is a training-run boundary only: it excludes experiments and failed runs preceding the final run, embodied hardware emissions, and all subsequent inference.

## Limitations and conflicts

Neither figure is from the model developer; xAI has disclosed nothing. Stanford's AI Index co-director Ray Perrault states the Grok estimates "rely heavily on inferred inputs drawn from public reporting (e.g., *Forbes* articles), xAI statements, and other non-verifiable sources." The AI Index does not publish its derivation, which is why the 2x gap with Epoch cannot be adjudicated. Epoch AI states most of its funding comes from grants and donations, the largest listed from Coefficient Giving (formerly Open Philanthropy), and that it also holds contracts with other organisations; it publishes compute estimates used across the field. The 0.49 kgCO2e/kWh factor assumes the gas-turbine configuration persisted through the training run, a point on which reporting is contested; with the AI Index derivation unpublished, how much of the 2x gap it explains cannot be established.

## Relation to existing corpus

The only outside estimate of a 2025 frontier training run in this folder. `research/ghg/037-mistral-2025-large2-lifecycle-assessment.md` gives a developer-reported figure for Mistral Large 2 (20.4 ktCO2e, with the training and usage boundary unstated), and `research/ghg/045-wang-2026-hugging-carbon-open-model-training-emissions.md` estimates open-model training in aggregate. Extends the training-cost line running from `research/ghg/001-jiang-2024-llm-chatbot-lifecycle-footprint.md`. The dispersion here is the counterpoint to 026: per-query inference estimates are converging within an IQR, while training-run estimates for undisclosed runs still differ by 2x.

---
Retrieved: 2026-12-10
Search: Jina Reader on epoch.ai/data-insights/grok-4-training-resources, epoch.ai/about/transparency and spectrum.ieee.org/state-of-ai-index-2026; Serper "AI Index 2026 Grok 4 72,816 OR 72,000 tons CO2 training emissions Perrault" for the AI Index 2026 PDF (IMT Lucca repository copy), extracted locally
