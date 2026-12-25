# Latest run

- Finished: 2026-12-25T12:39:31Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 24, wellfound 24, ats 24, freehire 24
- raw rows 6493 → deduped 4035 → kept 341 (excluded 3694) → **new 41** (already seen 300)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): naukri

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 550 | 0 | 0 | 18.8 | 30.9 | 0 | True | 42 | 11 |
| naukri | 66 | 28 | 0 | 0 | 2 | 0 | 0 | 700 | 0 | 0 | 7.0 | 20.9 | 0 | False | 41 | 0 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 2448 | 0 | 0 | 18.1 | 18.2 | 0 | True | 61 | 2 |
| ats | 118 | 101 | 17 | 0 | 0 | 0 | 0 | 1867 | 0 | 0 | 0.6 | 2.6 | 0 | True | 10 | 0 |
| freehire | 20 | 14 | 6 | 0 | 0 | 0 | 0 | 928 | 0 | 0 | 0.9 | 0.9 | 0 | True | 192 | 29 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 26 | 248 | 0 |
| greenhouse | 63 | 57 | 996 | 0 |
| lever | 20 | 18 | 623 | 0 |
