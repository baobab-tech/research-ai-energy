# Water

27 excerpts, every one verified against its source. Excerpts 042, 043 and 046 were read from copies the user supplied.

[Full index](_index.md)

## Boundaries decide the arguments

Almost every apparent conflict in this literature is a boundary mismatch:

- **Withdrawal** is water taken from a source and may return to the basin. **Consumption** is
  water removed from it. For electricity generation the two differ by about an order of magnitude.
- **Scope 1** is water evaporated in the facility's own cooling. **Scope 2** is water consumed
  generating its electricity, and it is the larger term.
- **WUE** has no single numerator. Google's counts consumption. Microsoft, AWS and Meta count
  withdrawal, and AWS converts an industry consumption WUE of 0.56 L/kWh to a withdrawal value of
  0.84, a 50% increase for the same system
  ([IEA 2026](039-iea-2026-powering-ai-wue-measures-water-stress.md)). The EU database reports
  water input ([Commission 2026](../policy/028-ec-2026-com-500-data-centre-energy-efficiency-report.md)).

## Per-request figures, like for like

| Source | Value | Scope |
|---|---|---|
| [Google 2025](017-google-2025-gemini-water-measurements.md) | 0.26 mL | 1 |
| [Li et al. 2023](001-li-2023-making-ai-less-thirsty.md) | 2.200 mL | 1 |
| Li et al. 2023 | 14.704 mL | 2 |
| Li et al. 2023 | 16.904 mL | 1+2, US average; 7.107 (Ireland) to 47.506 (Washington) |
| [Sharma et al. 2026](027-sharma-2026-water-cost-of-intelligence-boundary.md) | 0.725 mL | 1+2, Google's prompt |
| [OpenAI 2026](../ghg/033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md) | 0.002 mL median, 0.97 mL mean | 1, ChatGPT and Codex, all sites |
| OpenAI 2026 | 0.91 mL median, 11 mL mean | 2, US sites; 0.55 and 5.7 mL with hydropower at zero |

**The like-for-like comparison is 0.26 mL against 2.200 mL, a factor of about 8.5.** The 40x to
100x gap quoted elsewhere sets a scope-1 figure against a scope 1+2 total.

The figure "10 to 25 mL per query" appears in no version of Li et al. It was back-computed from
April 2023 preprint wording that the authors replaced with "10 to 50 medium-length responses".

OpenAI's 0.002 mL median and Google's 0.26 mL are built differently. Google applies a
fleet-average WUE to median energy. OpenAI takes the median of a per-query distribution across
sites with and without evaporative cooling, and states that its median query may have run at a
non-evaporative site reporting only domestic withdrawals. OpenAI's mean of 0.97 mL shows the
evaporative sites.

Google's 0.26 mL is not metered per prompt. It is measured IT energy multiplied by a fleet-average
WUE of 1.15 L/kWh under ISO/IEC 30134-9 Category 2, which counts on-site freshwater only and
excludes generation water, embodied water and all training water.

## Training

GPT-3 training consumed **5.439 million litres**: 0.708 million on-site and 4.731 million
generating the electricity, which is 87% of the total
([001](001-li-2023-making-ai-less-thirsty.md)). The quoted "700,000 litres" is the scope-1 term.

## Projections

Global AI is projected to **withdraw** 4.2 to 6.6 billion m³ in 2027 and to **consume** 0.38 to
0.60 billion m³ ([018](018-li-2025-cacm-ai-water-projections.md)). About 97% of the withdrawal
is off-site power-plant cooling. The derivation applies US-average intensity factors to a global
electricity projection at an assumed PUE of 1.1, with no geographic distribution.

## The indirect multiplier is unsettled

Scope 2 water against scope 1:

