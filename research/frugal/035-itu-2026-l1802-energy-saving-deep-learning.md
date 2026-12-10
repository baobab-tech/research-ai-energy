# ITU-T L.1802 (07/2026) sets requirements for energy-saving practice in deep learning computing, with no measurement method, metric threshold or reporting obligation

**Topic:** Frugal AI — international standards on energy-efficient AI; 2026 status
**Source:** International Telecommunication Union, Telecommunication Standardization Sector (ITU-T), Recommendation L.1802, 2026
**Type:** agency report
**URL:** https://www.itu.int/epublications/publication/itu-t-l-1802-2026-07-energy-saving-strategy-for-deep-learning-computing
**Published:** 2026-07

## Finding

ITU-T Recommendation L.1802, "Energy saving strategy for deep learning computing", in force from July
2026, is a list of practices. It identifies five components of deep-learning energy use (computing
hardware, storage, network, cooling, power delivery), names the causes of waste in each, and sets
numbered requirements for the computing stage: hardware-aware model design, hyperparameter and batch
configuration, mixed-precision training, deployment at INT8, FP8 or FP4 where the hardware supports it,
utilisation monitoring, energy-aware scheduling and KV-cache management. Requirements are phrased as
"required" or "recommended" practices; the Recommendation defines no energy-per-task metric, no
measurement boundary, no threshold and no disclosure. Its one quantitative use case, an informative
appendix, shows that an intermediate GPU clock frequency minimises energy for LLM inference on an A6000.
Smaller or task-specific models appear only in a note listing pruning, quantisation and distillation as
compression options; whether AI is needed for a task is not addressed.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Status | In force, L.1802 (07/2026) | ITU-T Recommendation |
| Scope | factors affecting energy efficiency in deep learning computing; energy-saving strategies | Clause 1 |
| Energy components named | computing hardware, data storage, network communication, cooling, power infrastructure | Clause 7.1 |
| Inference precision requirement | Req 3-4-1: recommended to deploy at INT8/FP8/FP4 where the hardware supports it; Req 3-4-2: required to validate accuracy-latency-energy trade-offs | Clause 8.2.3.4 |
| Inference serving requirement | Req 2-4-1: required to configure dynamic and continuous batching by traffic pattern | Clause 8.2.2.4 |
| Monitoring indicators required | throughput per watt, utilisation, energy per training iteration, thermal status | Req 4-2-2 |
| DVFS use case | intermediate clock frequency gives lowest energy for LLM inference on one A6000 | Appendix I, informative; values in a figure only |
| Background figure cited | ~1,287 MWh and 552 tCO2e to train one LLM | Patterson et al. 2021 (GPT-3), cited in the introduction |

## Methodology

A standards text, not a study. Clause 7 sets out a causal framework from configuration and orchestration
inefficiencies to high energy use; clause 8 converts it into requirements for the computing stage and
refers network, cooling and power-supply savings to other ITU-T Recommendations (L.1390, Y.3329, L.1327,
L.1240). Terms such as energy efficiency and energy saving are taken from ISO/IEC 13273-1 and ISO/TS
50044. The only measured result is the informative DVFS appendix, whose numbers appear in a figure.

## Limitations and conflicts

The retrieved text names no contributing organisations and states no funding. Conformance is not tied to any measured outcome, so a
deployment can satisfy every "required" practice without reporting energy. Several requirements
encode claims that measurements in this folder qualify: lower-precision deployment is recommended without
the batch-size condition under which it saves energy. The introduction states without a source that
GPT-4 has over one trillion parameters. The retrieved text is the ITU e-publication HTML; figures were not
read.

## Relation to existing corpus

The precision requirement is the practice that
/research/frugal/021-delavande-2026-quantization-batching-serving-energy.md and
/research/frugal/025-chung-2026-inference-energy-diagnosis-variance.md find saves energy only at large
batch, and that /research/frugal/031-abkin-2026-quantized-agents-energy-per-task.md finds can raise
energy per completed agent task; Req 3-4-2's requirement to validate the energy trade-off is the
safeguard. The DVFS appendix matches the frequency result in
/research/frugal/012-stojkovic-2025-dynamollm-energy-efficient-inference.md. No other 2026 standard on
frugal or energy-efficient AI was retrieved in this pass: AFNOR Spec 2314 (2024) shows no 2026 revision,
and ISO/IEC TR 20226:2025 and CEN/CLC/TR 18145:2025 were found only as sales-catalogue or sample
pages and were not read.

---
Retrieved: 2026-12-10
Search: Serper "ITU-T recommendation energy efficiency AI model inference measurement 2026"; Jina Reader on the ITU e-publication
