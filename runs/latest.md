# Latest run

- Finished: 2026-12-28T14:42:09Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 51, wellfound 24, ats 24, freehire 24
- raw rows 5743 → deduped 3578 → kept 331 (excluded 3247) → **new 37** (already seen 294)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): naukri

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 544 | 1 | 0 | 20.6 | 32.8 | 0 | True | 50 | 20 |
| naukri | 66 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0.0 | 0.7 | 0 | False | 0 | 0 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 2474 | 0 | 0 | 18.0 | 18.0 | 0 | True | 64 | 0 |
| ats | 118 | 101 | 17 | 0 | 0 | 0 | 0 | 1791 | 0 | 0 | 1.0 | 2.9 | 0 | True | 7 | 0 |
| freehire | 20 | 13 | 7 | 0 | 0 | 0 | 0 | 934 | 0 | 0 | 0.8 | 0.9 | 0 | True | 213 | 19 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 26 | 246 | 0 |
| greenhouse | 63 | 57 | 983 | 0 |
| lever | 20 | 18 | 562 | 0 |
