# Across 46 models and 1,858 configurations on H100 and B200, task type alone changes inference energy 25x and GPU utilisation another 3–5x

**Topic:** Frugal AI — how comparable published AI energy figures actually are; sources of variance
**Source:** Chung, Wu, Ma & Chowdhury (University of Michigan; ML.ENERGY project), 2026
**Type:** preprint
**URL:** https://arxiv.org/abs/2601.22076
**Published:** 2026-01-29 (v2 2026-01-30)

## Finding

A measurement sweep of 46 generative models across 7 tasks and 1,858 configurations on NVIDIA H100 and
B200 GPUs finds order-of-magnitude variation inside the same model: LLM task type alone changes energy up
to 25x, video generation can exceed image generation by more than 100x, and differences in GPU
utilisation alone produce 3–5x. The authors argue that measurement without diagnosis is not actionable
and give a framework attributing time and energy to latent metrics — memory footprint and utilisation —
that are in turn set by choices across the algorithm, software and hardware layers. The framework extends
to throughput per watt, the metric that matters when a datacenter is power-constrained rather than
capital-constrained.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Scope | 46 models, 7 tasks, 1,858 configurations | NVIDIA H100 and B200 |
| Energy spread from LLM task type | up to 25x | Same model, different task |
| Video vs image generation | sometimes >100x | Generative AI beyond text |
| Energy spread from GPU utilisation | 3–5x | Utilisation as a latent variable |
| Causal chain proposed | algorithm / software / hardware → memory and utilisation → time and energy | Framework, not a single number |
| Derived metric | throughput per watt | For power-constrained datacenters |
| Problem Solving (reasoning) vs Text Conversation, energy per response | mean 4,625 J vs 184 J (25x) | Across LLMs, GPU energy at each model's minimum-energy configuration |
| Qwen 3 32B, Problem Solving (reasoning mode) vs Text Conversation (non-reasoning), same model | 2,192 J vs 95 J per response (23x); 0.312 vs 0.151 J per token at each task's maximum batch (2.1x); 7,035 vs 627 mean output tokens | 1x B200; tasks differ as well as mode |
| FP8 vs BF16 energy per token, batch 8–16 | FP8 wins 0/7 comparisons; +13% to +56%, median +30% | Native FP8 checkpoints, H100 and B200 |
| FP8 vs BF16 energy per token, batch 17–64 | FP8 wins 6/13; −12% to +32%, median +1% | Same |
| FP8 vs BF16 energy per token, batch 65–256 | FP8 wins 11/12; −29% to 0%, median −11% | Same |
| B200 vs H100 at matched latency constraints | B200 lower energy in 79–88% of comparisons | Text to Image median 15% less; Text to Video median 4% less |

## Methodology

Direct measurement in deployment-representative environments, continuing the ML.ENERGY Benchmark line of
work from the same group. B200 is included, so this is one of the few 2026 sources with measured
next-generation datacenter GPU energy rather than analytical projection. The contribution beyond the
numbers is the attribution framework: rather than reporting that configuration A beats configuration B,
it identifies memory and utilisation as the mediating variables, which is what makes a result transfer
to a configuration that was not measured.

Boundary is GPU energy on the serving node, measured with Zeus. No PUE, no full-datacenter overhead.

The precision result is the measured counterpart to the INT8 penalty in /research/frugal/021: lower
precision on hardware with native FP8 tensor cores still costs more energy at small batch, because of
unfused quantisation operations and GPU underutilisation, and saves energy only once the batch saturates
the GPU. No FP4 configuration is measured.

## Limitations and conflicts

Academic (University of Michigan); the preprint carries no funding statement. ML.ENERGY publishes a public leaderboard, which is both the credential
and the interest — its figures are cited by other parties in a live dispute over whether public inference
energy estimates are too high (see /research/frugal/017, where Microsoft authors use ML.ENERGY
measurements as their validation set while arguing that benchmark-derived numbers overstate production
energy by 4–20x). The variance reported here is the strongest available evidence that both sides can be
arithmetically correct: a 25x task effect and a 3–5x utilisation effect are together enough to span the
disputed range without anyone miscounting.

The practical consequence for this corpus: any single "Wh per query" figure, including those already in
these files, is a point estimate drawn from a distribution at least an order of magnitude wide, and
figures from different sources are not comparable unless task, configuration, utilisation and boundary all
match. Very few published figures state all four.

## Relation to existing corpus

No direct overlap. It supplies the comparability caveat that every per-query number elsewhere in the
corpus needs, including /research/frugal/017 (Oviedo et al.), /research/frugal/019 (Manya et al.),
/research/frugal/021 (Delavande et al.) and /research/frugal/027-luccioni-2024-power-hungry-processing.md. MLPerf
Inference v6.0 and v6.1 contain no power results at all
(/research/frugal/028-mlcommons-2025-mlperf-inference-power-fp4-b200.md), so this measurement line is the
main public source of measured per-token GPU energy on B200.

---
Retrieved: 2026-12-10
Search: arXiv abs:"H100" AND abs:"energy" AND (abs:"B200" OR abs:"Blackwell"); MLCommons v6.0/v6.1 results pages
