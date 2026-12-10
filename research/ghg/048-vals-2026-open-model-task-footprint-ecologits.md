# Vals estimates a 10-turn chat at 169.5 Wh on Kimi K3 and 10.5 Wh on DeepSeek V4 Flash, using EcoLogits on an assumed H100 16-bit stack

**Topic:** GHG and energy — per-task and per-conversation footprint of open-weight models; agentic benchmark tasks
**Source:** Vals AI, 2026 ("Vals Environmental Impacts Report")
**Type:** corporate report (AI benchmarking company; not peer reviewed)
**URL:** https://www.vals.ai/blogs/vals-environmental-impacts-report
**Published:** 2026-09

## Finding

Vals combined token counts from its Vals Index agentic benchmark with the open-source EcoLogits library to estimate electricity, carbon and water for open-weight models only. In a simulated 10-turn conversation, Kimi K3 is estimated at 169.5 Wh, GLM-5.2 at 50.4 Wh and DeepSeek V4 Flash at 10.5 Wh. Kimi K3 has about 3x GLM-5.2's footprint while generating half the tokens. Output-token price does not predict footprint: DeepSeek V4 Pro is about 15x cheaper per output token than Kimi K3 and has "roughly the same environmental footprint".

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| 10-turn conversation, Kimi K3 | 6.4k generated tokens; 169.5 Wh; 92.4 gCO2e; 733 mL water | EcoLogits estimate; simulated user from Vals' "upcoming" Child Safety Benchmark |
| 10-turn conversation, GLM-5.2 | 12.3k tokens; 50.4 Wh; 27.4 gCO2e; 218 mL | Same |
| 10-turn conversation, DeepSeek V4 Flash | 6.9k tokens; 10.5 Wh; 5.7 gCO2e; 46 mL | Same |
| Derived energy per 1,000 generated tokens | Kimi K3 26.5 Wh; GLM-5.2 4.1 Wh; DeepSeek V4 Flash 1.5 Wh | Arithmetic done here from the three rows above |
| Hypothetical 6T-parameter model, 30% active, 256 × H100, batch 64 | 21.2 kWh, 11.5 kgCO2e, 91.9 L per Vals Index task | Vals' calculator; closed-model architecture is unknown, so this is a user-parameter scenario |
| Population scale-up | 66M US adults × one DeepSeek V4 Flash conversation: ~690 MWh, 375 t CO2, 3M L | Vals' extrapolation using a Pew estimate of 66M daily chatbot users; reproduces from 66M × 10.5 Wh = 693 MWh |
| Vals Index, Kimi K3 accuracy | 57%; DeepSeek V4 Flash "only 4% behind" (as stated) | Open-weight leaderboard, 2,157-task index (score-weighted) |
| Implied carbon intensity | ~540 gCO2e/kWh (5.7 g / 10.5 Wh; 11.5 kg / 21.2 kWh) | Derived here; the page states no grid assumption |

## Methodology

EcoLogits takes token counts plus a model's total and active parameter counts and estimates electricity, carbon and water for an assumed hardware and serving configuration. Vals assumes NVIDIA H100 GPUs, 16-bit weights and vLLM. The index-wide estimates use benchmark-aligned mean output tokens across the 2,157-task Vals Index; "input, cache, and prefill compute are excluded." The page does not say whether the three 10-turn conversation rows include prefill. Closed-weight models are excluded because EcoLogits needs the architecture.

Status: estimate. The page calls the results "best-effort estimates rather than direct measurements."

## Limitations and conflicts

- Vals is an AI-evaluation company that benchmarks the same models (Vals Index leaderboard). The page states no funding source for the study and no conflict.
- The H100 16-bit vLLM assumption is one configuration. The page notes that quantisation lowers energy and that closed-loop cooling "may significantly reduce water consumption."
- The per-task and per-model Index figures are in interactive charts that the retrieved text does not carry. Only the figures in the table are available as text.
- The page does not state the model-size or active-parameter inputs per model, or the grid intensity, so the numbers cannot be reproduced from the page alone.
- Absolute levels differ from `research/ghg/047-jegham-2026-cleer-per-session-energy-closed-models.md` by about 75x for the same model (Kimi K3: 169.5 Wh for a 10-turn, 6.4k-token conversation here; 2.25 Wh for a "short back-and-forth" session there). The workloads differ (6.4k generated tokens against an unpublished, shorter token budget) and so do the hardware assumptions (H100 16-bit against measured B300 at batch 384). The two sources agree on the ratio between Kimi K3 and GLM-5.2: 3.4x here, 3.0x in CLEER's chat-typical row.
- The "10,000 times" per-task comparison that Bloomberg attributes to this report (Bloomberg, 2026-09-03) does not appear in the text of the report as retrieved.
- Energy, carbon and water exclude the community effects the page lists (noise, heat island, grid strain).

## Relation to existing corpus

A second, independent method on open models. `research/ghg/026-oviedo-2026-per-query-inference-energy.md` models open models on 8×H100 FP8 at 0.31 Wh median per query, a different workload from Vals' agentic and 10-turn tasks. `research/ghg/047-jegham-2026-cleer-per-session-energy-closed-models.md` covers the same open models with measured power curves on newer GPUs and reaches lower absolute energy. Neither estimate covers the closed models that `research/ghg/033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md` measures. `research/frugal/019-manya-2026-reasoning-vs-nonreasoning-consumer-energy.md` estimates reasoning variants at 15 to 20x the energy of non-reasoning ones, which bears on the token counts that drive the Vals figures.

---
Retrieved: 2026-12-10
Search: fetched https://www.vals.ai/blogs/vals-environmental-impacts-report via Jina Reader (2026-11-09 and again 2026-12-10, page published 2026-09-03; every figure re-checked); GLM-5.2 and Kimi K3 CLEER values re-read from `cleer-public` `models.json`; located from a Bloomberg explainer (2026-11-08) that cites the Vals AI report
