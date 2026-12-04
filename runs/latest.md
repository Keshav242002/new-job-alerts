# Latest run

- Finished: 2026-12-04T06:58:22Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 25, wellfound 24, ats 24, freehire 24
- raw rows 6735 → deduped 4461 → kept 551 (excluded 3910) → **new 42** (already seen 509)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): naukri

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 468 | 11 | 0 | 52.8 | 64.4 | 0 | True | 52 | 14 |
| naukri | 66 | 18 | 0 | 0 | 4 | 0 | 0 | 440 | 0 | 0 | 4.8 | 15.3 | 0 | False | 60 | 4 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 2462 | 0 | 0 | 18.1 | 18.2 | 0 | True | 55 | 4 |
| ats | 119 | 107 | 12 | 0 | 0 | 0 | 0 | 2109 | 0 | 0 | 0.4 | 2.3 | 0 | True | 30 | 2 |
| freehire | 20 | 16 | 4 | 0 | 0 | 0 | 0 | 1256 | 0 | 0 | 1.0 | 1.1 | 0 | True | 365 | 19 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 29 | 302 | 0 |
| greenhouse | 64 | 59 | 1157 | 0 |
| lever | 20 | 19 | 650 | 0 |
