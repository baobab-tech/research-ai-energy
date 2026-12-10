# A 4-bit model used 6–16% less energy per token than 8-bit but up to 3.5x more energy per completed agent task, because it needed more tokens and more attempts

**Topic:** Frugal AI — whether quantisation reduces energy per completed task in locally hosted agents
**Source:** Abkin, Yang, Flesher, Kodarapu, Panigrahy, Tyagi & Houngninou (Texas A&M University), 2026
**Type:** preprint
**URL:** https://arxiv.org/abs/2610.32417
**Published:** 2026-10-23 (v1); 2026-10-30 (v3)

## Finding

Running coding and data-analysis agents on 29 tasks with automatic pass/fail checks, the authors measured
CPU and GPU energy for the 4-bit (Q4_K_M) and 8-bit (Q8_0) llama.cpp files of Qwen3-30B-A3B and Devstral
Small 2 on an NVIDIA A100. The 4-bit files used 6–16% less energy per output token on average, so a
per-token benchmark favours them almost everywhere. Per completed task, counting failed attempts against
the successes, the result reversed on some everyday tasks beyond run-to-run variation: on those tasks
4-bit used a median 66% more energy per completed task, and 3.5x as much in the worst supported case. The
extra energy came from extra tokens, a median 1.6–2.0x as many per completed task, produced by malformed
tool calls, reruns of tests that had already passed, and wrong answers that failed attempts. An
unquantised 16-bit file was never clearly cheaper than either quantised file.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| 4-bit vs 8-bit energy per output token | 6–16% less, average over 29 tasks, both models | CPU package (powercap) + GPU board (NVML), 0.1 s sampling |
| 4-bit vs 8-bit energy per completed task, where 4-bit is costlier | median +66%; worst supported case 3.5x | Failed attempts charged to completions; 95% bootstrap intervals |
| Tasks where 4-bit costs more per completed task | three in each of the three conditions tested | Beyond run-to-run variation |
| Extra tokens per completed task on those tasks | median 1.6–2.0x | Token factor in the paper's decomposition |
| Worked example, business SQL query at one million rows | 4-bit 14% cheaper per token, 59% more tokens per completion, 29% more energy per completed task | Both precisions complete all ten attempts |
| 16-bit (BF16) reference | never clearly cheaper than the quantised files | Run on the 80 GB machine |
| Bits per weight actually stored | 4.88 (Qwen 4-bit file), 8.5 (Q8_0) | Shared scales and 6-bit tensors |
| Models | Qwen3-30B-A3B-Instruct-2507 (MoE, 3.3B active); Devstral Small 2 (dense, 24B) | llama.cpp GGUF files |
| Hardware | bare-metal Chameleon nodes: 2x AMD EPYC 7763, one A100 40 GB (one 80 GB machine) | No co-tenants |

## Methodology

Twenty-nine tasks in six families, from single-answer SQL analytics to multi-step repository bug fixing,
each with a hidden verifier; the precision of each attempt runs in seeded random order with 45 s between
attempts for power to settle. Energy counters for both CPU packages (Linux powercap) and the GPU board
(NVML) are read every 0.1 s, and each model call and tool call is attributed its share. The authors
decompose the ratio of energy per completed task into the per-token ratio, a token factor (tokens per
completed task) and a boundary factor (how energy grows from model calls to the whole task window), and
give a break-even rule: a lower precision saves energy per completed task only while its extra tokens
stay below its per-token saving. Held-out BIRD text-to-SQL and EvalPerf tasks test whether the task-family
pattern predicts where 4-bit is cheaper. All energy figures are measurements.

## Limitations and conflicts

Academic authors; no funding statement or acknowledgements section appears in the preprint. The boundary
excludes DRAM, storage, fans and power-supply losses; AMD package counters are model-based estimates and
the GPU sensor samples intermittently, which the design addresses by comparing precisions on the same
machine. The setting is single-agent, single-GPU llama.cpp serving at local scale, not batched datacenter
serving, and the precisions are GGUF file formats that differ in calibration and kernels as well as bit
width. Two models, 29 tasks. Which precision completes more tasks depends on the turn, token and time
budget the agent is given.

## Relation to existing corpus

Extends /research/frugal/021-delavande-2026-quantization-batching-serving-energy.md, where lower precision
failed to cut decode energy per token, to the next level up: even where a lower precision is cheaper per
token, an agent can spend the saving in extra tokens and failed attempts. The per-completed-task metric
is the same one used in /research/frugal/030-luo-2026-agent-energy-full-system-blackwell.md and
/research/frugal/034-siraj-2026-right-sizing-agent-models.md. A companion preprint by the same group,
arXiv:2610.41672, reports the shared-GPU case and is not held.

---
Retrieved: 2026-12-10
Search: arXiv abs:agent* AND abs:energy AND (abs:LLM OR abs:"language model") AND (abs:measur* OR abs:joule*), sortBy=submittedDate; full text arXiv PDF v3
