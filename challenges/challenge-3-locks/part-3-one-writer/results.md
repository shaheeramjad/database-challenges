# Challenge 3, part 3: one writer at a time

Recorded 2026-12-26 16:13 UTC with Node.js 22.24.0, SQLite 3.54.1, PostgreSQL 17.12, MySQL 8.4.13.

## The deferred trap, step by step

Both connections have a 5,000 ms busy timeout. Watch how long B's claim takes to fail.

| step | watcher | action | sqlite | postgres | mysql |
| --- | --- | --- | --- | --- | --- |
| 1 | A | BEGIN | ok | ok | ok |
| 2 | B | BEGIN | ok | ok | ok |
| 3 | A | reads task 1 | pending | pending | pending |
| 4 | B | reads task 1 | pending | pending | pending |
| 5 | A | claims task 1 | 1 row changed | 1 row changed | 1 row changed |
| 6 | A | COMMIT | ok | ok | ok |
| 7 | B | claims task 1 | error 517: database is locked (after 0 ms) | 0 rows changed, no error (after 1 ms) | 0 rows changed, no error (after 0 ms) |

## Four writers

Four processes claim 100 tasks. Each claim is one transaction: read the next pending task, wait 2 ms, update it, insert a session, commit. A failed transaction is rolled back and tried again.

| database | begin | busy timeout (ms) | sessions | tasks with two sessions | failed transactions | total (ms) | errors |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sqlite | BEGIN | 0 | 100 | 0 | 244 | 425 | 162 x 517: database is locked; 82 x 5: database is locked |
| sqlite | BEGIN | 5000 | 100 | 0 | 265 | 448 | 97 x 5: database is locked; 168 x 517: database is locked |
| sqlite | BEGIN IMMEDIATE | 0 | 100 | 0 | 773 | 435 | 773 x 5: database is locked |
| sqlite | BEGIN IMMEDIATE | 5000 | 100 | 0 | 0 | 483 | none |
| postgres | BEGIN | none | 100 | 0 | 0 | 649 | none |
| mysql | BEGIN | none | 100 | 0 | 0 | 695 | none |
