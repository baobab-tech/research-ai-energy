# Research Plan: AI Environmental Impact

## Research Stance

**Critical lens**: Scrutinize corporate claims, identify greenwashing/bluewashing, demand verifiable numbers with sources.

**Key questions**:
- What are the actual numbers vs. what companies report?
- Who funds the studies? What are the conflicts of interest?
- What's being hidden or obscured?
- How do estimates vary and why?

**Time Period:** 2024-2026 (prioritize 2025-2026)

**Priority Sources** (revised 2026-09-19; full hierarchy in CLAUDE.md):
1. Measurement from instrumented production systems
2. Agency and statutory data: IEA, LBNL, EIA, EPRI, grid operators, PUC and FERC filings
3. Peer-reviewed papers and preprints via OpenAlex and arXiv
4. Corporate disclosures, as primary evidence of what is claimed, never as neutral fact
5. Journalism only to reach a document otherwise unavailable

## Current Landscape (December 2026)

Evidence for each item is in the topic folder named. Claims that could not be sourced are marked.

- **Aggregate load**: data centres 485 TWh globally in 2025, ~950 TWh by 2030 (IEA 2026 update);
  the WEO 2026 gives just under 500 TWh (1.7%) and 1,000 TWh in 2030. US 192 TWh in 2024 (4.7%),
  649 TWh reference case for 2030 (LBNL 2026).
- **AI emissions**: 32.6-79.7 MtCO2 for 2025, operational only (de Vries-Gao). No operator
  discloses AI-specific emissions; every aggregate is inferred. Data-centre CO2 ~350 Mt by 2035
  (IEA 2026 update), electricity supply only.
- **Accounting gap**: market-based vs location-based Scope 2 diverges by 4.4x (Microsoft) to
  ~722x (Meta, 2025). Amazon publishes no location-based figure. Independent attribution of 403
  US hyperscale sites gives 314 gCO2/kWh against a 348 g US average, location-based; modelled
  marginal emissions of added load in PJM are about twice the regional average.
- **Water**: like for like, Google's 0.26 mL scope-1 prompt against Li et al.'s 2.200 mL scope-1
  request is a factor of 8.5. The 40-100x gap quoted elsewhere compares scope 1 against scope
  1+2. OpenAI's first-party ChatGPT figures are 0.002 mL median direct, 0.91 mL median indirect.
  GPT-3 training is 5.44 million litres total, of which 0.71 million is the on-site term usually
  quoted alone. The 4.2-6.6 bn m3 projection is withdrawal; consumption is 0.38-0.60 bn m3.
  Nationally 1,451 US data centres consume 0.12% of US freshwater (0.49% counting hydropower);
  at one site, 134% of the host utility's peak-day delivery capacity. No measurement exists of
  water use at liquid- or immersion-cooled sites; the IEA's statement that liquid cooling with
  dry coolers limits on-site water is modelled.
- **Grid economics**: PJM's market monitor attributes $6.50bn of one capacity auction to
  data-centre load, 76% of it forecast load. The 2028/29 auction cleared at the cap, 6,831 MW
  short. Counter-evidence exists (IV study finding rates fell); the disagreement is about supply
  constraints.
- **Interconnection**: ERCOT holds ~474 GW of large-load requests, roughly 5x its 91,134 MW
  system peak; 9,456 MW is approved to energise and 5,115 MW observed operating (October 2026).
  No source publishes GW energised per year nationally.
- **Regulation**: the EU AI Act energy duty is applicable and has no measurement standard behind
  it; the GPAI form records inference as a FLOPs count. The EU rating scheme makes facility PUE and
  WUE classes public from 15 August 2027. US instruments govern curtailment and cost allocation.
  State water reporting has passed in Virginia and California; the federal and ERCOT instruments
  contain no water term.
- **Avoided-emissions claims**: Google's 41 Mt figure is 68% Google Earth, computed without an
  attribution fraction or additionality test. The IEA's 1.4 Gt case assumes adoption barriers
  are overcome and excludes rebound, and the IEA states there is "no momentum" toward it. The two
  global models that net benefits against costs disagree in sign.
- **Community opposition**: the widely-cited "cancellations quadrupled in 2025" traces to an
  unpublished equity-research note with no stated methodology or definition, and is marked
  unsupported. The main opposition tracker has no denominator and is run by a vendor to AI
  companies.

