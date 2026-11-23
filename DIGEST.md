# Digest, 2026-11-23

Summary: 16 claims, 15 verified, 1 held (`python3 verify.py`).

## Added (3 new captures, 8 new claims)

| Capture | Release | Questions |
|---|---|---|
| `census-nrc-2026-10` | Monthly New Residential Construction, October 2026 (released Nov 18) | Housing slowdown |
| `bea-income-2026-09` | Personal Income and Outlays, September 2026 (released Oct 29) | Consumer prices |
| `fomc-2026-10` | FOMC statement, October 28, 2026 | Consumer prices (inflation, policy rate) |

Claims c9 to c16 came from these. Highlights:
- Permits fell 7.4% from September and 8.7% from October 2025 (c14, c15).
- Starts were 2.8% above October 2025 (c13).
- Completions were 10.4% below October 2025 (c16).
- PCE prices rose 3.6% over 12 months, or 3.1% excluding food and energy (c10, c11). They rose 0.5% on the month (c12).
- The Fed held the target range at 3-3/4 to 4 percent (c9).

## Verified
c1 to c7 and c9 to c16 (15 claims).

## Held
- c8 (trade deficit up 24.4%, `bea-trade-2026-07`): the quote does not appear word for word in the capture. This claim was already held before this run. I did not touch it.

## Watchlist pages
All three were reachable: Census, BEA and the Fed RSS feed.

## Notes
- The Census capture uses the page `.../nrc/current/index.html`, which always shows the latest release. Its URL will match the next release too, so a future run may find it already in `sources.json` and skip it. The data in the capture is October 2026.
- Not captured: FOMC minutes (Oct 27-28), discount-rate minutes and the 2027 meeting schedule. The watchlist says statements only. BEA's September GDP advance estimate and trade release were also skipped. The GDP release might carry residential investment, so the next run could check it.
- Temp files from a failed cleanup remain in `/` (`scratch_*.out`). The safety check blocked removing them, so they need manual deletion.
