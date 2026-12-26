# Latest run

- Finished: 2026-12-26T12:15:50Z (UTC)
- Run: morning
- Windows (h): linkedin 24, naukri 48, wellfound 24, ats 24, freehire 24
- raw rows 6824 → deduped 4135 → kept 372 (excluded 3763) → **new 38** (already seen 334)
- Failed sources (fail the run): none
- Failed best-effort sources (logged only): none

| source | queries | ok | empty | blocked | captcha | timeout | error | rows | 429s | browser_retries | runtime_min | total_run_min | process_exit | success | kept | new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| linkedin | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 548 | 0 | 0 | 24.7 | 37.1 | 0 | True | 40 | 11 |
| naukri | 66 | 45 | 0 | 0 | 5 | 0 | 0 | 1090 | 0 | 0 | 11.8 | 35.9 | 0 | True | 58 | 4 |
| wellfound | 100 | 85 | 5 | 0 | 0 | 0 | 0 | 2455 | 0 | 0 | 17.6 | 17.7 | 0 | True | 64 | 1 |
| ats | 118 | 101 | 17 | 0 | 0 | 0 | 0 | 1794 | 0 | 0 | 0.3 | 2.3 | 0 | True | 9 | 0 |
| freehire | 20 | 14 | 6 | 0 | 0 | 0 | 0 | 937 | 0 | 0 | 0.8 | 0.8 | 0 | True | 207 | 22 |

ATS boards scanned:

| ats | companies | with_india_jobs | india_jobs | errors |
|---|---|---|---|---|
| ashby | 35 | 26 | 242 | 0 |
| greenhouse | 63 | 57 | 995 | 0 |
| lever | 20 | 18 | 557 | 0 |
