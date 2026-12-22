# Latest run

- Finished: 2026-12-22T13:07:27Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 50, wellfound 24, ats 24, freehire 24
- raw rows 6675 → deduped 4317 → kept 459 (excluded 3858) → **new 66** (already seen 393)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): naukri

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 533 | 1 | 0 | 17.1 | 29.3 | 0 | True | 56 | 19 |
| naukri | 66 | 24 | 0 | 0 | 2 | 0 | 0 | 600 | 0 | 0 | 6.6 | 19.8 | 0 | False | 44 | 6 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 2411 | 0 | 0 | 17.9 | 17.9 | 0 | True | 72 | 11 |
| ats | 119 | 102 | 17 | 0 | 0 | 0 | 0 | 2066 | 0 | 0 | 1.2 | 3.3 | 0 | True | 21 | 1 |
| freehire | 20 | 16 | 4 | 0 | 0 | 0 | 0 | 1065 | 0 | 0 | 0.8 | 0.8 | 0 | True | 276 | 31 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 27 | 250 | 0 |
| greenhouse | 64 | 57 | 1030 | 0 |
| lever | 20 | 18 | 786 | 0 |
