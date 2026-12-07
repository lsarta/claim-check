# Digest — 2026-12-07

## Added (3 new releases, 8 claims: c9–c16)
| Capture | Release | Question |
|---|---|---|
| `bea-income-2026-10` | BEA Personal Income and Outlays, October 2026 (Nov 25) | consumer prices |
| `census-nrc-2026-10` | Census New Residential Construction, October 2026 (Nov 18) | housing construction |
| `fomc-2026-10-statement` | FOMC statement, Oct 28, 2026 | consumer prices (rate policy) |

Headline numbers: PCE prices +3.8% from a year ago (core 3.3%); housing starts 1,309,000 (+2.8% y/y, +9.9% m/m); permits 1,295,000 (−7.4% m/m, −8.7% y/y); fed funds target held at 3-3/4 to 4 percent.

## Verified
15 of 16 claims verified, including all 8 new ones.

## Held
- **c8** (trade deficit +24.4%, `bea-trade-2026-07`): pre-existing; quote does not appear word for word in the capture. Not touched by this run.

## Not reached
None. All three watchlist pages were reachable.

## Notes
- `fomc-2026-10` is a truncated stub capture (84 bytes). My first `--to "Share"` marker cut the statement off. I tried to remove it, but the cleanup was blocked, so I saved the full statement as `fomc-2026-10-statement`. No claims use the stub. Please delete it and its `sources.json` entry on review.
- `fomc-2026-10-statement` includes a media-contact line (press office email/phone). It can't be edited without breaking its fingerprint. Re-save it with a tighter `--to` marker if you want it removed.
- Census page URL (`.../nrc/current/index.html`) always shows the latest release, so it will need a new capture ID each month.
- The Fed RSS feed's other new items (enforcement, orders, minutes) were skipped. Only FOMC statements were in scope.