## Research Areas

### 1. Greenhouse Gas Emissions (`/research/ghg/`)

#### 1.1 Training Emissions
- GHG cost of training large models (GPT-4, Claude, Llama, Gemini)
- CO2, methane, and other GHG breakdown
- Comparison of published estimates (who says what, and why do they differ?)

#### 1.2 Inference Emissions
- Per-query GHG estimates (with confidence intervals)
- Scaling: what happens at billions of queries/day?
- Hidden costs: model routing, failed requests, redundancy

#### 1.3 Lifecycle & Embodied Emissions
- Hardware manufacturing (GPUs, servers, networking)
- E-waste and disposal
- Rare earth mining impacts

#### 1.4 Actual Numbers
- Collect and compare ALL published estimates
- Track methodology differences
- Flag unrealistic or unsubstantiated claims

### 2. Water Consumption (`/research/water/`)

#### 2.1 Direct Water Use
- Cooling systems: evaporative vs closed-loop vs air-cooled
- Per-query water estimates (the "bottle of water per query" claims)
- Regional variations and water stress zones

#### 2.2 Water Reuse & Recycling
- Actual reuse rates vs claims
- Wastewater treatment and discharge
- Impact on local water systems

#### 2.3 "Water Positive" Claims
- What does "water positive" actually mean?
- Offset schemes vs actual reduction
- Bluewashing tactics and scrutiny

#### 2.4 Actual Numbers
- Liters per query estimates (range and methodology)
- Annual consumption by provider (where disclosed)
- Comparison to other industries

### 3. Data Centers (`/research/datacenters/`)

#### 3.1 Infrastructure Growth
- New construction pipeline
- Geographic distribution (why there?)
- Grid capacity and strain

#### 3.2 Power Sources
- "100% renewable" claims vs grid reality
- PPAs vs actual electrons consumed
- Nuclear deals (Amazon, Google, Microsoft)

#### 3.3 Efficiency Metrics
- PUE trends (and why PUE is misleading)
- WUE (Water Usage Effectiveness)
- Carbon intensity by region

### 4. Greenwashing & Bluewashing (`/research/washing/`)

#### 4.1 Corporate Sustainability Claims
- "Carbon neutral" - what it actually means
- "100% renewable energy" - the PPA shell game
- "Water positive by 2030" - offset schemes

#### 4.2 Reporting Gaps
- What's disclosed vs what's hidden
- Scope 1, 2, 3 emissions games
- Cherry-picked metrics

#### 4.3 Third-Party Verification
- Who audits these claims?
- Conflicts of interest
- Standards and their weaknesses

### 5. Policy & Regulation (`/research/policy/`)

#### 5.1 Current Regulation
- EU AI Act environmental provisions
- US state-level actions (California, Virginia)
- Disclosure requirements

#### 5.2 Proposed Policies
- Mandatory reporting proposals
- Carbon pricing for AI
- Water usage restrictions

#### 5.3 Industry Self-Regulation
- Voluntary commitments (and their track record)
- Industry consortiums
- Standards bodies

### 6. Community & Grid Impact (`/research/community/`)

#### 6.1 Local Opposition
- Project cancellations: needs a source with a stated methodology and a denominator
- Environmental justice: siting against income, race, existing pollution burden
- Community organizing tactics and outcomes (moratoria, rezoning denials, referenda)

#### 6.2 Electricity Prices & Grid
- Impact on residential electricity rates
- Grid reliability concerns
- Who pays for infrastructure upgrades?

### 7. Frugal AI (`/research/frugal/`)

#### 7.1 Efficient Architectures
- Small language models (SLMs)
- Model distillation and compression
- Sparse models and mixture of experts

#### 7.2 Inference Optimization
- Quantization
- Pruning
- Edge deployment

#### 7.3 When NOT to Use AI
- Task-appropriate model selection
- Traditional methods vs AI overkill
- The carbon cost of AI hype

#### 7.4 Research & Initiatives
- Green AI movement
- Carbon-aware computing
- Efficiency benchmarks (beyond just accuracy)

### 8. The "AI for Climate" Narrative (`/research/narrative/`)

