# ThreadSafe Queues

This page explains how TerraLink uses thread-safe queues to coordinate background work across multiple systems, including chunk generation, meshing, uploading, saving, and unloading, all while minimizing CPU overhead and maximizing responsiveness.

---

## Overview

`ThreadSafeQueue<T>` is a custom queue class designed to safely and efficiently pass tasks between threads in a multithreaded environment. These queues:

- Use `std::mutex` and `std::condition_variable` for synchronization
- Allow both blocking (`waitPop`) and non-blocking (`tryPop`) operations
- Support graceful shutdown (`stop()`)
- Enable bulk operations with `drain()`

By using these queues, TerraLink decouples major stages of chunk processing and prevents threads from stalling or spinning unnecessarily.

---

## Queue Responsibilities

Each system in TerraLink uses its own `ThreadSafeQueue<T>` to isolate responsibilities and maintain clean task boundaries:

| Queue Name            | Description                                            |
|------------------------|--------------------------------------------------------|
| `chunkCreationQueue`   | Stores positions of chunks that need terrain generation |
| `meshGenerationQueue`  | Holds chunks waiting to be converted into meshes        |
| `meshUpdateQueue`      | Tracks chunks that need their mesh rebuilt              |
| `meshUploadQueue`      | Buffers chunks waiting to upload mesh data to the GPU   |
| `chunkUploadQueue`     | Finalized chunks ready to enter the live world map      |
| `chunkSaveQueue`       | Chunks to serialize and write to disk                   |
| `chunkRemovalQueue`    | Tracks chunks ready to be unloaded and cleaned up       |

---

## Thread Interactions

### Chunk Generation Threads

- Use `waitPop()` to sleep until new work arrives
- Never waste CPU cycles looping or polling
- Wake instantly when the manager thread queues a chunk

### Mesh Generation Threads

- First, check `meshUpdateQueue` with `tryPop()`
- If no mesh updates, check `meshGenerationQueue`
- Sleep briefly if both are empty to yield CPU

### Main Thread (Rendering)

- Uses `tryPop()` in `uploadChunkMeshes()` for safe, non-blocking mesh uploads
- Caps uploads per frame for consistent performance

### Manager Thread

- Uses `drain()` on various queues (like during position shifts)
- Moves large batches of work efficiently between stages

---

## Why This Is Efficient

The `ThreadSafeQueue<T>` system helps achieve:

- **Zero-spin idle**: Threads sleep when idle, saving CPU time
- **Fast wakeups**: Threads resume instantly when new tasks arrive
- **No global lock contention**: Each thread works on its own stage
- **Cache-local work**: Threads handle related data (e.g., terrain → mesh) to improve memory access patterns
- **Clean shutdown**: `stop()` ensures threads wake and exit gracefully

---

## Example API

Key methods of `ThreadSafeQueue<T>`:

```cpp
void push(const T& value);        // Add item and notify a waiting thread
bool tryPop(T& value);            // Try to get item without blocking
bool waitPop(T& value);           // Block until item is available or stopped
void drain(std::vector<T>& out); // Move all items out in a single call
void stop();                      // Stop the queue and wake all waiting threads
bool empty() const;              // Check if queue is empty
```

---

## Summary

The `ThreadSafeQueue<T>` system is a core part of TerraLink's engine architecture. It enables safe, efficient communication between threads handling terrain generation, mesh processing, disk I/O, and GPU uploads.

**Key benefits:**

- **Smooth chunk streaming**: Chunks load and unload seamlessly as the player moves through the world.
- **Zero idle waste**: Threads sleep while waiting for work instead of spinning, conserving CPU resources.
- **Clear task separation**: Each stage of the pipeline (generation, meshing, uploading, saving) has its own dedicated queue, reducing contention and improving clarity.
- **Thread-safe by design**: Synchronization and locking are handled internally, keeping calling code simple and error-free.
- **Scales with hardware**: More worker threads can be added easily on systems with more cores, improving performance on high-end machines.
- **Flexible coordination**: Features like `drain()` and `stop()` allow the system to quickly re-prioritize or shut down cleanly when needed.

Together, these queues allow TerraLink to deliver a high-performance, real-time terrain system that remains responsive and stable even under heavy multithreaded workloads.