| Source | Ratio | Basis |
|---|---|---|
| [LBNL 2024](029-shehabi-2024-lbnl-direct-vs-indirect-water.md) | 12:1 | 66 GL direct, ~800 GL indirect |
| [Guidi & Dominici 2026](032-guidi-dominici-2026-scope1-scope2-water-geography.md) | 3:1 | 472 facilities; 1.7:1 without hydro allocation |
| [Siddik et al. 2021](044-siddik-2021-environmental-footprint-us-data-centers.md) | About 3:1 | US 2018; direct assumed at 1.8 m³/MWh; indirect 3.83 × 10⁸ m³ against 1.30 × 10⁸ m³ |
| [UT Austin BEG 2025](045-beg-2025-texas-data-centre-water-white-paper.md) | About 1.5:1 | Texas scenarios; indirect 60% to 61% of total |
| [CRS / IEA 2026](034-crs-2026-data-centers-water-faq.md) | 1.5:1 | 40:60 direct to indirect |
| [IEA 2026](039-iea-2026-powering-ai-wue-measures-water-stress.md) | About 2.7:1 | About two-thirds electricity and primary energy, one-quarter direct cooling, remainder chip manufacturing; no method stated |
| [OpenAI 2026](../ghg/033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md) | 5:1 to 9:1 | Per ChatGPT and Codex query, US sites; company authors; hydropower allocation drives much of the upper end |

The spread turns on whether reservoir evaporation is allocated to hydropower. Three independent
sources converge on 1.78 to 1.80 L/kWh for thermoelectric generation excluding hydro. The choice
can reverse regional rankings 94-fold. Of 31 published estimation studies rated by Masanet, 85%
of those with indirect estimates do not state their hydropower accounting
([037](037-masanet-2026-estimating-data-center-water-use-best-practices.md)).

Independent academic and agency estimates, none with company authors and with funding from DOE, NSF,
NIH or a university grant where one is stated, all put the electricity share at 60% or more by volume. Hydropower allocation moves the multiple but not the
direction: with hydro at zero Guidi still gives 1.7:1 and the Michigan model 41% to 96.6%. Weighted
by local scarcity the picture shifts, because on-site water sits in more stressed subbasins:
direct use is over 40% of the scarcity-weighted national footprint in 2018 even though it is a
quarter of the volume ([044](044-siddik-2021-environmental-footprint-us-data-centers.md)).
Google reports only direct water; ITIF, which argues indirect water is overstated, is funded by
Alphabet, Amazon, Meta, Microsoft and others ([035](035-gaster-itif-2026-cooling-technology-water-energy-tradeoff.md)).

## Why totals diverge

Combining the highest and lowest published inputs for one US 2030 scenario gives a 24-fold span in
total consumption: IT electricity 295 or 612 TWh, WUE 0.22 or 2.5 L/kWh, PUE 1.04 or 1.75, and
electricity-water factor 1.11 or 7.6 L/kWh
([037](037-masanet-2026-estimating-data-center-water-use-best-practices.md)). The span combines
extremes; it is not the difference between two actual studies. Only 29% of the 31 studies avoid
imprecise terms such as "footprint" and "usage", and none counts water used to fill cooling loops.

## Scale depends on where it is measured

Direct data-centre water is about 2% of US consumptive use
([034](034-crs-2026-data-centers-water-faq.md)). Peak-day demand at one Meta campus reaches 134%
of its host utility's entire delivery capacity, with burden across ten US sites spanning 0.002 to
1.34 ([033](033-akinade-2026-water-consumption-impact-utility-burden.md)).

Of 9,347 mapped facilities worldwide, 25% sit in cells where water demand exceeded supply for at
least one month a year under 2001-2010 hydrology, rising to 33% at +3 °C. That counts exposure; it
estimates no consumption ([036](036-rosa-2026-global-data-centres-water-gap-exposure.md)). The IEA
puts about 34% of AI-dedicated capacity in high or extremely high baseline stress, and its
executive summary says nearly 40% ([039](039-iea-2026-powering-ai-wue-measures-water-stress.md)).

Load balancing redistributes the burden without removing it. Water-minimising placement still
leaves the worst-hit site at 1.62x the fleet average, and it is the worst strategy for carbon at
2.18x ([019](019-li-2023-environmental-equity-regional-water.md)).

Ceres reports 3.4 trillion gallons **withdrawn** across seven states in 2024, about 78% of it
hydropower pass-through ([028](028-ceres-2026-water-behind-the-watts.md)).

## Disclosure

Microsoft reports 13,266 ML withdrawn and 8,170 ML consumed in FY25 against 14.2 million m³
replenished, reaching "water positive" as a global aggregate. Its own site table shows
replenishment delivered at 7 of 28 locations, concentrated where withdrawal is small
([030](030-microsoft-2026-fy25-site-level-water.md)). Google's consumption rose 34% to 10,869
million gallons, with replenishment covering 78% of **freshwater** consumption and 71% of total
([031](031-google-2026-fy2025-water-disclosure.md)).

