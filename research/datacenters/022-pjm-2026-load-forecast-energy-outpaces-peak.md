# PJM's 2026 forecast has energy demand growing at 5.3%/year against summer peak at 3.6%, and fourteen zones are manually adjusted for data-centre load growth

**Topic:** Data-centre infrastructure — regional load forecasting, PJM / Northern Virginia
**Source:** PJM Interconnection, Resource Adequacy Planning Department, *2026 PJM Load Forecast Report*
**Type:** grid-operator filing
**URL:** https://www.pjm.com/-/media/DotCom/library/reports-notices/load-forecast/2026-load-report.pdf
**Published:** 2026-01-14

## Finding

PJM projects net energy load growing 5.3% per year over ten years while summer peak grows 3.6% and winter peak 4.0%. Energy rising faster than peak means the added load runs at a higher load factor than the existing system — the arithmetic signature of always-on data-centre demand rather than weather-driven residential or commercial growth. Fourteen transmission zones have had their forecasts manually adjusted for "growth in data center load": twelve for that alone, Dominion (DOM) together with a voltage optimisation programme, and PSE&G (PS) together with port electrification. PJM uses these adjustments for "large, unanticipated load changes" that its econometric model does not capture, so the data-centre growth is an input rather than a model output. The same edition tightened those adjustments: near-term years now require "firm" commitments (Electric Service Obligation or Construction Commitments), longer-term projects are derated as "non-firm", and the 2026 forecast is lower than the 2025 forecast in the near term through 2032 as a result, together with changes to the EV forecast and economics. The summer peak forecast is 2,564 MW lower for 2026, 4,414 MW lower for 2028 and 1,630 MW lower for 2031 than in the 2025 report. Winter peak now grows faster than summer peak, which changes which season sets resource adequacy requirements.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Summer peak growth, 10-year | 3.6%/yr average | RTO total |
| Summer peak, 2036 | 222,106 MW (+65,733 MW over 10 years) | |
| Summer peak, 2046 | 253,077 MW (+96,704 MW over 20 years) | 2.4%/yr |
| Winter peak growth, 10-year | 4.0%/yr average | |
| Winter peak, 2035/36 | 204,650 MW (+66,980 MW) | |
| Winter peak, 2045/46 | 236,693 MW (+99,023 MW) | 2.7%/yr |
| Net energy growth, 10-year | 5.3%/yr average | |
| Net energy, 2036 | 1,437,629 GWh (+581,554 GWh over 10 years) | |
| Net energy, 2046 | 1,667,075 GWh (+811,000 GWh over 20 years) | 3.4%/yr |
| Zonal 10-year peak growth spread | −0.2% to 6.4%, median 1.6% | Growth is concentrated, not general |
| Zones adjusted for data-centre load growth only | AEP, ATSI, APS, BGE, COMED, DAYTON, DLCO, JCPL, METED, PECO, PEPCO, PL | Manual load adjustments |
| DOM (Dominion Virginia) | adjusted for data-centre load growth *and* a voltage optimisation programme | Northern Virginia zone |
| PS (PSE&G) | adjusted for data-centre load growth *and* port electrification | New Jersey zone |
| Change in RTO summer peak forecast against the 2025 report | −2,564 MW (−1.6%) for 2026 (3rd IA); −4,414 MW (−2.6%) for 2028 (RPM auction); −1,630 MW (−0.8%) for 2031 (RTEP study) | PJM; attributed to EV forecast, economics and firmer large-load criteria |
| Large-load adjustment criteria | near-term years need firm ESO or construction commitments; longer-term projects derated as non-firm | Load Adjustment Request Implementation document |

## Methodology

PJM's econometric forecast uses Itron end-use data for appliance saturation, efficiency and intensity, consistent with EIA's 2025 Annual Energy Outlook, plus zone-supplied load research. The important qualifier is the "Load Adjustments" mechanism: where the model cannot capture large unanticipated load changes, PJM overrides it zone by zone. The data-centre component of PJM's forecast is therefore substantially an assumption input rather than a model output, and the report does not publish a GW figure for the data-centre adjustment itself.

The median zonal 10-year growth rate of 1.6% against an RTO average of 3.6% shows the growth is concentrated in a minority of zones. Most of PJM is growing slowly; a handful of zones carry the aggregate.

## Limitations and conflicts

PJM has a direct interest in the forecast: it sets capacity auction obligations and justifies transmission expansion, and a high forecast supports higher capacity procurement. The report body does not decompose the data-centre adjustments into announced, contracted and energised capacity; that detail sits in tables B-9/B-9b and the Supplement, not examined here. The firm-commitment screen in this edition applies to near-term years only; the long-term adjustments remain non-firm and derated by an undisclosed method. Behind-the-meter solar and battery and EV forecasts are purchased from S&P Global. Load-adjustment detail lives in tables B-9/B-9b and a Supplement not examined here.

## Relation to existing corpus

The load-factor point is the demand-side complement to the PUE critique in `023-verrus-2026-pue-critique-pux.md`: data-centre load is hard on the grid because it is flat and additive, not because it is peaky.

---
Retrieved: 2026-12-10
Search: PJM PDF re-fetched and extracted with pdftotext; executive summary and Load Adjustments table re-read
