# Research Queue

Last updated: 2026-11-09

## State

151 excerpts, one file per finding. Every excerpt has been read against its source, carries a
stated system boundary, and records funding and affiliation.

## Complete

**2026 refresh.** Eight parallel searches across GHG, water, data centres, grid and community,
policy, greenwashing, frugal AI and the AI-for-climate narrative. 84 excerpts now in the corpus
come from that pass and the work after it, drawing on agency reports, grid-operator data,
regulatory filings and corporate disclosures.

**Verification.** All 148 pre-existing excerpts were re-pulled against full text. 42 survived
and were rewritten; the rest were removed. Removals fell into five groups: sources with no AI or
data-centre content whose relevance had been asserted by the excerpt, duplicate write-ups of one
source, files whose headline claims were not in the cited paper, one file citing the wrong paper
entirely, and files whose claims inverted what the source states.

## 2026-10-25 water update

Nine excerpts added (water 036-041, policy 027-029), then four more from user-supplied copies (water 042-043, policy 030-031; marked `Retrieval: manual` and protected from pruning, see CLAUDE.md rule 12). Corrections to water/027, 030, 035,
policy/024 and washing/023, and to the statements in README.md, RESEARCH_PLAN.md and the water
and policy READMEs that every state disclosure bill failed. Other folders were not re-audited.

Needs manual retrieval (blocked to automated routes):

- [ ] Albatayneh 2026, *Resources, Conservation and Recycling* (Texas water-energy-food stress),
      doi 10.1016/j.resconrec.2026.109144
- [ ] Wang et al. 2026, *J. Cleaner Production* (WUE across China), doi 10.1016/j.jclepro.2026.149559;
      Brahmbhatt et al. 2026 (burden shifting), SSRN 6722099
- [ ] Kordani et al. 2026, *Discover Sustainability* (water and carbon in cooling), doi 10.1007/s43621-026-04733-1
- [ ] Warren Senate report, 2 October 2026
- [ ] UNECE slide decks linked from the Sustainable Data Centres page (403): `unece.org/sites/default/files/2026-07/EN-data-centers_0.pdf` and `2026-10/EN-data-centers-CA-KAZ-NPD-Sept-2026.pdf`
- [ ] Commission dashboard: the Data sheet and the 2024 period for comparison (only the 2025 overview was supplied)
- [ ] University of Minnesota, "Data Centers, Water, and Energy: Considerations for Local Government Decision-making in Southeast Minnesota" (openalex W7223427921). The PDF supplied, ESMC report 26-03, is the Southeast Minnesota Community Needs Assessment and has no data-centre content

Leads not yet chased: Mistral Large 2 LCA and Altman's 0.32 mL as primaries; CEEW and Systemiq 2026
report on India; Environmental Law Institute analysis; Thames Water document behind the Global Action
Plan range; arXiv 2603.02705 ("Small Bottle, Big Pipe"; check against water/033); AWWA "Cooling the
Cloud"; the University of Michigan estimate of 14 billion gallons off-site cited by Bloomberg; Meta's
calendar-2025 data when published.

## 2026-10-25 independent-source pass

Six excerpts added from independent sources (water 044-045; datacenters 026-029), after the user
questioned whether the water findings leaned on industry framing. Corrections to datacenters/025,
community/022 and water/035.

Pointers and leads not yet written:

- [ ] PEC / EmPower Analytics COBRA study (Vantage VA2, Sterling): modelled, permit-based, commissioned
      by an advocacy group
- [ ] SELC / EmPower health-damage study of the 41 permanent turbines: only SELC's press release was
      supplied ($30-44M a year in health damages; up to 0.5 µg/m³ PM2.5; commissioned by SELC, led by
      Dr. Michael Cork). The study itself is on SELC's ShareFile
      (southernenvironment.sharefile.com/share/view/eb945349f3c14a12/foc0fb51-03a4-405e-9198-b5f76b4661b2); paste the PDF to write the excerpt
