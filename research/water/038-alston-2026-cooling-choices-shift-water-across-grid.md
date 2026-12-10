# In a Michigan Grid Model, Air-Cooled Chillers Cut a 200 MW Data Centre's Total Water 44% but Moved 96.6% of It to Power Generators

**Topic:** Water — direct against indirect consumption by cooling configuration; where the indirect water lands
**Source:** Alston, Love, Haider (University of Michigan), 2026
**Type:** preprint (arXiv 2609.25437, modelling study; not peer reviewed)
**URL:** https://arxiv.org/abs/2609.25437
**PDF:** https://arxiv.org/pdf/2609.25437
**Published:** 2026-09-21

## Finding

The authors couple a data-centre cooling model to hourly economic dispatch of the Michigan grid and to monthly subbasin water depletion. For a fixed 200 MW IT load, replacing a water-cooled chiller with an air-cooled chiller cuts direct water by 97% and total water by 44%, while raising facility electricity 32% and indirect (generator) water 32%. The indirect share goes from 41% to 96.6% of the footprint. In a 4,625 MW build-out scenario, 43% of the water footprint falls on generator subbasins away from the sites.

## Key Data

### Scenario 1: fixed 200 MW IT load, Oakland County, Southeast Michigan

| Configuration | Facility electricity | Direct water | Indirect water | Total water | Indirect share |
|---|---|---|---|---|---|
| Water-cooled chiller | 3.08 TWh | 6.45 million m³ | 4.48 million m³ | 10.93 million m³ | 41% |
| Hybrid airside economizer / water-cooled chiller | 2.76 TWh | 3.20 million m³ | 3.98 million m³ | 7.19 million m³ (34% below water-cooled) | — |
| Air-cooled chiller | 4.06 TWh | 0.21 million m³ | 5.91 million m³ | 6.12 million m³ (44% below water-cooled) | 96.6% |

The hybrid case ran in economizer mode for 25% of the year and had the lowest electricity and indirect water of the three.

### Scenario 2: 4,625 MW build-out, three facilities with liquid-cooled IT, waterside economizer and water-cooled chiller

| Metric | Value |
|---|---|
| Facility electricity | 36.22 TWh/yr |
| Direct water consumption | 70.71 million m³/yr |
| Indirect (generator) water consumption | 53.41 million m³/yr; about 14.1 billion US gallons (unit conversion, not stated in the paper) |
| Total water consumption | 124.11 million m³/yr (124.13 with relocated siting) |
| Share of the footprint at the facility sites (direct) | 57% |
| Share at generators elsewhere in the state (indirect) | 43% |
| Peak subbasin depletion increase, concentrated siting | 6.74% and 2.58% (two Southeast Michigan subbasins) |
| Peak subbasin depletion increase, relocated siting | 2.78%; same direct consumption |
| Subbasins reached only through generation | Four of them rise 0.81% to 1.5% |
| One indirect-only subbasin | +1.48% on a baseline depletion of 4.4%; second-highest total depletion |

## Methodology

A three-part model: a data-centre facility model (PUE and WUE from the 2024 DOE/LBNL report's ranges by cooling configuration and size), a 4-bus, 4-line Michigan grid with 32.4 GW installed capacity dispatched hourly, and generator-level water consumption intensities (EIA-reported where available, fixed values otherwise) mapped to monthly HUC-8 subbasin depletion. Hydroelectric generation is assigned a consumption intensity of zero, on the argument that a plant's operation does not change reservoir evapotranspiration. Scenario 2 uses a load profile described as representative of an AI hyperscale facility.

## Limitations and conflicts

Preprint, one US state, not validated against metered data. The grid has four buses, which the authors say limits spatial variation in dispatch and flattens the distribution of indirect impacts across cooling cases. PUE and WUE are DOE ranges rather than facility values, and the hybrid configuration uses fixed temperature and humidity thresholds. The zero-hydropower convention removes the allocation question that drives the corpus's indirect-water disagreement, so these indirect volumes are lower than reservoir-allocated ones would be. Funded by the University of Michigan Graham Sustainability Institute Catalyst Grant; all three authors are at the University of Michigan.

## Relation to existing corpus

Demonstrates for data-centre cooling the direction `research/water/035-gaster-itif-2026-cooling-technology-water-energy-tradeoff.md` describes for power-plant cooling: lower on-site water costs electricity, and the electricity carries water. Agrees with `research/water/022-lei-2025-us-midsize-data-centers-wue.md` that water-cooled chillers raise WUE. Shows at generator-subbasin resolution, for one grid, the pattern in `research/water/032-guidi-dominici-2026-scope1-scope2-water-geography.md` that electricity-related water lands in different places from cooling water. Its hydropower convention differs from the net-evaporation allocations discussed in `research/water/037-masanet-2026-estimating-data-center-water-use-best-practices.md`.

---
Retrieved: 2026-12-10
Search: arXiv API search "all:data center AND all:water" sorted by submission date; record confirmed by id_list (title, authors, date); PDF downloaded and extracted with pdftotext
