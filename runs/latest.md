# Latest run

- Finished: 2026-12-11T23:01:38Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 26, wellfound 24, ats 24, freehire 24
- raw rows 7892 → deduped 5056 → kept 616 (excluded 4440) → **new 86** (already seen 530)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): none

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 519 | 9 | 0 | 53.9 | 66.8 | 0 | True | 52 | 16 |
| naukri | 66 | 64 | 0 | 0 | 2 | 0 | 0 | 1600 | 0 | 0 | 15.9 | 48.8 | 0 | True | 151 | 13 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 2434 | 0 | 0 | 18.1 | 18.2 | 0 | True | 68 | 2 |
| ats | 119 | 105 | 14 | 0 | 0 | 0 | 0 | 2138 | 0 | 0 | 0.6 | 2.6 | 0 | True | 26 | 0 |
| freehire | 20 | 15 | 5 | 0 | 0 | 0 | 0 | 1201 | 0 | 0 | 0.9 | 1.0 | 0 | True | 341 | 59 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 28 | 311 | 0 |
| greenhouse | 64 | 59 | 1095 | 0 |
| lever | 20 | 18 | 732 | 0 |
