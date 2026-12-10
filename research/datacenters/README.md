# Data Centres

31 excerpts on data-centre electricity demand, capacity pipelines, grid interconnection, on-site
generation, siting and efficiency metrics. Every excerpt was re-checked against its source on
2026-12-10.

[Full index](_index.md)

## Established figures

| Figure | Boundary | Status | Excerpt |
|---|---|---|---|
| Global data-centre electricity just under 500 TWh (1.7% of global demand); 1,000 TWh in 2030 | All data centres and AI; IEA server-shipment model; 2030 in the Stated Policies Scenario | Model output | [031](031-iea-2026-weo-data-centre-electricity-capacity.md) |
| Global data-centre capacity 120 GW; 93 AI campuses at 17 GW inferred potential capacity (September 2026), about 50 GW on completion | Capacity basis not defined; campus figure inferred from satellite imagery of buildings | Estimate | [031](031-iea-2026-weo-data-centre-electricity-capacity.md) |
| US data centres 192 TWh in 2024 (4.7%); 649 TWh in 2030 (11.8%), range 521 to 843 TWh | Servers, storage, network and facility load; excludes crypto mining | Model output | [016](016-lbnl-2026-us-dc-energy-2025-update.md) |
| 148 GW US interconnection capacity implied for 2030, 17.4 GW a year | 2030 energy divided by an assumed 50% utilisation | Model output on an assumption the authors call "not well documented" | [016](016-lbnl-2026-us-dc-energy-2025-update.md) |
| US average PUE 1.45 (2024), 1.36 (2030); AI-serving facilities 1.145; non-IT load 31% of US data-centre electricity (2024) | National, energy-weighted | Model output | [016](016-lbnl-2026-us-dc-energy-2025-update.md) |
| Ireland: 7,663 GWh in 2025, 23% of metered electricity, up 10% in a year | Metered accounts attributed to data centres by the CSO | Measurement | [019](019-cso-2026-ireland-datacentres-23-percent.md) |
| ERCOT: ~474 GW of large-load requests (June 2026), ~90% data centres; system peak 91,134 MW (22 July 2026, unofficial) | Texas; requests, not projects | Administrative count | [017](017-ercot-2026-large-load-queue-474gw.md) |
| ERCOT: 9,456 MW approved to energise; 5,115 MW observed operating (October 2026) | All large-load types; operating figure is a non-simultaneous monthly peak | Measurement | [034](034-ercot-2026-large-load-approved-vs-operating.md) |
| ERCOT Batch Zero conditional classification: 66.4 GW base load, 127.9 GW studied load (3 September 2026); energisation of new data centres and crypto sites of 75 MW or more paused from August 2026 | Texas; subject to an audit due 2026-12-10 | Administrative count | [034](034-ercot-2026-large-load-approved-vs-operating.md) |
| PJM net energy +5.3% a year against summer peak +3.6%; 14 zones adjusted for data-centre load | PJM RTO, 10-year forecast | Forecast | [022](022-pjm-2026-load-forecast-energy-outpaces-peak.md) |
| US gas for data centres: 189 GW in development, 16.9 GW under construction (GEM, August 2026); 177 GW contracted to named projects (October 2026); ~180 GW planned (IEA); 75 GW of firm equipment orders | Four definitions, see below | Pipeline counts | [030](030-gem-2026-us-gas-data-center-189gw.md), [032](032-earthjustice-bdcp-2026-ai-gas-rush-byop-177gw.md), [031](031-iea-2026-weo-data-centre-electricity-capacity.md), [033](033-holbrook-2026-semianalysis-btm-75gw-orders.md) |
| Southaven plant serving Colossus 2: NOx 870 ± 165 kg/h after February 2026, about 19 times the permit-implied rate | Satellite (TEMPO) flux, calibrated to power-plant monitors | Measurement, preprint | [026](026-gauld-2026-satellite-nox-colossus-2-southaven.md) |
| Southaven: 69 temporary turbines, 1,775.7 MW nameplate, 14 with catalytic NOx control | Mississippi Agreed Order, July 2026 | Regulatory record | [027](027-mdeq-spacex-2026-southaven-69-turbines-agreed-order-s1.md) |
| Hyperscaler nuclear: up to 13 GW announced; no new or restarted capacity with an in-service date before 2027 | Announced deals | Think-tank assessment | [020](020-carnegie-2026-hyperscaler-nuclear-13gw-zero-operating.md) |
| North American vacancy 1.4%; 80.4% of 7,481 MW under construction preleased | CBRE primary markets; excludes most hyperscaler self-build | Broker data | [024](024-cbre-2026-vacancy-1-4-percent-preleasing.md) |
| Servers and network equipment depreciated over 5 to 6 years (Amazon 5 for a subset, Meta 5.5) | 10-K accounting estimates; no accelerator-specific life | Company filings | [038](038-hyperscaler-10k-2026-server-useful-lives.md) |
| Duke Energy Carolinas data-centre customers of 50 MW or more: uncompensated curtailment of 95% of load for up to 50 h/yr, or 50% for 100 h/yr, during ramp-up plus one year | North Carolina; Amazon, Google and Microsoft signed the settlement | Regulatory order | [039](039-ncuc-2026-duke-data-centre-mandatory-curtailment.md) |

