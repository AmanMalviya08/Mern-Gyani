# 19. What are Streams and Backpressure?

## Overview

- **Streams** let Node.js process data **piece-by-piece (in chunks)** instead of loading an entire file or payload into memory at once. This keeps memory usage low and constant (e.g., streaming a 10 GB video using only ~64 KB buffers).
- **4 Stream Types**: `Readable` (`fs.createReadStream`), `Writable` (`fs.createWriteStream`, HTTP `res`), `Duplex` (TCP sockets), and `Transform` (`zlib.createGzip`).

---

## What is Backpressure?
**Backpressure** occurs when a **Readable stream produces data faster** than a **Writable stream can consume/write it** (e.g., reading fast from SSD and writing slowly over a 3G network).

Without backpressure handling, unread chunks buffer up in RAM until the process crashes with Out-Of-Memory (OOM).

### How Node.js Handles Backpressure
1. `writable.write(chunk)` returns `false` when its internal buffer (`highWaterMark`) is full.
2. The producer should **pause** reading (`readable.pause()`) until the writable emits the `'drain'` event.
3. **`stream.pipeline()`** (or `.pipe()`) handles this automatically—and `pipeline()` also properly forwards errors and cleans up streams!

---

## Code Example

```javascript
const fs = require("fs");
const zlib = require("zlib");
const { pipeline } = require("stream/promises");

// 1. Recommended: stream.pipeline() handles backpressure + errors + cleanup automatically
async function compressFile(inputPath, outputPath) {
  await pipeline(
    fs.createReadStream(inputPath),
    zlib.createGzip(),
    fs.createWriteStream(outputPath)
  );
  console.log("Compression complete!");
}

// 2. Manual Backpressure Handling (how it works under the hood)
function copyWithManualBackpressure(src, dest) {
  const reader = fs.createReadStream(src, { highWaterMark: 16 * 1024 });
  const writer = fs.createWriteStream(dest, { highWaterMark: 16 * 1024 });

  reader.on("data", (chunk) => {
    const canContinue = writer.write(chunk);
    if (!canContinue) {
      // Writable buffer is full -> pause readable
      reader.pause();
    }
  });

  writer.on("drain", () => {
    // Buffer drained -> resume readable
    reader.resume();
  });

  reader.on("end", () => writer.end());
}
```
