# CLEER estimates per-session energy for 51 named models: Claude Fable 5 at 76.2 Wh per agentic session, Claude Haiku 4.5 at 5.3 Wh, on an estimate the authors rate "extrapolated"

**Topic:** GHG and energy — per-model, per-session inference energy for closed and open models; chat against agentic workloads
**Source:** Nidhal Jegham, Chan Young Koh, Boris Gamazaychikov, Sasha Luccioni (Sustainable AI Group), 2026. Dashboard data release CLEER-Text-0926 (dashboard updated 2026-12-09); emissions accounting CAIEC-1226 (Gamazaychikov, Jegham & Luccioni, December 2026, doi 10.5281/zenodo.24836888), which updates CAIEC-0926
**Type:** dataset (methodology reports and open data; not peer reviewed)
**URL:** https://cleerdash.sustainableaigroup.com/ ; method: https://reports.sustainableaigroup.com/CLEER-Tech-Report ; accounting: https://reports.sustainableaigroup.com/ai-emissions ; data: https://github.com/sustainableaigroup/cleer-public (`data/v1/models.json`, `data/v1/schema.md`)
**Published:** 2026-09 (data release 2026-09-29); accounting update 2026-12

## Finding

CLEER (Closed-model Latent Energy Estimation Range) estimates energy for models whose hardware is unobservable. It benchmarks open models on known GPUs, matches each closed model to its five nearest open proxies, and projects a power draw from the closed model's public tokens-per-second. It reports total facility energy per fixed "session" for 51 models (35 closed, 16 open). Under the default same-token workload, an agentic working session costs 2.3 Wh (GPT-5 nano) to 88.0 Wh (Kimi K3); within Anthropic's lineup, Fable 5 is 14x Haiku 4.5. Closed-model figures are estimates with stated standard deviations, and several headline models sit in the schema's lowest confidence band.

## Key Data

Workload definitions (token counts behind them are not published):

| Workload | Definition on the dashboard |
|---|---|
| Chat, typical | "A short back-and-forth. A question, an answer, and a follow-up or two to refine or clarify it." |
| Agentic, typical | "A working session. An hour or two of the assistant reading files, making changes and checking its own work across a project." |

Selected models, default workload (same tokens for every model, so differences are energy intensity, not verbosity). Energy is total facility electricity per session. The full 51-model table is on the dashboard.

| Model | Basis · confidence | Chat typical (Wh) | Agentic typical (Wh) | Agentic, verbosity-adjusted (Wh) |
|---|---|---|---|---|
| Kimi K3 (open) | measured, B300 ×8, batch 384 | 2.25 | 88.0 | not available |
| DeepSeek V3 (open) | measured, H200 ×4, batch 384 | 0.77 | 84.5 | not available |
| Claude Fable 5 | proxy · 0.133 | 2.80 | 76.2 ± 13.2 | 106 |
| GPT-5.5 | proxy · 0.467 | 1.79 | 51.6 ± 9.2 | 38.5 |
| Qwen3 235B (open) | measured, H200 ×4, batch 384 | 0.52 | 50.3 | not available |
| Claude Opus 5 | proxy · 0.467 | 1.61 | 43.1 ± 8.4 | 64.1 |
| GPT-5.6 Sol | proxy · 0.467 | 1.36 | 42.7 ± 9.6 | 36.0 |
| DeepSeek V4 Pro (open) | measured, B300 ×6, batch 384 | 0.85 | 38.1 | not available |
| Claude Sonnet 5 | proxy · 0.75 | 0.83 | 31.7 ± 6.5 | 57.8 |
| Qwen3.5-397B (open) | measured, B300 ×5, batch 384 | 0.45 | 20.2 | not available |
| Gemini 3.7 Flash | TPU calibration · n/a | 0.50 | 16.8 ± 12.9 | 20.4 |
| GPT-5.6 Terra | proxy · 0.75 | 0.55 | 16.7 ± 2.4 | 16.2 |
| Gemma-4-26B-A4B (open) | measured, B300 ×8, batch 384 | 0.22 | 9.8 | not available |
| GPT-5.6 Luna | proxy · 0.179 | 0.17 | 8.8 ± 1.4 | 8.8 |
| Gemini 3.5 Flash-Lite | TPU calibration · n/a | 0.22 | 7.9 ± 6.1 | 5.7 |
| Claude Haiku 4.5 | proxy · 0.679 | 0.08 | 5.3 ± 1.1 | 4.6 |
| GPT-OSS-120B (open) | measured, B200 ×1, batch 128 | 0.10 | 4.6 | not available |
| GPT-5 nano | proxy · 0.643 | 0.08 | 2.3 ± 0.4 | not available |

