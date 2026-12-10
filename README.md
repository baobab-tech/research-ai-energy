# AI Environmental Impact Research

![Last commit](https://img.shields.io/github/last-commit/baobab-tech/research-ai-energy?color=2ea44f)
![Excerpts](https://img.shields.io/badge/excerpts-verified%20against%20source-2ea44f)
![Updated](https://img.shields.io/badge/updated-every%202--3%20weeks-0969da)
![AI-assisted](https://img.shields.io/badge/AI--assisted-research%2C%20extraction%2C%20synthesis-d97706)
![Format](https://img.shields.io/badge/format-markdown-6e7781)
![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey)

A sourced corpus on the environmental footprint of AI systems: energy, emissions, water, grid
effects, and the distance between corporate environmental claims and the data underlying them.

210 excerpts, one file per finding, each checked against its source by an AI verification pass
(see AI use below). Each records one source, its numbers, the system boundary those numbers were
computed on, and what the source omits.

A hyper-focused agent runs every two to three weeks to keep this current, drawing on work
already published by others so the corpus stays frugal to maintain.

Last refresh: 2026-12-10.

## AI use

AI did most of the work here. AI agents searched for sources, extracted the figures, wrote the
excerpts and summaries, and ran the checks of each excerpt against its source. The models are
Anthropic's Claude family, run through Claude Code. Baobab Tech sets the scope and rules and
directs the work. AI systems misread sources and misattribute statements, and this corpus's own
checking found and removed several such errors, so others may remain. No human expert has
reviewed it line by line.

**Verify all claims yourself.** Check any figure you rely on against the original source named
in its excerpt. Details are in [NOTICE.md](NOTICE.md).

## Start here

- **A topic.** Open its folder in the table below. Each folder opens on a summary of the
  established figures, how to read them, and what no source establishes.
- **A specific number.** Figures in the summaries link to the excerpt they came from, and each
  excerpt links to the original source.
- **A question.** Point an AI assistant at this repository and ask. It answers from the excerpts
  and reports the gaps.
- **How it is maintained.** [METHOD.md](METHOD.md) sets out how the corpus is updated and checked.

## Scope

| Topic | Focus | Excerpts |
|-------|-------|---------:|
| [GHG emissions](research/ghg/) | Training, inference, embodied, marginal and aggregate figures | 36 |
| [Water](research/water/) | Per-request figures, boundaries, cooling, disclosure | 34 |
| [Data centres](research/datacenters/) | Buildout, interconnection, power sourcing, efficiency metrics | 31 |
| [Greenwashing](research/washing/) | Claims against underlying disclosure, by named company | 17 |
| [Policy](research/policy/) | AI Act, EED Article 12, US state and federal instruments, other jurisdictions | 27 |
| [Frugal AI](research/frugal/) | Energy measurements of efficiency techniques | 26 |
| [Grid and community](research/community/) | Prices, cost allocation, air quality, siting, environmental justice | 20 |
| [AI-for-climate narrative](research/narrative/) | Avoided-emissions claims and their counterfactuals | 19 |

## Findings

### Aggregate energy and emissions

Data centres consumed 485 TWh in 2025 and reach about 950 TWh by 2030 on the IEA's central case;
associated CO2 reaches about 350 Mt by 2035, electricity supply only
([IEA 2026](research/ghg/024-iea-2026-key-questions-energy-ai.md)). The IEA's World Energy
Outlook 2026 puts consumption just under 500 TWh, 1.7% of global demand, and 1,000 TWh in 2030
under stated policies ([IEA WEO 2026](research/datacenters/031-iea-2026-weo-data-centre-electricity-capacity.md)).
US data centres used 192 TWh in 2024, 4.7% of national electricity, with a 2030 reference case
of 649 TWh and a range of 521 to 843 TWh
([LBNL 2026](research/datacenters/016-lbnl-2026-us-dc-energy-2025-update.md)).

AI-attributable emissions for 2025 are estimated at 32.6 to 79.7 MtCO2, operational only
([de Vries-Gao 2025](research/ghg/022-de-vries-gao-2025-ai-carbon-water-footprint.md)). The
floor is 2.4x below the ceiling. The estimate excludes manufacturing and is a model built on the
IEA's model, which rests on proprietary datasets that cannot be independently audited.

No operator discloses AI-specific emissions, so every figure above is inferred from total
data-centre load.

### Scope 2 accounting

Every large operator can report two Scope 2 numbers. Headline claims rest on the market-based
figure; physical grid emissions track the location-based figure. From company filings:

| Company | Market-based Scope 2 | Location-based | Ratio |
|---------|---------------------:|---------------:|------:|
| [Meta, 2025](research/washing/020-meta-2026-scope2-restatement-and-reduction-claim.md) | 10,861 t | 7,844,361 t | ~722x |
| [Google, 2025](research/washing/018-google-2026-market-vs-location-based-gap.md) | 2,815,000 t | 15,148,700 t | 5.4x |
| [Microsoft, FY25](research/washing/017-microsoft-2026-unbundled-rec-withdrawal.md) | 2,707,428 t | 12,030,556 t | 4.4x |
| [Amazon, 2025](research/washing/022-amazon-2026-market-based-only-no-location-disclosure.md) | 3,740,000 t | not published | |

The Meta ratio is excerpt arithmetic. Meta restated its 2024 market-based figure from 1,358 t to
7,876 t, and labels the 7.8 Mt gap between its two 2025 figures "operational emissions reduced".

Google reports operational emissions falling 2.3% in 2025 while its electricity use rose 37%.
Its location-based Scope 2 rose 36.9%, tracking consumption. About 12 Mt of its headline "over
58 Mt avoided" is the difference between the two methods, as its endnote 144 defines it; the rest
is six efficiency and supply-chain counterfactuals against Google-defined baselines. Google's
cumulative 2012-2025 clean-energy figure, about 57 Mt, carries the note "hasn't been
independently verified".

Annual volumetric matching produces this divergence mechanically. Microsoft's market-based
Scope 2 rose 10.4x in FY25 after it ended spot purchases of unbundled certificates in February
2025 ([Microsoft 2026](research/washing/017-microsoft-2026-unbundled-rec-withdrawal.md)).
Independent attribution of 403 US hyperscale sites to their balancing authorities gives
314 gCO2/kWh against a 348 g US average, 25.7 MtCO2 central (21.2 to 31.0 Mt), location-based
([Guidi et al. 2026](research/ghg/030-guidi-2026-us-hyperscale-carbon-intensity.md)). Added
load is dirtier than average: in PJM a model puts the short-run marginal rate at 0.65 to 0.69
t/MWh against a 0.35 to 0.36 average
([Shi & Yan 2026](research/ghg/043-shi-yan-2026-pjm-directional-carbon-intensity-ramps.md)).

### Water

Comparisons in this literature usually mismatch boundaries. Scope 1 is water evaporated in the
facility's own cooling; scope 2 is water consumed generating its electricity, and every
independent estimate puts it at or above scope 1 by volume.

| Source | Value | Scope |
|---|---|---|
| [Google 2025](research/water/017-google-2025-gemini-water-measurements.md) | 0.26 mL, median prompt | 1 |
| [OpenAI 2026](research/water/053-openai-2026-chatgpt-query-direct-indirect-water.md) | 0.002 mL median, 0.97 mL mean | 1 |
| OpenAI 2026 | 0.91 mL median, 11 mL mean | 2, US plants only |
| [Li et al. 2023](research/water/001-li-2023-making-ai-less-thirsty.md) | 2.200 mL | 1 |
| Li et al. 2023 | 16.904 mL | 1+2, US average |
| [Sharma et al. 2026](research/water/027-sharma-2026-water-cost-of-intelligence-boundary.md) | 0.725 mL | 1+2, Google's prompt |

The like-for-like comparison is 0.26 mL against 2.200 mL, a factor of about 8.5. The 40x to 100x
gap quoted elsewhere sets Google's scope-1 figure against a scope 1+2 total. The figure "10 to
25 mL per query" appears in no version of Li et al. Google's and OpenAI's figures are first-party
estimates; neither has been independently verified.

GPT-3 training consumed 5.439 million litres in total, of which 0.708 million is the on-site
cooling term usually quoted as "700,000 litres". The projection of 4.2 to 6.6 billion m³ of
global AI water by 2027 is withdrawal; projected consumption is 0.38 to 0.60 billion m³
([Li et al. 2025](research/water/018-li-2025-cacm-ai-water-projections.md)).

Google's 2026 report derives its water figure by applying a 2024 fleetwide WUE to a May 2025
energy measurement, and publishes no WUE anywhere in the document
([Google 2026](research/water/031-google-2026-fy2025-water-disclosure.md)).

The off-site to on-site ratio runs from about 1.5:1 to about 12:1 across sources, turning largely
on whether reservoir evaporation is charged to hydropower
([Han et al. 2026](research/water/051-han-2026-every-liter-zip-code-subwatershed.md),
[LBNL 2024](research/water/029-shehabi-2024-lbnl-direct-vs-indirect-water.md)). Weighted by
local scarcity, direct use is over 40% of the 2018 US footprint though a quarter of the volume
([Siddik et al. 2021](research/water/044-siddik-2021-environmental-footprint-us-data-centers.md)).

Estimates diverge because inputs do: highest and lowest published assumptions for one US 2030
scenario give a 24-fold span, and of 31 studies rated, 85% of those with indirect estimates do not
state their hydropower accounting
([Masanet 2026](research/water/037-masanet-2026-estimating-data-center-water-use-best-practices.md)).
Published WUE also has no common numerator: Google reports consumption, and the IEA classes
Microsoft, AWS and Meta as withdrawal-based
([IEA 2026](research/water/039-iea-2026-powering-ai-wue-measures-water-stress.md)); Meta's 2026
report defines WUE as consumption while printing the values its 2025 index defined as withdrawal
([Meta 2026](research/water/050-meta-2026-fy2025-water-and-embedded-electricity-water.md)).

Nationally the share is small. 1,451 US data centres consumed 0.12% of US freshwater in 2024
(0.49% counting hydropower), and their on-site use was 0.95% of public-supply consumption; 55 of
86,733 subwatersheds supply half of it
([Han et al. 2026](research/water/051-han-2026-every-liter-zip-code-subwatershed.md)). Of 9,347
mapped facilities worldwide, 25% sit where water demand exceeded supply for at least one month a
year, 33% at +3 °C
([Rosa et al. 2026](research/water/036-rosa-2026-global-data-centres-water-gap-exposure.md)). At
individual sites the constraint is tighter: modelled peak-day demand at Meta's Lebanon, Indiana
facility reaches 1.34x the host utility's capacity
([Akinade et al. 2026](research/water/033-akinade-2026-water-consumption-impact-utility-burden.md)).

### Grid and prices

PJM's statutory market monitor re-cleared the 2027/28 capacity auction with data-centre load
removed. Revenues fall from $16.41bn to $9.91bn. Data centres account for $6.50bn in that year
and $23.10bn across three auctions. Of the 17,071 MW driving the result, 13,018 MW is forecast
load ([Monitoring Analytics 2026](research/community/016-monitoring-analytics-2026-pjm-capacity-data-center.md)).
The 2028/29 auction cleared at the $325/MW-day cap and 6,831 MW short of the reliability
requirement ([PJM 2026](research/community/017-pjm-2026-bra-2028-2029-shortfall.md)).

An instrumental-variable study reaches the opposite result: a 10% rise in data-centre capacity
lowered residential rates about 0.4% over 2015-2024, on the mechanism that durable new load
spreads embedded fixed costs
([Watten et al. 2026](research/community/018-watten-2026-data-centers-lowered-rates-iv.md)).
Two of three authors are EPRI-funded and the first-stage F statistic is 7.9, a weak instrument.
The two studies agree on the economics and differ on whether the system is supply-constrained.

Requests far exceed load. ERCOT holds about 474 GW of large-load requests against a 91,134 MW
system peak; 9,456 MW is approved to energise and 5,115 MW was observed operating in October 2026,
a sum of non-simultaneous monthly peaks across all large-load types
([ERCOT 2026](research/datacenters/017-ercot-2026-large-load-queue-474gw.md),
[ERCOT October 2026](research/datacenters/034-ercot-2026-large-load-approved-vs-operating.md)).

Health damage falls mostly on Scope 2 and lands away from host communities: $20.90bn and
1,262 deaths in 2028 under high growth, about 92% of it from generating plants on a share
computed from the paper's table
([Han et al. 2026](research/community/023-han-2026-data-center-health-costs-county.md)).

### Efficiency techniques measured in joules

Techniques validated on proxy metrics such as precision width, latency and FLOPs do not
reliably reduce energy
([Delavande et al. 2026](research/frugal/021-delavande-2026-quantization-batching-serving-energy.md),
[Dutta et al. 2026](research/frugal/022-dutta-2026-speculative-decoding-energy.md),
[Alfarizy et al. 2026](research/frugal/023-alfarizy-2026-moe-sparsity-edge-energy.md),
[Abkin et al. 2026](research/frugal/031-abkin-2026-quantized-agents-energy-per-task.md)):

- INT8 used 2 to 3x more energy than FP32 in memory-bound decode on an H100
- Speculative decoding ranged from a 2.51x saving to a 1.6x penalty by model and dataset
- MoE with 1.3B active parameters used 0.96 J/token against 0.45 for a dense 1B model on Jetson
- 4-bit agents used 6 to 16% less energy per token than 8-bit but up to 3.5x more per completed
  task on affected tasks

Model and task choice move energy further than any technique. Image generation draws 2.907 kWh
per 1,000 inferences against 0.002 kWh for text classification, a spread above 1,450x, and on
extractive question answering a task-specific model emits 0.3 gCO2e per 1,000 inferences against
10 g for multi-purpose models
([Luccioni et al. 2024](research/frugal/027-luccioni-2024-power-hungry-processing.md)).

Reasoning post-training used 98,464 kWh against 5,659 kWh for the instruction variant of the same
base model, 17x, with 87% of the reasoning-specific energy in RL rollout generation. Development
runs were 82.2% of total compute
([Morrison et al. 2026](research/frugal/018-morrison-2026-olmo3-reasoning-posttraining-17x.md)).
Test-time scaling raises a modelled median query from 0.31 to 3.91 Wh, 13x
([Oviedo et al. 2026](research/frugal/017-oviedo-2026-production-inference-energy-test-time-scaling.md)).
On coding agents, GPU telemetry missed 48 to 80% of measured system energy
([Luo et al. 2026](research/frugal/030-luo-2026-agent-energy-full-system-blackwell.md)).

OpenAI measured a median ChatGPT or Codex query at 0.33 Wh and a mean of 2.9 Wh in July 2026,
total facility energy including idle capacity
([OpenAI 2026](research/ghg/033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md)).
Per-model session estimates exist for 51 named models. CLEER puts a typical agentic working
session at 76.2 Wh for Claude Fable 5 and 5.3 Wh for Claude Haiku 4.5, total facility energy,
with Fable 5 in the schema's lowest ("extrapolated") confidence band. Open models are measured;
closed models are projected from latency and matched to open proxies
([Jegham et al. 2026](research/ghg/047-jegham-2026-cleer-per-session-energy-closed-models.md)).
An independent EcoLogits estimate on an H100 assumption gives 169.5 Wh for a 10-turn Kimi K3
conversation against CLEER's 2.25 Wh for a short chat; workloads and hardware differ
([Vals 2026](research/ghg/048-vals-2026-open-model-task-footprint-ecologits.md)).

Published per-query figures are not comparable across studies. Task type alone swings energy 25x
and utilisation another 3 to 5x
([Chung et al. 2026](research/frugal/025-chung-2026-inference-energy-diagnosis-variance.md)).
Reported savings are not normalised either: the Green AI review's 13% to 115% range covers 27 of
98 studies, each self-reported against its own baseline with no common definition, median 53%
([Verdecchia et al. 2023](research/ghg/016-verdecchia-2023-green-ai-systematic-review-savings.md)).

### Avoided-emissions claims

Google attributes 41 MtCO2e of avoided emissions to "AI solutions." Google Earth accounts for
27.8 Mt of that, computed by interviewing developers about whether Earth imagery informed their
projects, then counting the full annual generation of every solar and wind plant those developers
built since 2020. The method applies no attribution fraction and no additionality test
([Google 2026](research/narrative/022-google-2026-enabled-emissions-41mt.md)). Google's own 2025
footprint was about 14.5 Mt.

The IEA's 1.4 GtCO2 reduction in 2035 covers existing applications in industry, transport and
buildings, assumes adoption barriers are overcome, and excludes rebound. The IEA states there is
"currently no momentum" toward that adoption and that the impact "could be marginal." Fossil-plant
efficiency, 850 MtCO2 a year, is modelled separately and lies outside the 1.4 Gt
([IEA 2025](research/narrative/021-iea-2025-energy-and-ai-avoided-emissions-scenario.md)).
BCG's "5 to 10% of global emissions" has no published derivation
([BCG 2021, 2023](research/narrative/030-bcg-2021-2023-ai-5-to-10-percent-claim-origin.md)).

Global models that net AI's benefits against its costs disagree in sign. Stern et al. give 3.2 to
5.4 GtCO2e a year of reductions by 2035 against 0.4 to 1.6 Gt from AI and data-centre power
([Stern et al. 2025](research/narrative/031-stern-2025-ai-3-to-5-gt-vs-datacentre-netted.md)).
A general-equilibrium model that applies AI productivity gains to fossil and renewable supply
alike finds net CO2 rising 0.47 to 1.8 Gt a year
([Alpine et al. 2026](research/narrative/032-alpine-2026-cge-enabled-exceed-avoided-emissions.md)).
For the US, a sector model with rebound gives a net energy increase of 2.16 quads, against about
0.6 quads of US data-centre electricity
([He et al. 2026](research/narrative/026-he-2026-adoption-side-net-energy-increase.md)).

Across five avoided-emissions guidance documents, 14 methodological components appear and 2 are
common to all five
([O'Keeffe & Brander 2026](research/narrative/023-okeeffe-brander-2026-avoided-emissions-methodology-comparison.md)).
Of 523 environmental studies of AI, 82% portray it as positive: 92% of application-level studies
and 53% of systemic ones
([Carmeno et al. 2026](research/narrative/028-carmeno-2026-systematic-review-82-percent-positive.md)).

The DeepMind 40% cooling-reduction claim, from one data centre on "a typical day of testing" in
July 2016, has no independent verification. Google's 2026 report mentions DeepMind only for its
cyclone model and attributes none of its PUE to machine-learning cooling
([Google DeepMind 2016; Google 2026](research/narrative/024-google-2026-frozen-2008-pue-baseline-and-deepmind-claim.md)).

### Regulation

The EU AI Act's energy-documentation duty became applicable on 2 August 2025 with no measurement
standard behind it. The Bundesnetzagentur states that the Article 40(2) standards have not been
delivered ([Bundesnetzagentur 2026](research/policy/017-bnetza-2026-no-harmonised-standard-ai-energy-efficiency.md)).
The GPAI documentation form requests training energy in MWh and inference as a FLOPs count, is
not published, and permits "N/A" where a compute provider withholds data
([EC AI Office 2025](research/policy/016-ec-2025-gpai-code-of-practice-model-documentation-form.md)).

The first mandatory EU data-centre reporting round reached about 36% of facilities across 770
sites, with six member states reporting nothing. It yielded weighted PUE 1.36 and WUE 0.58
m³/MWh, with a renewable factor of 0.87 that counts Guarantees of Origin carrying no
additionality test
([DG ENER 2025](research/policy/020-dg-ener-2025-first-eu-data-centre-reporting-round.md)).
The 2025 reporting period shows 773 facilities in 11 countries at weighted PUE 1.27 and WUE
0.51; the country coverage differs, so the two periods are not a trend
([EC dashboard 2026](research/policy/030-ec-2026-eed-dashboard-2025-reporting-period.md)). A
rating scheme adopted in September 2026 gives each reporting facility a public label with PUE
and WUE classes from 15 August 2027
([EC 2026](research/policy/032-ec-2026-data-centre-rating-scheme-delegated-act.md)).

US instruments in 2025 and 2026 mostly govern curtailment and cost allocation. Texas SB 6 and
FERC's large-load show-cause orders contain no energy, water or emissions term
([Texas](research/policy/021-texas-2025-sb6-large-load-curtailment.md),
[FERC](research/policy/022-ferc-2026-large-load-show-cause-orders.md)). Virginia requires water
suppliers to report volumes delivered to data centres from 1 January 2027 (HB 496, SB 553)
([state legislative tracking 2026](research/policy/024-us-states-2026-data-centre-legislation.md)).
California signed AB 2619 and AB 2469 on 21 September 2026
([NCSL and California](research/policy/027-ncsl-california-2026-state-data-centre-water-laws.md)).
Texas surveys data centres' water use annually and 233 of 334 identified facilities never
returned a survey ([Texas 2026](research/water/041-twdb-2026-texas-data-centre-water-survey-compliance.md)).

Oregon is the exception, and a narrow one. A large load is not energised until a plan of service
exists that does not impede the utility's statutory emissions targets, and lower-queued loads may
pass higher-queued ones lacking such a plan
([Oregon PUC 2026](research/policy/026-oregon-puc-2026-power-act-large-load.md)). The condition
binds the utility's clean-energy compliance. The Commission declined to set efficiency, storage
or flexibility standards for the data centre, and declined to collect water-use data.

## Gaps in the evidence

- No operator discloses AI-specific energy or emissions. Every aggregate is inferred.
- No source publishes GW energised per year nationally. ERCOT's operating stock for one grid is
  the nearest; other sources report requests, forecasts or leases.
- No measurement of an AI rebound effect exists. The only quantitative work is modelled.
- No independent assessment of "water positive" pledge delivery at watershed level exists.
  Corporate self-report only.
- No independent verification of any per-query water figure exists, Google's 0.26 mL and
  OpenAI's figures included.
- No measured water consumption at a liquid- or immersion-cooled site.
- No study quantifies whether clean generation or interconnection capacity allocated to AI
  displaces electrification. The opportunity-cost argument is unevidenced in both directions.
- No study with a credible identification strategy measures data-centre effects on property
  values in either direction.
- No measured emissions exist for any data-centre turbine plant; held figures are permit ceilings.
  The one satellite measurement, for Southaven, is a preprint.
- No 2026 regulatory or advertising-standards ruling against a named technology company over AI
  or data-centre environmental claims was found.

## Method

Searches run against OpenAlex, arXiv, Serper, and direct retrieval of agency and corporate
documents. Templates in [`/skills/`](skills/); retrieval notes for blocked sources in
[`skills/primary-sources.md`](skills/primary-sources.md).

Every excerpt states the system boundary its numbers were computed on, distinguishes measurement
from estimate from projection, and records funding and affiliation. Searches returning nothing
are logged in [`research/_log.md`](research/_log.md).

```
/research/<topic>/
  README.md                  # folder summary: established figures, caveats, gaps
  _index.md                  # scannable table of every excerpt
  NNN-author-year-topic.md   # one source, one file
```

Each topic folder opens on its own summary. Start there:
[ghg](research/ghg/), [water](research/water/), [datacenters](research/datacenters/),
[washing](research/washing/), [policy](research/policy/), [frugal](research/frugal/),
[community](research/community/), [narrative](research/narrative/).

## Stance

Claims are checked against the documents underlying them, including claims whose conclusions
support the corpus's critical framing. Every excerpt here was read against its source in
December 2026, with two exceptions. Three could not be fully re-retrieved and carry their
earlier verification (narrative/023 and policy/002; policy/015 for its Annex XI wording). Seven were read from copies the
user supplied and are checked only against a new copy (community/028-029, policy/030-031,
water/042, 043 and 046). What the checks found:

- The "10 to 25 mL per ChatGPT query" figure appears in no version of Li et al. Its scope-1
  figure is 2.200 mL, making the comparison against Google's 0.26 mL a factor of 8.5.
- One source cited for AI's water burden states that data-centre water "is miniscule in
  comparison to other areas where water is used"
  ([Markelius et al. 2024](research/narrative/002-markelius-2024-ai-hype-planetary-costs.md)).
- A survey cited for "AI emits far less than humans" charges the human a pro-rata share of their
  entire annual national footprint across all 8,760 hours of the year
  ([Tomlinson et al. 2024](research/ghg/013-tomlinson-2024-ai-vs-human-emissions-comparison.md)).
- "Data-centre cancellations quadrupled in 2025" traces to an unpublished equity-research note
  with no stated methodology
  ([Data Center Watch 2026](research/community/021-data-center-watch-2026-opposition-tracking.md)).

Sources whose claims did not survive that check were removed. Where a company's position has
merit, the excerpt records it beside the critique.

## Licence

Original text, analysis and tables are licensed under [CC BY 4.0](LICENSE). Credit
"Baobab Tech, AI Environmental Impact Research" with a link to this repository. The papers,
reports and filings cited here stay under their own terms; [NOTICE.md](NOTICE.md) covers
third-party material, quotation, and how rights holders can reach us.

See [RESEARCH_PLAN.md](RESEARCH_PLAN.md) for open questions and [CLAUDE.md](CLAUDE.md) for the
rules excerpts are written under.
