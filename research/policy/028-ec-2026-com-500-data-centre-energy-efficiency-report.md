# The Commission's September 2026 Report Puts Average EU Reported WUE at 0.58 m³/MWh on 458 Facilities and Finds About Half of Reporters Above Its PUE 1.5 and WUE 0.4 Baselines

**Topic:** Policy and regulation — the Commission's own assessment of the first EU data-centre reporting period; rating scheme and minimum standards
**Source:** European Commission, *Report on the energy efficiency of data centres in the EU*, COM(2026) 500 final
**Type:** agency report
**URL:** https://energy.ec.europa.eu/publications/report-energy-efficiency-data-centres-eu_en
**Source note:** the Commission page returns an empty bot-challenge response to automated retrieval; text read from the Council register copy, ST 13443/26: https://data.consilium.europa.eu/doc/document/ST-13443-2026-INIT/en/pdf
**Published:** 2026-09-21

## Finding

The Commission reports that 770 data centres submitted data in the first reporting period, about 36% of the estimated EU total, with six member states reporting none. From the validated data it computes an EU average PUE of 1.36 and an average WUE of 0.58 m³/MWh, the latter on 458 facilities that reported non-zero water. It states that roughly half of reporters exceed a recommended PUE baseline of 1.5 and/or a WUE baseline of 0.4, and that it has adopted, as part of a data centre energy efficiency package, a delegated regulation for a common rating scheme and launched a consultation on minimum performance standards. Preliminary data for the second reporting period cover at least 30% more data centres.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| EU data-centre electricity, 2024 | 68 TWh; 114 TWh expected by 2030 (3.2% of EU demand) | Commission estimate, sources in footnotes not read |
| Reporting facilities, first period | 770, about 36% of the estimated EU total | Six member states reported zero; five reported fewer than three |
| Data judged reliable | 70.1% | Consistency across reported metrics |
| Second period | Preliminary data from at least 30% more facilities | Analysis in a later report |
| Average PUE, 2024 | 1.36; national 1.15 to 1.66; 500-1,000 kW sites 1.64 | Weighted by facility energy |
| Average WUE, 2024 | 0.58 m³/MWh; national 0.07 to 1.28; rises with facility size | Weighted by energy; n=458; only facilities with non-zero water, so dry-cooled sites are excluded; numerator is total water input |
| Industry WUE target cited | 0.4 m³/MWh by 2040 (Climate Neutral Data Centre Pact) | Most reporters above it |
| Facilities above recommended baselines | Roughly half exceed PUE 1.5 and/or WUE 0.4 | Figures 6 and 7 of the report |
| Heat reuse | 67 facilities reported any; about 1.8% of heat generated | — |
| Renewable energy factor | 0.86 weighted; over 70% of sites match 100% annually | PPAs and guarantees of origin not necessarily connected to local production or additionality (the report's own caveat) |

### Measures

A Commission delegated regulation (C(2026) 3472, adopted 21 September 2026; the report cites it as "(EU) 2026/7000", the number the act's own draft text uses before Official Journal publication) sets up a common rating scheme, with thresholds set from first-period data (see `research/policy/032-ec-2026-data-centre-rating-scheme-delegated-act.md`); a public consultation on minimum performance standards is launched; the report proposes simplifying reporting, including replacing "potable water input" with "freshwater input", and suggests a later indicator on local water availability and supply risk, naming WRI Aqueduct and the EEA's WEI+. The label design and PUE and WUE classes are in 032.

## Methodology

An Article 12(5) Energy Efficiency Directive assessment built on a technical study by consultants (see `research/policy/020-dg-ener-2025-first-eu-data-centre-reporting-round.md`). Operators self-report to the European database under Delegated Regulation (EU) 2024/1364. WUE is defined in the report as total water input divided by IT energy.

## Limitations and conflicts

The Commission is both regulator and author, and the report argues for the rating scheme and standards it proposes. Reporting is self-submitted and covers about a third of facilities by count and about a fifth by energy (14,088 GWh reported in `research/policy/020-dg-ener-2025-first-eu-data-centre-reporting-round.md` against 68 TWh, arithmetic by the excerpt author). The WUE average is input-based and excludes zero-water sites, so it does not measure consumption and overstates the typical site. The 70.1% reliability figure appears in both this report and the first technical report.

## Relation to existing corpus

Restates the first-period figures of `research/policy/020-dg-ener-2025-first-eu-data-centre-reporting-round.md` (770, 36%, PUE 1.36, WUE 0.58, n=458, which agree) and adds the Commission's policy response. Its WUE definition is the input-based variant that `research/water/037-masanet-2026-estimating-data-center-water-use-best-practices.md` distinguishes from consumption. Criticism of the reporting design is in `research/policy/029-lighthouse-2026-eu-data-centre-reporting-foi-gaps.md`.

---
Retrieved: 2026-12-10
Search: Serper "European Commission data centre energy package 2026 minimum performance standards consultation data centres" surfaced the Council register copy (ST 13443/26), fetched directly and text extracted with pdftotext -layout; every figure in Key Data found in that text
