# 26. How did your Seat-Locking System prevent two users from booking the same seat?

## Overview

When two users click "Book Seat A1" at the exact same millisecond, naive `SELECT` -> `UPDATE` logic causes a **race condition (double booking)**. A production seat-locking system combines **atomic distributed locks (Redis)** for short-term holds during checkout with **database-level constraints/transactions** as the final source of truth.

---

## Two-Layer Defense Architecture

### Layer 1: Temporary Hold with Atomic Redis Lock (During Checkout)
- Use Redis `SET key value NX EX ttl` (**`NX`** = only set if key does not exist; **`EX`** = auto-expire after e.g. 5–10 minutes if user abandons checkout).
- Because Redis executes commands single-threadedly, `SET ... NX` is **100% atomic**: only **one** user wins the lock; the second user immediately gets `null` ("Seat currently held").
- Store the `userId` as the lock value and use a **Lua script** when releasing/extending so User B can never accidentally release User A's lock.

### Layer 2: Database Transaction + Unique Constraint / Optimistic Locking (On Payment Confirmation)
- Even if Redis expires or fails over, the database enforces correctness:
  - **Unique Partial Index** (PostgreSQL): `CREATE UNIQUE INDEX uniq_booked_seat ON bookings (show_id, seat_id) WHERE status = 'CONFIRMED';`
  - Or **Optimistic Locking** (`version` column) / **Pessimistic Locking** (`SELECT ... FOR UPDATE`).

---

## Code Example (Redis Atomic Lock + Safe Lua Release)

```javascript
const Redis = require("ioredis");
const redis = new Redis();

// 1. Acquire temporary seat lock (5-minute checkout window)
async function lockSeat(showId, seatId, userId, ttlSeconds = 300) {
  const lockKey = `seat_lock:${showId}:${seatId}`;

  // Atomic: sets ONLY if key doesn't exist, with auto-expiration
  const acquired = await redis.set(lockKey, userId, "EX", ttlSeconds, "NX");
  if (!acquired) {
    return { locked: false, message: "Seat is already held by another user." };
  }
  return { locked: true, expiresIn: ttlSeconds };
}

// 2. Safely release lock ONLY if owned by the same user (atomic Lua script)
const RELEASE_LOCK_LUA = `
  if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
  else
    return 0
  end
`;

async function releaseSeatLock(showId, seatId, userId) {
  const lockKey = `seat_lock:${showId}:${seatId}`;
  const released = await redis.eval(RELEASE_LOCK_LUA, 1, lockKey, userId);
  return released === 1;
}
```
