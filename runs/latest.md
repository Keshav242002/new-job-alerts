# Latest run

- Finished: 2026-12-18T12:18:01Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 24, wellfound 24, ats 24, freehire 24
- raw rows 6955 → deduped 4463 → kept 474 (excluded 3989) → **new 53** (already seen 421)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): naukri

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 492 | 6 | 0 | 51.1 | 63.1 | 0 | True | 52 | 12 |
| naukri | 66 | 31 | 0 | 0 | 2 | 0 | 0 | 775 | 0 | 0 | 7.7 | 23.6 | 0 | False | 57 | 5 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 2440 | 0 | 0 | 18.1 | 18.2 | 0 | True | 67 | 3 |
| ats | 119 | 102 | 17 | 0 | 0 | 0 | 0 | 2151 | 0 | 0 | 0.5 | 2.5 | 0 | True | 26 | 4 |
| freehire | 20 | 16 | 4 | 0 | 0 | 0 | 0 | 1097 | 0 | 0 | 0.9 | 0.9 | 0 | True | 285 | 32 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 27 | 269 | 0 |
| greenhouse | 64 | 57 | 1047 | 0 |
| lever | 20 | 18 | 835 | 0 |
