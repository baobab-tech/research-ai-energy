# Policy and Regulation

19 excerpts, every one verified against its source. Excerpts 030 and 031 were read from copies the user supplied. Instruments that bind AI and data-centre
environmental reporting or operation, plus two studies on how such duties perform.

[Full index](_index.md)

## EU: a duty without a measurement standard

The AI Act's Annex XI 2(e) energy-documentation duty became applicable on 2 August 2025. The
Article 40(2) harmonised standards that would define how to measure have not been delivered, as
the Bundesnetzagentur states directly ([017](017-bnetza-2026-no-harmonised-standard-ai-energy-efficiency.md)).
The Commission opened its consultation on how to measure AI energy in April 2026, industry
respondents only, scoping a potential AI energy label ([018](018-ec-2026-consultation-measuring-ai-energy-label.md)).

What the GPAI Model Documentation Form asks for ([016](016-ec-2025-gpai-code-of-practice-model-documentation-form.md)):

| Item | Unit | Disclosed to |
|---|---|---|
| Training energy | MWh, 2 significant figures | AI Office and national authorities |
| Inference | floating point operations | AI Office and national authorities |

Nothing is published. All of it falls under Article 78 trade-secret protection. "N/A" is
permitted for training energy where a compute or hardware provider withholds data, covering any
model trained on rented capacity. The duty produces no public comparable figure and records no
operational inference energy.

## EU: the one working disclosure regime

EED Article 12 with Delegated Regulation 2024/1364 requires annual reporting above 500 kW IT
load ([019](019-eu-2024-eed-article-12-delegated-regulation-1364.md)). The first round
([020](020-dg-ener-2025-first-eu-data-centre-reporting-round.md)):

- 770 data centres, about 36% coverage; six member states reported nothing
- Ireland returned 18 of ~123 facilities; Germany returned 335 of ~456
- 14,088 GWh, 3,738.86 MW installed IT power, 6,223,391 m³ water
- Weighted PUE 1.36 (n=681), from 1.64 at 500 kW to 1.21 above 10 MW
- WUE 0.58 m³/MWh (n=458); renewable factor 0.87, inflated by Guarantees of Origin with no
  additionality test

Facility-level data is confidential under Article 5(5), so no figure can be attributed to a
named operator.

The Commission's own report of 21 September 2026 restates the first-round results (WUE 0.58 m³/MWh
on 458 facilities, input-based), finds about half of reporters above PUE 1.5 and/or WUE 0.4, adopts
a common rating scheme and opens a consultation on minimum performance standards
([028](028-ec-2026-com-500-data-centre-energy-efficiency-report.md)). Lighthouse Reports' requests
in all 27 member states found ten that held no figures and a Dutch registry listing 104 of at
least 186 reportable facilities; its Aarhus complaint faces an admissibility test in November
([029](029-lighthouse-2026-eu-data-centre-reporting-foi-gaps.md)). The Commission's dashboard
for the 2025 period shows 773 facilities in 11 countries, 20.7 TWh, 8,752,919 m³ of water input and
weighted PUE 1.27 and WUE 0.51; the countries differ from the first round, so the two periods do
not show growth ([030](030-ec-2026-eed-dashboard-2025-reporting-period.md)).

## US: grid economics, not environment

Most enacted instruments govern curtailment and cost allocation and contain no energy, water or
emissions term. Water is the exception at state level, below.

- **Texas SB 6**, effective 20 June 2025: remote-disconnection equipment as a condition of ERCOT
  interconnection at 75 MW. Proposed PUCT rule adds $50,000/MW security and a $50,000/MW
  non-refundable interconnection fee ([021](021-texas-2025-sb6-large-load-curtailment.md)).
- **FERC**, 18 June 2026: show cause orders to all six RTOs, defining a large load as 50 MW above
  69 kV, covering cost allocation, flexible service and co-location
  ([022](022-ferc-2026-large-load-show-cause-orders.md)).
- **Oregon**, Order 26-154, tariffs effective 10 June 2026: Schedule 96 at 20 MW, 10 to 30 year
  terms, 90% minimum generation and transmission demand, exit fee, and a 1 cent/kWh surcharge on
  customers above 100 MW funding efficiency and DER for energy-burdened customers
  ([026](026-oregon-puc-2026-power-act-large-load.md)).
- **States**, 2026: Virginia enacted cost allocation at 25 MW and water-reporting bills HB 496
  and SB 553. Disclosure bills in Georgia, South Carolina, Kansas, Iowa and Michigan were
  introduced and had not passed as of March 2026
  ([024](024-us-states-2026-data-centre-legislation.md)).
- **State water law**, 2025-26: NCSL counts about 100 bills in 39 states, mostly reporting. On
  21 September 2026 California signed AB 2619 (use estimates under penalty of perjury, actual use
  and cooling type on renewal) and AB 2469 (water supply assessment, and from 2028 a water
  scarcity plan, before a permit)
  ([027](027-ncsl-california-2026-state-data-centre-water-laws.md)). Enactment of the Utah,
  Florida and Oklahoma measures was not checked against statute text.

India has no dedicated data-centre policy; a minister announced one on 14 October 2026 without
content ([031](031-reuters-2026-india-data-centre-policy-announcement.md)).

Oregon is the one US instrument with a clean-energy condition on grid access. Under HB 3546, a
large load on PGE's Schedule 96 is not energised until a plan of service exists that does not
impede the utility's HB 2021 emissions targets of 80% by 2030, 95% by 2035 and 100% by 2040, and
lower-queued loads may pass higher-queued ones lacking a compliant plan
([026](026-oregon-puc-2026-power-act-large-load.md)). The condition binds the utility's
compliance, not the data centre: the Commission expressly declined to set efficiency, storage or
flexibility standards for the facility, and expressly declined to collect water-use data.

US mandatory emissions reporting now rests on one state statute. The SEC voted on 29 May 2026 to
propose full rescission of its 2024 climate rule. SB 261 was enjoined; SB 253 survived, with
CARB setting 10 August 2026 for first Scope 1 and 2 filings
([023](023-sec-carb-2026-climate-disclosure-status.md)).

Ireland's CRU ended the de facto Dublin moratorium in December 2025, conditioning connection on
matching on-site generation or storage ([025](025-cru-2025-ireland-data-centre-connection-policy.md)).

## How these duties perform

An IMF review of AI regulation through early 2024 enumerates six rationales for regulating AI,
none of them environmental ([002](002-comunale-2024-imf-ai-regulation-review.md)). That is the
corpus's evidence that environment sat outside the AI regulatory debate, and it is the authors'
reading of that debate, not a tally over a coded population of instruments.

Voluntary targets go unenforced. Of 1,041 firms with emissions targets expiring in 2020, 88
failed and 320 stopped reporting the target; three of the failures drew media coverage and none
of the 320 did ([011](011-jiang-2025-emissions-target-accountability.md)).

## Gaps

- FERC order text and the RTO compliance filings due 17 August 2026. ferc.gov blocks automated retrieval.
- Virginia enrolled text and chapter numbers. Bill numbers are confirmed; final amended content is not.
- Whether the 10 August 2026 SB 253 filings occurred.
- The second EU reporting round, due 15 May 2026, has no published assessment.
- Amsterdam, Singapore and Chile restrictions. No linkable primary instrument located.
