# Stage 2: High-Load Performance and Zero-Freeze Engineering

Goal: keep UIs responsive and backends or servers free of freezes or stalls under 1,000 to 3,000+ concurrent users.

## Checklist
1. **Non-Blocking Execution:** Avoid synchronous blocking calls, heavy CPU loops on main or request threads, and unbounded background tasks; offload heavy work to async or worker queues.
2. **Database and Pool Tuning:** Eliminate N+1 queries, add needed indexes, paginate large result sets, set query or statement timeouts, and size connection pools for concurrent bursts.
3. **Caching and Payload Efficiency:** Cache hot read paths with sensible TTLs and invalidation; return only required fields or payloads and enable compression where appropriate.
4. **Timeouts, Backpressure and Retries:** Configure explicit timeouts on external APIs and databases, bound concurrency or queues so load fails fast instead of hanging, and use jittered retries only where safe and idempotent.
5. **Staged Load Testing (1,000-3,000+ VUs):** Ramp traffic gradually (for example with `k6`, `locust`, `artillery`, or `hey`) while tracking latency (`p95` and `p99`), error rate, CPU, memory, and database saturation; fix bottlenecks iteratively.

## Infrastructure Note
- Application code alone cannot guarantee 3,000 concurrent users; actual results depend on server CPU and RAM, autoscaling or replicas, database limits, network bandwidth, and measured load-test runs.