#### 8.1 Efficiency Claims - Scrutinized
- "AI will save X tonnes of CO2" - source and methodology?
- Who funds these studies?
- Rebound effects and Jevons paradox

#### 8.2 Net Impact Debate
- Problem vs solution framing
- Actual lifecycle assessments
- Opportunity cost: what else could that energy power?

## Folder Structure

```
/research/
  /ghg/
  /water/
  /datacenters/
  /washing/
  /policy/
  /community/
  /frugal/
  /narrative/
```

## Key Search Terms

### GHG Emissions
- "AI carbon footprint", "LLM greenhouse gas emissions", "AI CO2 emissions"
- "training emissions GPT", "inference carbon cost"
- "AI environmental impact", "machine learning emissions"

### Water
- "AI water consumption", "data center water usage", "ChatGPT water footprint"
- "water positive data center", "AI water stress", "cooling water AI"
- "water reuse data center", "evaporative cooling AI"

### Greenwashing
- "AI greenwashing", "data center renewable energy claims"
- "carbon neutral AI", "tech sustainability claims"
- "PPA renewable energy criticism"

### Frugal AI
- "frugal AI", "green AI", "efficient machine learning"
- "small language models", "model compression energy"
- "sustainable AI", "carbon-aware computing"

### Policy
- "AI regulation environment", "data center regulation"
- "AI disclosure requirements", "tech emissions reporting"

## Running a pass

METHOD.md holds the procedure: audit, ask, search, verify, prune, rebuild, check, commit. One
agent per topic folder with exclusive ownership, or one agent per source where a source spans
folders. Agents do not edit indexes or summaries; those are rebuilt from the final file state.

## Open Questions

Answered questions have moved to the topic indexes. These remain.

### Unevidenced in either direction
- GW energised per year, nationally. ERCOT's operating stock covers one grid; every other source
  reports requests, forecasts, or leases.
- AI rebound effects. No measurement; the only quantitative work is modelled.
- Opportunity cost: whether clean generation or interconnection allocated to AI displaces
  electrification of heat, transport, industry.
- Data-centre effects on property values. No study has a credible identification strategy.
- Delivery against "water positive" pledges, assessed independently at watershed level.
- Measured emissions from data-centre turbine plants. Held figures are permit ceilings, apart
  from one satellite preprint for Southaven.

### Blocked on disclosure
- AI-specific energy and emissions. No operator publishes them.
- Foundry-level emission factors per wafer. The only figure held is imec's model.
- Full lifecycle of a GPU accelerator. NVIDIA publishes cradle-to-gate baseboard footprints only.
- Facility-level EU data under Article 12. The rating scheme makes PUE and WUE classes public from
  15 August 2027; everything else stays confidential.
- Audited 2026 accelerator energy. MLPerf Inference v6.0 and v6.1 publish no power results.
- Operating life of AI accelerators. 10-K filings give server lives of 5 to 6 years only.
- Water consumption at a liquid- or immersion-cooled site.

### Retrievable but not yet retrieved
- FERC rulings on the PJM and MISO filings of 16 November 2026; filings by SPP, CAISO, ISO-NE
  and NYISO.
- E3 May 2026 rate-decomposition report; EDGI July 2026 air-pollution analysis.
- New Jersey's 2026 data-centre energy and water reporting law (P.L. 2026, c.75); Virginia
  HB 1393 enacted text; California, Florida and Oklahoma enacted texts.
- New York Executive Order 62 (July 2026 moratorium); the Sierra Club's November 2026
  permit-based report; DELTa's Q3 2026 large-load tariff update.
- TSMC emission intensity per wafer layer.
- ISO/IEC TR 20226:2025, CEN/CLC/TR 18145:2025 and AFNOR Spec 2314.

### Methodological
- Whether reservoir evaporation should be allocated to hydropower. This single convention moves
  the indirect:direct water multiplier from about 1.5:1 to 12:1 across held sources and can
  reverse regional rankings, a ~94x swing for Oregon in one study.
- Marginal versus average emissions for added data-centre load. Two marginal factors are held,
  both model outputs; no measured factor exists.
- Agentic and multi-turn workloads. Lab measurements of single agents exist; no production
  measurement, and no measurement of concurrent agents sharing a server.
