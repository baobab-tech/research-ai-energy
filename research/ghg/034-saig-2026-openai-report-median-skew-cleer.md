# Sustainable AI Group reads OpenAI's mean above the 90th percentile as a heavy tail, with the top tenth of queries near 24 Wh and 84% of energy, and quotes OpenAI's IT median as 0.28 Wh where the report gives 0.25 Wh

**Topic:** GHG emissions; interpretation of OpenAI's per-query disclosure, tail of the query distribution, and comparison with a model-based estimator
**Source:** Sasha Luccioni and Nidhal Jegham, Sustainable AI Group, *Our take on OpenAI's new report*, 2026
**Type:** commentary (research and advisory firm; not peer reviewed; includes the firm's own model estimates)
**URL:** https://sustainableaigroup.com/openai-dec2026
**Published:** 2026-12

## Finding

The Sustainable AI Group (SAIG) welcomes OpenAI's report as "a new bar for AI environmental
disclosure" and draws three conclusions from it. First, that OpenAI's mean of 2.9 Wh, above its
90th percentile of 2.7 Wh, implies a heavy tail: fitting a log-normal curve through the median and
90th percentile and stretching the top tenth until the mean reaches 2.9 Wh puts those queries near
24 Wh each and 84% of total energy. Second, that SAIG's CLEER estimates of GPU energy per light
chat are "squarely aligned" with OpenAI's figures. Third, that a single median cannot describe AI
energy use, and that disclosures need full distributions, energy per token or periodic totals,
breakdowns by model and task, third-party audit of data and code, and regular repetition.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| Top 10% of queries, average | about 24 Wh, "almost 75×" the median | SAIG model output: log-normal through 0.33 Wh median and 2.7 Wh p90, top decile stretched to meet the 2.9 Wh mean; total energy including facility overhead |
| Top 10% share of energy | 84% | Same model |
| Lower half share of energy | 2.2% in the chart; "no more than 2.5%" in the text | Same model |
| OpenAI median IT energy, as SAIG states it | 0.28 Wh (85%), with 0.05 Wh (15%) for cooling and losses | Not in OpenAI's report, which gives 0.25 Wh IT within 0.33 Wh total |
| OpenAI GPU share, as SAIG derives it | 0.14 to 0.17 Wh | SAIG's 0.28 Wh × "roughly half"; the report says accelerators are "just over half" of IT energy, citing Google and Microsoft studies |
| CLEER, GPT-5.5 | 0.21 Wh; 95% range 0.139 to 0.288 | GPU only; one light chat exchange; model estimate from per-token energy |
| CLEER, GPT-5.6 Sol | 0.16 Wh; 0.092 to 0.232 | Same |
| CLEER, GPT-5.6 Terra | point not stated in text; 0.047 to 0.085 | Same |
| CLEER, GPT-5.6 Luna | 0.02 Wh; 0.015 to 0.028 | Same |

Recomputed here from SAIG's stated assumption: a log-normal through 0.33 Wh and 2.7 Wh has
σ = 1.64 and a mean of 1.27 Wh. The lightest 90% contribute 0.46 Wh to the mean, so the top
tenth must average 24.4 Wh (74× the median) and carry 84.3% of energy; the lower half carries
2.2%. SAIG's figures follow from its assumption. A pure log-normal through the same two points
would give a mean of 1.27 Wh, not 2.9 Wh, so the published mean requires a tail heavier than
log-normal. Under any shape, the lightest 90% can contribute at most 0.5 × 0.33 + 0.4 × 2.7 =
1.25 Wh, so the top tenth carries at least 57% of energy. These are estimates made here, not
figures from either source.

Applying OpenAI's 0.25 Wh with "just over half" gives a GPU share starting near 0.13 Wh, an
estimate made here. The report does not state the GPU share of the median query.

## Methodology

The tail figures are an illustration: SAIG states that "the 100 queries here are our extrapolation
from those three figures, not measured data." Only the shape of the lightest 90% is assumed; the
top tenth is scaled to fit the mean. CLEER-Text-0926 estimates GPU energy for a "light chat
conversation" (one exchange) from per-token energy factors for each model, with 95% ranges; its
methodology is published separately by SAIG and was not read for this excerpt.

## Limitations and conflicts

SAIG describes itself on its home page as "an AI sustainability research and advisory firm". The
authors built CLEER, and the home page states Luccioni co-created the AI Energy Score while AI &
Climate Lead at Hugging Face. The CLEER comparison therefore tests the firm's own product against
the report, and SAIG calls the result "squarely aligned". The page carries no funding or conflict
statement and states no relationship with OpenAI either way.

The comparison is not like for like on three counts. OpenAI's median spans all models, text,
image and audio, Codex and multi-request queries, and includes idle capacity; CLEER gives one
model and one light exchange, GPU only. The CLEER points span 0.02 to 0.21 Wh, a tenfold range, and
only GPT-5.6 Sol's point estimate falls inside SAIG's 0.14 to 0.17 Wh band. The band itself rests
on the 0.28 Wh IT figure, which does not appear in the OpenAI report retrieved on 2026-12-10;
recomputed from 0.25 Wh it falls to about 0.13 Wh and up.

The claim that other providers' queries are likely distributed the same way is SAIG's assertion,
with no data. The statement that partial disclosures "can skew results by many orders of
magnitude" cites the AI Energy Score leaderboard without a figure.

## Relation to existing corpus

Commentary on [033](033-chun-openai-2026-chatgpt-codex-per-query-energy-water.md), whose figures
were read directly from the report for this corpus; the report's water figures are also at
[water/053](../water/053-openai-2026-chatgpt-query-direct-indirect-water.md). The CLEER method and
dashboard behind SAIG's comparison are at
[047](047-jegham-2026-cleer-per-session-energy-closed-models.md); its light-chat GPU figures quoted
here (GPT-5.5 0.21 Wh, GPT-5.6 Sol 0.16 Wh, GPT-5.6 Luna 0.02 Wh, and Terra's 0.047 to 0.085 Wh
range) match the accelerator components in CLEER's `models.json` (0.212, 0.161, 0.021 and a 0.065
Wh point for Terra). The tail argument extends the variance
findings in [frugal/025](../frugal/025-chung-2026-inference-energy-diagnosis-variance.md) and the
test-time scaling multiple in
[frugal/017](../frugal/017-oviedo-2026-production-inference-energy-test-time-scaling.md). Luccioni
is lead author of [frugal/027](../frugal/027-luccioni-2024-power-hungry-processing.md), a
measurement study with no overlap in data.

---
Retrieved: 2026-12-10
Search: URL supplied by the user; page read via Jina Reader and raw HTML (chart values render as
placeholders in the reader view; CLEER point estimates taken from the page text); home page
https://sustainableaigroup.com/ read for affiliation
