# Frugal AI

26 excerpts on what reduces AI energy in measured systems, what does not, and the limits of efficiency
as a strategy: model and task choice, precision, serving, agents, accelerators, benchmarks and standards.

[Full index](_index.md)

## Established figures

| Figure | Boundary | Status | Source |
|---|---|---|---|
| Image generation 2.907 kWh vs text classification 0.002 kWh per 1,000 inferences (>1,450x) | GPU+CPU+RAM of one A100 node, batch 1 | Measured | [027](027-luccioni-2024-power-hungry-processing.md) |
| Linear classifier: accuracy 0.57 at 0.12 Wh per 189 texts; best LLM (Qwen 2.5 72B) 0.51 at 48.66 Wh | GPU (NVML) + TDP-estimated CPU, inference only | Measured | [032](032-zschache-2026-classical-vs-llm-text-classification.md) |
| Task type swings energy 25x within one model; utilisation 3–5x | GPU energy, H100 and B200, 46 models | Measured | [025](025-chung-2026-inference-energy-diagnosis-variance.md) |
| FP8 vs BF16 energy per token: median +30% at batch 8–16, median −11% at batch 65–256 | GPU energy, H100 and B200 | Measured | [025](025-chung-2026-inference-energy-diagnosis-variance.md) |
| INT8 decode 2–3x more energy than FP32; INT4 at parity | GPU, one H100, bitsandbytes | Measured | [021](021-delavande-2026-quantization-batching-serving-energy.md) |
| 4-bit 6–16% less energy per token than 8-bit, but median +66% and up to 3.5x more per completed agent task on affected tasks | CPU package + GPU board, A100, llama.cpp | Measured | [031](031-abkin-2026-quantized-agents-energy-per-task.md) |
| FP4 on 8x B200: 0.064 J/token (Llama 3.1 8B), 0.10 (Llama 2 70B), 6.0–7.7 (405B) | AC wall power of whole server, full load, no PUE | Measured power and throughput; J/token computed | [028](028-mlcommons-2025-mlperf-inference-power-fp4-b200.md) |
| Sequential HF Transformers to TGI: 12.5x lower energy per request; with fixed 500 ms spacing 100x | GPU, Llama 3.1-8B on H100 | Measured | [021](021-delavande-2026-quantization-batching-serving-energy.md) |
| Speculative decoding: 2.51x saving to 0.63x (a 1.6x penalty) by model and dataset | GPU, A5000/A6000 | Measured | [022](022-dutta-2026-speculative-decoding-energy.md) |
| MoE with 1.3B active: 0.96 J/token vs 0.45 for a dense 1B (2.1x) | SoC power rails, Jetson Orin Nano | Measured | [023](023-alfarizy-2026-moe-sparsity-edge-energy.md) |
| Cluster reconfiguration cut inference energy 42% (24 h); 23.4% at high load | GPU, 11 servers of 8x H100 | Measured; 47–56% from simulation | [012](012-stojkovic-2025-dynamollm-energy-efficient-inference.md) |
| Distillation incl. 32B teacher: 1.2x (13B) to 2.4x (1B) the energy of plain fine-tuning | NVML GPU on one H100, full pipeline | Measured; ratios computed | [033](033-lambert-2026-distillation-end-to-end-energy.md) |
| Reasoning post-training: 98,464 vs 5,659 kWh (17x); development 82.2% of compute | GPU power x 1.74 x PUE 1.2 | Measured then scaled | [018](018-morrison-2026-olmo3-reasoning-posttraining-17x.md) |
| Test-time scaling: 0.31 to 3.91 Wh median per query (13x) | Full node x PUE | Modelled | [017](017-oviedo-2026-production-inference-energy-test-time-scaling.md) |
| Reasoning on vs off, same model: 154x, 514x, 697x | GPU only, H100, 1,000 queries | Measured | [029](029-hf-2025-ai-energy-score-v2-reasoning.md) |
| Reasoning vs non-reasoning, ten commercial models: 15–20x | Response time x assumed power factor | Estimated | [019](019-manya-2026-reasoning-vs-nonreasoning-consumer-energy.md) |
| 61–93% of reasoning steps truncatable without changing the answer | Tokens and steps; no energy | Measured | [020](020-zhai-2026-reasoning-redundancy-structural.md) |
| Coding agents: 126–1,376 kJ per task; GPU telemetry misses 48–80% of system energy | Full system via IPMI, 2x RTX PRO 6000 Blackwell | Measured | [030](030-luo-2026-agent-energy-full-system-blackwell.md) |
| Agents 32–105x the energy per token of batched serving; thinking off −74% at the same resolve rate | Same | Measured | [030](030-luo-2026-agent-energy-full-system-blackwell.md) |
| 20-step agent task: 3B model 0.39 kJ vs 27B 4.2 kJ; 100 steps: 1.7B 39 kJ vs 8B 10.4 kJ | GPU board, RTX 5060 Ti, synthetic tasks | Measured | [034](034-siraj-2026-right-sizing-agent-models.md) |
| Accelerator idle power 20% of TDP (NVIDIA, AMD) to 80% (Cerebras); Cerebras parity with H100 above 34% duty cycle | Accelerator power | Measured | [024](024-golden-2026-accelerator-competition-idle-power.md) |
| MLPerf Inference power results: 337 (v5.0), 24 (v5.1), 0 (v6.0), 0 (v6.1) | Published summary files | Count | [028](028-mlcommons-2025-mlperf-inference-power-fp4-b200.md) |

