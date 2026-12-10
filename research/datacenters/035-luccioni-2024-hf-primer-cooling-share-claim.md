# Hugging Face's AI and environment primer puts cooling at 30-40% of data-centre energy with no citation; LBNL's US model puts all non-IT load at 31% in 2024

**Topic:** Data-centre infrastructure — checking a circulating claim about the cooling share of data-centre energy
**Source:** Luccioni, S., Trevelin, B. and Mitchell, M. (Hugging Face), *The Environmental Impacts of AI – Policy Primer*, 2024
**Type:** NGO/corporate policy primer (company-authored explainer; checked against an agency report)
**URL:** https://huggingface.co/blog/sasha/ai-environment-primer
**Source note:** PDF version at https://www.sashaluccioni.com/assets/AI%20+%20Environment%20Primer%20(Hugging%20Face).pdf, same text on this point
**Published:** 2024-09-03

## Finding

The primer states that "on average, 40-50% of the energy used by a data center is used for powering the computing equipment, with a further 30%–40% dedicated to cooling the equipment." The sentence carries no citation in either the blog or the PDF version, while neighbouring sentences do, so the primer gives no primary basis for the figure. The "as much as 40%" version that circulates is the upper end of this unsourced range. The figure does not fit the best-documented national estimate in the corpus: LBNL's 2026 model puts all infrastructure (cooling, power conversion and other non-IT load together) at 31% of US data-centre electricity in 2024, down from 36% in 2018. A cooling share of 30-40% of total energy would by itself exceed LBNL's total non-IT share, and an IT share of 40-50% implies a PUE of 2.0 to 2.5, against LBNL's modelled US average of 1.45 (both comparisons the excerpt author's arithmetic).

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| IT share of data-centre energy, primer | 40-50% | No citation |
| Cooling share, primer | 30-40% | No citation |
| Implied PUE from the primer's IT share | 2.0 to 2.5 | Excerpt author's arithmetic, 1/0.5 and 1/0.4 |
| Infrastructure share of US data-centre electricity, LBNL | 36% (2018), 31% (2024) | Modelled; all non-IT load, of which cooling is part (`016`) |
| US average PUE, LBNL | 1.45 (2024); 1.145 for AI-serving facilities | Modelled (`016`) |
| Cooling share cited in a peer-reviewed simulation paper | 30-50% of total data-centre electricity | Cited to prior literature, not measured (`004`) |

## Methodology

The primer's text was read in both published versions and the footnotes checked for a source attached to the cooling sentence; none is attached. The comparison figures come from excerpts verified in this pass. No search found a primary measurement giving a 30-40% fleet-average cooling share for current data centres.

## Limitations and conflicts

The primer's authors are Hugging Face staff; Luccioni also co-founded the Sustainable AI Group behind the CLEER dashboard (`../ghg/047-jegham-2026-cleer-per-session-energy-closed-models.md`). The primer is a policy explainer, not research, and makes no claim to have measured the figure. The cooling share does vary by facility: small and legacy sites with PUEs near 2 (`012-lei-2025-us-small-midsize-dc-cbecs.md` estimates 1.82-2.28 for US small data centres) could have cooling near 30-40% of total energy, so the range is plausible for that part of the stock and wrong as an average for current, hyperscale-weighted consumption. LBNL's 31% is itself modelled.

## Relation to existing corpus

Same pattern as the PUE of 2.23 in `015-setyo-2025-dc-energy-efficiency-thermal-review.md`: a share figure with no stated population or year, which implies a PUE well above the energy-weighted national estimate in `016-lbnl-2026-us-dc-energy-2025-update.md`. The 30-50% cooling figure in `004-kim-2024-data-center-pue-economizers.md` is also secondhand.

---
Retrieved: 2026-12-10
Search: named lead; Serper "\"AI and the Environment\" Hugging Face primer cooling 40% energy" found the PDF; blog version via Jina Reader
