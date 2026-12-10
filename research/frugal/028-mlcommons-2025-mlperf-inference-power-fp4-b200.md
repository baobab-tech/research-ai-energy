# MLPerf Inference power results fell from 337 in v5.0 to none in v6.0 and v6.1; the last LLM submissions, FP4 on 8x B200, imply 0.06–7.7 J per token at the wall

**Topic:** Frugal AI — standardised, audited inference energy measurement; FP4 on Blackwell
**Source:** MLCommons, MLPerf Inference results repositories v5.0, v5.1, v6.0 and v6.1 (submissions by Lenovo, Fujitsu and others), 2025–2026
**Type:** dataset
**URL:** https://github.com/mlcommons/inference_results_v5.1
**Published:** 2025-09 (v5.1); v6.1 results 2026-09-16

## Finding

The number of MLPerf Inference results carrying a power measurement collapsed across four rounds: 337 of
17,454 result rows in v5.0, 24 of 1,448 in v5.1, and none in v6.0 (520 rows) or v6.1 (492 rows), as
recorded by the `has_power` field of each round's published summary file. The last large-language-model
power results are Lenovo's v5.1 submissions on eight NVIDIA B200 GPUs with FP4 weights, measured as AC
power at the wall for the whole system. Dividing the published wall power by the published token
throughput gives 0.064 J per token for Llama 3.1 8B, 0.10 J for Llama 2 70B, and 6.0–7.7 J for Llama
3.1 405B. A v5.0 Fujitsu submission on eight H100-NVL GPUs at FP8 gives 0.27 J per token for Llama 2 70B,
2.7 times the B200 FP4 figure; system, vendor, GPU generation and precision all differ between the two.
The September 2026 v6.1 announcement reports performance gains and new agentic and RAG tests without
mentioning power.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Results with power, v5.0 (2025-04) | 337 of 17,454 rows; 318 of them ResNet from one submitter (GATEOverflow), 19 from Fujitsu | `has_power` field, summary_results.json |
| Results with power, v5.1 (2025-09) | 24 of 1,448 rows (Lenovo 12, GATEOverflow 12) | Same |
| Results with power, v6.0 (2026) | 0 of 520 rows | Same |
| Results with power, v6.1 (2026-09) | 0 of 492 rows | `has_power` field, summary.csv |
| Llama 3.1 8B, 8x B200, FP4 weights, Offline | 146,960 tokens/s at 9,436 W; 0.064 J/token | Measured wall power and throughput; J/token computed here |
| Llama 2 70B, 8x B200, FP4, Offline / Server | 102,909 tokens/s at 10,401 W (0.101 J/token); 99,159 tokens/s at 10,442 W (0.105 J/token) | Same |
| Llama 3.1 405B, 8x B200, FP4, Offline / Server | 1,637 tokens/s at 9,892 W (6.04 J/token); 1,249 tokens/s at 9,566 W (7.66 J/token) | Same |
| Stable Diffusion XL, 8x B200, FP8, Offline | 31.8 samples/s at 9,514 W; 299 J per image | Same |
| Llama 2 70B, 8x H100-NVL, FP8, Offline (v5.0, Fujitsu) | 18,085 tokens/s at 4,952 W; 0.274 J/token | Same |
| Power boundary | AC power at the wall for the whole system under test: accelerators, CPUs, memory, fans | SPEC PTDaemon with an approved analyser; no facility overhead or PUE |

## Methodology

MLPerf Inference runs a fixed set of models and datasets under defined scenarios: Offline (maximum
throughput, all queries available at once) and Server (Poisson arrivals under a latency bound). Results
meet accuracy targets set at 99% or 99.9% of the reference model's scores (ROUGE for the Llama tasks). The
MLPerf power rules require total system power to be measured at the wall with the MLPerf Power workflow,
which uses SPEC's PTDaemon software and a supported power analyser, with LoadGen logs and analyser logs
submitted together. Results are peer reviewed among submitters before publication.

The joules-per-token figures in this file are arithmetic on two published numbers per row (average wall
power divided by throughput), not figures MLCommons publishes. They are an estimate of energy per
reported token at full load on one eight-GPU server, with no idle time and no facility overhead.

## Limitations and conflicts

MLCommons is an industry consortium whose members include the hardware vendors that submit. Every power
result is a vendor's own submission on a system configured for the benchmark, at sustained full load;
deployed fleets run at lower utilisation and add idle power, cooling and power-delivery losses. The power
category is optional (described as "optional energy metrics" by the AI Energy Score documentation), and
the counts above show submitters stopped using it. The FP4 B200 and FP8 H100 rows come from different
vendors, server designs, GPU generations and precisions, so their 2.7x ratio cannot be attributed to FP4.
Submission counts are taken from each round's summary file as published; the v5.0 file has many more rows
per submission than later rounds, so counts are comparable within a round, not across rounds. The MLPerf
power workflow software is available only to MLCommons members.

## Relation to existing corpus

Provides a system-wall, full-load energy-per-token figure for FP4 on Blackwell that the other measured
sources in this folder lack: /research/frugal/021-delavande-2026-quantization-batching-serving-energy.md
measures bitsandbytes INT8 and NF4 on one H100, and
/research/frugal/025-chung-2026-inference-energy-diagnosis-variance.md measures FP8 against BF16 on H100
and B200 GPU energy only. The full-load condition matches the upper end of the utilisation range in
/research/frugal/025 and the batching gains in /research/frugal/012; the absence of idle time is the
opposite condition to the agent measurements in /research/frugal/030-luo-2026-agent-energy-full-system-blackwell.md.

---
Retrieved: 2026-12-10
Search: GitHub API mlcommons/inference_results_v5.0, v5.1, v6.0, v6.1 summary files (has_power field); mlcommons/inference_policies power_measurement.adoc; Serper "MLPerf Inference v6.1 power results energy"
