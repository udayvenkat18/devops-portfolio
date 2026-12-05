# MySQL health check

Fictional examples only — database `demo_db`, host `db.example.local`, no real data.

## 1. Is MySQL up and responsive?

```bash
mysqladmin -h db.example.local -u monitor -p ping
mysql -h db.example.local -u monitor -p -e "SELECT VERSION();"
```

Expected: `mysqld is alive` and a version string. If it hangs, check the process, disk space and the error log before anything else.

## 2. Slow-query investigation checklist

- [ ] Confirm the slow query log is enabled:
  ```sql
  SHOW VARIABLES LIKE 'slow_query_log';
  SHOW VARIABLES LIKE 'long_query_time';
  ```
- [ ] Find the worst offenders (example — run against the slow log summary, e.g. via `mysqldumpslow`):
  ```bash
  mysqldumpslow -s t /var/log/mysql/slow.log | head -20
  ```
- [ ] For a specific slow query, run `EXPLAIN`:
  ```sql
  EXPLAIN SELECT * FROM orders WHERE customer_id = 42 AND created_at > '2026-01-01';
  ```
  Look for `type: ALL` (full table scan) and `rows` far larger than the result set — that usually means a missing index.
- [ ] Check for missing indexes on the columns in `WHERE` / `JOIN` / `ORDER BY`.
- [ ] Check the query is not doing `SELECT *` on wide tables or `LIKE '%...%'` leading-wildcard searches.
- [ ] Check for lock contention:
  ```sql
  SHOW PROCESSLIST;
  ```
  Look for queries stuck in `Waiting for table metadata lock` or long-running `Sending data` states.
- [ ] Re-run the query after the fix and compare execution time.

**Fictional example:** a query on `orders` took 12s; `EXPLAIN` showed a full scan of 480,000 rows. Adding an index on `(customer_id, created_at)` cut it to 0.04s.

## 3. Database size analysis

```sql
-- Size per database
SELECT table_schema AS db,
       ROUND(SUM(data_length + index_length) / 1024 / 1024, 1) AS size_mb
FROM information_schema.tables
GROUP BY table_schema
ORDER BY size_mb DESC;

-- Largest tables in a database
SELECT table_name,
       ROUND((data_length + index_length) / 1024 / 1024, 1) AS size_mb,
       table_rows
FROM information_schema.tables
WHERE table_schema = 'demo_db'
ORDER BY size_mb DESC
LIMIT 10;
```

**Fictional example output:**

| db | size_mb |
|----|---------|
| demo_db | 1,240.5 |
| demo_logs | 860.2 |

Interpretation: `demo_logs` growing fast usually means log/archival tables need pruning or partitioning; a single table dominating the database is the first candidate for archiving or indexing review.

## 4. Quick health snapshot

```sql
SHOW GLOBAL STATUS LIKE 'Threads_connected';
SHOW GLOBAL STATUS LIKE 'Threads_running';
SHOW GLOBAL STATUS LIKE 'Slow_queries';
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_reads';
```

- `Threads_running` staying high → queries piling up; check the process list.
- `Slow_queries` climbing fast → slow-log investigation above.
- High `Innodb_buffer_pool_reads` relative to `Innodb_buffer_pool_read_requests` → buffer pool too small or working set too large.
