# In a Monte Carlo Model of a Hypothetical 100 MW Data Centre, Sealed Closed-Loop Cooling Saves Water but Carries a Median 33% Cooling-Carbon Penalty; Embodied Fab Water Is About 55% of Low-Evaporation Designs' Water

**Topic:** Water — cooling architecture trade-offs between water and carbon; embodied (scope 3) water; liquid and immersion cooling
**Source:** Mohammad Javad Kordani, Milad Mokhtari (University of Tehran), Amir Hossein Nimjerdi, Seyedhossein Sajadifar (Amirkabir University of Technology), 2026, *Discover Sustainability* 7:2242
**Type:** peer-reviewed (modelling study)
**URL:** https://doi.org/10.1007/s43621-026-04733-1
**Published:** 2026-09

## Finding

The authors build a water and material flow model for a reference 100 MW facility and run 10,000 Monte Carlo draws over cooling, power, embodied-water and grid parameters. Against an evaporative baseline, sealed closed-loop cooling reaches a median water circularity of 85% (90% interval 58-100%) but a median cooling-carbon performance of -33% (interval -55% to -15%), because it shifts load to mechanical chillers; direct-to-chip and immersion reach 96% and 83% water circularity with +89% and +92% carbon performance. Within the sampled space closed-loop is dominated by direct-to-chip in 78% of draws and by immersion in 53%. For low-evaporation designs, embodied semiconductor-fabrication water is about 55% of all water mobilised. The authors state all figures are illustrative and conditional on assumed parameter ranges, and claim no comparative superiority for any design.

## Key Data

| Metric | Value | Boundary / method |
|---|---|---|
| Water circularity, evaporative baseline | 17% | Model output; baseline WUE 1.7/1.8/1.9 L/kWh (triangular) |
| Water circularity, closed-loop / direct-to-chip / immersion | 85% / 96% / 83% (medians) | Model output |
| Cooling-carbon performance vs baseline | closed-loop -33% (-55% to -15%); direct-to-chip +89%; immersion +92% | Operational cooling electricity only |
| Closed-loop dominated by direct-to-chip / immersion | 78% / 53% of draws | Pareto screening of 10,000 draws |
| Embodied water share, low-evaporation designs | about 55% of water mobilised | Scope 3 fabrication water included |
| Evaporative baseline withdrawal | about 1,260 ML/yr | Reference facility, Eq. 5 |
| Evaporative loss share of withdrawal | 78-80% | Cited from literature |
| Assumed WUE ranges | closed-loop 0/0.02/0.10; direct-to-chip 0/0.05/0.20; immersion 0/0.02/0.10 L/kWh | Input assumptions, triangular |
| Stressed against abundant basin | operational water circularity an order of magnitude lower | AWARE scarcity weighting |

## Methodology

ISO 14046 water-footprint accounting coupled to installed hardware stock and refresh cycle, with embodied fabrication water and AWARE scarcity weights applied at each component's basin. Parameter ranges come from company disclosures (Microsoft fleet WUE 0.49 L/kWh in 2021 and 0.30 in 2023; AWS 0.19 in 2024; a Microsoft closed-loop saving of about 0.125 Mm³ a year per facility) and secondary literature (an "industry mean" WUE of 1.80 L/kWh). The closed-loop result reproducing Microsoft's disclosed saving is described by the authors as a consistency check, not validation, because the disclosure informed the parameters.

## Limitations and conflicts

Model output for a hypothetical facility; no facility is measured. The evaporative baseline is set at about 1.8 L/kWh, several times the fleet WUEs the paper itself tabulates for Microsoft and AWS and above LBNL's national 0.36 L/kWh, which enlarges every saving measured against it. The boundary omits cooling-hardware and dielectric-fluid manufacture, which the authors say favours the liquid architectures. Carbon is operational cooling electricity only. The authors declare no funding and no competing interests; all four are at Iranian universities.

## Relation to existing corpus

Supplies modelled, not measured, numbers for the liquid- and immersion-cooling gap; `research/water/042-alobid-2026-ai-water-energy-footprint-review.md` finds the direct-liquid-cooling evidence rests on simulation and vendor data, and this paper adds another model. Its closed-loop carbon penalty parallels the air-cooled chiller result in `research/water/038-alston-2026-cooling-choices-shift-water-across-grid.md`, which counts generator water. The national site WUE it should be read against is in `research/water/029-shehabi-2024-lbnl-direct-vs-indirect-water.md`.

---
Retrieved: 2026-12-10
Search: named lead (manual-retrieval list), doi 10.1007/s43621-026-04733-1; Crossref record matches title and authors (Discover Sustainability, 2026-09-19); full PDF text fetched by orchestrator via r.jina.ai on https://link.springer.com/content/pdf/10.1007/s43621-026-04733-1.pdf