## How to read these numbers

**Requested, approved and operating capacity.** The chain runs: requested, studied, approved,
under construction, energised. In Texas, of about 474 GW requested, about 9.5 GW is approved to
energise and about 5.1 GW is operating ([017](017-ercot-2026-large-load-queue-474gw.md),
[034](034-ercot-2026-large-load-approved-vs-operating.md)). The operating figure sums each load's
own monthly peak, so it overstates simultaneous load, and it covers crypto and industrial load as
well as data centres. Fewer than one in five proposed US power projects reaches operation
([021](021-granderson-2026-dc-demand-flexibility-tariffs.md)).

**LBNL's GW figure rests on one assumption.** The 148 GW comes from dividing 2030 energy by 50%
interconnection utilisation; at 70% the same energy implies about 106 GW (excerpt arithmetic,
[016](016-lbnl-2026-us-dc-energy-2025-update.md)).

**Gas pipeline counts use different definitions.** GEM counts plants built primarily to serve data
centres across announced, pre-construction and construction phases, including some grid plants.
Earthjustice and the Better Data Center Project count gas explicitly contracted to named data-centre
projects (about 121 GW behind the meter). The IEA's 180 GW draws on GEM and S&P Global data.
SemiAnalysis counts only firm orders placed with equipment makers, from a proprietary tracker. None
is operating capacity; the IEA expects most of the planned US gas to run only in the 2030s
([031](031-iea-2026-weo-data-centre-electricity-capacity.md)). Where technology is disclosed, 52% of
contracted gas is engines and simple-cycle turbines ([032](032-earthjustice-bdcp-2026-ai-gas-rush-byop-177gw.md)).

**Potential to emit against measured emissions.** Litigant and permit figures for Southaven are
potential to emit at design capacity: NOx above 1,700 t/yr for the 27 turbines in the April 2026
complaint, above 5,000 t/yr for the plant as described in October 2026
([025](025-selc-earthjustice-2026-xai-memphis-unpermitted-turbines.md)). The satellite result is a
measured rate, compared against a permit for 41 planned turbines while a different, temporary fleet
was running ([026](026-gauld-2026-satellite-nox-colossus-2-southaven.md)). In October 2026 the
federal court held that the plant is not a mobile source and refused to dismiss the Clean Air Act
suit, which runs against the premise of Mississippi's order
([027](027-mdeq-spacex-2026-southaven-69-turbines-agreed-order-s1.md)).

**US share of world consumption.** LBNL's 192 TWh over the IEA's 415 TWh for 2024 gives about 46%;
the IEA's own 2026 figures (about 200 of just under 500 TWh) give about 40%. Both are ratios of
modelled figures ([018](018-iea-2026-global-dc-electricity-us-share.md),
[031](031-iea-2026-weo-data-centre-electricity-capacity.md)). The IEA's 2025 growth figure appears
as both 17% and about 15% in the same report.

**PUE and cooling shares.** Published PUE figures differ by population and method:

