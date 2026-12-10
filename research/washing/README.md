# Greenwashing and Bluewashing

17 excerpts on how technology companies account for and present their climate and water claims:
market-based against location-based Scope 2, certificates and offsets, target boundaries, pledges,
lobbying on the standard, and regulatory scrutiny.

[Full index](_index.md)

## Scope 2, as filed

Every large operator can report two Scope 2 figures under the GHG Protocol. Headline claims rest
on the market-based figure, which applies energy attribute certificates matched annually. The
location-based figure applies grid-average emission factors to the electricity consumed.

| Company, year | Market-based | Location-based | Ratio | Status | Source |
|---|---:|---:|---:|---|---|
| Meta, 2025 | 10,861 t | 7,844,361 t | ~722x | company-reported; ratio is excerpt arithmetic | [020](020-meta-2026-scope2-restatement-and-reduction-claim.md) |
| Google, 2025 | 2,815,000 t | 15,148,700 t | 5.4x | company-reported, limited assurance | [018](018-google-2026-market-vs-location-based-gap.md) |
| Microsoft, FY2025 | 2,707,428 t | 12,030,556 t | 4.4x | company-reported, limited assurance | [017](017-microsoft-2026-unbundled-rec-withdrawal.md) |
| Amazon, 2025 | 3,740,000 t | not published | n/a | company-reported | [022](022-amazon-2026-market-based-only-no-location-disclosure.md) |

## Established figures

| Figure | Boundary | Status | Source |
|---|---|---|---|
| Microsoft market-based Scope 2 rose 10.4x, 259,090 → 2,707,428 tCO2e, FY2024 → FY2025 | after ending spot unbundled EAC purchases, Feb 2025 | company-reported | [017](017-microsoft-2026-unbundled-rec-withdrawal.md) |
| Google "over 58 Mt avoided" in 2025, of which ~12 Mt is operational clean energy | ~12 Mt = market-based vs location-based Scope 2; remainder is six efficiency and supply-chain counterfactuals (hardware 24.3 Mt, software 14.1 Mt) | company estimate | [018](018-google-2026-market-vs-location-based-gap.md) |
| Google clean energy avoided ~57 Mt, 2012-2025 | same market-vs-location construct | company estimate, stated as not independently verified | [018](018-google-2026-market-vs-location-based-gap.md) |
| Meta "operational emissions reduced" 7.8 Mt in 2025 | location-based minus market-based Scope 2 | company estimate | [020](020-meta-2026-scope2-restatement-and-reduction-claim.md) |
| Meta 2024 market-based Scope 2: 1,358 t in the 2025 Data Index, 7,876 t in the 2026 report | restated for excluded and misclassified sources | company-reported | [020](020-meta-2026-scope2-restatement-and-reduction-claim.md) |
| Google excludes 4.37 MtCO2e (23% of its GHGP inventory) from its net-zero tracking metric | Cat 1 food and day-to-day purchases 2.97 Mt; Other Bets capital goods 1.28 Mt; Google states 25% of 2019 Scope 3, within SBTi's 33% | company-reported | [019](019-google-2026-ambition-boundary-exclusions.md) |
| Meta 2023 data-centre emissions: 733 t reported, 770,000 t net consequential | hourly marginal emissions; 8.12 Mt induced, ~7.35 Mt avoided | model estimate by WattTime, whose studies Meta and Apple have funded | [021](021-watttime-2025-meta-carbon-matching.md) |
| Share of 206 companies behind their market-based Scope 2 targets: 28% as reported, up to 50% under stricter REC rules | country, facility-age and PPA restrictions | peer-reviewed recomputation | [025](025-bjorn-2025-stricter-scope2-rules.md) |
| Same US clean-electricity procurement cuts 10.7 Mt CO2/yr under national annual matching, 76.4 Mt/yr under hourly matching in 16 zones | US power sector, 2035, procurement = 10% of C&I load | model output, preprint, Amazon-funded | [030](030-livengood-2026-spatiotemporal-matching-consequential.md) |
| GHG Protocol consultation: 22% of 909 raters supported mandatory hourly matching, 70% no or low support; companies 12%, NGOs 49%, academia 48% | self-selected respondents, 43.5% companies; 1-5 rating | standard-setter count | [029](029-ghgp-2026-scope2-dual-method-direction.md) |
| 87% of offsets retired by the 20 largest corporate buyers (2020-2023) are high-risk | SEI/GHGMI quality framework; no tech company in the sample | peer-reviewed | [027](027-trencher-2024-offset-quality-base-rate.md) |
| Water replenishment: Google 78% of freshwater consumption, Amazon 75% toward data-centre water positive (2025) | global project portfolios; no published basin-level balance | company-reported | [023](023-water-positive-pledge-accounting-2026.md) |
| Llama 3.3 training: 11,390 tCO2e location-based, 0 tCO2e market-based | Meta model card as cited by Watershed | company-reported, cited | [031](031-watershed-2026-ai-emissions-framework-dual-reporting.md) |

