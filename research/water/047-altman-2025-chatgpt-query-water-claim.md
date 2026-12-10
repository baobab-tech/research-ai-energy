# Altman's 0.32 mL per ChatGPT Query Is One Sentence in a Blog Post, With No Boundary, Method or Model Stated

**Topic:** Water — per-query water claims; what the OpenAI figure covers
**Source:** Sam Altman (OpenAI chief executive), 2025, "The Gentle Singularity", personal blog
**Type:** corporate disclosure (executive statement on a personal blog; no accompanying document)
**URL:** https://blog.samaltman.com/the-gentle-singularity
**Published:** 2025-06

## Finding

The widely quoted "0.32 mL per ChatGPT query" traces to a parenthetical in Altman's June 2025 essay. He writes that the average query uses about 0.34 Wh and "about 0.000085 gallons of water; roughly one fifteenth of a teaspoon." The post gives no system boundary, no method, no model, no time period and no source for either number. The figure 0.32 mL is a unit conversion of 0.000085 US gallons, not a number Altman states.

## Key Data

| Metric | Value | Boundary / method |
|---|---|---|
| Water per average ChatGPT query | 0.000085 US gallons, "roughly one fifteenth of a teaspoon" | Not stated: on-site or including generation, consumption or withdrawal, and which models are all unspecified |
| Same, in millilitres | about 0.32 mL | Unit conversion (0.000085 × 3,785.4 mL/gal); not in the source |
| Energy per average query | about 0.34 Wh | Not stated: accelerator-only or facility-level unspecified |
| Statistic | "average query" | Mean or median not stated; query mix not stated |

## Methodology

None given. The figures appear as an aside in an essay about AI progress. No technical note, footnote, or OpenAI publication accompanies them.

## Limitations and conflicts

Self-report by the chief executive of the company whose product is described, with no supporting document and no independent check. The figure cannot be placed against any other per-query water estimate because none of the dimensions that decide comparability (scope 1 against scope 1+2, consumption against withdrawal, mean against median, model and hardware) is stated. The ratio 0.32 mL / 0.34 Wh implies about 0.95 L/kWh (excerpt author's arithmetic), which sits near on-site cooling WUE values and far below on-site-plus-generation intensities; that is consistent with an on-site boundary but the source does not say so. Funding and affiliation: Altman is OpenAI's chief executive; the post is on his personal blog.

## Relation to existing corpus

Not comparable like for like with `research/water/017-google-2025-gemini-water-measurements.md` (0.26 mL, on-site consumption, median text prompt, stated method) or `research/water/001-li-2023-making-ai-less-thirsty.md` (scope 1 and scope 2 stated separately). `research/water/027-sharma-2026-water-cost-of-intelligence-boundary.md` makes the boundary argument that applies here. OpenAI's December 2026 white paper (`research/water/053-openai-2026-chatgpt-query-direct-indirect-water.md`) gives per-query water with stated boundaries for July 2026: direct 0.002 mL median and 0.97 mL mean, indirect 0.91 mL median and 11 mL mean. It does not mention or reconcile the 2025 figure.

---
Retrieved: 2026-12-10
Search: Serper web `Sam Altman "the gentle singularity" water "fifteenth of a teaspoon"` → blog.samaltman.com; page fetched with curl and text extracted
