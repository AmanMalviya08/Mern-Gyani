# 28. How would you scale Socket.IO across multiple servers?

## Overview

In a single-server setup, Socket.IO stores all connected sockets and rooms in memory. When you scale horizontally across multiple Node.js instances (behind a load balancer):
1. **Handshakes can break** if HTTP polling requests hit different servers.
2. **Broadcasts (`io.to("room").emit(...)`) only reach clients connected to that same server**, missing clients on other servers.

---

## Solution: 3 Key Pieces

1. **Sticky Sessions at the Load Balancer**:
   - Socket.IO's initial HTTP long-polling handshake requires multiple requests to hit the **same** server before upgrading to WebSocket (unless clients connect with `transports: ["websocket"]` only).
   - Configure NGINX / AWS ALB with sticky sessions (cookie- or IP-based).
2. **Redis Pub/Sub Adapter (`@socket.io/redis-adapter`)**:
   - Connects all Socket.IO servers to a shared Redis Pub/Sub channel.
   - When Server A calls `io.to("room1").emit("msg", data)`, the adapter publishes the event to Redis, and Servers B, C, etc. forward it to their locally connected clients in `"room1"`.
3. **Externalize Shared State**:
   - Never store room metadata, online user lists, or session state in local JS variables—store them in **Redis** (or a DB).

---

## Code Example (Socket.IO + `@socket.io/redis-adapter`)

```javascript
const { createServer } = require("http");
const { Server } = require("socket.io");
const { createClient } = require("redis");
const { createAdapter } = require("@socket.io/redis-adapter");

async function startSocketServer() {
  const httpServer = createServer();
  const io = new Server(httpServer, {
    cors: { origin: "*" },
  });

  // Create dedicated Pub and Sub Redis clients
  const pubClient = createClient({ url: process.env.REDIS_URL || "redis://localhost:6379" });
  const subClient = pubClient.duplicate();

  await Promise.all([pubClient.connect(), subClient.connect()]);

  // Attach Redis Adapter so broadcasts work across all server instances
  io.adapter(createAdapter(pubClient, subClient));

  io.on("connection", (socket) => {
    socket.on("join-room", (roomId) => {
      socket.join(roomId);
      // Reaches clients in `roomId` across ALL Node.js instances
      io.to(roomId).emit("user-joined", { socketId: socket.id });
    });
  });

  httpServer.listen(3000, () => console.log("Socket.IO node running on :3000"));
}

startSocketServer();
```
