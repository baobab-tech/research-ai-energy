# An analyst firm tracks 75 GW of firm equipment orders for behind-the-meter AI power and projects about 3 GW of US data-centre IT capacity running behind the meter by the end of 2026

**Topic:** Data-centre infrastructure — on-site generation: firm orders against operating capacity, technology shift, operating problems
**Source:** SemiAnalysis newsletter, *What Is So Hard About Behind-the-Meter Power for Datacenters? Part 1*, 2026. Cited in the CLEER accounting document as Holbrook, E., Boswall, R., Eliahou Ontiveros, J., Bontigui, N. and Patel, D. (2026); the byline is not shown in the text retrieved
**Type:** analyst publication (commercial research firm; free portion of a partly paywalled report)
**URL:** https://newsletter.semianalysis.com/p/what-is-so-hard-about-behind-the
**Published:** 2026-09-10

## Finding

SemiAnalysis says its proprietary Energy Model tracks 75 GW of "firm, binding orders" placed with equipment makers for behind-the-meter power serving AI compute, about 20 GW of it ordered in the second quarter of 2026, and excludes what it calls speculative announcements. Against that order book, it projects that about 3 GW of operational US data-centre IT capacity will be powered behind the meter by the end of 2026. Orders have shifted from gas turbines, whose first delivery slots are now past 2030, toward reciprocating engines; the firm counts 22 engine makers with multi-hundred-megawatt data-centre orders, up from 12 a year earlier. Fuel-cell orders are almost all Bloom Energy (3.8 GW of the tracker's fuel-cell bookings against 0.03 GW for FuelCell Energy).

The report also describes operating problems that bear on emissions: at Colossus 1, gas turbines faced load swings of 10 to 20 MW several times a second, which led xAI to install 150 MW of Tesla Megapack batteries; and turbine combustors hold their permitted emissions performance only above roughly half of rated load (about 35% with upgrades), so fast-swinging AI training loads can push NOx, CO and unburned hydrocarbons up.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Firm orders for behind-the-meter AI power | 75 GW | Proprietary tracker of OEM orders, project level; not public |
| Ordered in Q2 2026 | ~20 GW | Same |
| US data-centre IT capacity powered behind the meter | ~3 GW by end-2026 | Projection; IT capacity, not generation |
| Engine makers with multi-hundred-MW data-centre orders | 22 (12 a year earlier) | Firm's count |
| Fuel-cell bookings | Bloom 3.8 GW; FuelCell Energy 0.03 GW | Tracker |
| Microsoft behind-the-meter nameplate signed, 2026 to date | over 5 GW, including 2.7 GW with Joulent and Chevron | Firm's claim |
| Google | 930 MW aeroderivatives (Armstrong County); 900 MW Bloom fuel cells (Wyoming) | Firm's claim |
| OpenAI Shackelford County, TX | 1.4 GW IT, over 500 Jenbacher J624 engines of 4.25 MW | Firm's claim |
| Colossus 1 load swings | 10 to 20 MW several times a second; 150 MW of Megapacks added | Firm's account |
| Turbine low-emissions floor | above ~50% of rated load, ~35% with turndown upgrades | Engineering statement, not measured here |
| Islanded plant capital cost | ~$5 billion per GW of IT | Firm's estimate |

## Methodology

None published. The figures come from SemiAnalysis's subscription Energy Model and Datacenter Model, built from equipment-maker orders, permits and channel checks. The free portion states conclusions and examples; the order-level data and the technology breakdown sit behind the paywall.

## Limitations and conflicts

SemiAnalysis sells subscriptions to the models these numbers come from and writes for investors; its framing is openly favourable to behind-the-meter power (the subtitle, as cited by CLEER, contrasts "Dumb Science Experiments" with "Money Printing Machines"). The data cannot be audited. The 3 GW is a projection for year-end, not an observed figure, and is IT capacity, not generation. Company deal sizes are the firm's claims, not filings. The technology shares the CLEER accounting document attributes to this report (simple cycle 35.3%, engines 32.3%, combined cycle 26.0%, fuel cells 5.1% of generation) do not appear in the free text and were not verified. Anthropic, whose model assists in maintaining this repository, is named as a buyer of engine capacity and as the tenant of a Texas campus with over 1.5 GW of off-grid generation.

## Relation to existing corpus

The narrowest of the pipeline counts in the folder: 75 GW of firm orders, against 177 GW of contracted proposals in `032-earthjustice-bdcp-2026-ai-gas-rush-byop-177gw.md` and 189 GW in development in `030-gem-2026-us-gas-data-center-189gw.md`. Its ~3 GW of behind-the-meter IT capacity by year-end is the only figure in the corpus for on-site generation actually serving load, and it is a commercial projection. The Colossus 1 load swings and the low-load emissions penalty bear on the satellite NOx result in `026-gauld-2026-satellite-nox-colossus-2-southaven.md`. Ellie Holbrook is the analyst quoted on trucked gas in `028-bloomberg-2026-oracle-trucked-gas-project-jupiter.md`. This report is the source of the ~75 GW binding-order base cited by `../ghg/047-jegham-2026-cleer-per-session-energy-closed-models.md`.

---
Retrieved: 2026-12-10
Search: lead from the CLEER accounting document reference list (reports.sustainableaigroup.com/ai-emissions, "Holbrook et al. 2026"); Serper "SemiAnalysis behind-the-meter gas turbines data center onsite power 75 GW Holbrook"; newsletter page via Jina Reader
