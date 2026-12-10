# Counting teacher-side work, distilling OLMo-2 students from a 32B teacher used 1.2–2.4x the end-to-end energy of plain fine-tuning, and plain fine-tuning dominated at 7B and 13B

**Topic:** Frugal AI — the full energy cost of producing a smaller model by distillation
**Source:** Lambert (University of Toronto) & Luccioni (Sustainable AI Group), 2026
**Type:** peer-reviewed (ICML 2026, per the arXiv record) / preprint
**URL:** https://arxiv.org/abs/2605.13981
**Published:** 2026-05-13

## Finding

Distillation is promoted as a route to cheaper models, but the usual accounting counts only student
training or downstream inference. Measuring every stage on one H100, including the 32B teacher's logit
caching or synthetic-data generation, the authors find that with teacher artifacts generated once per
experiment, knowledge distillation and synthetic-data fine-tuning cost 16.9 and 16.65 kWh to produce a 1B
student against 7.0 kWh for fine-tuning the same 1B model directly on the original labels, about 2.4x, for
a quality gain of 0.01–0.02 on the authors' normalised score. At 7B and 13B, plain fine-tuning both used
less energy and reached higher quality than either distillation pipeline. Distillation moves toward the
energy-quality frontier only when the teacher's artifacts are reused across many student runs.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Baseline SFT, 1B / 7B / 13B | 7.00 / 19.50 / 34.60 kWh; 0.84 / 2.34 / 4.15 J per token; Q 0.69 / 0.90 / 0.99 | NVML GPU energy plus estimated CPU, full pipeline, mean of 2–3 runs |
| Logit-based KD, 1B / 7B / 13B | 16.90 / 28.40 / 42.50 kWh; 2.03 / 3.41 / 5.10 J/token; Q 0.70 / 0.78 / 0.82 | Includes teacher logit caching |
| Synthetic-data SFT, 1B / 7B / 13B | 16.65 / 28.25 / 40.70 kWh; 2.00 / 3.39 / 4.88 J/token; Q 0.71 / 0.79 / 0.85 | Includes teacher data generation |
| 1B student, distillation vs baseline SFT | about 2.4x the energy for 0.01–0.02 higher Q | Ratio stated by the authors |
| Distillation vs baseline SFT energy, all sizes | 2.4x (1B), 1.4–1.5x (7B), 1.2x (13B) | Computed here from Table 2 |
| 1B to 13B, baseline SFT | energy roughly quintupled; Q up by at most 0.15–0.2 | Same |
| Teacher | OLMo-2 32B SFT | Students: OLMo-2 1B, 7B, 13B |
| Quality score Q | mean teacher-relative retention over five benchmarks, including AlpacaEval 2 LC | Normalised to the 32B teacher |
| Hardware | one NVIDIA H100 SXM 80 GB, 16 Xeon Gold 6442Y cores, exclusive node | Totals exclude pre-run validation |

## Methodology

Each pipeline is split into pre-run, preprocessing, teacher-side computation (logit caching with top-100
logits, or synthetic response generation), student training to an early-stopping criterion, and
evaluation, and each stage's energy, time and tokens are logged. GPU energy comes from NVML telemetry,
treated as the primary measurement; CPU energy and CO2e use CodeCarbon-style estimators. The main
instruction-tuning workload is TULU, with maths and code workloads (including Open-R1 Codeforces) for
sensitivity tests. A further analysis plots average energy per trained student against the number of
students sharing one set of teacher artifacts. The energy figures are measurements; Q is a constructed
quality index.

## Limitations and conflicts

No funding statement appears in the preprint. Luccioni co-authors the AI Energy Score v2 release
(/research/frugal/029-hf-2025-ai-energy-score-v2-reasoning.md). The study covers one model family, one GPU,
students up to 13B and one teacher size; the authors state their conclusions depend on the definition of
Q, the small model sizes and the end-to-end boundary. Teacher pre-training and the energy of serving
the resulting students are outside the boundary, so the paper does not test whether a distilled student's
inference savings repay its production cost over a deployment. No PUE or facility overhead.

## Relation to existing corpus

Qualifies the claim in /research/frugal/017-oviedo-2026-production-inference-energy-test-time-scaling.md
that distillation delivers 5–10x energy reductions, which refers to inference; this paper measures the
production side that claim leaves out. It is a training-side counterpart to
/research/frugal/018-morrison-2026-olmo3-reasoning-posttraining-17x.md on the same OLMo model family, where
post-training choices also dominated energy.

---
Retrieved: 2026-12-10
Search: arXiv au:Luccioni, sortBy=submittedDate; full text arXiv PDF v1
