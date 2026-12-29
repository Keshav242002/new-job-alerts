# Latest run

- Finished: 2026-12-29T13:53:35Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 74, wellfound 24, ats 24, freehire 24
- raw rows 6328 → deduped 3955 → kept 371 (excluded 3584) → **new 35** (already seen 336)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): naukri

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 550 | 0 | 0 | 12.9 | 24.3 | 0 | True | 50 | 14 |
| naukri | 66 | 24 | 0 | 0 | 5 | 0 | 0 | 590 | 0 | 0 | 6.5 | 20.7 | 0 | False | 40 | 5 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 2419 | 0 | 0 | 18.0 | 18.1 | 0 | True | 71 | 6 |
| ats | 118 | 101 | 17 | 0 | 0 | 0 | 0 | 1742 | 0 | 0 | 1.3 | 3.3 | 0 | True | 8 | 0 |
| freehire | 20 | 14 | 6 | 0 | 0 | 0 | 0 | 1027 | 0 | 0 | 0.8 | 0.8 | 0 | True | 209 | 12 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 26 | 243 | 0 |
| greenhouse | 63 | 57 | 980 | 0 |
| lever | 20 | 18 | 519 | 0 |