Electricity-related water is 75% of operational water consumption across 472 US hyperscale
facilities, and it lands in different basins from the facilities themselves
([032](032-guidi-dominici-2026-scope1-scope2-water-geography.md)).

A peer-reviewed commentary reports the same gap from the facility side: WUE is tracked by fewer than
one-third of operators, utilities redact records, and cited local shares include 21% of Council Bluffs
water use and 29% of The Dalles demand, none independently derived
([046](046-privette-2026-data-centers-water-footprint-transparency.md)).

State and basin regulators see little of it. Texas's water board surveyed 329 data centres for
2025 and about 30% responded; 233 of 334 facilities identified for 2020 to 2025 never returned a
survey, and the 97 responders reported 1.4 billion gallons
([041](041-twdb-2026-texas-data-centre-water-survey-compliance.md)). The Delaware River Basin
Commission counts about 65 operating data centres and has no application from any, because all
buy public supply ([040](040-drbc-2026-delaware-basin-data-centre-tracking.md)). New statutes:
California AB 2619 and AB 2469
([policy 027](../policy/027-ncsl-california-2026-state-data-centre-water-laws.md)). The EU
reporting scheme and the access dispute around it are in
[policy 028](../policy/028-ec-2026-com-500-data-centre-energy-efficiency-report.md) and
[policy 029](../policy/029-lighthouse-2026-eu-data-centre-reporting-foi-gaps.md). The Commission's
dashboard for the 2025 period shows 773 facilities in 11 countries reporting 8,752,919 m³ of water
input and a weighted WUE of 0.51
([policy 030](../policy/030-ec-2026-eed-dashboard-2025-reporting-period.md)).

## Cooling

At power plants, dry cooling cuts water by more than 90% for a 1 to 1.5% output penalty; hybrid
cuts evaporation 75%; zero-liquid-discharge reverse osmosis costs under 0.1% of output
([035](035-gaster-itif-2026-cooling-technology-water-energy-tradeoff.md)). For data-centre
cooling the same source gives near-zero water for closed-loop direct-to-chip with dry coolers as
an announcement, not a measurement.

In a Michigan grid model, replacing a water-cooled with an air-cooled chiller cut a 200 MW
facility's total water 44% and direct water 97%, raised generator water 32%, and moved 96.6% of the
remaining footprint off-site; the model assigns hydropower zero
([038](038-alston-2026-cooling-choices-shift-water-across-grid.md)). The IEA likewise states that
liquid cooling with a dry cooler limits on-site water, and that a closed server loop feeding an
evaporative tower still consumes it (modelled, not measured). LBNL projects national site WUE
rising to 0.45 to 0.48 L/kWh.

US midsize data centres improved PUE from 1.46-1.83 to 1.43-1.76 while WUE **rose** from
0.52-0.86 to 0.56-0.96 L/kWh, by adopting water-cooled chillers
([022](022-lei-2025-us-midsize-data-centers-wue.md)). Neither figure is measured; both weight
published per-cooling-system values by modelled county server counts.

## Siting conflict

Google's Cerrillos facility was permitted for 169 L/s in a drought-stricken Santiago district. A
non-binding referendum returned 38% approve and 49% reject, and a 2019 environmental tribunal
found scientific uncertainty on aquifer availability
([002](002-lehuede-2024-elemental-ethics.md)).

## Gaps

- No independent verification of Google's 0.26 mL beyond reconstruction from Google's own inputs,
  or of OpenAI's per-query water figures, whose external reviewer saw the method only.
- No independent assessment of water-positive pledge delivery. Corporate self-report only.
- Meta has published no FY2025 water data; its latest covers calendar 2024.
- No measurement of water consumption at liquid-cooled or immersion-cooled sites. The IEA and
  Gaster state that liquid cooling with dry coolers limits on-site water; both are modelled or
  announced. A 103-source review states that the direct-liquid-cooling figures derive largely
  from simulation and vendor data ([042](042-alobid-2026-ai-water-energy-footprint-review.md)),
  and Masanet notes closed loops still need fill water and humidification.
- No facility-level water consumption for most data centres. Texas's survey reached about 30% of
  facilities, the Delaware basin regulator sees none, and the EU database is not public at
  facility level.
- Meta's calendar-2025 water data is not held. Central Asia has no mandatory water reporting for
  data centres, and UNECE's own analysis is unpublished
  ([043](043-unece-2026-sustainable-data-centres-central-asia.md)).
