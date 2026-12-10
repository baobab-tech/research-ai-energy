# imec models an advanced N2 logic wafer at about 1,600 kgCO2e, with electricity (Scope 2) up to 60% of it

**Topic:** GHG — embodied emissions of AI chips; per-wafer fabrication emission factor
**Source:** Emily Gallagher (imec, program director for sustainable semiconductor manufacturing), "How can we reduce environmental impact in chip manufacturing?", imec, 2025; first published in *Semiconductor Digest*, July/August 2025
**Type:** research-institute article reporting model output (imec.netzero); not peer reviewed
**URL:** https://www.imec-int.com/en/articles/how-can-we-reduce-environmental-impact-chip-manufacturing
**Published:** 2025-08-19

## Finding

imec's net.zero model puts the fabrication footprint of an advanced N2 logic wafer at "approximately
1,600 kg CO₂eq per wafer", varying with user-selected inputs including how the electricity is
generated. Dry etch and lithography contribute nearly 40% of the total, and Scope 2 electricity can be
60% of the wafer footprint, because lithography energy rises with each node. The article attributes
30% of the total carbon footprint of AI-driven data centres to the chips themselves and puts the
semiconductor industry at 185 MtCO2e a year; neither figure is sourced in the text.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| N2 logic wafer | ~1,600 kgCO2e per wafer | model output (imec.netzero); figure caption: industry-average grid mix and 100% abatement; varies with user inputs; wafer diameter not stated |
| Dry etch + lithography share | nearly 40% | same model |
| Scope 2 (electricity) share | up to 60% | same model |
| Wet processing share of chemical use, N2 | ~50% per wafer | simulation |
| Chips' share of AI data-centre footprint | 30% | stated by imec; no source or boundary given |
| Semiconductor industry emissions | 185 MtCO2e per year | stated by imec; no year or source given |

## Methodology

imec.netzero is a process-level life-cycle model of IC manufacturing built from imec's own process
flows, covering wafer processing and sub-fab utilities (chillers, abatement, tool power) across
energy, water and chemical emissions. The 1,600 kg figure is a scenario result for a representative
N2 flow, not a measured figure from any foundry. The article compares N28 and N2 in a chart but does not print
the N28 value in text.

## Limitations and conflicts

imec develops net.zero and sells research partnerships to industry (the page invites readers to join
its programs); the article also promotes imec's own process improvements (dose reduction,
wafer-cleaning methods). The author is a member of SEMI's Semiconductor Climate Consortium. No
funding statement. The per-wafer figure is modelled on an industry-average grid mix with 100%
abatement of process gases, so it cannot be compared directly with a foundry's reported intensity
on its actual grid and abatement. It is per wafer, not per good die: converting to a GPU requires die area, yield and
packaging, none of which the article gives. TSMC reports its own intensity per 12-inch-equivalent
wafer mask layer in its sustainability report, which could not be retrieved in this pass.

## Relation to existing corpus

The fabrication emissions in NVIDIA's HGX H100 and B200 footprints (041) come from this imec
net.zero tool, so those footprints inherit its assumptions. The 30% chip share stated here is higher than Google's finding that manufacturing is
under 25% of a TPU's lifetime emissions (027); imec gives no boundary for its figure, so the two are
not established as conflicting.

---
Retrieved: 2026-12-10
Search: Serper web "per-wafer carbon footprint advanced node 3nm kgCO2e per wafer imec 2026" (returned the imec article); page fetched with curl and converted to text
