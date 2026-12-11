# 27. How do you verify a Razorpay Webhook and handle duplicate events?

## Overview

Payment gateways like **Razorpay** send asynchronous webhook POST requests (`payment.captured`, `order.paid`, etc.) to notify your backend of payment status. Two things are critical:
1. **Cryptographic Signature Verification** (prove the request came from Razorpay, not an attacker).
2. **Idempotency** (handle duplicate/retried webhook deliveries safely without double-crediting the user).

---

## 1. Signature Verification
- Razorpay sends an `x-razorpay-signature` header.
- Compute **HMAC-SHA256** of the **raw request body** (not re-stringified JSON!) using your **Webhook Secret** (`RAZORPAY_WEBHOOK_SECRET`).
- Compare using `crypto.timingSafeEqual()` to prevent timing attacks.

> **Crucial Express Gotcha**: You must use `express.raw({ type: "application/json" })` on the webhook route so `req.body` is the exact raw `Buffer` bytes Razorpay signed.

---

## 2. Handling Duplicate Events (Idempotency)
Razorpay retries webhooks if your server times out or returns non-2xx. To handle duplicates safely:
- Read the unique `x-razorpay-event-id` header (or `payment.id` + `event`).
- Store processed event IDs in a **database table with a `UNIQUE` constraint** (or Redis `SET NX`) inside the same DB transaction that updates the order/payment status.
- If the event ID already exists, return `200 OK` immediately without re-processing.

---

## Code Example (Express + Razorpay Webhook)

```javascript
const express = require("express");
const crypto = require("crypto");
const router = express.Router();

// Use express.raw() on this route to preserve exact raw body bytes!
router.post(
  "/webhooks/razorpay",
  express.raw({ type: "application/json" }),
  async (req, res) => {
    const signature = req.headers["x-razorpay-signature"];
    const eventId = req.headers["x-razorpay-event-id"];
    const webhookSecret = process.env.RAZORPAY_WEBHOOK_SECRET;

    // 1. Verify HMAC-SHA256 signature on raw body
    const expectedSignature = crypto
      .createHmac("sha256", webhookSecret)
      .update(req.body) // raw Buffer
      .digest("hex");

    const isValid =
      signature &&
      expectedSignature.length === signature.length &&
      crypto.timingSafeEqual(
        Buffer.from(expectedSignature),
        Buffer.from(signature)
      );

    if (!isValid) {
      return res.status(400).send("Invalid webhook signature");
    }

    // 2. Idempotency check (e.g., insert into processed_webhooks table with UNIQUE(event_id))
    const alreadyProcessed = await db.processedWebhooks.exists({ eventId });
    if (alreadyProcessed) {
      return res.status(200).json({ status: "duplicate_ignored" });
    }

    const payload = JSON.parse(req.body.toString("utf8"));

    if (payload.event === "payment.captured") {
      const payment = payload.payload.payment.entity;
      await db.transaction(async (tx) => {
        await tx.processedWebhooks.create({ eventId });
        await tx.orders.markPaid(payment.order_id, payment.id);
      });
    }

    return res.status(200).json({ status: "ok" });
  }
);
```
