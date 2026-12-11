# 50. How do you manage a Socket.IO connection in React and avoid duplicate listeners?

## Overview

Common mistakes with Socket.IO in React include:
- Creating `io()` **inside** a component body (opens a new connection on every re-render!).
- Attaching `socket.on("event", handler)` without calling `socket.off("event", handler)` in the `useEffect` cleanup (causes **duplicate listeners**, especially under React 18+ **StrictMode** which double-invokes effects in development).

---

## Best-Practice Pattern

1. **Create a Singleton Socket Instance** outside React components (with `autoConnect: false`), and connect/disconnect explicitly on auth/mount.
2. **Register Listeners Inside `useEffect`** and **always remove the exact handler reference** with `socket.off(event, handler)` in the cleanup function.

---

## Code Example

### 1. Singleton Socket Module (`src/lib/socket.ts`)
```ts
import { io, Socket } from "socket.io-client";

export const socket: Socket = io(import.meta.env.VITE_API_URL, {
  autoConnect: false,
  transports: ["websocket"],
});
```

### 2. React Component with Clean Listener Lifecycle
```tsx
import { useEffect, useState } from "react";
import { socket } from "../lib/socket";

export function ChatRoom({ roomId, token }: { roomId: string; token: string }) {
  const [messages, setMessages] = useState<string[]>([]);

  // Manage connection lifecycle
  useEffect(() => {
    socket.auth = { token };
    socket.connect();

    return () => {
      socket.disconnect();
    };
  }, [token]);

  // Manage room & event listeners without duplicates
  useEffect(() => {
    socket.emit("join-room", roomId);

    const handleNewMessage = (msg: string) => {
      setMessages((prev) => [...prev, msg]);
    };

    socket.on("new-message", handleNewMessage);

    // Cleanup removes ONLY this specific handler (prevents duplicates in StrictMode!)
    return () => {
      socket.emit("leave-room", roomId);
      socket.off("new-message", handleNewMessage);
    };
  }, [roomId]);

  return (
    <ul>
      {messages.map((m, i) => (
        <li key={i}>{m}</li>
      ))}
    </ul>
  );
}
```
