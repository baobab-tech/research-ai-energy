# A linear classifier on sentence embeddings beat every zero-shot LLM on a public-administration text task at 0.12 Wh per 189 documents, against 48.66 Wh for the most accurate LLM

**Topic:** Frugal AI — measured energy and accuracy of traditional machine learning against LLMs on the same task
**Source:** Zschache & Hartwig (Application Lab for AI and Big Data, German Environment Agency), 2026
**Type:** peer-reviewed
**URL:** https://doi.org/10.1038/s41598-026-45023-0
**Source note:** Scientific Reports 16, 12717; full text read from arXiv:2508.14170v2 (2026-04-21)
**Published:** 2026-04-17

## Finding

On a German public-consultation dataset (378 texts in 14 categories), the most accurate model was a
logistic-regression classifier on pre-trained sentence embeddings: accuracy 0.57 for 0.12 Wh to classify
189 test texts. The most accurate LLM, Qwen 2.5 72B used zero-shot on two H100s, reached 0.51 for 48.66
Wh, and the DeepSeek-R1 distilled reasoning models reached at most 0.46 for 80 to 702 Wh. Even a linear
model on TF-IDF features, under 0.01 Wh, outperformed several LLMs. The result is task-dependent: on four
further benchmark datasets at least one LLM beat the best traditional model, by 0.05 accuracy on news
classification (0.88 against 0.83, at 34.15 Wh against 0.0021 Wh) and by more than 0.08 on Yelp
sentiment. Energy correlated almost linearly with runtime.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Linear model, sentence embeddings, FKTG dataset | accuracy 0.57; 0.12 Wh per 189 texts; 1.64 s | Inference only, after loading; CodeCarbon (NVML + CPU), mean of 10 runs, one H100 node |
| Linear model, TF-IDF | accuracy 0.41; <0.01 Wh | Same |
| XGBoost, TF-IDF / embeddings | 0.47 / 0.47; <0.01 / 0.21 Wh | Same |
| Qwen 2.5 72B, zero-shot (2 GPUs) | accuracy 0.51; 48.66 Wh; 164 s | Same |
| Qwen 2.5 7B, zero-shot | accuracy 0.45; 5.58 Wh | Same |
| Llama 3.1 70B, zero-shot (2 GPUs) | accuracy 0.48; 48.60 Wh | Same |
| DeepSeek-R1-Distill-Llama-70B | accuracy 0.46; 702.06 Wh; 2,543 s | Same |
| Energy range across models on the same task | over six orders of magnitude | Same |
| News dataset, Llama 3.1 70B vs best linear model | accuracy 0.88 vs 0.83; 34.15 Wh vs 0.0021 Wh | Second-stage benchmark datasets |
| Energy vs runtime fit | R² 0.989–1.000 by hardware system | Linear regression of energy on runtime and runtime x GPU count; three systems |

## Methodology

Traditional models (logistic regression and XGBoost on bag-of-words, character TF-IDF or sentence
embeddings) are trained on half the data and tested on the other half; LLMs are used zero-shot with a
fixed prompt template through vLLM. Each experiment repeats over the same 10 random train-test splits.
Energy covers the inference step only, after model and data are loaded, and is recorded with CodeCarbon:
GPU energy from NVML, CPU energy estimated from TDP and utilisation because RAPL was unavailable on the
cluster. Hardware is the Capella cluster (4x H100 per node), with comparisons on A30 and V100 nodes. All
energy figures are measurements; the per-189-text unit is the authors' test set.

## Limitations and conflicts

Both authors are employees of the German Environment Agency (Umweltbundesamt); the paper states no
specific grant and acknowledges support from the Federal Ministry for the Environment (BMUV) and computing
time at TU Dresden and Leipzig University. No competing interests are declared. The comparison is
asymmetric by design: traditional models are trained on task data while LLMs are zero-shot, so fine-tuned
or few-shot LLMs could narrow the accuracy gap. The main dataset is small and domain-specific. The TDP-based
CPU estimate overstates CPU energy on a shared node, which the authors note inflates the traditional
models' energy and so works against their own finding. Training energy of the traditional models and
model-loading energy are excluded. Accuracies on the main dataset are low for every model (0.30–0.57).

## Relation to existing corpus

A measured case of a classical method matching or beating an LLM on accuracy at two to five orders of
magnitude less inference energy, on one task, and of the reverse on others. It extends the task-specific
versus multi-purpose gap in /research/frugal/027-luccioni-2024-power-hungry-processing.md from fine-tuned
transformers to non-neural models, and supports the claim in
/research/frugal/017-oviedo-2026-production-inference-energy-test-time-scaling.md that traditional NLP
techniques can cut energy by orders of magnitude on classification.

---
Retrieved: 2026-12-10
Search: arXiv ("traditional machine learning" OR "classical machine learning" OR BERT OR "logistic regression") AND LLM AND energy AND (accuracy OR F1), sortBy=submittedDate; Crossref bibliographic query for the journal version
