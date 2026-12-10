# IEA's World Energy Outlook 2026 puts data-centre electricity just under 500 TWh, doubling to 1,000 TWh by 2030, with 120 GW of capacity today and 17 GW of AI campuses inferred from satellite imagery

**Topic:** Data-centre infrastructure — global demand baseline, installed and inferred capacity, on-site gas, generation mix
**Source:** International Energy Agency, *World Energy Outlook 2026*, Chapter 1 section 1.10, Box 3.5 and Box 4.6
**Type:** agency report
**URL:** https://www.iea.org/reports/world-energy-outlook-2026
**Source note:** full PDF https://www.iea.org/files/3ee5ae12-00e3-4975-956b-775d078a9aef/WorldEnergyOutlook2026.pdf (CC BY 4.0), extracted with pdftotext; the HTML report page returns a Cloudflare check to automated requests
**Published:** 2026-11-19

## Finding

The IEA's 2026 outlook raises its global data-centre baseline from the 415 TWh for 2024 in *Energy and AI* to "just under 500 TWh" today, 1.7% of global electricity, after consumption grew 17% in 2025 (Chapter 1; Box 4.6 gives "around 15%"). Consumption doubles to 1,000 TWh by 2030 in the Stated Policies Scenario, with AI-optimised capacity driving about three-quarters of the growth. Data centres of all types have an aggregate capacity of 120 GW today; another 120 GW is built by 2030 in the STEPS. The IEA now tracks 93 purpose-built AI campuses from Earth-observation imagery: their inferred potential capacity grew tenfold in 24 months to 17 GW as of September 2026 and reaches about 50 GW when complete.

On supply, about 180 GW of gas-fired capacity was planned in the United States to supply data centres as of August 2026 (11 GW in Canada, 4 GW elsewhere), most of it not expected to operate until the 2030s because of the turbine backlog. Coal and gas generate about 60% of the electricity that physically serves data centres today, and the IEA puts data-centre emissions on track to rise 70% by 2030.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Global data-centre electricity, today | just under 500 TWh; 1.7% of global demand | "Data centres and AI"; IEA model driven by server shipments; base year 2025 |
| Growth in 2025 | 17% (Chapter 1); around 15% (Box 4.6) | The report gives both |
| Global data-centre electricity, 2030 | 1,000 TWh | Stated Policies Scenario; AI-optimised capacity drives ~three-quarters of growth |
| US data-centre electricity, today | about 200 TWh | Box 3.5, Current Policies Scenario |
| US addition to 2030 | about 350 TWh; data centres over 10% of US demand by 2030 | Current Policies Scenario |
| Data-centre investment, 2025 | USD 565 billion; a further USD 4 trillion anticipated by 2030 | IEA estimate |
| Accelerated-server stock | grown 18-fold since 2020 | From Omdia shipment data |
| Aggregate data-centre capacity, all types | 120 GW today; nearly 80% in China, the EU and the US | IEA estimate; capacity basis not defined in the text |
| Capacity added by 2030 | another 120 GW, over three-quarters for AI-optimised servers | STEPS projection |
| AI campuses tracked by Earth observation | 93; inferred potential capacity 17 GW (September 2026), about 50 GW on completion | "Potential capacity ... based on observed operational real estate"; not metered |
| Planned on-site gas for data centres | ~180 GW US, 11 GW Canada, 4 GW rest of world (August 2026) | IEA analysis of GEM and S&P Global data; announced, pre-construction and under construction |
| Share of data-centre supply from coal and gas | around 60% | Physical supply, not contracted |
| Renewables PPAs | cover nearly half of commercial data-centre demand | Contractual |
| Data-centre emissions | on track to rise 70% by 2030 | STEPS |
| Battery demand from data centres | around 25 GW by 2030 | IEA estimate |
| US sub-national moratoria | nearly five times as many in the first seven months of 2026 as in all of 2025 | IEA count |
| Thailand | 49 projects under construction and 117 awaiting approval paused, September 2026 | Reported by the IEA |

## Methodology

The IEA's data-centre demand model takes annual global server shipments as its central input (Omdia), builds an installed stock and applies energy-use and efficiency assumptions; scenario results come from the WEO's Current Policies and Stated Policies scenarios. The 93-campus capacity series is new: the IEA infers potential capacity from satellite and Earth-observation imagery of construction (ESA and Epoch AI data), which measures buildings, not power drawn. The on-site gas figure is the IEA's analysis of GEM and S&P Global project data.

## Limitations and conflicts

The IEA is an intergovernmental agency funded by its member governments; no commercial interest is apparent. Every demand figure is model output, not measurement. The report is internally inconsistent on 2025 growth (17% in Chapter 1, about 15% in Box 4.6) and does not state the year that "today" refers to. The 120 GW aggregate capacity does not say whether it is IT, facility or grid-connection capacity. The 17 GW inferred AI capacity is potential capacity from observed buildings, not energised load. The 180 GW of planned gas is a pipeline stock across development stages, and the IEA itself says most will not operate before the 2030s. The 70% emissions rise depends on the IEA's generation-mix assumptions for data-centre supply, which the text does not set out. Water figures in the same section (885 billion litres in 2025, 240 billion litres used directly) belong to the water folder and were not checked further here.

## Relation to existing corpus

Later edition of the IEA series held in `../ghg/023-iea-2025-energy-and-ai-datacentre-electricity.md` (415 TWh for 2024, 945 TWh in 2030). The US figure of about 200 TWh sits close to LBNL's bottom-up 192 TWh for 2024 in `016-lbnl-2026-us-dc-energy-2025-update.md`, and the two together put the US share of world consumption near 40%, which bears on `018-iea-2026-global-dc-electricity-us-share.md`. The 180 GW of planned US gas matches the order of GEM's 189 GW in `030-gem-2026-us-gas-data-center-189gw.md`, which is one of its inputs. The Earth-observation capacity series is the first agency attempt in the corpus to track AI-campus buildout physically; it measures construction, not energisation, so the energised-capacity gap stands.

---
Retrieved: 2026-12-10
Search: Serper "site:iea.org world energy outlook 2026 data centres electricity 2030" → WEO 2026 PDF from iea.org/files; Chapter 1 section 1.10, Box 3.5 and Box 4.6 read in the extracted text
