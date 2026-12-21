# Digest, 2026-12-21

Checker result: **17 claims: 16 verified, 1 held** (before this run: 8 claims, 7 verified, 1 held).

## Added (3 new captures, 9 new claims)

| Capture | Release | Question | Claims |
|---|---|---|---|
| `census-nrc-2026-11` | New Residential Construction, November 2026 (Dec 17) | Is housing construction slowing? | c9-c13 |
| `bea-income-2026-10` | Personal Income and Outlays, October 2026 (Nov 25) | How fast are prices rising? | c14-c16 |
| `fomc-2026-12` | FOMC statement, Dec 9, 2026 | How fast are prices rising? | c17 |

Highlights: housing starts of 1,191,000 in November, down 7.1% from October and 9.7% from a year earlier; permits down 8.2% on the month. PCE prices were up 3.8% over 12 months (3.3% excluding food and energy). The FOMC raised the target range 1/4 point to 4 to 4-1/4 percent.

## Verified
c9-c17 (all 9 new claims) and c1-c7.

## Held
- **c8** (trade deficit "jumped 24.4 percent", `bea-trade-2026-07`): the quote does not appear word for word in the capture. This claim was already held before this run, and I did not touch it.

## Not found / notes
- All three watchlist pages were reachable.
- Census: the watchlist page is an index, so I captured the current press release at `/construction/nrc/current/index.html`.
- BEA: the newest Personal Income and Outlays release listed is October 2026. The September release is not in `sources.json` and was skipped. The BEA GDP second estimate for Q3 2026 is also listed but I did not capture it (limit: the most recent release per page that answers a question).
- FOMC: the Dec 9 economic projections release (`monetary20261209b`) was not captured.
- Capture hygiene: the first FOMC fetch attempt included the press-office contact line. I deleted it and refetched with a tighter end marker. The three captures from this run were all created by `verify.py`.
