# Latest run

- Finished: 2026-12-21T13:42:05Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 27, wellfound 24, ats 24, freehire 24
- raw rows 6506 → deduped 4127 → kept 435 (excluded 3692) → **new 54** (already seen 381)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): naukri

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 528 | 2 | 0 | 35.2 | 47.3 | 0 | True | 45 | 18 |
| naukri | 66 | 13 | 0 | 0 | 2 | 0 | 0 | 325 | 0 | 0 | 3.4 | 10.6 | 0 | False | 35 | 1 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 2471 | 0 | 0 | 18.4 | 18.5 | 0 | True | 66 | 3 |
| ats | 119 | 102 | 17 | 0 | 0 | 0 | 0 | 2116 | 0 | 0 | 0.4 | 2.3 | 0 | True | 22 | 1 |
| freehire | 20 | 14 | 6 | 0 | 0 | 0 | 0 | 1066 | 0 | 0 | 0.8 | 0.8 | 0 | True | 277 | 34 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 27 | 263 | 0 |
| greenhouse | 64 | 57 | 1040 | 0 |
| lever | 20 | 18 | 813 | 0 |