| Figure | Population | Method |
|---|---|---|
| 1.145 AI-serving, 1.45 US fleet | national ([016](016-lbnl-2026-us-dc-energy-2025-update.md)) | modelled from stock |
| 1.36 weighted | 681 EU facilities ([policy/020](../policy/020-dg-ener-2025-first-eu-data-centre-reporting-round.md)) | mandatory reporting |
| 1.16 to 1.43 | one 10 MW air-cooled hall across 15 climate zones ([004](004-kim-2024-data-center-pue-economizers.md)) | simulation |
| 1.82 to 2.28 small, 1.43 to 1.76 midsize | US non-hyperscale, 2018 ([012](012-lei-2025-us-small-midsize-dc-cbecs.md)) | survey-weighted estimate |
| 2.23 | six undated published breakdowns ([015](015-setyo-2025-dc-energy-efficiency-thermal-review.md)) | reciprocal of a mean IT share |

The 2.23 is 1 / 0.448, an unweighted mean of six IT shares, four of them illustrative diagrams.
Hugging Face's primer puts cooling at 30 to 40% of data-centre energy with no citation; LBNL puts
all US non-IT load at 31% in 2024 ([035](035-luccioni-2024-hf-primer-cooling-share-claim.md)).
PUE does not register waste inside the IT load: LBNL's High Inference Energy sensitivity adds 20.6%
to 2030 electricity with PUE unchanged ([016](016-lbnl-2026-us-dc-energy-2025-update.md)). PUE's
originator backs adding utilisation metrics alongside it, in a framework from a developer that
scores well on them ([023](023-verrus-2026-pue-critique-pux.md)).

**Off-grid models against built campuses.** Modelled off-grid hybrids beat the grid for a flat
50 MW load only with 50 MW of gas at every site, 2023 peak retail prices as the comparator and grid
carbon intensity held flat for 35 years ([013](013-rollinson-2025-offgrid-hyperscale-feasibility.md)).
Built AI campuses have chosen gas: Southaven's temporary fleet reached 1,775.7 MW nameplate
([027](027-mdeq-spacex-2026-southaven-69-turbines-agreed-order-s1.md)), and Oracle is reported to
truck compressed gas at about four times pipeline cost
([028](028-bloomberg-2026-oracle-trucked-gas-project-jupiter.md)). Gas water use varies about
eightfold by plant type in one advocacy estimate
([029](029-uce-2026-stratos-onsite-gas-emissions-water-estimate.md)).

**Vendor claims.** Delta's 5 TWh saving from a 0.5-point power-supply efficiency gain reproduces
only by applying the gain to all 945 TWh projected for 2030
([036](036-delta-2026-psu-efficiency-5twh-vendor-claim.md)).

**Overbuild.** Near-zero vacancy and high preleasing ([024](024-cbre-2026-vacancy-1-4-percent-preleasing.md))
sit alongside queue inflation ([017](017-ercot-2026-large-load-queue-474gw.md)); the two measure
different things, and CBRE's data excludes most hyperscaler self-build.

## Gaps

- **GW energised per year, nationally.** No source gives it. ERCOT's operating stock for one grid
  ([034](034-ercot-2026-large-load-approved-vs-operating.md)) and a commercial projection of about
  3 GW of behind-the-meter IT capacity by end-2026 ([033](033-holbrook-2026-semianalysis-btm-75gw-orders.md))
  are the nearest. No US metered series exists; EIA has proposed one from 2027
  ([037](037-eia-2026-dcecs-form-872-proposed-survey.md)).
- How much of the 175 to 190 GW of proposed data-centre gas will be built, and when.
- Measured emissions from on-site gas at any campus other than Southaven. Trucked gas volumes and
  emissions: no filing found.
- Depreciation or operating life of AI accelerators specifically. Filings give server lives only
  ([038](038-hyperscaler-10k-2026-server-useful-lives.md)).
- 24/7 carbon-free energy progress for hyperscalers other than Google, whose 2026 report gives about
  65% for 2025 ([ghg/028](../ghg/028-google-2026-environmental-report-accounting-gap.md)).
- Whether any hyperscaler has executed a service agreement under a mandatory-curtailment tariff, or
  been curtailed under one ([039](039-ncuc-2026-duke-data-centre-mandatory-curtailment.md) shows
  only the settlement and order).
- What the IEA's 120 GW of global capacity measures: IT, facility or grid-connection capacity.
