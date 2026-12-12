# Latest run

- Finished: 2026-12-12T21:53:11Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 24, wellfound 24, ats 24, freehire 24
- raw rows 6998 → deduped 4228 → kept 466 (excluded 3762) → **new 41** (already seen 425)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): naukri

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 21 | 0 | 1 | 0 | 0 | 0 | 463 | 11 | 0 | 59.1 | 71.5 | 0 | True | 39 | 17 |
| naukri | 66 | 0 | 0 | 0 | 0 | 0 | 66 | 0 | 0 | 0 | 1.2 | 34.3 | 0 | False | 0 | 0 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 3261 | 0 | 0 | 23.0 | 23.1 | 0 | True | 74 | 6 |
| ats | 119 | 105 | 14 | 0 | 0 | 0 | 0 | 2129 | 0 | 0 | 0.3 | 2.3 | 0 | True | 24 | 0 |
| freehire | 20 | 16 | 4 | 0 | 0 | 0 | 0 | 1145 | 0 | 0 | 0.8 | 0.9 | 0 | True | 334 | 19 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 28 | 311 | 0 |
| greenhouse | 64 | 59 | 1093 | 0 |
| lever | 20 | 18 | 725 | 0 |