## How to read these numbers

**The market-to-location ratio is an accounting effect.** Annual volumetric matching lets a
company apply certificates from any hour and, under current rules, any region in a broad market.
A ratio of 722x says the market-based figure carries no information about the grid electricity
consumed. It does not establish intent.

**"Avoided" and "reduced" figures are partly the same gap relabelled.** Google's ~12 Mt and
Meta's 7.8 Mt are location-based minus market-based Scope 2. The rest of Google's 58 Mt rests on
counterfactual baselines Google defines ([018](018-google-2026-market-vs-location-based-gap.md)).

**Consequential estimates cut both ways.** WattTime finds Meta's reported 2023 data-centre figure
about 1,050x too low and also credits Meta's procurement with ~7.35 Mt of real avoided emissions
([021](021-watttime-2025-meta-carbon-matching.md)). The EPRI model finds stricter matching
raises abatement about seven-fold but nearly doubles certificate prices, and it does not model
buyers leaving the market ([030](030-livengood-2026-spatiotemporal-matching-consequential.md)).

**Funding runs on both sides of the matching dispute.** InfluenceMap records Google-funded
research supporting hourly matching and Meta-, Microsoft- and Apple-funded research opposing it
([024](024-influencemap-2026-ghgp-scope2-lobbying.md)). The EPRI study favouring stricter rules
was funded by Amazon, which opposed them.

**Pledge metrics are revised after publication.** Meta restated 2023-2024 Scope 2 and 2024 water
restoration ([020](020-meta-2026-scope2-restatement-and-reduction-claim.md),
[023](023-water-positive-pledge-accounting-2026.md)). Amazon gives three unreconciled forward
replenishment figures ([023](023-water-positive-pledge-accounting-2026.md)).

## Targets and metrics in 2026

- Microsoft stopped reporting its carbon-neutral and percentage-of-renewable-electricity metrics;
  it keeps the carbon-negative 2030 pledge and a direct-renewable metric that reached 100% in
  FY2025 ([026](026-restated-climate-targets-2026.md)).
- Google keeps net-zero 2030 and 24/7 carbon-free energy by 2030, now described as
  "intentionally aspirational" moonshots ([026](026-restated-climate-targets-2026.md)).
- Meta's climate page no longer states a year for net zero, and its 2026 report puts the 2030
  timeframe under re-evaluation ([028](028-meta-2026-net-zero-2030-wording-withdrawn.md)).

## The standard and its scrutiny

- Google filed in support of hourly matching and deliverability. Amazon and Apple signed an April
  2026 statement asking that both stay optional; the Emissions First Partnership, including Amazon
  and Meta, opposed them ([024](024-influencemap-2026-ghgp-scope2-lobbying.md)).
- In the consultation, 12% of company respondents and 49% of NGO respondents supported mandatory
  hourly matching ([029](029-ghgp-2026-scope2-dual-method-direction.md)).
- The GHG Protocol is developing two market-based methods; the annual-matching method stays
  permitted until an undecided date, with the final standard slated for Q4 2028
  ([029](029-ghgp-2026-scope2-dual-method-direction.md)).
- Sixteen US state attorneys general asked Amazon, Microsoft, Meta and Google in September 2025 to
  justify REC-based "100% renewable" claims ([032](032-state-ags-2025-unbundled-rec-letter.md)).
- Morningstar Sustainalytics rates none of the seven largest US tech companies aligned with
  1.5°C and names Amazon as the one not consistently disclosing both Scope 2 methods
  ([033](033-morningstar-2026-mag7-scope2-disclosure.md)).

Emissions inventories from the same corporate reports are in [`../ghg/`](../ghg/), including
[Meta 2026](../ghg/035-meta-2026-sustainability-report-fy25-emissions.md). Site-level water
disclosure is in [`../water/`](../water/).

## Gaps

- No 2026 regulatory or advertising-standards ruling against a named technology company over AI
  or data-centre environmental claims. The 2025 attorneys-general letter is a request for
  information; no response or outcome is held.
- No independent quality assessment of the carbon credits or removals hyperscalers retired.
  BeZero has published 14 ex ante ratings of Microsoft-portfolio projects, commissioned by
  Microsoft; the ratings are behind a platform login and are not held.
- No held source gives the text of the April 2026 signatory statement; only a signatory's summary.
- No source establishes when, or whether, the GHG Protocol will require hourly matching for
  market-based claims.
- No basin-level comparison of where hyperscalers withdraw water and where they replenish it.
