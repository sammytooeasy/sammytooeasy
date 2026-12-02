# France 2027 — research overview

How do local economic conditions relate to protest activity and electoral behavior across France?

**Status:** independent research in progress. This overview describes the proposed analysis.

## Protest activity

- Start with a department-by-month panel of recorded protest events. Document the event source, geographic coverage and how duplicate reports are handled.
- Treat a month with confirmed coverage and no recorded events as a zero. Keep periods with unknown coverage missing.
- Fit a Poisson model for recorded events using department and month effects. Use log population as an offset when modeling events per resident. Compare results with and without departments where event coverage is sparse.
- Use lagged local economic indicators where available. Align release dates and geographic boundaries before joining the data.

## Electoral behavior

- Define turnout and vote shares separately using official counts with clearly documented denominators.
- Analyze survey responses separately from official results. If a survey provides weights, report which weights were used and who the survey represents.
- Report associations with uncertainty. A change in an aggregate vote share alone cannot identify changes in an individual's vote.

## Reproducibility

Record every source URL, license, retrieval date, reference period and geographic identifier. Keep a reproducible script for each data join and document exclusions and coverage gaps before interpreting model estimates.
