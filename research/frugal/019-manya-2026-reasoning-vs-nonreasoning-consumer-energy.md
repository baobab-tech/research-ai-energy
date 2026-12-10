# Reasoning modes of ten commercial models estimated at 15–20x the per-query energy of non-reasoning modes, from response time multiplied by an assumed power factor per model

**Topic:** Frugal AI — reasoning vs non-reasoning inference energy; demand-side abatement through model and prompt choice
**Source:** Manya & Hsu (Data-Driven EnviroLab and Department of Public Policy, UNC Chapel Hill), Thorpe & Vandenbergh (Climate Governance Lab, Vanderbilt Law School), Shirk (Vanderbilt University), Zhang & He (Arboretica, Rotterdam), 2026
**Type:** preprint
**URL:** https://arxiv.org/abs/2608.12350
**Published:** 2026-07-02

## Finding

Across 300 prompts sent to the reasoning and non-reasoning variants of five providers' models, the
authors estimate that reasoning variants used about 20x the energy of the non-reasoning baseline on the
lowest-complexity prompts and about 15x on the highest-complexity ones. Quality was compared by cosine
similarity of sentence embeddings between the two variants' answers, which exceeded 0.75 for every
prompt category; no accuracy score was computed. On the non-reasoning models, a "minimal answer"
instruction cut estimated energy 38–63% by task type, a terse "caveman" instruction 40–47% (with a 5%
increase on knowledge prompts), and an "energy-efficient persona" instruction 4–35%. The household
equivalents in the abstract (at least 141,000 US households for switching away from reasoning, up to
7,200 for the persona prompt) are extrapolations from these per-query differences under a daily-usage
assumption.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Reasoning vs non-reasoning energy, lowest-complexity prompts | ~20x | Estimated: client-side time to last token x assumed per-model power factor (GPU and non-GPU power x PUE) |
| Reasoning vs non-reasoning energy, highest-complexity prompts | ~15x | Same |
| Non-reasoning baseline median, knowledge prompts | 0.16 Wh | Same |
| Non-reasoning baseline median, create prompts | 0.68 Wh | Same |
| Semantic similarity, reasoning vs non-reasoning answers | >0.75 cosine for all question types | all-MiniLM-L6-v2 embeddings; similarity, not correctness |
| "Minimal answer" prompt | 38% (knowledge) to 63% (creation) lower estimated energy | Non-reasoning models; cosine similarity to baseline 0.55–0.73 |
| "Caveman" prompt | 40% (comprehension) to 47% (creation) lower; +5% on knowledge | Non-reasoning models; similarity 0.64–0.75 |
| "Energy-efficient persona" prompt | 4% (knowledge) to 35% (creation) lower | Non-reasoning models; median similarity 0.8–0.9 |
| Power factor, OpenAI reasoning vs non-reasoning model | 4,872.0 vs 410.4 (watts; energy = k x seconds / 3600) | Assumed from estimated parameter counts and batching of 16 (reasoning) or 32 (non-reasoning) concurrent requests |
| Prompts | 300: 50 in each of six Bloom's-taxonomy categories | Drawn from Chatbot Arena, Natural Questions, MMLU |
| Extrapolated saving, reasoning to non-reasoning | at least 141,000 US household-years of electricity | Authors' daily-usage assumption |

## Methodology

Energy is **estimated, not measured**. For each query the authors record the client-side time to last
token and the token count, then apply a per-model equation of the form E(Wh) = k x response time,
following Jegham et al. (2025) as modified by Bao et al. (2026). The constant k encodes assumed GPU and
non-GPU power, an assumed batch size (32 concurrent requests for non-reasoning models, 16 for
reasoning models) and PUE. Parameter counts for the closed models are the authors' estimates; the Gemini
3.1 figures are lower-bound estimates using Gemini 2.5 parameters. Requests were sent from the US at
night to limit queuing effects on response time.

The reasoning-to-non-reasoning ratio therefore combines two factors: the observed difference in
response time and the assumed difference in k between the two models of a provider. For OpenAI the
assumed k differs 11.9-fold (computed here from the paper's Table 3) before any response time enters. For
xAI the same model is used in both modes and k differs 2-fold. The ratio is not driven by observed token
counts alone.

Quality is assessed as semantic similarity between answers, using all-MiniLM-L6-v2 embeddings and
cosine similarity. The authors' statement that non-reasoning models "provide sufficient quality" rests on
that similarity measure.

## Limitations and conflicts

Funded by a William and Flora Hewlett Foundation grant to Hsu; no industry funding is declared. Two
authors are at Arboretica, a Rotterdam company. Vandenbergh's research is on private environmental
governance and behavioural abatement, which is the frame the paper adopts.

Every absolute Wh figure and every ratio inherits the assumed hardware, parameter counts and batching
for closed models whose deployment is undisclosed. Client-side timing includes network latency and
queuing. Cosine similarity of embeddings measures whether two answers say similar things, not whether
either is correct, so the paper does not establish an accuracy-per-joule trade-off. Reasoning models are
deployed for hard problems; a task set drawn from general user prompts is one where their advantage is
expected to be small. The household equivalents depend on an assumed global query volume.

## Relation to existing corpus

Brackets the reasoning-energy question from the client side, where
/research/frugal/017-oviedo-2026-production-inference-energy-test-time-scaling.md models a 13x rise from
longer generations under production batching, and
/research/frugal/029-hf-2025-ai-energy-score-v2-reasoning.md measures 154–697x on H100 for the same open
model with reasoning switched on. The three differ in method and boundary; all three find a large
multiplier. The estimation method is the one extended in
/research/ghg/033-jegham-2026-cleer-per-session-energy-closed-models.md.

---
Retrieved: 2026-12-10
Search: arXiv all:"reasoning models" AND all:"energy", sortBy=submittedDate; full text arXiv PDF v1
