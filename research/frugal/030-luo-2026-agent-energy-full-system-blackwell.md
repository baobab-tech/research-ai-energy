# LLM coding agents on a two-GPU Blackwell server used 126–1,376 kJ per task; GPU telemetry missed 48–80% of system energy, and switching thinking off cut energy 74% at the same resolve rate

**Topic:** Frugal AI — measured full-system energy of agentic, multi-turn workloads; which levers reduce it
**Source:** Luo, Li, Wang & Chen (Hong Kong University of Science and Technology, Guangzhou) and D. Wang (Tsinghua University), 2026
**Type:** preprint
**URL:** https://arxiv.org/abs/2609.29707
**Published:** 2026-08-31 (v1); 2026-12-06 (v2, extended version of a NeurIPS 2026 workshop paper)

## Finding

On a bare-metal server with two NVIDIA RTX PRO 6000 Blackwell GPUs, coding agents running SWE-bench
Verified and Terminal-Bench 2.1 tasks one at a time used 126 to 1,376 kJ of system energy per task,
measured at the baseboard management controller. The CPUs and other components drew a nearly constant
574–602 W throughout each task, including while the GPUs waited for tools, so GPU-only telemetry missed
48.4–51.0% of system energy for the dense Qwen3.8-27B and 73.6–80.1% for gpt-oss-20b. Energy therefore
tracked task duration. Per output token, the sequential agents used 32–105x the system energy of the
same server batching ShareGPT requests at 16 per second. Switching off Qwen3.8-27B's thinking shortened
SWE-bench Verified tasks 71% and cut their energy 74% with the resolve rate unchanged at 78%; a 300 W
GPU power cap and a second GPU changed energy per task by less than run-to-run variation.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Qwen3.8-27B (dense, BF16, 2 GPUs), SWE-bench Verified | 79.0% resolved; 12.9 min, 967 kJ per task; 32,868 mJ per output token | Full system via IPMI, 100 sampled tasks, one task at a time |
| Qwen3.8-27B, Terminal-Bench 2.1 | 50.6% resolved; 20.4 min, 1,376 kJ per task; 36,265 mJ per token | Same, 79 tasks |
| gpt-oss-20b (MoE, MXFP4, 1 GPU), SWE-bench Verified | 37.0% resolved; 2.6 min, 126 kJ per task; 10,118 mJ per token | Same |
| gpt-oss-20b, Terminal-Bench 2.1 | 19.0% resolved; 5.2 min, 232 kJ per task; 33,125 mJ per token | Same |
| Share of system energy missed by GPU telemetry | 48.4–51.0% (Qwen3.8-27B); 73.6–80.1% (gpt-oss-20b) | NVML vs IPMI |
| Power breakdown, Qwen3.8-27B on SWE-bench Verified | GPUs 643 W (51.6%), CPUs 357 W (28.7%), DRAM 21 W (1.7%), other 223 W (18.0%) of 1,245 W | Other includes 76 W of fans and an estimated ~7% PSU loss |
| Loaded-idle power as share of average system power | 60–61% (Qwen3.8-27B); 83–87% (gpt-oss-20b) | 300 s idle measurement with the model loaded |
| Agent vs batched serving, per output token | 32–105x; Qwen3.8-27B 32,868 vs 896 mJ/token at 16 req/s | Serving: ShareGPT, Poisson arrivals, continuous batching |
| Thinking off, Qwen3.8-27B, 50 SWE-bench Verified tasks | 875 to 226 kJ per task; resolve rate 78.0% both ways | Energy per resolved task −74% |
| Thinking off, Qwen3.8-27B, 40 Terminal-Bench 2.1 tasks | 1,366 to 919 kJ; resolved 50.0% to 42.5% | −21% per resolved task, not significant |
| gpt-oss-20b low effort, SWE-bench Verified | 116 to 71 kJ per task; resolved 46.0% to 8.0% | Energy per resolved task +252% |
| Thinking, single-stream maths (Qwen3.8-27B) | +76–200% energy per problem from 76–184% more tokens; energy per token changes by at most 1.6% | AIME 2022–2024 and MATH-500; AIME accuracy 78.9% on, 85.6% off |
| Run-to-run variation | resolve rate up to 20 points, mean energy per task up to 57% | Ten tasks rerun with a different seed |

## Methodology

GPU power from NVML, CPU and DRAM from RAPL (cross-checked against IPMI to within 0.1–0.3%), and full
system power from IPMI on the server's baseboard management controller; the residual is attributed to
fans, power-supply losses, motherboard and storage. The agent framework is mini-SWE-agent 2.4.6, one bash
command per step, with each task in a fresh Firecracker microVM. Models are served by vLLM with chunked
prefill and prefix caching; Qwen3.8-27B uses tensor parallelism across both GPUs, gpt-oss-20b runs on one
GPU with the second idle. Energy per task includes failed attempts. All figures are direct measurement;
the split of "other" power into fans, PSU loss and the rest is an estimate.

## Limitations and conflicts

Academic authors; no funding statement appears in the preprint. One server, two models, two agent
benchmarks, one agent framework. The platform pairs two 330 W CPUs with two 600 W workstation GPUs and has
deep CPU idle states disabled, which raises the non-GPU share; the authors state that with idle states
enabled GPU-only telemetry would miss less. Agents run one task at a time, which is the condition under
which idle platform power is charged to a single task; concurrent agents would share it, and the authors
leave that untested. There is no external power meter to validate the BMC readings, and other users'
workloads occasionally ran on the server, changing system power by tens of watts. No PUE or facility
overhead is included. Several knob effects fall inside the measured run-to-run variation, which the
authors report rather than claiming them.

## Relation to existing corpus

Measures directly what /research/frugal/017-oviedo-2026-production-inference-energy-test-time-scaling.md
excludes by construction (tool calling and agent loops) and what the folder's per-query studies omit.
The 32–105x per-token gap against batched serving is the same mechanism as the batching gains in
/research/frugal/021-delavande-2026-quantization-batching-serving-energy.md and the idle-power penalty in
/research/frugal/024-golden-2026-accelerator-competition-idle-power.md. The thinking-off result is the
energy counterpart of the redundancy measured without energy in
/research/frugal/020-zhai-2026-reasoning-redundancy-structural.md. Task-level energy with failed attempts
counted is also the metric in /research/frugal/031-abkin-2026-quantized-agents-energy-per-task.md and
/research/frugal/034-siraj-2026-right-sizing-agent-models.md.

---
Retrieved: 2026-12-10
Search: arXiv abs:(B200 OR Blackwell OR GB200) AND abs:energy AND abs:inference, sortBy=submittedDate; full text arXiv PDF v2
