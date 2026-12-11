# 16. How does Node.js handle many requests on a single thread?

## Overview

Node.js runs JavaScript on a **single main thread** (using the V8 engine), yet it can handle tens of thousands of concurrent connections using **non-blocking, asynchronous I/O** powered by **libuv** and the **Event Loop**.

---

## How It Works Under the Hood

1. **Single JS Thread**: Incoming requests are received by the main thread without spawning a new OS thread per request (unlike traditional thread-per-request servers).
2. **Offloading I/O to the OS / libuv**:
   - **Network I/O (HTTP, TCP sockets, DNS)** uses OS-level non-blocking kernel primitives (`epoll` on Linux, `kqueue` on macOS, `IOCP` on Windows)—no extra threads needed.
   - **Blocking operations** (File System `fs`, `crypto` hashing, `zlib` compression, `dns.lookup`) are offloaded to **libuv's thread pool** (default size: 4 threads, configurable via `UV_THREADPOOL_SIZE`).
3. **Event Loop Callbacks**: Once an I/O operation finishes, its callback is queued. The Event Loop picks it up when the Call Stack is empty and executes it on the main thread.

### Important Caveat: CPU-Bound Tasks
Because JS runs on one thread, heavy synchronous CPU work (e.g., large JSON parsing, image processing, tight loops) **blocks the event loop** for all other users. Offload CPU-heavy work to **Worker Threads** or separate microservices.

---

## Code Example (Non-Blocking vs Blocking)

```javascript
const fs = require("fs");
const http = require("http");

const server = http.createServer((req, res) => {
  if (req.url === "/async") {
    // Non-blocking: libuv handles file read in background; main thread stays free
    fs.readFile(__filename, "utf8", (err, data) => {
      if (err) {
        res.writeHead(500);
        return res.end("Error");
      }
      res.writeHead(200, { "Content-Type": "text/plain" });
      res.end(`Async read ${data.length} bytes`);
    });
  } else if (req.url === "/blocking") {
    // BAD: Blocks the entire event loop for ALL concurrent users!
    const start = Date.now();
    while (Date.now() - start < 3000) {} // 3s CPU block
    res.end("Blocked for 3s");
  } else {
    res.end("Fast response!");
  }
});

server.listen(3000, () => console.log("Server listening on :3000"));
```
