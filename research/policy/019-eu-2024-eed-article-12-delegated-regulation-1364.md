# The EU's mandatory data-centre reporting regime collects facility-level energy and water data and publishes it only in aggregate

**Topic:** Policy and regulation — the design of the EU data-centre disclosure obligation
**Source:** Directive (EU) 2023/1791 Article 12; Commission Delegated Regulation (EU) 2024/1364
**Type:** primary legal text
**URL:** https://eur-lex.europa.eu/eli/reg_del/2024/1364/oj
**Source note:** EED: https://eur-lex.europa.eu/eli/dir/2023/1791/oj . Text read from EUR-Lex CELEX:32024R1364 through Jina Reader.
**Published:** 2024-03-14 (adopted); OJ L 2024/1364, 17 May 2024

## Finding

Delegated Regulation (EU) 2024/1364 sets the information and indicators that operators of data centres with installed IT power demand of at least 500 kW must communicate to the European database on data centres, by 15 September 2024, then by 15 May 2025 and every year after. The indicators include total and IT energy, installed IT power demand, total and potable water input under EN 50600-4-9, waste heat reused and its temperature, renewable energy split into guarantees of origin, PPAs and on-site generation, floor areas and grid functions. Article 5(2) publishes the data only in aggregate at member-state and Union level, and Article 5(5) requires the Commission and member states to "keep confidential all information and key performance indicators for individual data centres". Breakdowns by type or size category are shown only where a category holds at least three data centres.

## Key Data

| Element | Provision | Value |
|---|---|---|
| Scope threshold | Art. 1 | Installed IT power demand ≥ 500 kW |
| Reporting dates | Art. 3(1) | By 15 September 2024, then by 15 May 2025 and annually |
| First-period omissions | Art. 3(2) | Certain Annex II indicators may be omitted for technical reasons, with an explanation |
| Colocation | Art. 3(3) | For the first two periods, colocation operators may estimate and state the floor-area share covered |
| Publication | Art. 5(2), Annex IV | Aggregates at member-state and Union level only |
| Confidentiality | Art. 5(5) | Individual data-centre information confidential under Reg. 1049/2001 Art. 4(2) and Dir. 2003/4/EC |
| Aggregation | Annex IV | PUE, WUE, ERF and REF weighted by total energy consumption; type and size breakdowns only with at least three data centres |
| Water input | Annex II 1(h)-(i) | Total water input measured by EN 50600-4-9 WUE Category 2, or Category 1 if not possible; potable input by Category 1; operator states the category used |

## Methodology

Reading of the delegated regulation. The 500 kW threshold is installed IT power demand, not facility connection capacity, so a hyperscale campus and a 500 kW enterprise room sit in the same population.

## Limitations and conflicts

The confidentiality rule means no outside party can check a named operator's PUE, water draw or renewable claim from this regime. The water indicators count water entering the data-centre boundary, which excludes water consumed in generating the electricity the site uses. Renewable energy includes guarantees of origin, so a high renewable factor can be met by certificate purchase without physical supply. There is no AI or compute-workload indicator. The Commission is author and regulator.

## Relation to existing corpus

Results of the first round are in `research/policy/020-dg-ener-2025-first-eu-data-centre-reporting-round.md` and `research/policy/028-ec-2026-com-500-data-centre-energy-efficiency-report.md`. The September 2026 rating-scheme act in `research/policy/032-ec-2026-data-centre-rating-scheme-delegated-act.md` amends Article 5(5) so that what appears on each facility's public label is no longer confidential, and replaces potable water input with freshwater input.

---
Retrieved: 2026-12-10
Search: EUR-Lex https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1364 fetched through Jina Reader (coordinator fetch, 2026-12-10)
