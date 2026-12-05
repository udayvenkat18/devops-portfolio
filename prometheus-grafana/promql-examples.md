# Useful PromQL queries (fictional demo)

1. **CPU usage per instance**
   `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)`
   — Percentage of CPU in use, averaged per host.

2. **Memory usage per instance**
   `(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100`
   — Percentage of RAM in use per host.

3. **5xx error rate per service**
   `sum by (job) (rate(http_requests_total{status=~"5.."}[5m])) / sum by (job) (rate(http_requests_total[5m]))`
   — Share of requests returning a 5xx error, per job.

4. **Request latency (95th percentile)**
   `histogram_quantile(0.95, sum by (le, job) (rate(http_request_duration_seconds_bucket[5m])))`
   — p95 request latency per service, from the histogram buckets.

5. **Disk space remaining on root filesystem**
   `node_filesystem_avail_bytes{mountpoint="/"} / 1024 / 1024 / 1024`
   — Free gigabytes on the root filesystem, per host.
