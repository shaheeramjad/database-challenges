# Challenge 3, part 1: wait your turn

Recorded 2026-12-26 15:53 UTC with Node.js 22.24.0, SQLite 3.54.1, PostgreSQL 17.12, MySQL 8.4.13.

## SQLite has no FOR UPDATE

The same SELECT ... FOR UPDATE that PostgreSQL accepts, sent to SQLite:

| database | answer |
| --- | --- |
| sqlite | near "FOR": syntax error |

## Who waited

A locks task 1 and keeps the lock for 300 ms. B asks for a lock as soon as A holds its own. PostgreSQL uses SELECT ... FOR UPDATE on one row; SQLite uses BEGIN IMMEDIATE, its only way to lock before reading. Times are ms after A asked for its lock.

| database | scenario | watcher | task | asked (ms) | got lock (ms) | done (ms) | saw | action |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| sqlite | same task | A | 1 | 0 | 1 | 311 | pending | claimed it |
| sqlite | same task | B | 1 | 4 | 334 | 334 | claimed | skipped: already claimed |
| sqlite | different task | A | 1 | 0 | 1 | 304 | pending | claimed it |
| sqlite | different task | B | 2 | 3 | 332 | 642 | pending | claimed it |
| postgres | same task | A | 1 | 0 | 14 | 319 | pending | claimed it |
| postgres | same task | B | 1 | 17 | 319 | 321 | claimed | skipped: already claimed |
| postgres | different task | A | 1 | 0 | 3 | 307 | pending | claimed it |
| postgres | different task | B | 2 | 5 | 9 | 312 | pending | claimed it |
| mysql | same task | A | 1 | 0 | 14 | 329 | pending | claimed it |
| mysql | same task | B | 1 | 17 | 331 | 332 | claimed | skipped: already claimed |
| mysql | different task | A | 1 | 0 | 14 | 327 | pending | claimed it |
| mysql | different task | B | 2 | 16 | 23 | 328 | pending | claimed it |
