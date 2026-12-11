# 20. When would you use `cluster`, `worker_threads`, or `child_process`?

## Overview

Because a single Node.js process runs on one CPU core, Node provides three mechanisms to scale across CPU cores or run external tasks:

| Mechanism | Architecture | Memory | Best For |
| :--- | :--- | :--- | :--- |
| **`cluster`** | Multiple Node.js **processes** sharing the same server port (master distributes connections) | Separate V8 & memory per worker; IPC via JSON | Scaling **HTTP/network servers** across all CPU cores |
| **`worker_threads`** | Multiple JS **threads** inside one Node.js process | Can share memory (`SharedArrayBuffer`) & transfer `ArrayBuffer` | **CPU-intensive JS tasks** (image processing, crypto, ML inference, heavy parsing) |
| **`child_process`** | Spawns an external **OS process** (`spawn`, `exec`, `fork`) | Completely isolated OS process | Running **external binaries/scripts** (FFmpeg, Python scripts, shell commands, Git) |

---

## Code Examples

### 1. `cluster`: Scaling an HTTP Server Across CPU Cores
```javascript
const cluster = require("cluster");
const http = require("http");
const os = require("os");

if (cluster.isPrimary) {
  const numCPUs = os.cpus().length;
  console.log(`Primary ${process.pid} spawning ${numCPUs} workers`);
  for (let i = 0; i < numCPUs; i++) cluster.fork();

  cluster.on("exit", (worker) => {
    console.log(`Worker ${worker.process.pid} died; restarting...`);
    cluster.fork();
  });
} else {
  http.createServer((req, res) => {
    res.end(`Handled by worker ${process.pid}`);
  }).listen(3000);
}
```

### 2. `worker_threads`: Offloading CPU-Heavy Work
```javascript
const { Worker, isMainThread, parentPort, workerData } = require("worker_threads");

if (isMainThread) {
  function runFibonacci(n) {
    return new Promise((resolve, reject) => {
      const worker = new Worker(__filename, { workerData: n });
      worker.on("message", resolve);
      worker.on("error", reject);
    });
  }
  runFibonacci(40).then((res) => console.log("Result:", res));
} else {
  const fib = (n) => (n <= 1 ? n : fib(n - 1) + fib(n - 2));
  parentPort.postMessage(fib(workerData));
}
```

### 3. `child_process`: Running an External Command (`spawn`)
```javascript
const { spawn } = require("child_process");

const py = spawn("python3", ["script.py", "--input", "data.csv"]);
py.stdout.on("data", (data) => console.log(`stdout: ${data}`));
py.stderr.on("data", (data) => console.error(`stderr: ${data}`));
py.on("close", (code) => console.log(`Exited with code ${code}`));
```
