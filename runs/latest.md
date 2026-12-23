# Latest run

- Finished: 2026-12-23T12:42:36Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 74, wellfound 24, ats 24, freehire 24
- raw rows 6676 → deduped 4280 → kept 441 (excluded 3839) → **new 54** (already seen 387)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): naukri

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 542 | 0 | 0 | 15.6 | 27.3 | 0 | True | 56 | 16 |
| naukri | 66 | 25 | 0 | 0 | 2 | 0 | 0 | 625 | 0 | 0 | 6.6 | 20.8 | 0 | False | 44 | 3 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 2430 | 0 | 0 | 18.4 | 18.5 | 0 | True | 73 | 3 |
| ats | 119 | 102 | 17 | 0 | 0 | 0 | 0 | 2007 | 0 | 0 | 0.7 | 2.7 | 0 | True | 17 | 1 |
| freehire | 20 | 16 | 4 | 0 | 0 | 0 | 0 | 1072 | 0 | 0 | 0.9 | 1.0 | 0 | True | 260 | 32 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 27 | 249 | 0 |
| greenhouse | 64 | 57 | 1017 | 0 |
| lever | 20 | 18 | 741 | 0 |
