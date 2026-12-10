# IEA, October 2026: Hyperscaler WUE Figures Use Two Different Water Measures, and 34% of AI Data-Centre Capacity Sits in High Baseline Water Stress

**Topic:** Water — what "WUE" counts at each hyperscaler; AI capacity by local water stress; water-energy trade-off in cooling
**Source:** International Energy Agency, *Powering Artificial Intelligence*, 2026 (prepared at the request of France's G7 Presidency)
**Type:** agency report
**URL:** https://www.iea.org/reports/powering-artificial-intelligence
**PDF:** https://iea.blob.core.windows.net/assets/cd360a30-aaef-43cd-84e6-a125c3a0bc67/PoweringArtificialIntelligence.pdf
**Published:** 2026-10-14

## Finding

The IEA reports that the numerator of published WUE differs by company: Google reports freshwater consumption, while Microsoft, Amazon Web Services and Meta report withdrawal (water entering the facility, including water later discharged). It gives AWS's own conversion of an industry consumption WUE of 0.56 L/kWh to a withdrawal WUE of 0.84 L/kWh as a 50% increase for the same modelled system. It reports that about 34% of identified AI-dedicated data-centre capacity was in areas of high or extremely high baseline water stress in September 2026, and that the underlying data do not reveal cooling technology, so on-site consumption cannot be determined.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Google WUE numerator | Freshwater consumption | Freshwater input minus water returned; Gemini inference methodology under ISO Category 2 |
| Microsoft, AWS, Meta WUE numerator | Withdrawal | Water entering the data-centre boundary, including water later discharged |
| AWS conversion of industry WUE | 0.56 L/kWh consumption → 0.84 L/kWh withdrawal (+50%) | Stated cooling-system assumption |
| Sources of data-centre water consumption | About two-thirds primary energy supply and electricity generation; about one-quarter direct cooling; remainder semiconductor manufacturing | No source or method given for the split in the passage read |
| AI data-centre capacity in high or extremely high baseline water stress | About 34% (September 2026, body text, p.31); "nearly 40%" (executive summary, p.9) | Epoch AI facility data with WRI Aqueduct 4.0; capacity-weighted; cooling technology unknown |
| Virginia, 2024 legislative review | Data centres under 0.5% of state water withdrawals; 21% of use, excluding reclaimed water, at one of six utilities examined | Cited from the review |
| 1 GW IT load at 80% utilisation | Air cooling, cooling tower and liquid-plus-dry cooling compared on cooling power and daily on-site water consumption | Derived from site WUE and Lei et al. (2025); read from a chart, values not tabulated |

## Methodology

Policy analysis with IEA modelling and secondary sources. The WUE table is built from Google (2025), Microsoft (2026), AWS's sustainability site and Meta's 2025 environmental data index, and describes the numerator each uses, not the companies' wider water accounting. The stress share overlays Epoch AI's AI data-centre list on Aqueduct 4.0 baseline stress.

## Limitations and conflicts

The report's two stress shares (nearly 40% and about 34%) are given for what appears to be the same dataset and are not reconciled in the text. The water split by process is stated without a source in the pages read. The IEA is funded by its member governments and wrote this report for the G7 Presidency. The chart values for cooling options are not reported as numbers. It states that Chile's environmental court partially annulled approval of Google's Cerrillos site in 2024; `research/water/002-lehuede-2024-elemental-ethics.md` cites a 2019 tribunal finding, and the two rulings are not established here to be the same decision.

## Relation to existing corpus

Confirms the boundary problem the corpus README treats as the main source of apparent conflict, and names the numerator each company uses: Google's consumption WUE in `research/water/031-google-2026-fy2025-water-disclosure.md` is not comparable with a withdrawal WUE, which applies to the Microsoft figures in `research/water/030-microsoft-2026-fy25-site-level-water.md` and Amazon's "7 times better" claim in `research/washing/023-water-positive-pledge-accounting-2026.md`. Its two-thirds / one-quarter split is another indirect-to-direct ratio alongside `research/water/029-shehabi-2024-lbnl-direct-vs-indirect-water.md`, `research/water/032-guidi-dominici-2026-scope1-scope2-water-geography.md` and `research/water/034-crs-2026-data-centers-water-faq.md`, with chip manufacturing included. Its withdrawal classification of Meta follows Meta's 2025 Environmental Data Index; Meta's 2026 report defines WUE as consumption per kWh (`research/water/050-meta-2026-fy2025-water-and-embedded-electricity-water.md`). The 34% capacity share is a different indicator from facility counts in `research/water/036-rosa-2026-global-data-centres-water-gap-exposure.md`.

---
Retrieved: 2026-12-10
Search: Serper web search "IEA data centres water 2026 report" (2026-10); PDF downloaded from iea.blob.core.windows.net and extracted with pdftotext -layout; passages read at pp.9, 30-32
