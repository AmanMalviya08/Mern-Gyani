# 25. You reduced API latency by 60%. How did you measure it, and what did you change?

## Overview

In system/backend interviews, this question tests whether you **measure before optimizing** (avoiding guesswork) and apply targeted backend fixes.

---

## 1. How to Measure Latency Properly

- **Percentiles, Not Just Averages**: Track **p50 (median)**, **p95**, and **p99** latency (averages hide tail-latency spikes).
- **Tools**:
  - **APM / Tracing**: OpenTelemetry, Datadog, or Jaeger to break down time spent in middleware, DB queries, external HTTP calls, and serialization.
  - **Load Testing**: `autocannon`, `k6`, or `wrk` before and after each change under realistic concurrency.
  - **Database Profiling**: `EXPLAIN ANALYZE` (PostgreSQL) or `.explain("executionStats")` (MongoDB) to spot sequential scans.
  - **Node.js Profiling**: `perf_hooks` (`performance.now()`), `clinic flame` for CPU/event-loop lag.

---

## 2. High-Impact Optimizations That Cut Latency by 60%+

1. **Eliminated N+1 Queries**: Replaced loops of individual DB queries with a single `JOIN` or `$in` / `WHERE id IN (...)` batch query.
2. **Added Composite Database Indexes**: Turned full collection/table scans (`COLLSCAN`/`Seq Scan`) into index-only scans.
3. **Parallelized Independent Async Calls**: Switched sequential `await` calls to `Promise.all([...])`.
4. **Redis Caching (Cache-Aside)**: Cached hot read endpoints (with TTL + invalidation on write) to drop DB roundtrips from ~40ms to ~2ms.
5. **Connection Pooling & Payload Reduction**: Reused DB/HTTP keep-alive connections, used `.lean()` / column projections (`SELECT id, name`), and enabled `compression` (gzip/brotli).

---

## Code Example (Before vs. After Optimization)

```javascript
// BEFORE: Sequential calls + N+1 query + full document fetch (~250ms)
async function getDashboardSlow(userId) {
  const user = await db.users.findById(userId);
  const orders = await db.orders.find({ userId }); // Sequential!

  for (const order of orders) {
    order.product = await db.products.findById(order.productId); // N+1!
  }
  return { user, orders };
}

// AFTER: Redis cache + Parallel queries + Batch lookup + Projection (~40ms)
async function getDashboardFast(userId, redis) {
  const cacheKey = `dashboard:${userId}`;
  const cached = await redis.get(cacheKey);
  if (cached) return JSON.parse(cached);

  const [user, orders] = await Promise.all([
    db.users.findById(userId).select("name email").lean(),
    db.orders.find({ userId }).select("id productId total").lean(),
  ]);

  const productIds = [...new Set(orders.map((o) => o.productId))];
  const products = await db.products
    .find({ _id: { $in: productIds } })
    .select("name price")
    .lean();

  const productMap = new Map(products.map((p) => [String(p._id), p]));
  for (const order of orders) {
    order.product = productMap.get(String(order.productId));
  }

  const result = { user, orders };
  await redis.set(cacheKey, JSON.stringify(result), "EX", 60); // 60s TTL
  return result;
}
```
