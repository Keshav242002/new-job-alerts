# Latest run

- Finished: 2026-12-27T12:19:02Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 25, wellfound 24, ats 24, freehire 24
- raw rows 7181 → deduped 4161 → kept 371 (excluded 3790) → **new 38** (already seen 333)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): naukri

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 550 | 0 | 0 | 22.0 | 33.6 | 0 | True | 33 | 8 |
| naukri | 66 | 26 | 0 | 0 | 3 | 0 | 0 | 630 | 0 | 0 | 6.7 | 21.5 | 0 | False | 42 | 0 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 3255 | 0 | 0 | 22.8 | 22.9 | 0 | True | 68 | 5 |
| ats | 118 | 101 | 17 | 0 | 0 | 0 | 0 | 1795 | 0 | 0 | 0.8 | 2.8 | 0 | True | 8 | 0 |
| freehire | 20 | 14 | 6 | 0 | 0 | 0 | 0 | 951 | 0 | 0 | 0.8 | 0.9 | 0 | True | 225 | 26 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 26 | 245 | 0 |
| greenhouse | 63 | 57 | 993 | 0 |
| lever | 20 | 18 | 557 | 0 |
