# Latest run

- Finished: 2026-12-02T00:33:47Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 31, wellfound 24, ats 24, freehire 24
- raw rows 6564 → deduped 4302 → kept 575 (excluded 3727) → **new 71** (already seen 504)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): naukri

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 529 | 4 | 0 | 34.4 | 46.8 | 0 | True | 57 | 26 |
| naukri | 66 | 14 | 0 | 0 | 2 | 0 | 0 | 350 | 0 | 0 | 3.9 | 11.5 | 0 | False | 57 | 3 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 2450 | 0 | 0 | 18.5 | 18.6 | 0 | True | 64 | 4 |
| ats | 119 | 105 | 14 | 0 | 0 | 0 | 0 | 2039 | 0 | 0 | 0.9 | 2.9 | 0 | True | 27 | 0 |
| freehire | 20 | 16 | 4 | 0 | 0 | 0 | 0 | 1196 | 0 | 0 | 0.9 | 0.9 | 0 | True | 379 | 39 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 28 | 295 | 0 |
| greenhouse | 64 | 58 | 1160 | 0 |
| lever | 20 | 19 | 584 | 0 |