- [ ] EPA's 2026 turbine rule (temporary-turbine category, reduced monitoring) cited by the
      Environmental Protection Network; chase the Federal Register notice
- [ ] EDF analysis of presidential air-pollution exemption requests (Grist, 2026-02-24)
- [ ] Pecos County, Texas (Pacifico, Amazon-tied) TCEQ turbine permit of 2026-01-21 and the Hilliard,
      Ohio Bloom fuel-cell permit: read only via secondary pages
- [ ] Texas rows for community/024 (Environmental Integrity Project: 32 plants, 287 Mt GHG, 20,000 t NOx)
- [ ] Siddik et al. 2024 (*Water Resources Research*) and Meta's primary indirect-water figure

## Manual retrievals, 2026-10-26

Water 046 (Privette et al., publisher PDF), community 028 (VCU report PDF) and community 029 (Reuters
text) were read from copies the user supplied and carry `Retrieval: manual`. This also clears two
items from the 2026-10-25 lead list above (VCU, Reuters) and the earlier Privette item.

## Next

Open questions are in RESEARCH_PLAN.md. Most tractable:

- [ ] Privette, Barros & Cai (*AGU Advances* 2026) on water boundaries. Gold OA, but Wiley serves
      a Cloudflare interstitial to every automated route including Jina Reader; needs a manual
      download or library access
- [ ] Meta and Amazon FY2025 disclosures when published; Meta's latest covers calendar 2024
- [ ] Second EU Article 12 reporting round, due 15 May 2026, once assessed
- [ ] FERC order text and the RTO compliance filings due 17 August 2026; ferc.gov and
      elibrary.ferc.gov block automated retrieval
- [ ] Wang et al. 2025 (*Energy Strategy Reviews*), held at narrative/011 from the publisher
      abstract only; ScienceDirect serves a Cloudflare interstitial to every automated route

Standing item: no source publishes GW energised per year.

## Before the next pass

Read METHOD.md. An update is audit, search, verify, prune, rebuild. The September 2026 refresh
added 82 excerpts without reopening any existing file, and verification afterwards found the
corpus's most-quoted figure was not in its cited paper.

## 2026-11-09 Bloomberg explainer pass

Three excerpts added (ghg 033-034, datacenters 030) from the primaries a Bloomberg explainer
(2026-11-08, pasted by the user) points to. Bloomberg itself is not written up. Other folders were
not re-audited.

Leads not yet chased:

- [ ] CLEER technical report PDF (`CLEER-Text-0926.pdf`) and accounting PDF (`CAIEC-0926.pdf`): the
      web versions were read, sections 5 (clustering distances), 9 (model development), 11
      (sensitivities) and the annexes were not
- [ ] Holbrook et al. 2026 (behind-the-meter generation mix, ~75 GW), cited by the CAIEC document
- [ ] Google 2026 Environmental Report: the page did not render via Jina. Bloomberg attributes the
      0.24 Wh, 33x and 44x figures to it; the corpus holds them from the August 2025 paper
      (water/017, May 2024 to May 2025). Check whether the 2026 report restates or updates them
- [ ] Sierra Club analysis (new US data centres emit more CO2 than Mexico by 2030, permit-based)
- [ ] RMI estimate of cement emissions from US AI facilities to 2030 (415,000 cars)
- [ ] EPRI 2024 whitepaper 3002028905 (ChatGPT query vs Google search, ~10x)
- [ ] Hugging Face / Luccioni AI + Environment primer (cooling "as much as 40%" of data-centre energy)
- [ ] Delta Electronics claim (0.5% power-supply efficiency gain = ~5 TWh and 2 Mt CO2 a year); vendor claim
- [ ] Morningstar report on AI disclosure; Watershed AI emissions framework (US PUE 1.45)
- [ ] Bloomberg 2026-09-03 article on the Vals report ("10,000 times" per-task claim, absent from the Vals text)
- [ ] CLEER dashboard states "Water soon"; re-check when water per session is published
