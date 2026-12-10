# Training the 5,227 Hugging Face models with more than 5,000 downloads emitted an estimated 60,000 ± 24,000 tCO2e, with fewer than 0.2% of repositories disclosing any footprint

**Topic:** GHG — aggregate training emissions of open-weight models; disclosure quality
**Source:** Xinlei Wang (INSAIT, Sofia University; University of Sydney), Ruibo Ming (INSAIT), Jing Qiu (University of Sydney), Junhua Zhao (Chinese University of Hong Kong, Shenzhen; Shenzhen Institute of Artificial Intelligence and Robotics for Society), Jinjin Gu (INSAIT), 2026
**Type:** peer-reviewed (Proceedings of the 43rd International Conference on Machine Learning, PMLR 306); preprint arXiv 2605.01549
**URL:** https://arxiv.org/abs/2605.01549 ; PMLR PDF: https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26fv/wang26fv.pdf
**Published:** 2026-05 (preprint); 2026-09 (PMLR)

## Finding

The authors estimate training emissions for the 5,227 Hugging Face models with more than 5,000
downloads at about 6.0 × 10^4 tCO2e, with a propagated uncertainty of ±2.4 × 10^4 tCO2e. Annual
emissions from newly released models in this set grew from about 450 tCO2e in 2020-2021 to more than
40,000 tCO2e in 2024-2025. The United States (2.3 × 10^4 tCO2e) and China (2.0 × 10^4 tCO2e) account
for most of it. Only 2,422 of more than two million repositories carry a CO2 field and under 200
give more detail, so most of the estimate is imputed from compute or parameter counts.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Total training emissions, >5,000 downloads | ~6.0 × 10^4 tCO2e ± 2.4 × 10^4 | estimate; training only; open models on Hugging Face |
| Annual emissions, models released | ~4.5 × 10^2 tCO2e (2020-21) → >4.0 × 10^4 tCO2e (2024-25) | same |
| Projection | ~9.4 × 10^4 tCO2e in 2035 from ~4.0 × 10^4 in 2024 | projection |
| By country | US 2.3 × 10^4; China 2.0 × 10^4 tCO2e | region of training as disclosed or imputed |
| Training carbon intensity (ATCI), mean | 0.14 t/EFLOP foundation; 0.23 fine-tuned; 0.16 CV and multimodal; 0.13 NLP | emissions per exaFLOP of training compute |
| Emissions by class | foundation and individual 5.6 × 10^4 t; fine-tuned 0.4 × 10^4 t | |
| H-family vs A-family GPUs | ~56% lower emissions | regression, controlling for compute and grid factor |
| Repositories with any footprint disclosure | 2,422 with a co2_eq field; <200 with more detail; <0.2% overall | of >2 million repositories |
| Validation against disclosed values | ~74% within 2x; ~82% within 3x | models with disclosed emissions; central 95% of relative errors |

## Methodology

Emissions = (GPU power ÷ GPU throughput) × PUE × training FLOPs × time-amplification factor ×
regional grid factor. Tier 1 models (rich disclosure: hardware, GPU hours or FLOPs) are computed
directly and used to calibrate regressions; Tier 2 (partial disclosure, e.g. FLOPs only) imputes
hardware efficiency and overheads; Tier 3 (parameters only or nothing) uses parameter-based
regressions or category averages. A single PUE and time-amplification factor is applied because data
centres are not disclosed. Uncertainty is first-order error propagation of the multiplicative terms.
Repository counts by tier in Table 1b are 742 (Tier 1), 2,623 (Tier 2) and 3,273 (Tier 3).

## Limitations and conflicts

Partially funded by Bulgaria's Ministry of Education and Science (INSAIT infrastructure support); no
industry funding stated. Training only: excludes inference, failed and experimental runs, embodied
hardware, and all closed models, which the authors expect to exceed the open-model total. The
per-tier repository counts sum to 6,638, not the 5,227 models stated, which the paper does not
explain. Nearly half the counted repositories are Tier 3, where emissions are imputed from parameter
counts; the ±40% uncertainty is propagated parameter error, not an empirical range. Region and grid
factor are often imputed. Location-based grid factors only; no market-based treatment.

## Relation to existing corpus

The whole open-model total (~60,000 tCO2e across 5,227 models) is below single-run estimates for
one closed frontier model held in 032 (72,000 tCO2e AI Index; ~154,000 tCO2e Epoch, for Grok 4).
Fine-tuning's minor share of the total is consistent with the BERT fine-tuning ratios in 017 and
extends them to the platform scale. Watershed's framework (040) amortises training at 10,000 tCO2e
per frontier model, from a Llama model card.

---
Retrieved: 2026-12-10
Search: OpenAlex search="embodied carbon GPU accelerator life cycle", filter from_publication_date:2026-09-01 (returned PMLR v306 record); arXiv API id_list=2605.01549 for authors; PMLR PDF extracted with pdftotext -layout
