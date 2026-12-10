# Policy and Regulation

27 excerpts on the instruments that bind AI and data-centre energy, water and emissions reporting,
grid access and siting: EU, US federal and state, Ireland, Oregon, Amsterdam, Singapore, Chile and
India. Excerpts 030 and 031 were read from copies the user supplied. 002 and 015 could not be
fully re-read in the December 2026 pass and carry their September 2026 retrieval.

[Full index](_index.md)

## Established figures

| Figure | Boundary | Status | Excerpt |
|---|---|---|---|
| First EU reporting round: 770 data centres, about 36% of the estimated EU total; six member states reported none | Facilities above 500 kW that reported under DR 2024/1364; denominator from a commercial directory | Self-reported, aggregated | [020](020-dg-ener-2025-first-eu-data-centre-reporting-round.md) |
| 14,088 GWh, 3,738.86 MW installed IT power, 6,223,391 m³ water input | Reporting facilities only; water is input under EN 50600-4-9 categories 1 and 2 | Self-reported | [020](020-dg-ener-2025-first-eu-data-centre-reporting-round.md) |
| Weighted PUE 1.36 (n=681); WUE 0.58 m³/MWh (n=458); renewable energy factor 0.87 (0.86 in the Commission's report) | Weighted by facility energy; WUE only for sites reporting non-zero water; REF includes guarantees of origin | Computed from reported data by the study team and the Commission | [020](020-dg-ener-2025-first-eu-data-centre-reporting-round.md), [028](028-ec-2026-com-500-data-centre-energy-efficiency-report.md) |
| EU data centres 68 TWh in 2024, 114 TWh expected in 2030 (3.2% of EU demand) | All EU data centres | Commission estimate and projection, citing the IEA | [028](028-ec-2026-com-500-data-centre-energy-efficiency-report.md) |
| 2025 reporting period: 773 data centres in 11 countries, 20.7 TWh, 8,752,919 m³ water input, weighted PUE 1.27, WUE 0.51 | Reporting facilities only; different countries from the first round | Dashboard aggregate, read from a screenshot | [030](030-ec-2026-eed-dashboard-2025-reporting-period.md) |
| EU rating scheme classes: PUE A ≤ 1.15 to G > 1.9; WUE A ≤ 0.1 to G > 1.0; public named labels from 15 August 2027 | Ratios on DR 2024/1364 definitions; no absolute consumption on the label | Adopted delegated act C(2026) 3472, not yet in the Official Journal | [032](032-ec-2026-data-centre-rating-scheme-delegated-act.md) |
| Texas: $50,000 per MW security and a $100,000 study fee for ERCOT loads of 75 MW or more | Adopted 16 TAC §25.194, 18 September 2026 | Rule | [021](021-texas-2025-sb6-large-load-curtailment.md) |
| Oregon PGE Schedule 96: 20 MW threshold, 10 to 30 year terms, 90% minimum generation and transmission demand, 1 cent/kWh above 100 MW | One utility's tariff | Commission order, upheld on reconsideration | [026](026-oregon-puc-2026-power-act-large-load.md) |
| Oregon: data centres about 15% of investor-owned utility load, 25% by 2030; PGE data-centre rates up 29%, residential down 1.3% | Investor-owned utilities only | PUC estimate and statement, method not given | [026](026-oregon-puc-2026-power-act-large-load.md) |
| Virginia: 21,791.4 MW contracted data-centre demand across five utilities | Contracted demand, not energised or metered load | Utility responses; total is excerpt arithmetic | [033](033-va-scc-2026-data-centre-load-water-generator-report.md) |
| Virginia: 10,290 Tier 2 or older generator sets (26,718 MW); 3,477 Tier 4 or equivalent (6,414 MW) | Permitted data-centre generator sets, nameplate | Permit records | [033](033-va-scc-2026-data-centre-load-water-generator-report.md) |
| Ireland: data centres about 22% of national electricity consumption in 2024, from about 5% in 2015 | National consumption | CRU, from system data | [025](025-cru-2025-ireland-data-centre-connection-policy.md) |
| Singapore: 200 MW allocated to four operators; design PUE 1.25 or better at 100% IT load; at least 50% from listed green energy pathways | New capacity under DC-CFA2 | Allocation conditions | [036](036-imda-edb-2026-singapore-dc-cfa2.md) |
| New Jersey: every data centre files semi-annual energy (kWh) and water input (m³) reports, published by facility; PUE and WUE confidential | All data centres, no size threshold; water is input | Statute, P.L. 2026 c.75 | [038](038-nj-2026-pl-c75-data-centre-water-energy-reporting.md) |
| India: 15 states support data centres; 5 state policies carry sustainability provisions; none sets PUE, WUE or carbon benchmarks | State policies | Authors' coding | [040](040-ceew-systemiq-2026-india-data-centre-state-policies.md) |
| Amsterdam: no new or expanded data centre beyond 2,000 m² and 5 MVA | Whole municipality, three parcels excluded | Zoning plan | [035](035-amsterdam-2026-datacenters-zoning-plan.md) |

## EU

The AI Act's Annex XI point 2(e) requires general-purpose AI providers to document model energy
consumption, on request to regulators, with no unit, boundary or publication
([015](015-eu-2024-ai-act-annex-xi-energy-documentation.md)). The Code of Practice form asks for
training energy in MWh and reduces inference to a FLOPs count, and "N/A" is allowed where a compute
provider withholds data ([016](016-ec-2025-gpai-code-of-practice-model-documentation-form.md)). The
Bundesnetzagentur states that the Article 40(2) standards have not been delivered
([017](017-bnetza-2026-no-harmonised-standard-ai-energy-efficiency.md)). The Commission's 2026
consultation on measuring AI energy and a possible label has produced no published output
([018](018-ec-2026-consultation-measuring-ai-energy-label.md)).

Data centres above 500 kW report under EED Article 12 and DR 2024/1364, which keeps facility-level
data confidential ([019](019-eu-2024-eed-article-12-delegated-regulation-1364.md)). The September
2026 rating act amends that rule: each reporting facility gets a public label with its name,
operator, NUTS3 region, PUE class, WUE class and energy-source split, and everything else stays
confidential ([032](032-ec-2026-data-centre-rating-scheme-delegated-act.md)). The Commission
finds roughly half of first-round reporters above PUE 1.5 and/or WUE 0.4
([028](028-ec-2026-com-500-data-centre-energy-efficiency-report.md)). Lighthouse Reports found ten
member states holding no figures and a Dutch registry listing 104 of at least 186 reportable
facilities ([029](029-lighthouse-2026-eu-data-centre-reporting-foi-gaps.md)).

## US

Most enacted instruments govern grid cost and curtailment and carry no energy, water or emissions
term.

- **Texas.** SB 6 makes remote disconnection a condition of ERCOT interconnection at 75 MW. The
  adopted rule sets per-MW security and a flat study fee; the proposed non-refundable fee was
  dropped ([021](021-texas-2025-sb6-large-load-curtailment.md)).
- **FERC.** The 18 June 2026 show cause orders take a preliminary view that a large load is 50 MW
  or more above 69 kV. The PJM proceeding was held in abeyance from 14 August; PJM and MISO filed
  tariff changes on 16 November 2026, and no FERC ruling on them is held
  ([022](022-ferc-2026-large-load-show-cause-orders.md)).
- **Oregon.** PGE customers on Schedule 96 are energised only when a plan of service exists that
  does not impede HB 2021's targets of 80% below baseline by 2030, 90% by 2035 and 100% by 2040.
  The Commission declined facility efficiency standards and water data collection
  ([026](026-oregon-puc-2026-power-act-large-load.md)). PacifiCorp's Schedule 401 requires
  non-emitting incremental resources and makes the facility responsible for emissions offsets when
  served from existing emitting supply ([034](034-or-puc-2026-pacificorp-large-load-tariff.md)).
- **Virginia.** From 1 January 2027 water suppliers report potable and reclaimed volumes delivered
  to data centres; new data-centre air permits require Tier 4-equivalent generator limits; sites of
  100 MW or more need a siting assessment ([024](024-us-states-2026-data-centre-legislation.md)).
  The SCC's first statutory report gives contracted demand and generator counts and no water
  figures ([033](033-va-scc-2026-data-centre-load-water-generator-report.md)).
- **New Jersey.** P.L. 2026, c.75 requires every data centre to report total and IT energy, total
  and peak daily water input, water sources and on-site generation permits twice a year; the Board
  of Public Utilities publishes them by facility. Efficiency ratios are confidential and required
  only of incentive recipients ([038](038-nj-2026-pl-c75-data-centre-water-energy-reporting.md)).
- **Congressional inquiry.** Three senators report that all four hyperscalers seek NDAs, that seven
  operators broadly opposed but-for cost allocation, and that none gave comprehensive job figures;
  the report paraphrases company responses and measures nothing
  ([039](039-warren-2026-senate-data-centre-cost-nda-investigation.md)).
- **Other states.** NCSL counts about 100 bills in 39 states on data-centre water. California
  signed AB 2619 (licence-stage water estimates and renewal reporting) and AB 2469 (water supply
  assessment, scarcity plan from 2028) on 21 September 2026; Florida SB 484 is law
  ([027](027-ncsl-california-2026-state-data-centre-water-laws.md)).
- **Emissions reporting.** The SEC's withdrawal of its climate rule is proposed, not final.
  California SB 253 Scope 1 and 2 reports were due 10 November 2026; the Ninth Circuit left
  Scope 1 and 2 in force and enjoined Scope 3 and SB 261
  ([023](023-sec-carb-2026-climate-disclosure-status.md)).

## Other jurisdictions

- **Ireland.** New data centres of 10 MVA or more must match import capacity with dispatchable
  on-site or proximate generation or storage and source at least 80% of annual demand from
  additional Irish renewables within six years ([025](025-cru-2025-ireland-data-centre-connection-policy.md)).
- **Amsterdam** caps data-centre size by floor area and connection
  ([035](035-amsterdam-2026-datacenters-zoning-plan.md)); **Singapore** allocates capacity by
  tender with efficiency and fuel conditions ([036](036-imda-edb-2026-singapore-dc-cfa2.md)).
- **Chile.** Data centres have no express environmental-assessment trigger and enter case by case
  through fuel storage, transmission lines or generation above 3 MW; water use is not a trigger
  ([037](037-sea-chile-2026-data-centre-seia-criterion.md)).
- **India** has no binding national data-centre policy; 15 states support data centres and their
  policies set no PUE, WUE or carbon benchmark ([040](040-ceew-systemiq-2026-india-data-centre-state-policies.md)).
  A minister announced a national policy on 14 October 2026 without content
  ([031](031-reuters-2026-india-data-centre-policy-announcement.md)).
- An IMF review of AI regulation to early 2024 lists six rationales for regulating AI, none
  environmental ([002](002-comunale-2024-imf-ai-regulation-review.md)). This is the authors'
  reading of the debate, not a coded count of instruments.

## How to read these numbers

- **EU water is input.** WUE and water totals count water drawn, not consumed, and exclude water
  embedded in electricity. The first-round WUE average excludes sites reporting zero water.
- **The renewable factor counts certificates.** The 0.87 REF includes guarantees of origin with no
  additionality test, so it does not measure physical renewable supply.
- **The two EU periods are not a trend.** The 2025 period covers 11 countries and 773 facilities;
  the first round covered different countries. The rise from 14,088 GWh to 20.7 TWh reflects
  coverage as much as growth.
- **Contracted is not consumed.** Virginia's 21.8 GW is contracted demand; the EU and Irish
  figures are reported or system consumption.
- **Design PUE and reported PUE differ.** Singapore's 1.25 is a design point at full IT load; the
  EU classes rate annual reported PUE.
- **Environmental terms bind utilities, not facilities.** Oregon's queue and PacifiCorp's
  non-emitting condition operate on the utility's resource plan; no US instrument held here caps a
  facility's emissions, efficiency or water use.
- **New Jersey is the exception on publication.** Its reports publish absolute energy and water
  input by named facility; the EU publishes aggregates and, from 2027, class labels without
  absolute figures.

## Gaps

- No Commission assessment of the second EU reporting round; only the dashboard aggregate (030).
- No published output from the AI energy measurement consultation, and no Article 40(2) standard.
- The rating act's Official Journal number and entry into force.
- FERC rulings on the November 2026 filings; filings by SPP, CAISO, ISO-NE and NYISO.
- Whether SB 253 reports were filed by 10 November 2026, and how many.
- Virginia data-centre water use: the SCC report is empty; the DEQ dashboard is due 1 January 2027.
  The enacted text of Virginia HB 1393 and the bill-to-chapter mapping.
- California, Florida and Oklahoma enacted texts; Utah HB 76 status.
- Whether the New Jersey Board of Public Utilities has published any facility reports.
- Any published facility-level energy, water or emissions figure for a named AI or data-centre
  operator from a mandatory regime; New Jersey's law requires one and none is held yet.
- India's announced national policy; any measured Indian data-centre water figure (the 150 billion
  litre estimate in 040 is a market-research figure with no stated boundary).
