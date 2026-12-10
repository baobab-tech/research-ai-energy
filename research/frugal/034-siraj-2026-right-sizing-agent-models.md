# Smaller agent models used a tenth of a 27B model's energy per completed 20-step task but up to four times an 8B model's at 100 steps, because failed tasks are repeated

**Topic:** Frugal AI — whether smaller models are greener for agents; energy per successfully completed task
**Source:** Siraj (Leeds University Business School; Ca' Foscari University of Venice) & Barbati (Ca' Foscari University of Venice), 2026
**Type:** preprint
**URL:** https://arxiv.org/abs/2610.19345
**Published:** 2026-10-14 (v1); 2026-10-29 (v2)

## Finding

When an agent's task succeeds only if every step succeeds, a model with lower energy per call can use more
energy per completed task, because failed tasks are repeated. The paper derives crossover task lengths
beyond which the more reliable model uses less of a resource per completed task, and tests them in a
pilot of 15 open-weight models (0.6B to 27B parameters) on two synthetic agent tasks with measured GPU
energy. The predicted crossover fell within the observed range for 72 of 88 observed crossovers. In the
order task, at 20 steps Llama 3.2 3B used 0.39 kJ per completed task against 4.2 kJ for the 27B model; at
100 steps Qwen3 1.7B used 39 kJ against 10.4 kJ for Qwen3 8B. In the harder tools task, the 27B model was
the lowest-energy choice from about 50–60 steps, and only 6 of the 15 models completed any 50-step task.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Order task, 20 steps, energy per completed task | Llama 3.2 3B 0.39 kJ vs Qwen3.8 27B 4.2 kJ | GPU board energy via NVML at 20 Hz; RTX 5060 Ti 16 GB; Ollama |
| Order task, 100 steps | Qwen3 1.7B 39 kJ vs Qwen3 8B 10.4 kJ | Same |
| Tools task, model with lowest energy per completed task | 27B model from about 50–60 steps | Same |
| Tools task, models completing any 50-step task | 6 of 15 | Same |
| Predicted vs observed crossover lengths | 72 of 88 observed crossovers within the predicted range | Closed-form model using per-step reliability and energy per step |
| Example crossover, order task | Llama 3.2 3B vs Qwen3 8B: energy ratio per step 0.34; crossover 107 steps (closed form), 94 observed (95% CI 72–112) | Table 10 |
| Models | 15 open-weight models from Qwen, Gemma, Llama, Ministral and GLM, 0.6B–27B | Each run alone, fully in GPU memory |

## Methodology

The decision model treats task success as a series system: if a model succeeds at each step with
probability ρ, an L-step task succeeds with probability ρ^L, and the expected resource per completed task
is the resource per attempt divided by that probability. Two models exchange rank at a crossover length
that depends on their per-step reliabilities and per-step resource use; energy, time and cost each have
their own crossover. Per-step reliability is estimated from where each run first fails, with
Clopper-Pearson intervals and bootstrap intervals for crossovers. The pilot tasks are synthetic: an
order-total task where an error is a wrong number, and a customer-account tools task with state that
the agent must track. Energy is measured GPU board energy summed over each call.

## Limitations and conflicts

Academic authors; no funding statement was found in the preprint. The pilot is
small: two synthetic tasks, one consumer GPU, local serving through Ollama, and GPU-board energy only,
which the authors state is a lower bound that excludes CPU, memory and cooling. Real agent tasks do not
have constant per-step reliability, and the paper gives conditions under which the structure holds when
reliability changes during a task rather than testing them on production workloads. Energy per completed
task charges every failed attempt to the successes, which assumes a failed task is retried rather than
abandoned.

## Relation to existing corpus

Supplies the mechanism behind the per-completed-task reversals measured in
/research/frugal/031-abkin-2026-quantized-agents-energy-per-task.md (precision) and the resolve-rate
effects in /research/frugal/030-luo-2026-agent-energy-full-system-blackwell.md (reasoning effort): a
cheaper-per-call configuration loses once its failure rate compounds over enough steps. It qualifies the
model-choice result in /research/frugal/027-luccioni-2024-power-hungry-processing.md, which compares
single inferences, for multi-step use.

---
Retrieved: 2026-12-10
Search: arXiv abs:agent* AND abs:energy AND (abs:LLM OR abs:"language model") AND (abs:measur* OR abs:joule*), sortBy=submittedDate; full text arXiv PDF v2