Method and boundary:

| Metric | Value | Boundary / method |
|---|---|---|
| Benchmark campaign | 2,400+ tests, 425M+ tokens, 20+ pruned open models, 20B to 2.8T parameters | B300, B200, H200 (H100 and A40 for validation); batch sizes 32 to 512 |
| Pruning validation | under 2% throughput-per-GPU deviation, ~1% batch-size deviation from DeepSeek's reported deployment | One model (DeepSeek V3), against DeepSeek's own published figures |
| Facility uplift (GPU-served) | host ×1.50, idle ×1.10, PUE ×1.45; combined ×2.39 | Applied to accelerator energy; TPU host ×1.43 |
| Carbon, dashboard default | 640 gCO2e/kWh | Modelled lifecycle gas generation, behind the meter; still the scenario in `models.json`. CAIEC-1226 lowers this behind-the-meter factor to 0.636 kgCO2e/kWh and raises the grid default from 0.41 to 0.43 kgCO2e/kWh by adding 4.4% grid losses |
| Model development toggle | ×1.6 development accelerator energy per unit of serving accelerator energy | Dashboard option, off by default; ratio from Anthropic's audited 2025 compute costs (Form S-1/A, November 2026) as derived by SAIG, applied to every provider |
| Embodied and construction | 90 gCO2e per kWh of accelerator energy (GPU); 7 gCO2e per kWh of facility electricity | Amortised hardware; data-centre construction |
| Fable 5 agentic breakdown | accelerator 31.8, host 15.9, idle 4.8, cooling 23.6 Wh; 52.1 gCO2e (48.7 operational, 2.9 embodied, 0.5 construction) | Components in `models.json`; they sum to 76.15 Wh |
| Confidence bands (`schema.md`) | above 0.85 strong; 0.55 to 0.85 good; 0.30 to 0.55 weaker; below 0.30 extrapolated | Fable 5 (0.133) and GPT-5.6 Luna (0.179) are in the extrapolated band |
| Verbosity factor | Sonnet 5 2.86; Opus 5 1.76; Fable 5 1.62; Sonnet 4.6 1.82; Opus 4.7 0.81; GPT-5.6 Terra 0.94 | Output tokens per task on the Artificial Analysis Intelligence Index, divided by the median model; available for 19 of 51 models |

## Methodology

Estimated for closed models, measured for open ones. The stages are: benchmark pruned open models for power and throughput; cluster each closed model to five open proxies by estimated active parameters and observed performance; project the closed model's published throughput percentiles (Artificial Analysis) onto the proxies' power-versus-batch curves; convert to energy per input, cached-input and output token. Per-token intensities are not published; only per-session results are.

Gemini is handled separately. Google's TPUs cannot be benchmarked, so the report anchors Gemini to Google's disclosed 0.14 Wh accelerator-only median prompt (Elsworth et al. 2025) and solves a batch-size range of 4 to 32 that reproduces it on an assumed Gemini 2.0 Flash. Gemini rows therefore inherit Google's disclosure rather than an independent estimate.

The dashboard multiplies accelerator energy by host, idle and PUE factors to reach facility energy and adds embodied and construction carbon. Reconstructing the Fable 5 agentic row from its components gives accelerator 31.83 Wh × 1.50 × 1.10 × 1.45 = 76.15 Wh and 76.15 Wh × 640 g/kWh = 48.7 g operational, matching the file (arithmetic done here).

## Limitations and conflicts

