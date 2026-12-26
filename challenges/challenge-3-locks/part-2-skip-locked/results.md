# Challenge 3, part 2: skip locked

Recorded 2026-12-26 16:13 UTC with Node.js 22.24.0, SQLite 3.54.1, PostgreSQL 17.12, MySQL 8.4.13.

## Draining 100 tasks with 4 workers

Worker processes start together. Each task takes 20 ms of work (a timer, so on Windows it often takes closer to 30 ms). "for update", "skip locked" and "begin immediate" hold the lock during the work; "short claim" commits the claim first and works with no lock held. The first row of each database is one worker alone, the time to beat.

| database | claim | workers | tasks | sessions | tasks with two sessions | total (ms) | waiting (ms) | claimed per worker |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| sqlite | one worker alone | 1 | 100 | 100 | 0 | 2147 | 122 | 100 |
| sqlite | begin immediate | 4 | 100 | 100 | 0 | 2243 | 6504 | 100 / 0 / 0 / 0 |
| sqlite | short claim | 4 | 100 | 100 | 0 | 567 | 139 | 26 / 25 / 24 / 25 |
| postgres | one worker alone | 1 | 100 | 100 | 0 | 2282 | 258 | 100 |
| postgres | for update | 4 | 100 | 100 | 0 | 2287 | 6826 | 34 / 23 / 19 / 24 |
| postgres | skip locked | 4 | 100 | 100 | 0 | 610 | 110 | 26 / 24 / 25 / 25 |
| postgres | short claim | 4 | 100 | 100 | 0 | 611 | 330 | 26 / 24 / 26 / 24 |
| mysql | one worker alone | 1 | 100 | 100 | 0 | 2417 | 391 | 100 |
| mysql | for update | 4 | 100 | 100 | 0 | 2391 | 7124 | 25 / 26 / 25 / 24 |
| mysql | skip locked | 4 | 100 | 100 | 0 | 628 | 127 | 24 / 26 / 25 / 25 |
| mysql | short claim | 4 | 100 | 100 | 0 | 631 | 433 | 25 / 26 / 24 / 25 |
