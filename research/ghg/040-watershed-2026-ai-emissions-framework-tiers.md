# One company's $100,000 of frontier-model API use comes to 13.4 tCO2e by spend, 3.6 to 5.2 by tokens and 2.8 to 4.5 from provider data in Watershed's AI emissions framework

**Topic:** GHG — corporate Scope 3 accounting of purchased AI use; per-token emission factors; training and embodied amortisation
**Source:** Watershed (carbon-accounting software company), *Estimating GHG Emissions from AI Use: Framework for Corporate-Level Measurement*, white paper, 2026-Oct update. Lead author John Bistline (Watershed); contributors Shaena Ulissi, Jonathan Glidden, James Joyce, Mo Li, Jackson Mohsenin (Watershed), Steven J. Davis (Stanford University), Sangwon Suh (Tsinghua University)
**Type:** corporate disclosure (methodology white paper from a commercial vendor; not peer reviewed)
**URL:** https://cdn.sanity.io/files/3ogo9b9g/production/2623a182a6099bf3ddb05cd17f4d23b653111a31.pdf ; announcement: https://watershed.com/blog/ai-emissions-framework
**Published:** 2026-07 (first release, blog dated 2026-07-22); October 2026 update of the white paper

## Finding

Watershed proposes a three-tier method for a company's purchased AI use: a spend tier, an activity
tier built on token counts and default energy factors, and a provider tier using a model provider's
own disclosed figures. The functional unit is kgCO2e per million tokens, reported with electricity.
In a worked example for a hypothetical company spending $100,000 a year on a frontier-model API, the
spend tier gives 13.4 tCO2e, the detailed activity tier 5.2 tCO2e location-based and 3.6 market-based,
and the provider tier, using Google's Gemini disclosure as a proxy, 4.5 and 2.8 tCO2e. Amortised
training is the largest uncertainty, 34% to 63% of the total in the example and 5% to 84% across
lifetime-token assumptions of 10^13 to 10^15. Every number in the example is illustrative, not a
measurement of any company.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Spend tier, FinCo example | 13.4 tCO2e/yr | $100,000 × 0.134 kgCO2e/USD (Open CEDA 2023, BEA sector 518200 data processing and hosting) |
| Simplified activity tier | 8.4 tCO2e/yr | 17,600 million tokens; 0.73 Wh per 1,000 tokens pre-PUE; PUE 1.45; 341 gCO2e/kWh US national location-based |
| Detailed activity tier | 5.2 tCO2e location-based; 3.6 tCO2e market-based | input 0.29 / output 0.87 Wh per 1,000 tokens pre-PUE; PUE 1.45; 282 gCO2e/kWh (eGRID 2024 RFCE) or 141 gCO2e/kWh assuming 50% RECs/PPAs; includes amortised embodied and training |
| Provider tier | 4.5 tCO2e location-based; 2.8 tCO2e market-based | Google Gemini Apps median prompt (0.24 Wh; 0.02 gCO2e market-based plus 0.01 gCO2e Scope 1 and 3) used as proxy; training not separately disclosed |
| Amortised training, detailed activity tier | 1.8 tCO2e; ~34% of location-based, ~48% of market-based total | 10,000 tCO2e per model (from Llama model card) over 10^14 lifetime tokens; assumption |
| Training share across token-lifetime range | 5% to 84% | 10^13 to 10^15 lifetime tokens |
| Default PUE, activity tier example | 1.45 | "Average U.S. value from LBNL 2024" report, as cited |
| Default PUE, Table 2 | 1.10 hyperscaler; 1.56 unknown provider | 2024-2025 Google/AWS/Microsoft averages; Uptime 2024 global average |
| Default energy intensity, hyperscaler | 0.29 Wh per 1,000 input tokens; 0.87 Wh per 1,000 output tokens | derived from Gemini 0.24 Wh median, ~500-token prompt (375 in, 125 out), 3:1 decode-to-prefill ratio, overhead removed at PUE 1.10 |
| Default energy intensity, unknown provider | 0.70 / 2.1 Wh per 1,000 input / output tokens | "consistent with" Luccioni et al. (2024) |
| Amortised embodied, hyperscaler | 0.017 kgCO2e per million tokens | 164 kgCO2e per H100 card, 4-year life, 50% utilisation, 2.4 billion tokens per accelerator-year; accelerator card only, stated as a lower bound |
| Embodied share in example | 6-13% of total | |
| Benchmark overstatement cited | 4-20x | from Oviedo et al. (2026); not Watershed's own measurement |

## Methodology

A framework document with a worked example. Default factors are derived from published sources:
Google's Gemini disclosure (Elsworth et al., 2025) for hyperscaler energy per token, Luccioni et al.
(2024) and Jegham et al. (2025) for the unknown-provider and reasoning ranges, LBNL for the 1.45 PUE,
eGRID 2024 for grid factors, NVIDIA's product carbon footprint for embodied hardware, and Llama model
cards for training. The 164 kgCO2e per H100 card is one-eighth of NVIDIA's 1,312 kgCO2e for an
eight-GPU HGX H100 baseboard (041), which also includes NVSwitch, thermal and board components. The
energy-per-token defaults come from one disclosed median prompt and an assumed prompt length and
decode ratio; they are derived, not measured. The paper says the Table 2 defaults are "presented here
for feedback" and that final defaults will follow in a later version.

## Limitations and conflicts

Watershed sells carbon-accounting software, and the framework is designed to feed its platform; the
paper argues that provider disclosure is in providers' "commercial self-interest" because measured
footprints have come out lower than modelled ones. A John Bistline is also named as a principal
investigator on EPRI's *Powering Intelligence 2026* (039). Two academic contributors (Stanford,
Tsinghua); customers Block and Okta and the non-profit BC3 were consulted. No funding statement
beyond authorship. The defaults lean on a single provider's self-reported median (Google); the
provider-tier example is Google's figure applied to an unnamed model priced like Claude Sonnet, so
the "most precise" tier in the example is a proxy for a different provider. The October update
changed several numbers against the July release: the activity tier range from 3.7-5.4 to 3.6-5.2
tCO2e, the provider tier lower bound from 3.2 to 2.8, the training share from 32-56% to 34-63%,
the prefill/decode defaults from 0.32/0.96 to 0.29/0.87 Wh per 1,000 tokens, and the cited Gemini
energy reduction from 47-fold to 33-fold. The announcement blog still carries the July training share
(32-56%). Behind-the-meter generation is discussed but not given a factor.

## Relation to existing corpus

The same white paper is read for its dual market- and location-based reporting at [washing/031](../washing/031-watershed-2026-ai-emissions-framework-dual-reporting.md); this file holds the tiers, defaults and worked example. Builds its hyperscaler defaults on the Gemini median held at `research/water/017` and the Oviedo
benchmark gap in 026. The CLEER accounting document (047) adopts Watershed's structure and its 1.45
PUE default. Embodied default rests on NVIDIA's HGX H100 PCF (041). Its training share sits beside
Epoch's per-run estimates (032); its per-token factors are well below CLEER's closed-model session
estimates (047), which is a boundary and method difference (Google-measured median against
latency-projected models).

---
Retrieved: 2026-12-10
Search: Serper web "Watershed AI emissions methodology PUE 1.45"; reference list of https://reports.sustainableaigroup.com/ai-emissions led to https://watershed.com/blog/ai-emissions-framework; both white-paper PDFs linked from the blog downloaded and extracted with pdftotext -layout (July "White Paper Final" and "2026-Oct Update"), compared line by line