## How to read these numbers

**Per-token and per-task results can point in opposite directions.** A lower precision or a smaller
model that saves energy per token can cost more per completed task when it generates more tokens or
fails more often, and failed attempts are repeated
([031](031-abkin-2026-quantized-agents-energy-per-task.md),
[034](034-siraj-2026-right-sizing-agent-models.md)). Reasoning effort works the same way: switching
thinking off saved 74% where the resolve rate held, while low effort on gpt-oss-20b raised energy per
resolved task 252% as its resolve rate fell from 46% to 8% ([030](030-luo-2026-agent-energy-full-system-blackwell.md)).

**Precision savings depend on batch size.** INT8 on an H100 cost more in memory-bound decode
([021](021-delavande-2026-quantization-batching-serving-energy.md)); native FP8 cost more at batch 8–16
and less above 64 ([025](025-chung-2026-inference-energy-diagnosis-variance.md)). The FP4 B200 figures
in [028](028-mlcommons-2025-mlperf-inference-power-fp4-b200.md) are at full load; their 2.7x advantage
over an FP8 H100 submission mixes vendor, server, GPU generation and precision.

**Boundaries differ by up to the whole non-GPU platform.** GPU-only figures (021, 022, 025, 029, 033,
034) exclude CPUs, memory, fans and power supply; on an agent server those were 48–80% of the total
([030](030-luo-2026-agent-energy-full-system-blackwell.md)). MLPerf wall power includes the whole
server but no facility overhead and no idle time. Only 017 and 018 apply a PUE.

**Reasoning multipliers are not one quantity.** 154–697x compares one open model with its own reasoning
switched off on short prompts ([029](029-hf-2025-ai-energy-score-v2-reasoning.md)); 23–25x compares
reasoning tasks with conversation tasks ([025](025-chung-2026-inference-energy-diagnosis-variance.md));
13x assumes 5,000 against 300 output tokens under production batching
([017](017-oviedo-2026-production-inference-energy-test-time-scaling.md)); 15–20x rests on assumed
power factors for closed models, 11.9x apart for OpenAI's pair, and on embedding similarity as the
quality test ([019](019-manya-2026-reasoning-vs-nonreasoning-consumer-energy.md)).

