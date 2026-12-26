# Challenge 3, part 2: skip locked

Recorded 2026-12-26 15:56 UTC with Node.js 22.24.0, SQLite 3.54.1, PostgreSQL 17.12, MySQL 8.4.13.

## Draining 100 tasks with 4 workers

Worker processes start together. Each task takes 20 ms of work (a timer, so on Windows it often takes closer to 30 ms). "for update", "skip locked" and "begin immediate" hold the lock during the work; "short claim" commits the claim first and works with no lock held. The first row of each database is one worker alone, the time to beat.

| database | claim | workers | tasks | sessions | tasks with two sessions | total (ms) | waiting (ms) | claimed per worker |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| sqlite | one worker alone | 1 | 100 | 100 | 0 | 2149 | 131 | 100 |
| sqlite | begin immediate | 4 | 100 | 100 | 0 | 2245 | 6505 | 100 / 0 / 0 / 0 |
| sqlite | short claim | 4 | 100 | 100 | 0 | 569 | 138 | 26 / 24 / 25 / 25 |
| postgres | one worker alone | 1 | 100 | 100 | 0 | 2299 | 280 | 100 |
| postgres | for update | 4 | 100 | 100 | 0 | 2289 | 6787 | 31 / 23 / 19 / 27 |
| postgres | skip locked | 4 | 100 | 100 | 0 | 614 | 114 | 25 / 25 / 25 / 25 |
| postgres | short claim | 4 | 100 | 100 | 0 | 613 | 299 | 24 / 26 / 25 / 25 |
| mysql | one worker alone | 1 | 100 | 100 | 0 | 2449 | 421 | 100 |
| mysql | for update | 4 | 100 | 100 | 0 | 2391 | 7133 | 24 / 25 / 26 / 25 |
| mysql | skip locked | 4 | 100 | 100 | 0 | 632 | 128 | 25 / 24 / 26 / 25 |
| mysql | short claim | 4 | 100 | 100 | 0 | 629 | 430 | 26 / 24 / 25 / 25 |
