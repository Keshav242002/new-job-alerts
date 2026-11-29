# Latest run

- Finished: 2026-11-29T14:57:59Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 25, wellfound 24, ats 24, freehire 24
- raw rows 8624 → deduped 4952 → kept 550 (excluded 4402) → **new 33** (already seen 517)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): naukri

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 519 | 3 | 0 | 35.0 | 46.9 | 0 | True | 38 | 11 |
| naukri | 66 | 20 | 0 | 0 | 2 | 0 | 0 | 495 | 0 | 0 | 5.8 | 16.8 | 0 | False | 72 | 1 |
| wellfound | 100 | 90 | 0 | 0 | 0 | 0 | 0 | 4235 | 0 | 0 | 26.4 | 26.4 | 0 | True | 62 | 4 |
| ats | 119 | 105 | 14 | 0 | 0 | 0 | 0 | 2094 | 0 | 0 | 0.3 | 2.2 | 0 | True | 28 | 0 |
| freehire | 20 | 17 | 3 | 0 | 0 | 0 | 0 | 1281 | 0 | 0 | 1.0 | 1.0 | 0 | True | 353 | 17 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 28 | 300 | 0 |
| greenhouse | 64 | 58 | 1161 | 0 |
| lever | 20 | 19 | 633 | 0 |
