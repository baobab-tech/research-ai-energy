# INT8 quantisation raised decode energy 2–3x over FP32 on an H100; a batching server plus fixed request spacing cut per-request energy up to 100x against a sequential baseline

**Topic:** Frugal AI — measured energy effects of the deployed serving stack (precision, batching, scheduling)
**Source:** Delavande (Hugging Face / ENS Paris-Saclay), Pierrard & Luccioni (Hugging Face), 2026
**Type:** preprint
**URL:** https://arxiv.org/abs/2601.22362
**Published:** 2026-01-29

## Finding

Measured on a dedicated NVIDIA H100 SXM 80GB, lower numerical precision reduces energy only where the
workload is compute-bound. In prefill on larger models, moving from FP32 to FP16/BF16/INT8 cut GPU energy
up to 4x. In decode — memory-bound at all model sizes and sequence lengths tested — energy per generated
token was largely invariant across FP32, FP16 and BF16, and INT8 consumed **2–3x more** energy than FP32
because on-the-fly dequantisation adds small, fragmented, irregular kernels while the GPU's ~120 W idle
floor keeps burning during the gaps. INT4 landed at roughly FP32 parity. Batching and, more strongly,
structured request timing dominated. For Llama 3.1-8B, moving from sequential requests in HF Transformers
to the TGI server cut mean energy per request 12.5x (0.12 to 0.0096 Wh), and spacing requests at a fixed
500 ms brought it to 0.0011 Wh, the paper's 100x against the sequential BF16 baseline. Llama 3.1-70B on
four H100s reached 0.024 Wh per request under TGI.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Prefill, FP32 → FP16/BF16/INT8, large models | up to 4x GPU energy reduction | H100 SXM 80GB, measured via CodeCarbon (NVML) |
| Decode, FP32 vs FP16 vs BF16 | energy per output token largely invariant | Memory-bound regime |
| Decode, INT8 vs FP32 | INT8 often 2–3x *more* energy | bitsandbytes LLM.int8() post-training quantisation |
| Decode, INT4 vs FP32 | approximately parity | NF4, weights packed two per byte |
| Latency improvement where energy did not follow | up to 10x lower latency in large models | Faster completion at higher instantaneous power |
| GPU idle power during decode gaps | ~120 W | Explains why shorter kernels do not save energy |
| Sequential Transformers to TGI, Llama 3.1-8B | 1.2 x 10^-1 to 9.6 x 10^-3 Wh per request (12.5x) | TGI burst-mode continuous batching, 10,000 requests, NVML |
| TGI with fixed 500 ms request spacing, Llama 3.1-8B | 1.1 x 10^-3 Wh per request; 100x below the sequential BF16 baseline | Combines the server change and the arrival pattern |
| TGI, Llama 3.1-70B on 4x H100 | as low as 2.4 x 10^-2 Wh per request | Same generation settings |
| Theoretical bandwidth-limited expectation | 2x (FP32→FP16), 4x (FP32→INT8) | Not observed in practice |
| Models | Qwen 2.5 at 0.5B / 1.5B / 3B / 7B / 14B; Llama 3.1-8B-Instruct; Llama 3.1-70B for the TGI experiment | HF Transformers; TGI for serving configuration |

## Methodology

Direct measurement, not modelling. GPU energy via CodeCarbon using NVML, CPU via pyRAPL, RAM estimated by
a CodeCarbon heuristic; hardware is one dedicated H100 SXM 80GB with 8 AMD EPYC cores. Five numerical
precisions (FP32, FP16, BF16, INT8, INT4), batch-size sweeps, and traffic-pattern experiments with Hugging
Face Text Generation Inference. Energy per input token is reported both on effective tokens (excluding
padding) and computed tokens (including padding), which matters because padding inflates the apparent
efficiency of large batches.

The boundary is GPU (plus CPU/RAM estimates) on a single node; the TGI arrival experiments report GPU
energy via NVML. No PUE, no datacenter overhead, so these
numbers are not comparable in level to /research/frugal/017 — only in ratio.

An important caveat the authors state: runs use HF Transformers static batching for the batch-size study,
not a continuous-batching production server, so the absolute decode numbers reflect a research stack. The
mechanism identified (idle power between fragmented kernels) is general; the magnitude is stack-specific.

## Limitations and conflicts

All three authors list Hugging Face (Delavande also ENS Paris-Saclay). Hugging Face publishes the AI Energy
Score, a benchmark that /research/frugal/017 (Microsoft) singles out as producing 4–20x overestimates;
this paper's finding that serving configuration moves per-request energy by up to 100x is consistent with
both positions. No funding statement or acknowledgements section appears in the preprint.

The precision and batching studies run on one GPU; only the TGI arrival experiment extends to Llama
3.1-70B on four H100s. No MoE and no speculative decoding. The 100x compares a tuned server and arrival
pattern against a sequential research-library baseline, so it is not a saving available to a deployment
that already batches. bitsandbytes is
one quantisation implementation among several and is not what production stacks use for FP8 on Hopper —
the INT8 penalty reported here should not be generalised to hardware-native FP8 or to FP4 on Blackwell,
which have dedicated tensor-core paths and no dequantisation kernels.

## Relation to existing corpus

It qualifies the blanket claim that quantisation reduces energy, which holds only in the compute-bound
part of the workload. /research/frugal/025-chung-2026-inference-energy-diagnosis-variance.md finds the same
batch dependence for hardware-native FP8 on H100 and B200 (FP8 costs more energy than BF16 at batch 8–16
and less from batch 65), and /research/frugal/031-abkin-2026-quantized-agents-energy-per-task.md finds a
4-bit model cheaper per token but up to 3.5x costlier per completed agent task. Luccioni also authors
/research/frugal/027-luccioni-2024-power-hungry-processing.md.

---
Retrieved: 2026-12-10
Search: arXiv abs:"quantization" AND abs:"energy" AND abs:"LLM inference", sortBy=submittedDate
