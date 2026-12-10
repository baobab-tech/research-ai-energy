# About Three-Fourths of US Data Centres' 2018 Operational Water Footprint Was Indirect, but Direct Water Is Over 40% of the Scarcity-Weighted Footprint

**Topic:** Water — direct against indirect consumption, volumetric against scarcity-weighted; independent academic baseline
**Source:** Siddik (Virginia Tech), Shehabi (Lawrence Berkeley National Laboratory) and Marston (Virginia Tech), 2021
**Type:** peer-reviewed (*Environmental Research Letters* 16(6):064017; open access)
**URL:** https://iopscience.iop.org/article/10.1088/1748-9326/abfba1
**Published:** 2021-05 (online 2021-05-21; issue 16(6), June 2021)

## Finding

For 2018, the authors estimate that US data centres' blue-water footprint was 1.30 × 10⁸ m³ direct (on-site) and 3.83 × 10⁸ m³ indirect from the electricity they used, with a further 4.5 × 10⁵ m³ from the utilities that treat their cooling water and wastewater. They state that roughly three-fourths of the operational footprint is indirect. Weighted by local water scarcity, the footprint is 1.29 × 10⁹ m³ of US-equivalent water, and direct use is over 40% of it, because on-site use sits in more stressed subbasins than the generation that supplies the electricity.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Direct water consumption, US data centres, 2018 | 1.30 × 10⁸ m³ | Estimated: electricity × 1.8 m³/MWh typical cooling requirement, assigned to the supplying utility's watershed |
| Indirect, from electricity used in operation | 3.83 × 10⁸ m³ | Power-plant-specific EIA generation and water consumption, linked to each data centre through balancing-authority supply |
| Indirect, from water and wastewater treatment | 4.50 × 10⁵ m³ | Electricity for treating cooling water and wastewater |
| Indirect share of the operational footprint | "Roughly three-fourths" | Authors' statement; recomputed 3.83 ÷ (1.30 + 3.83 + 0.0045) ≈ 74.6% (arithmetic by the excerpt author) |
| National average intensity | 7.1 m³ per MWh of data-centre electricity; range 1.8 to 105.9 by data centre | Volumetric, direct plus indirect |
| Scarcity-weighted footprint | 1.29 × 10⁹ m³ US-eq; 17.9 m³ US-eq/MWh | More than twice the volumetric total; direct is over 40% of it |
| Data centres' GHG emissions, 2018 | 3.15 × 10⁷ t CO₂e (almost 0.5% of US emissions) | Same method |

## Methodology

Spatially resolved records of data centres, power plants, water utilities and wastewater plants, with county-level data-centre electricity assigned to the balancing authority that serves it. Plant-level water consumption comes from EIA where reported; plants not reporting get national fuel-type averages. Annual resolution, average mix. The cooling-tower blowdown assumes 5 cycles of concentration. Scarcity weighting uses a water stress index per subbasin. Following Grubert, all reservoir evaporation is assigned to the dam's primary purpose (for example hydropower), so hydro-supplied electricity carries reservoir evaporation in the indirect term.

## Limitations and conflicts

Direct use is assumed at 1.8 m³/MWh for every facility, not metered, and the data-centre inventory is 2018, before the generative-AI build-out. The indirect term inherits EIA plant water data, which cover only plants above 100 MW that report water consumption. Funding: National Science Foundation Grant ACI-1639529 (INFEWS/T1) for Marston; LBNL is supported by the DOE Office of Science. No industry funding is stated. The LBNL co-author later led the 2024 national report held as `research/water/029-shehabi-2024-lbnl-direct-vs-indirect-water.md`.

## Relation to existing corpus

An earlier independent national estimate of the indirect share, by the lead author of `research/water/029-shehabi-2024-lbnl-direct-vs-indirect-water.md` and a related research group. Its scarcity-weighted result qualifies the view that indirect water dominates: by volume about three-fourths is indirect, but direct use is over 40% of the scarcity-weighted burden, which agrees with the site-level exposure in `research/water/036-rosa-2026-global-data-centres-water-gap-exposure.md` and `research/water/033-akinade-2026-water-consumption-impact-utility-burden.md`. Compare the later shares in `research/water/032-guidi-dominici-2026-scope1-scope2-water-geography.md` and `research/water/045-beg-2025-texas-data-centre-water-white-paper.md`.

---
Retrieved: 2026-12-10
Search: independent-source sweep for the electricity share of data-centre water (2026-10-25); full text fetched via Jina Reader from iopscience.iop.org