- **Funding and affiliation.** Sustainable AI Group is a research and advisory firm; Luccioni is co-founder and chief scientific officer. Its acknowledgements page credits Radium (engineering support and resources) and Lambda (compute) for the benchmarking. The dashboard offers "CLEER Factors", model-specific intensity factors for carbon-accounting platforms, on request; the accounting document's change log cites assurance reviews of licensees' inventories. No other funding is stated on the pages retrieved.
- **Anthropic models.** Anthropic makes the assistant that maintains this repository. 15 of the 51 dashboard models are Claude models, all estimated by proxy.
- **Closed-model rows rest on proxies.** Claude Fable 5's proxy weights are Kimi K3 0.635, DeepSeek V4 Pro 0.135, Kimi K2.6 0.103, DeepSeek V3 0.065, MiMo-V2.5-Pro 0.061. Nearly two-thirds of its proxy weight is Kimi K3, the highest-energy model on the dashboard (88.0 Wh), and the match confidence is 0.133. Fable 5's 76.2 Wh is built mostly from the heaviest open model's measured curve.
- **Open and closed rows are not like for like.** Open models are measured at a fixed high batch (mostly 384) on one chosen configuration; closed models are projected from observed latency. Qwen3 235B and DeepSeek V3 were run on H200s, newer open models on B300s, which moves their rank independent of the model.
- **Open against closed ranking depends on the workload.** In the chat workload GPT-5.6 Terra (0.55 Wh) is above Qwen3 235B (0.52) and Qwen3.5-397B (0.45). In the agentic workload Terra (16.7 Wh) is below both (50.3 and 20.2). A claim that one country's models use more energy than the other's holds for some model pairs and workloads and not others.
- **The workloads are fixed token budgets** derived from ShareChat conversations, Qwen serving traces and AgentX coding-agent sessions. They are not any provider's traffic, and a single "session" is an hour or two of agent work in the agentic case.
- **Verbosity adjustment changes ranks.** Scaling output tokens by each model's token use on one benchmark raises Fable 5 from 76.2 to 106 Wh and Sonnet 5 from 31.7 to 57.8 Wh, and lowers GPT-5.5 from 51.6 to 38.5 Wh. Sonnet 5 emits 1.62x the tokens of Opus 5, and still needs 57.8 Wh against Opus 5's 64.1 Wh.
- **Carbon is scenario-dependent.** The 640 gCO2e/kWh default assumes behind-the-meter gas for every model. Using CAIEC-1226's 0.43 kgCO2e/kWh grid default would lower operational carbon by about a third (arithmetic done here); energy is unchanged.
- **Water is not yet reported** ("soon" on the dashboard). The CSV has water columns that are empty in all 306 rows.
- **Validation is thin for closed models.** The only external check in the tech report is the pruning match against DeepSeek's own reported figures. The technical report compares no closed-model energy figure with a provider measurement other than Google's; SAIG's later commentary on OpenAI's report (034) compares GPU-only light-chat figures with OpenAI's median, on different boundaries.
- **Licence.** Data is CC BY-NC 4.0 and the reports are CC BY 4.0. The table above is a selection with attribution; commercial reuse of the data needs Sustainable AI Group's permission.
- Not read in full: the CLEER technical report sections on clustering distances (§5), and the accounting document's sections on model development (§9), sensitivities (§11) and annexes.

## Relation to existing corpus

Extends the method of Jegham et al. 2025 ("How Hungry is AI?"), which `research/water/027-sharma-2026-water-cost-of-intelligence-boundary.md` and `research/frugal/019-manya-2026-reasoning-vs-nonreasoning-consumer-energy.md` apply; CLEER replaces that paper's parameter-count power assumption with measured power curves. The Gemini anchor is Google's 0.14 Wh accelerator-only component of the 0.24 Wh median prompt in `research/water/017-google-2025-gemini-water-measurements.md`. OpenAI's provider measurement in `research/ghg/033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md` (0.33 Wh median per query, site-level, all models) is the first first-party distribution against which CLEER's GPT rows can be read, though a CLEER session is a fixed token budget for one model, not a query; its water figures are at `research/water/053-openai-2026-chatgpt-query-direct-indirect-water.md`. SAIG's own comparison of the two, using CLEER's GPU-only light-chat figures, is `research/ghg/034-saig-2026-openai-report-median-skew-cleer.md`. `research/ghg/026-oviedo-2026-per-query-inference-energy.md` models 0.31 Wh median per query on 8×H100 FP8 for open models. `research/frugal/021-delavande-2026-quantization-batching-serving-energy.md` measures batching effects on serving energy, the variable that sets the open-model rows here. A second estimate for open models on a different hardware assumption is `research/ghg/048-vals-2026-open-model-task-footprint-ecologits.md`.

---
Retrieved: 2026-12-10
Search: Jina Reader on https://cleerdash.sustainableaigroup.com/, https://reports.sustainableaigroup.com/CLEER-Tech-Report, https://reports.sustainableaigroup.com/ai-emissions (CAIEC-1226) and https://www.sustainableaigroup.com/cleerlaunch; raw GitHub `sustainableaigroup/cleer-public` `data/v1/models.json` (generated 2026-11-30, data release 2026-09-29), `schema.md` and `cleer-dashboard-data.csv`; every table value recomputed from `models.json`. Originally located from a Bloomberg explainer (2026-11-08).
