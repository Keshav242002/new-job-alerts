# Latest run

- Finished: 2027-01-01T15:38:33Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 25, wellfound 24, ats 24, freehire 24
- raw rows 5780 → deduped 3711 → kept 362 (excluded 3349) → **new 39** (already seen 323)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): naukri

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 326 | 40 | 0 | 109.3 | 122.2 | 0 | True | 42 | 13 |
| naukri | 66 | 16 | 0 | 0 | 3 | 0 | 0 | 390 | 0 | 0 | 4.1 | 13.3 | 0 | False | 36 | 2 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 2447 | 0 | 0 | 18.3 | 18.3 | 0 | True | 64 | 0 |
| ats | 118 | 101 | 17 | 0 | 0 | 0 | 0 | 1720 | 0 | 0 | 0.7 | 2.7 | 0 | True | 8 | 0 |
| freehire | 20 | 15 | 5 | 0 | 0 | 0 | 0 | 897 | 0 | 0 | 0.7 | 0.8 | 0 | True | 214 | 25 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 26 | 245 | 0 |
| greenhouse | 63 | 57 | 976 | 0 |
| lever | 20 | 18 | 499 | 0 |
