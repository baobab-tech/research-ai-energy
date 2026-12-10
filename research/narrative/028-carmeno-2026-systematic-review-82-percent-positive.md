# 82% of environmental studies of AI portray its impact as positive; 92% of application-level studies do, 53% of systemic ones

**Topic:** narrative — what the evidence base on AI and the environment contains
**Source:** Noemi Luna Carmeno (Universitat de Barcelona), Tiago Domingos (Instituto Superior Técnico, Universidade de Lisboa), Daniel W. O'Neill (Universitat de Barcelona; University of Leeds), 2026
**Type:** preprint (systematic literature review, arXiv v2)
**URL:** https://arxiv.org/abs/2602.24091
**Published:** 2026-10 (v2, 2026-10-02; v1 2026-02-27)

## Finding

A PRISMA systematic review of 1,291 studies (523 environmental, 768 well-being) selected from 6,655 records finds that 82% of environmental studies portray AI's impact as positive and 8% as negative. The positive share falls with the level at which impacts are assessed: 92% of application-level studies are positive, 69% of computing-related studies and 53% of systemic studies. Application-level work is 58% of the environmental sample and systemic work 11%, so the headline optimism is carried by studies of individual applications. 72% of environmental studies address only energy use and CO2; water appears in under 5%. The authors attribute the skew partly to "selection effects and narrow system boundaries." Well-being studies split 44% positive, 46% negative.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Records / included studies | 6,655 / 1,291 (523 environmental, 768 well-being) | Scopus, arXiv, NBER Working Papers plus citation tracking; English, 2010 to 31 Dec 2024 |
| Environmental studies, positive / negative sentiment | 82% / 8% | Sentiment coded from the balance of impacts each study's authors report |
| Positive share by level | application-level 92%; computing-related 69%; systemic 53% | Levels adapted from Kaack et al. (2022) |
| Environmental studies by level | application-level 58%; systemic 11% | Share of 523 |
| Environmental studies on energy use and CO2 | 72% | Impact type |
| Environmental studies on water | <5% | Impact type |
| Environmental studies, method and scale | 62% quantitative; 55% micro | — |
| Systemic-impact studies on rebound / on consumer-behaviour shifts | 31% / 40% | Share of systemic studies |
| Well-being studies, positive / negative | 44% / 46% | — |

## Methodology

Systematic review under PRISMA 2020, with separate environmental and well-being searches. Screening was blind to authorship and publication source. Studies at critical risk of bias were excluded. Extraction used an inductively developed coding frame; for studies rated "less relevant", about 30% of the sample, extraction was assisted by Microsoft 365 Copilot with standardised prompts, and the authors state every item was checked manually against the original. Sentiment is a count of how each study characterises AI's impact, not a synthesis of effect sizes: the review measures what the literature says, not what AI does. It nets no emissions.

## Limitations and conflicts

Funded by the European Union's Horizon Europe programme, grant 101137914 (MAPS, "Models, Assessment, and Policies for Sustainability"). The authors declare no competing interests.

The corpus ends on 31 December 2024, so post-2024 work on generative-AI load is outside it. Sentiment coding is a judgement on each study's overall balance, with "neutral" assigned where none is discernible; screening and extraction were conducted by the first author (per the author-contributions statement), and the review reports no inter-coder agreement statistic. LLM-assisted extraction on about 30% of studies adds a coding channel that manual checking is stated to control. The positive share is a property of what researchers chose to study: application papers typically present a tool designed to improve environmental performance.

## Relation to existing corpus

`narrative/018-ai-climate-resilience-systematic-review-2025.md` classifies a smaller resilience-framed literature (385 studies) by adaptation and mitigation without coding sentiment; the two reviews count different things. The application-level optimism measured here is the literature-level counterpart of the catalogue in `narrative/010-alzoubi-2024-green-ai-initiatives-validation-gap.md`, whose tools report benefits without validation. Neither review nets AI's own footprint against claimed benefits.

---
Retrieved: 2026-12-10
Search: arXiv API id_list=2602.24091 (v2 found, 2026-10-02); v2 PDF retrieved and text-extracted
