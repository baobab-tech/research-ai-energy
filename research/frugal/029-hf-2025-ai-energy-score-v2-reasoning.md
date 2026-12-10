# AI Energy Score v2: switching reasoning on raised H100 GPU energy 154–697x for the same model, and 8 of 14 newer non-reasoning models used as much or more energy than similar-sized predecessors

**Topic:** Frugal AI — benchmark of inference energy by model and task; reasoning cost; whether newer models are more efficient
**Source:** Luccioni & Gamazaychikov, AI Energy Score project (Hugging Face blog; benchmarking with Neuralwatt), 2025
**Type:** dataset
**URL:** https://huggingface.co/blog/sasha/ai-energy-score-v2
**Published:** 2025-12-04

## Finding

The second release of the AI Energy Score leaderboard added 39 models and a reasoning task. Measured as
GPU energy on NVIDIA H100s over 1,000 queries, three open models used 154x (DeepSeek-R1-Distill-Llama-70B),
514x (Phi-4-reasoning-plus, 15B) and 697x (SmolLM3-3B) more energy with reasoning enabled than with it
disabled, which the authors attribute mainly to 300–800x more output tokens. Across the leaderboard,
reasoning models used on average 30x the energy of non-reasoning ones. Of 14 non-reasoning dense models
in the new cohort compared with a similar-sized model from the February 2025 cohort, 8 used equal or
greater energy, with the range running from 3% to almost 2x of the reference. No leaderboard update
after December 2025 was found: the project repository's last commit is dated 2025-12-02.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| DeepSeek-R1-Distill-Llama-70B, reasoning off / on | 49.53 / 7,626.53 Wh per 1,000 queries (154x) | GPU energy, H100, CodeCarbon |
| Phi-4-reasoning-plus (15B), off / on | 18.42 / 9,461.61 Wh per 1,000 queries (514x) | Same |
| SmolLM3-3B, off / on | 18.35 / 12,791.22 Wh per 1,000 queries (697x) | Same |
| Output tokens, reasoning on vs off | 300–800x more | Same models |
| Reasoning vs non-reasoning models, average | 30x the energy | Across the leaderboard |
| GPT-OSS high vs low reasoning effort | 4.8x (20B); 1.6x (120B) | Same |
| Newer vs February 2025 models of similar active size | 8 of 14 used equal or more energy; range 3% to almost 2x | Non-reasoning, non-MoE models only |
| Models added in v2 | 39, of which 21 text generation (11 class A, 3 class B, 7 class C) | Class A fits one consumer GPU; B one H100; C multiple GPUs |
| Measurement boundary | GPU energy only, NVIDIA H100, controlled batching, 1,000 prompts per task | AI Energy Score documentation |

## Methodology

Each task has a 1,000-prompt dataset sampled equally from three public datasets; text generation and
reasoning draw on WikiText, OSCAR and UltraChat. Every model runs on NVIDIA H100 GPUs with the same
batching settings, and energy is recorded with CodeCarbon. The documentation states that the score counts
GPU energy only, which excludes CPU, memory, networking, cooling and idle capacity. Star ratings divide
each task's GPU-energy range into five equal bands and are recalibrated at each release, so a rating is
relative to the cohort; the Wh figures are the measurements. v2 introduced an open-source package, AI
Energy Benchmarks, built with Neuralwatt.

## Limitations and conflicts

The blog is the project's own announcement and reports results for its own benchmark. Luccioni was at
Hugging Face, which hosts the leaderboard; the post does not state Gamazaychikov's affiliation, and the
corpus records both authors under the Sustainable AI Group in
/research/ghg/033-jegham-2026-cleer-per-session-energy-closed-models.md. The post promotes adoption of the
benchmark by Salesforce. No funding is stated.

The three reasoning multipliers are for one model each with reasoning toggled, on the benchmark's prompt
mix; they are not general constants. The comparison of newer and older models uses one reference model
per new model, matched on active parameters, and excludes MoE and reasoning models, so it does not
measure fleet efficiency. GPU-only energy on one H100 configuration understates full-system energy; the
agent measurements in /research/frugal/030-luo-2026-agent-energy-full-system-blackwell.md find GPU
telemetry missing 48–80% of system energy in a different workload.

## Relation to existing corpus

The same-model reasoning multipliers (154–697x) are far larger than the 13x modelled in
/research/frugal/017-oviedo-2026-production-inference-energy-test-time-scaling.md and the 15–20x
estimated in /research/frugal/019-manya-2026-reasoning-vs-nonreasoning-consumer-energy.md, and larger
than the 23x per response measured on Qwen 3 32B in
/research/frugal/025-chung-2026-inference-energy-diagnosis-variance.md. The difference follows from the
comparison: here each model's own reasoning-off mode, on short prompts where the non-reasoning answer is
short, against 017's assumed 300 versus 5,000 output tokens and 025's comparison across tasks. The
methodology continues /research/frugal/027-luccioni-2024-power-hungry-processing.md and is the benchmark
/research/frugal/017 criticises as unrepresentative of batched production serving.

---
Retrieved: 2026-12-10
Search: Serper "AI Energy Score leaderboard 2026 update Hugging Face"; GitHub API huggingface/AIEnergyScore commits; Jina Reader on the v2 blog and huggingface.github.io/AIEnergyScore
