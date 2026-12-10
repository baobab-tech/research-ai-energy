# xAI ran unpermitted gas turbines at both Memphis-area campuses; in October 2026 a federal court rejected the DOJ's and xAI's attempts to dismiss the Clean Air Act suit and held the Southaven plant is not a mobile source

**Topic:** Data-centre infrastructure — power sourcing, behind-the-meter gas for AI campuses
**Source:** Southern Environmental Law Center; Earthjustice (counsel for the NAACP in NAACP v. xAI, N.D. Miss.), 2026; SELC attorney interview with Tech Policy Press, 2026-06-28
**Type:** litigation record / NGO case documentation (advocacy parties — see conflicts)
**URL:** https://earthjustice.org/case/xai-illegal-gas-power-plant-data-center-colossus
**Source note:** also https://www.selc.org/news/xai-built-an-illegal-power-plant-to-power-its-data-center/ (read through the Exa contents API; plain requests are refused), https://earthjustice.org/press/2026/judge-throws-out-u-s-doj-attempt-to-deny-communities-day-in-court-against-musks-company-xai, https://earthjustice.org/press/2026/court-denies-xais-motion-to-dismiss-air-pollution-lawsuit-against-elon-musks-company, and https://techpolicy.press/inside-selcs-clean-air-case-against-xai-in-memphis
**Published:** case page created 2026-04-14; press releases 2026-10-20 and 2026-10-30

## Finding

xAI's Memphis-area AI campuses were powered by gas turbines installed ahead of grid interconnection and run without air permits. At Colossus 1, which began operating in June 2024, xAI used as many as 35 unpermitted turbines, removed them after SELC sent a notice of intent to sue on behalf of the NAACP, and obtained permits for its remaining 15. For Colossus 2, which began operating late in 2025, xAI installed 27 turbines of up to 495 MW at a former power-plant site in Southaven, Mississippi; the NAACP sued over them in April 2026. By July 2026 Mississippi's own order counted 69 temporary turbines there (`027-mdeq-spacex-2026-southaven-69-turbines-agreed-order-s1.md`).

The regulatory sequence, as SELC tells it: in August 2024 the Shelby County Health Department declined to require permits for the Colossus 1 turbines and referred the question to EPA; EPA later issued a rule stating that it has always treated temporary turbines as stationary sources requiring permits; on 15 June 2026 the Department of Justice filed to intervene and dismiss the citizen suit, citing national security. In October 2026 the US District Court for the Northern District of Mississippi denied the DOJ's attempt to dismiss the suit (while allowing it to intervene) and then denied xAI's motion to dismiss, holding that "the Plant is not a 'mobile source'" and is not exempt from Clean Air Act permitting. The preliminary-injunction motion was still undecided at 30 October 2026.

## Key Data

| Metric | Value | Source in record |
|--------|-------|------------------|
| Colossus 1 unpermitted turbines | as many as 35 | SELC, April 2026 |
| Colossus 1 turbines permitted after notice of intent | 15 | SELC |
| Colossus 1 data-centre size | 300 MW, to be served from the grid with turbines as backup | SELC attorney, Tech Policy Press interview |
| Colossus 2 data-centre size | 1,200 MW | Same interview |
| Colossus 2 turbines named in the April 2026 suit | 27, up to 495 MW | SELC; Earthjustice case page |
| Potential to emit, 27 turbines (April 2026) | NOx >1,700 t/yr; PM2.5 up to 180 t/yr; CO 500 t/yr; formaldehyde 19 t/yr | SELC and Earthjustice case pages |
| Potential to emit, plant as described in October 2026 | NOx >5,000 t/yr; PM2.5 >400 t/yr; formaldehyde >47 t/yr | Earthjustice press releases, 2026-10-20 and 2026-10-30 |
| Shelby County Health Department referral to EPA | August 2024 | SELC attorney interview |
| DOJ motion to intervene and dismiss | filed 2026-06-15 | Tech Policy Press note, linking the filing |
| DOJ dismissal attempt denied | October 2026 (press release 2026-10-20); Fifth Circuit had denied a stay | Earthjustice |
| xAI motion to dismiss denied | October 2026 (press release 2026-10-30) | Earthjustice, quoting the order |
| Legal basis | Clean Air Act citizen suit | N.D. Miss. |

## Methodology

Facts are drawn from the litigants' own case pages and press releases, an SELC attorney's account in a recorded interview, and SELC's aerial and thermal imaging of the sites. Emissions figures are *potential to emit*, the regulatory maximum at design capacity, not measured stack emissions. The October 2026 figures are larger than the April ones because the plant grew; the press releases do not state the turbine count behind them.

## Limitations and conflicts

Both organisations are counsel for the plaintiffs; every figure here is an adversarial party's characterisation. The court orders were read only as quoted in Earthjustice's releases; the orders, the DOJ brief, the EPA rule text and the Shelby County permits were not retrieved. The 300 MW and 1,200 MW data-centre sizes come from an attorney speaking in an interview, not from a filing. xAI's position is not represented. Turbine counts differ across sources and dates (27 in the April 2026 complaint, 69 in the July 2026 state order), because the fleet grew.

## Relation to existing corpus

A satellite measurement of the Southaven plant's NOx is in `026-gauld-2026-satellite-nox-colossus-2-southaven.md`, and the regulator's turbine list in `027-mdeq-spacex-2026-southaven-69-turbines-agreed-order-s1.md`. The complaint and injunction brief are covered in `../community/022-naacp-xai-2026-memphis-turbines-clean-air-act.md`, and Reuters' analysis of the turbines in `../community/029-reuters-2026-xai-turbines-unpermitted-analysis.md`. The court's October 2026 holding that the plant is not a mobile source runs against the premise of Mississippi's July order in 027, which treated the temporary units as mobile sources.

This is the built counter-case to `013-rollinson-2025-offgrid-hyperscale-feasibility.md`, which models off-grid hybrid renewables beating the grid on cost and emissions. The off-grid AI campus actually built chose unabated gas, and the dispute that followed turned on air permitting rather than on cost.

---
Retrieved: 2026-12-10
Search: Earthjustice case page and two October 2026 press releases via Jina Reader; SELC page via Exa /contents; Tech Policy Press interview via Jina Reader
