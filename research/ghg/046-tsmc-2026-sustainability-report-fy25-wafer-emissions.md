# TSMC emitted 49.63 MtCO2e in 2025, 73% of it Scope 3, and reports a 46.5% fall since 2023 in the cradle-to-gate carbon footprint of its 7nm-and-below wafers

**Topic:** GHG — foundry emissions behind AI accelerators; per-wafer and per-wafer-layer intensity
**Source:** Taiwan Semiconductor Manufacturing Company (TSMC), *2025 Sustainability Report* (calendar 2025 data). Assurance by DNV; GHG inventory verified by DNV
**Type:** corporate disclosure
**URL:** https://esg.tsmc.com/file/public/2025-TSMC-Sustainability-Report-e.pdf
**Published:** 2026-07 (DNV assurance statement dated 21 July 2026)

## Finding

TSMC reports total 2025 greenhouse-gas emissions of 49,626,066 tCO2e: Scope 1 about 4%, Scope 2
about 23% and Scope 3 about 73%. Emissions were 2% above the 2020 base year, "falling short of the
annual target", which TSMC attributes to the expansion of advanced process capacity. The report
opens on AI and high-performance computing demand ("Electricity powers tokens"). Its ISO 14067
cradle-to-gate product carbon footprint fell 46.5% from 2023 to 2025 for advanced-process fabs
(7nm and below) and 8.8% for mature fabs. Intensity per 12-inch-equivalent wafer mask layer was
0.0026 tCO2e for Scope 1 in 2025 and 34.7 kWh of energy. Renewables supplied 20.1% of electricity.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Total GHG, 2025 | 49,626,066 tCO2e | Scopes 1, 2 and 3; Scope 3 boundary revised in 2025 to SBTi requirements |
| Scope 1, 2025 | 2,196,516 tCO2e (306,387 + 1,890,129) | Operational control; IPCC AR6 GWP100 from 2025; includes fluorinated gases and N2O |
| Scope 2, 2025 | 11,130,571 tCO2e (29,668 + 11,100,903) | Grid factors as stated per site: Taiwan 0.474, Arizona 0.320, Washington 0.288, JASM 0.423, Shanghai 0.574, Nanjing 0.531 kgCO2e/kWh |
| Scope 3, 2025 | 36.299 Mt | The extracted summary table is unlabelled; the excerpt author assigned this value to Scope 3 because the Scope 1 and Scope 2 values match their own tables and the three sum to the total |
| Share by scope | ~4% / ~23% / ~73% | As stated in the text |
| Change against 2020 base | +2% | As stated; target missed |
| Scope 1 intensity, 2025 | 0.0026 tCO2e per 12-inch-equivalent wafer mask layer | 2021 to 2024: 0.0031, 0.0026, 0.0029, 0.0027 |
| Scope 2 intensity, 2021-2025 | 0.0117 to 0.0178 tCO2e per wafer mask layer | Values printed in a chart; the extracted text does not pair them with years |
| Energy, 2025 | 30,990 GWh; 92.8% purchased electricity, 7.1% natural gas | Company-wide |
| Unit energy, 2025 | 34.7 kWh per 12-inch-equivalent wafer mask layer (2021: 25.9; 2023: 40.5) | Taiwan fabs excluding the R&D Center |
| Renewable share, 2025 | 20.1% of electricity, 5,780 GWh; Taiwan operations 11.5% | Targets: 40% by 2030 (stated in one passage), RE60 by 2030 (stated in another), RE100 by 2040 |
| Product carbon footprint change, 2023-2025 | −46.5% advanced fabs (≤7nm); −8.8% mature fabs (>7nm) | ISO 14067 and the PCR for IC wafer fabrication; cradle-to-gate; third-party verified every three years |
| Product carbon footprint per wafer | Chart values from 323 to 5,793 kgCO2e per wafer across 8-inch, N16-N90, N7-N10, N5 and N3 wafers, 2014-2025 | The extracted text does not let node and year be paired, so no per-node figure is given here |
| Claimed "carbon handprint", 2025 | 89,093,040 tCO2e avoided; 188,000 GWh saved | Estimated by ITRI for ICT products using TSMC chips; counterfactual, not an inventory figure |

## Methodology

Self-reported inventory under ISO 14064, verified by DNV (verification statements dated July 2026).
Scope 2 applies the site grid factors listed above; the extracted text does not state a separate
market-based figure or how the 20.1% renewable supply enters Scope 2. Product carbon footprints
follow ISO 14067 with a cradle-to-gate boundary from raw material extraction to the end of TSMC's
processes, assessed annually from 2025. The 12-inch-equivalent wafer mask layer is TSMC's
production unit: wafers weighted by the number of mask layers.

## Limitations and conflicts

Self-reported by the manufacturer, which also presents an 89 Mt "carbon handprint" that is 1.8x its
own footprint; that figure is a modelled counterfactual estimated by the Industrial Technology Research
Institute (ITRI) and is not netted here. The report was read through Jina Reader's PDF extraction because
the TSMC host refused direct download. Chart data lost its layout in extraction: per-node product
carbon footprints and the year order of Scope 2 intensity cannot be recovered, and a manual copy of
pages 96 to 98 would settle both. No figure allocates TSMC's emissions to AI accelerators or to any
customer. The per-layer intensity mixes nodes, so it is not the footprint of an advanced AI die.

## Relation to existing corpus

Partly fills the foundry gap that `research/ghg/042-imec-2025-n2-wafer-carbon-footprint.md`
addresses by modelling: imec's ~1,600 kgCO2e per N2 wafer sits inside the 323 to 5,793 kg range
TSMC charts, though the two cannot be matched node for node. NVIDIA's HGX H100 and B200 baseboard
footprints in `research/ghg/041-nvidia-2025-hgx-h100-b200-product-carbon-footprint.md` are the
customer-side counterpart: cradle-to-gate figures for boards whose chips are fabricated upstream.

---
Retrieved: 2026-12-10
Search: Jina Reader on https://esg.tsmc.com/file/public/2025-TSMC-Sustainability-Report-e.pdf (default markdown, and again with x-respond-with: text); URL from fork B's Serper search "TSMC sustainability report 2025 pdf esg.tsmc.com"
