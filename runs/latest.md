# Latest run

- Finished: 2026-12-08T17:29:32Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 24, wellfound 24, ats 24, freehire 24
- raw rows 6310 → deduped 4134 → kept 479 (excluded 3655) → **new 91** (already seen 388)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): naukri

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 530 | 2 | 0 | 39.6 | 51.7 | 0 | True | 44 | 21 |
| naukri | 66 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0.0 | 0.7 | 0 | False | 0 | 0 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 2416 | 0 | 0 | 18.1 | 18.2 | 0 | True | 71 | 5 |
| ats | 119 | 106 | 13 | 0 | 0 | 0 | 0 | 2185 | 0 | 0 | 0.4 | 2.4 | 0 | True | 34 | 4 |
| freehire | 20 | 14 | 6 | 0 | 0 | 0 | 0 | 1179 | 0 | 0 | 0.9 | 1.0 | 0 | True | 340 | 64 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 29 | 318 | 0 |
| greenhouse | 64 | 59 | 1135 | 0 |
| lever | 20 | 18 | 732 | 0 |
