# Stage 2: High-Load Performance & Zero-Freeze Engineering

Goal: keep UIs responsive and backends/servers free of freezes or stalls under 1,000 to 3,000+ concurrent users.

## Checklist
1. **Non-Blocking Execution:** Avoid synchronous blocking calls, heavy CPU loops on main/request threads, and unbounded background tasks; offload heavy work to async/worker queues.
2. **Database & Pool Tuning:** Eliminate N+1 queries, add needed indexes, paginate large result sets, set query/statement timeouts, and size connection pools for concurrent bursts.
3. **Caching & Payload Efficiency:** Cache hot read paths with sensible TTLs and invalidation; return only required fields/payloads and enable compression where appropriate.
4. **Timeouts, Backpressure & Retries:** Configure explicit timeouts on external APIs/DBs, bound concurrency/queues so load fails fast instead of hanging, and use jittered retries only where safe/idempotent.
5. **Staged Load Testing (1,000-3,000+ VUs):** Ramp traffic gradually (e.g., with `k6`, `locust`, `artillery`, or `hey`) while tracking latency (`p95`/`p99`), error rate, CPU, memory, and DB saturation; fix bottlenecks iteratively.

## Infrastructure Note
- Application code alone cannot guarantee 3,000 concurrent users; actual results depend on server CPU/RAM, autoscaling/replicas, database limits, network bandwidth, and measured load-test runs.