**Headline serving savings depend on the baseline.** The 100x in
[021](021-delavande-2026-quantization-batching-serving-energy.md) is against sequential requests in a
research library, and the 42% in [012](012-stojkovic-2025-dynamollm-energy-efficient-inference.md)
against one fixed pool at maximum clock, falling to 23.4% at high load. Most of 012's money saving is
GPU consolidation ($1,362.70/h) against $4.40/h of electricity.

**Model choice moves energy further than technique.** The task spread in
[027](027-luccioni-2024-power-hungry-processing.md) exceeds 1,450x, and a classical classifier beat
every zero-shot LLM on one public-administration task at about 400 times less energy
([032](032-zschache-2026-classical-vs-llm-text-classification.md), ratio computed). On news and
sentiment datasets an LLM was more accurate, so the result is task-specific.

**Producing a smaller model has its own cost.** Counting the teacher, distillation used more energy
than fine-tuning the student directly at every size tested, and plain fine-tuning reached higher
quality at 7B and 13B ([033](033-lambert-2026-distillation-end-to-end-energy.md)). The 5–10x
distillation saving cited in [017](017-oviedo-2026-production-inference-energy-test-time-scaling.md)
refers to inference.

**Accelerator efficiency claims need a duty cycle.** Specialised silicon idles at 30–80% of TDP
([024](024-golden-2026-accelerator-competition-idle-power.md)). The claims held here and what they rest on:

| Claim | What it rests on |
|---|---|
| FPGA at 6.0x a V100S ([003](003-zeng-2024-flightllm-fpga.md)) | Batch 1, against an unoptimised baseline; 3.8x against an A100 with vLLM; margin falls to batch 64; compressed 3.5-bit model at worse perplexity |
| Photonic accelerator ([013](013-hua-2025-photonic-accelerator-ultralow-latency.md)) | 2.38 TOPS/W including lasers; advantage is latency on an Ising problem, not inference |
| Silicon neuron ([014](014-pazos-2025-silicon-transistor-neuromorphic.md)) | Two 180 nm transistors; no network built |
| Memristive synapse ([006](006-weilenmann-2024-memristor-synaptic.md)) | 96x estimate against a well-utilised A100; 966x only against an under-utilised one; synapses only |
| Survey range 3.1x to 10,000x ([016](016-kachris-2025-hardware-accelerators-llm-survey.md)) | 26 schemes, 15 with an energy figure, each against a different baseline; ASICs simulated, mostly at 40–55 nm, one at 22 nm; no energy figure against an A100 or H100 |

None reports a duty cycle against a deployed workload.

**Efficiency and carbon are separate gaps.** Compute efficiency does not imply energy efficiency, and
neither implies carbon efficiency ([026](026-wright-2025-compute-energy-carbon-efficiency.md)); the
rebound argument in that paper is asserted without measurement. The nearest quantitative work is a
sector model in [../narrative/026](../narrative/026-he-2026-adoption-side-net-energy-increase.md).

**Standards set practice, not limits.** ITU-T L.1802 (07/2026) recommends low-precision deployment and
batching with no energy metric, threshold or disclosure
([035](035-itu-2026-l1802-energy-saving-deep-learning.md)).

## Gaps

- No measurement of an AI rebound effect. The only quantitative work is modelled.
- No controlled FP4 against FP8 comparison on the same system. The FP4 B200 figures are one vendor's
  full-load submission.
- MLPerf Inference v6.0 and v6.1 publish no power results at all, so no audited 2026 energy figure for
  any accelerator exists.
- No measurement of concurrent agents sharing a server; the agent studies run one task at a time.
- No study tests whether a distilled model's inference savings repay the energy of producing it.
- No 2026 standard defines an energy metric or disclosure for AI inference. ISO/IEC TR 20226:2025,
  CEN/CLC/TR 18145:2025 and AFNOR Spec 2314 were not read; no 2026 AFNOR revision was found.
- No AI Energy Score release after December 2025.
- No accelerator efficiency claim in this folder reports a duty cycle against a deployed workload.
