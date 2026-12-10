# Hyperscalers have announced up to 13 GW of nuclear commitments; none of it is new operating capacity, and the earliest restart is targeted for 2027

**Topic:** Data-centre infrastructure — power sourcing, nuclear deals contracted vs delivering
**Source:** Pendleton, J. and Schuessler, M., Carnegie Endowment for International Peace, 2026
**Type:** think-tank report
**URL:** https://carnegieendowment.org/research/2026/06/beyond-the-hype-assessing-hyperscaler-nuclear-commitments-against-us-energy-realities
**Published:** 2026-06-02

## Finding

Hyperscaler nuclear commitments total up to 13 GW, split roughly evenly between power purchase agreements (~6.9 GW, "by the early 2030s") and direct development partnerships (~6.1 GW, "by the mid-2030s", contingent on technologies "that have not yet been commercialized"). The report does not state a figure for capacity operating today. Reading its tables, the deals involving existing plants (Clinton, Susquehanna, Vistra) buy output or credits from reactors already running, and none of the restart or new-build capacity has a stated in-service date before 2027; the "0 GW new capacity operating" line below is that reading, not a number the report prints. Even assuming full delivery, the authors calculate the portfolio at roughly 102 TWh/year — under 20% of projected data-centre demand through 2035. The report also identifies the accounting structure that lets an existing reactor be counted as new clean power: in Meta's Clinton agreement, Meta is not buying electricity for its data centres at all. Power continues to be sold and delivered to the regional market; Meta purchases the plant's clean energy credits and counts that generation toward its 100%-renewable target. Nothing about the grid's physical emissions changes.

## Key Data

| Project | Buyer / owner | Capacity | Stated in-service |
|---------|---------------|----------|-------------------|
| Crane Clean Energy Center (Three Mile Island Unit 1) | Microsoft / Constellation | 835 MW | 2027 — restart of a unit shut in 2019 |
| Susquehanna | Amazon / Talen | 1,900 MW | full volume by 2032 — existing plant |
| Clinton | Meta / Constellation | 1,121 MW | already operating — credits purchase, not new capacity |
| Vistra (Ohio, Pennsylvania) | Meta | 2,600 MW | life extensions and uprates approved |
| Hermes-2 (Kairos) | Alphabet / TVA | 50 MW | 2030 |
| X-energy Cascade, first stage | Amazon / Energy Northwest | 320 MW | construction begins ~2030 |

| Aggregate metric | Value | Note |
|------------------|-------|------|
| Total announced | up to 13 GW | |
| Via PPA | ~6.9 GW, early 2030s | |
| Via direct partnership | ~6.1 GW, mid-2030s | |
| New capacity operating from these deals | none stated before 2027 | Excerpt author's reading of the in-service dates; not printed in the report |
| Annual generation if all delivered | ~102 TWh/yr | Capacity factor not stated |
| Share of projected demand through 2035 | <20% | Report: not enough "to meet even the lowest demand case" |

## Methodology

Assembly and assessment of publicly announced agreements against US energy system constraints. The authors distinguish PPAs on existing or restarting reactors from partnerships contingent on SMRs and other pre-commercial designs, and judge the latter subject to first-of-a-kind manufacturing, licensing, supply-chain and workforce risk.

## Limitations and conflicts

Carnegie Endowment is a policy institute; the report states no specific funding for this work. Pendleton is a visiting scholar in Carnegie's Nuclear Policy and Technology and International Affairs programmes, formerly of the US Government Accountability Office; Schuessler is a former research assistant in the Nuclear Policy Program. The report is analysis and judgement, not primary data, and its delivery assessment is qualitative. The 102 TWh/yr figure depends on assumed capacity factors the summary does not state. Announced deal terms are largely as disclosed by the counterparties, so capacity and date figures are self-reported by the firms whose claims are being assessed.

## Corroborating primary evidence on delivery

Two independent checks support the contracted-versus-delivering distinction:
- **Crane/TMI:** Constellation sought FERC assistance with the restart in April 2026 and was granted an NRC waiver in June 2026; NRC environmental review was still taking public comment in July 2026. Target remains 2027. https://www.ans.org/news/2026-04-03/article-7905/constellation-seeks-ferc-help-with-crane-restart/ and https://www.utilitydive.com/news/constellation-three-mile-island-crane-nuclear-ferc-waiver/821836/ (DOE project page: https://www.energy.gov/edf/crane-restart). The NRC reactor record at https://www.nrc.gov/info-finder/reactors/ccec refuses automated retrieval and was not read.
- **Palisades (Holtec, Michigan):** the first US restart of a shut-down reactor, originally targeted for February 2026. As of 2026-07-08 it had still generated no electricity to the grid, with roughly 5,000 work items outstanding and no confirmed restart date; the CEO's stated expectation was to beat a March 2027 contractual supply obligation. https://www.ans.org/news/2026-07-08/article-8187/palisades-restart-projects-holtec-ipo-lawsuit-dismissal-but-no-restart-date/

- **Palisades, December 2026:** Holtec announced completion of fuel loading and entry into Mode 5 (cold shutdown), with control-system testing and a staged progression through operating modes still to come; no date for power to the grid was given. https://www.power-eng.com/nuclear/palisades-restart-enters-new-phase-with-core-loaded-and-reactor-head-installed/ (2026-12-02; trade press reporting the company's announcement)

A restart of an intact, recently operating plant running more than ten months past its February 2026 target is the realistic prior for SMR schedules a decade out.

## Relation to existing corpus

Directly relevant to `../washing/027-trencher-2024-offset-quality-base-rate.md`: the Clinton structure is the same unbundled-attribute problem in a nuclear wrapper rather than an offset wrapper.

---
Retrieved: 2026-12-10
Search: Serper "small modular reactor data center PPA 2026 in service date none operating"; "Palisades nuclear plant restart 2025 2026 Holtec online"
