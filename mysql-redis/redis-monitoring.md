# Redis monitoring

Fictional examples only — host `cache.example.local`, no real data.

## 1. Memory

```bash
redis-cli -h cache.example.local INFO memory
```

Key fields:

- `used_memory_human` — total memory Redis is using.
- `used_memory_peak_human` — highest usage seen; compare with `maxmemory`.
- `mem_fragmentation_ratio` — near 1.0 is healthy; well above 1.5 means fragmentation is wasting memory; below 1.0 can mean swapping.
- `maxmemory` / `maxmemory_policy` — know the limit and the eviction policy (`allkeys-lru`, `volatile-lru`, etc.) before memory runs out.

**Fictional example:**
```
used_memory_human: 412.35M
used_memory_peak_human: 488.10M
maxmemory_human: 512.00M
mem_fragmentation_ratio: 1.08
```
Interpretation: usage is close to the 512M limit — plan a larger limit or evict/expire stale keys before evictions start.

Watch evictions too:
```bash
redis-cli -h cache.example.local INFO stats | grep evicted_keys
```
Rising `evicted_keys` means the working set no longer fits in memory.

## 2. Connections

```bash
redis-cli -h cache.example.local INFO clients
```

Key fields:

- `connected_clients` — current client count; a sudden jump can mean a connection leak or a traffic spike.
- `blocked_clients` — clients waiting on blocking commands (BLPOP etc.); a high number can stall other work.
- `maxclients` — the configured ceiling; approaching it causes new connections to be refused.

Also check per-client detail when the count looks wrong:
```bash
redis-cli -h cache.example.local CLIENT LIST | wc -l
```

## 3. Persistence / AOF checks

```bash
redis-cli -h cache.example.local INFO persistence
```

Key fields:

- `rdb_last_save_time` / `rdb_last_bgsave_status` — last snapshot time and whether it succeeded (`ok`).
- `aof_enabled` — 1 if append-only file persistence is on.
- `aof_last_rewrite_time_sec` / `aof_last_bgrewrite_status` — last AOF rewrite and its result.
- `aof_current_size` / `aof_base_size` — if the current AOF is much larger than the base size, a rewrite is due.
- `loading` — 1 while Redis is loading data at startup; don't treat slow startup as a hang until loading finishes.

**Checks to run:**
- [ ] Last RDB save succeeded and is recent enough for the recovery target.
- [ ] AOF rewrite status is `ok`; no failed background saves.
- [ ] Disk has free space for the next snapshot/AOF rewrite.
- [ ] `redis-cli -h cache.example.local BGSAVE` works in a maintenance window if a manual snapshot is needed.

## 4. Quick health snapshot

```bash
redis-cli -h cache.example.local INFO server | grep -E 'redis_version|uptime_in_days'
redis-cli -h cache.example.local INFO stats | grep -E 'total_commands_processed|instantaneous_ops_per_sec|keyspace_hits|keyspace_misses'
redis-cli -h cache.example.local INFO keyspace
```

- `instantaneous_ops_per_sec` — current throughput; a sharp drop with high latency points to slow commands or blocking clients.
- `keyspace_hits` vs `keyspace_misses` — hit ratio below ~80% usually means the cache is not warming well or keys are expiring too fast.
- `INFO keyspace` — keys per database; a database growing without bound needs a TTL/expiry review.
