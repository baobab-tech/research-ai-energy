# A Review of 103 Sources Finds the Evidence for Direct Liquid Cooling's Water Advantage Rests on Simulation and Vendor Data, and Per-Query Estimates Differ 2.4-Fold on Measurement Boundary Alone

**Topic:** Water and energy — secondary compilation of reported AI footprints; evidential basis for liquid-cooling claims; disclosure gaps
**Source:** Mohannad Alobid (Justus Liebig University Giessen) and István Szűcs (University of Debrecen), 2026
**Type:** peer-reviewed (*Next Sustainability* 8:100470; open access, CC BY 4.0; review)
**URL:** https://doi.org/10.1016/j.nxsust.2026.100470
**Retrieval:** manual. ScienceDirect serves a bot interstitial to every automated route. The user supplied the publisher PDF on 2026-10-25. A later update that cannot re-fetch this source must keep the excerpt and not treat the failure as grounds for removal.
**Published:** 2026-09-07 (online); received 2026-02-19, accepted 2026-08-24

## Finding

The review compiles 103 sources, of which 14 supply the extractable quantitative records it tabulates. It concludes that water use is set by cooling technology rather than compute volume, that evaporative cooling lowers energy and raises water, and that direct liquid cooling (DLC) improves both on the published evidence. It states that the DLC figures "derive largely from simulation and vendor data rather than from independent field measurement", and that the 63-80% cooling-energy saving for single-phase immersion comes from a validated simulation across ten climates, not from operating facilities. It adds no measurement of its own.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Sources / quantitative records | 103 / 14 | Structured narrative search, not PRISMA; intermediate screening counts not logged |
| Company-wide water withdrawal, calendar 2023 | Microsoft about 24 bn L; Google about 23 bn L; Meta about 3.1 bn L | Operators' own disclosures as compiled by the authors; withdrawal, not data-centre consumption; AWS omitted as it publishes no comparable figure. Not checked against the operators' reports here |
| Per-query electricity and water | Gemini Apps median text prompt 0.24 Wh and 0.26 mL (production measurement, May 2025); Llama 3 70B 1.7 Wh and 0.9 mL; GPT-4 class 3.0 Wh and 1.5 mL | The last two are model-based single-source estimates |
| Accelerator-only against full-stack measurement | About 2.4x | Production measurement including host, idle capacity and overhead against accelerator-only, for the median Gemini prompt: accelerator 58% of energy, host 25%, idle 10%, PUE overhead 8% |
| Published typical PUE / WUE (L/kWh), 2022-2025 | Air 1.5-1.8 / 0.1-0.5; evaporative 1.2-1.4 / 1.5-4.0; direct liquid 1.05-1.15 / 0.01-0.1 | Ranges from peer-reviewed studies, industry benchmarks and vendor documents; overlap in practice; not a controlled comparison |
| DLC "well implemented installations" | PUE 1.02-1.05; WUE approaching 0.01 L/kWh | Published values; evidential basis described by the authors as weaker than frequent citation suggests |
| Implied training water intensity | About 500-530 L/MWh | Ratio of compiled water to electricity estimates; derived, not measured |
| US direct server water footprint from stressed watersheds | About one-fifth; nearly half of servers partly powered from stressed regions | Cited from a US bottom-up assessment, not computed here |
| Projection cited | 312.5-764.6 bn L (2025) | De Vries-Gao; the authors note the 2.4x width |

## Methodology

Searches of Web of Science, Scopus, Google Scholar and arXiv for 2020-2025 records (priority 2023-2025) plus corporate and agency documents. Extracted values are in a CSV supplied as supplementary material, with a flag for values corroborated by a second independent stream; uncorroborated values are labelled single-source. The authors report descriptive statistics only and state that one to four observations per category cannot support inference. Their text records the removal of a regression and of proposed PUE and WUE thresholds from an earlier version.

## Limitations and conflicts

A secondary compilation: its numbers come from corporate disclosures, preprints and technical reports, and the authors call these "first party, unaudited". The review is explicit that boundaries are not harmonised. The 2023 withdrawal totals use a different year and boundary from `research/water/030-microsoft-2026-fy25-site-level-water.md` and `research/water/031-google-2026-fy2025-water-disclosure.md` and were not reconciled. No funding statement was found in the PDF (the CRediT section lists a "funding acquisition" role); competing interests are declared as none. Affiliations are academic (agronomy and agricultural economics). The review's selection is non-systematic, which the authors acknowledge as a risk of selection bias.

## Relation to existing corpus

Supports the corpus gap that no measurement exists of water use at liquid-cooled sites, and adds the authors' statement that the DLC literature is simulation and vendor data. Repeats Google's per-query measurement from `research/water/017-google-2025-gemini-water-measurements.md` and the de Vries-Gao range in `research/ghg/022-de-vries-gao-2025-ai-carbon-water-footprint.md`; its 2.4x accelerator-only against full-stack factor is the one recorded in `skills/verification.md`. Its Table 4 ranges are published typical values, comparable with the cooling-configuration ranges used in `research/water/038-alston-2026-cooling-choices-shift-water-across-grid.md`.

---
Retrieved: 2026-10-25 (manual copy supplied by the user)
Search: OpenAlex title_and_abstract.search "AI water footprint" from 2026-08-20; Crossref record confirmed (title, authors Alobid and Szűcs, *Next Sustainability*, 2026-09-07); full text read from the user-supplied PDF
