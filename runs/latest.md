# Latest run

- Finished: 2026-12-31T13:38:11Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 25, wellfound 24, ats 24, freehire 24
- raw rows 6073 → deduped 3826 → kept 395 (excluded 3431) → **new 31** (already seen 364)
- Failed sources (fail the run): linkedin
- Failed best-effort sources (logged only): none

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 1 | 0 | 3 | 0 | 0 | 0 | 10 | 13 | 0 | 29.3 | 31.3 | 0 | False | 2 | 0 |
| naukri | 66 | 45 | 0 | 0 | 5 | 0 | 0 | 1110 | 0 | 0 | 12.2 | 36.8 | 0 | True | 91 | 9 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 2420 | 0 | 0 | 18.1 | 18.2 | 0 | True | 72 | 2 |
| ats | 118 | 100 | 17 | 0 | 0 | 0 | 1 | 1539 | 0 | 0 | 1.0 | 3.1 | 0 | True | 9 | 0 |
| freehire | 20 | 15 | 5 | 0 | 0 | 0 | 0 | 994 | 0 | 0 | 0.9 | 0.9 | 0 | True | 223 | 20 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 26 | 244 | 0 |
| greenhouse | 63 | 57 | 977 | 0 |
| lever | 20 | 17 | 318 | 1 |
