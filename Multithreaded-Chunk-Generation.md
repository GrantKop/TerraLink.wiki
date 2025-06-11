# Multithreaded Chunk Generation

This page describes how **TerraLink** handles dynamic chunk generation, mesh construction, GPU uploading, and networking using a robust multithreaded architecture. The system is designed for real-time terrain streaming with minimal frame drops and maximum scalability.

---

## System Overview

The world is divided into chunks, each representing a cubic volume (16x16x16) of terrain blocks. These chunks are:

- Generated procedurally using Perlin noise and biome blending
- Meshed into vertex/index buffers using face culling
- Uploaded to the GPU by the main thread
- Streamed to/from other clients or servers over the network

### Thread Responsibilities

| Thread              | Description                                      |
|---------------------|--------------------------------------------------|
| `chunkWorkerThread` | Generates chunk terrain procedurally             |
| `meshWorkerThread`  | Builds render meshes for chunks                  |
| `managerThread`     | Detects player movement, queues generation tasks |
| `networkThread`     | Handles chunk exchange via UDP and TCP           |

---

## ThreadSafe Queues

All background tasks communicate via [[Thread Safe Queues]]:

Key queues:

- `chunkCreationQueue`
- `meshGenerationQueue`
- `meshUploadQueue`
- `chunkUploadQueue`
- `chunkSaveQueue`
- `chunkRemovalQueue`
- `meshUpdateQueue`

---

## Chunk Generation Process

1. Player moves to a new chunk → `managerThread` detects this
2. Nearby chunk positions are sorted by distance and pushed to `chunkCreationQueue`
3. `chunkWorkerThread` processes each position:
   - Loads chunk from file if it exists
   - Requests a chunk from the server (if online)
   - Otherwise, it creates a new unique chunk pointer and generates it procedurally with `Chunk::generateTerrain()`
4. Chunks are pushed to `meshGenerationQueue`

    Example early-exit optimization:
    
        if (BiomeNoise::isChunkLikelyEmpty(position)) {
            mesh.isEmpty = true;
            return;
        }

---

## Procedural Terrain Generation

Chunks use biome-aware terrain logic:

- Elevation: `BiomeNoise::generateBlendedHeight()`
- Biome blending influences block types
- Stochastic features like trees or cacti are placed randomly

Biome logic includes:

- **Deserts**: Sand, dead bushes, cacti
- **Forests**: Trees and grass generation
- **Mountains**: Elevation-based stone and snow

---

## Mesh Generation

Chunks are meshed in `meshWorkerThread()` using `Chunk::generateMesh()`. This process:

- Culls hidden faces using a lambda that queries neighbor blocks, checking if they are transparent
- Supports special models like `cross` and `covered_cross` for non-cubic block types
- Uses a cached transparency lookup for efficiency

    Transparency cache example:

        thread_local std::vector<bool> isTransparentCache;

Meshes are pushed to `meshUploadQueue`.

---

## GPU Uploading

GPU interactions only occur in the main thread. Each frame:

- `uploadChunkMeshes(int maxPerFrame)` pulls from `meshUploadQueue`
- VAO/VBO/EBO is created or updated
- Vertex attributes (position, normal, texcoord) are applied

    Attribute example:

        vao.addAttribute(0, 3, GL_FLOAT, GL_FALSE, sizeof(Vertex), offsetof(Vertex, position));

Chunks with `hasNewMesh` will have their buffers rebuilt.

---

## Chunk Networking

### Client-Server Sync

1. Client sends a `ChunkRequest` over UDP
2. Server replies with either:
   - `ChunkData` (ZSTD-compressed)
   - `ChunkNotFound` if unavailable
3. If not found, the client generates a chunk and sends it back via `ChunkGeneratedByClient`
4. If the client produces a chunk update (e.g., block placed or destroyed), it sends the new compressed chunk via `ClientChunkUpdate`

### Compression

Chunks are serialized and compressed with **ZSTD** before sending:

    size_t compressedSize = ZSTD_compress(...);

Both TCP and UDP are supported (UDP is primarily used as of now; TCP connection is made, but only used to track clients).

---

## Persistent Saving

When a chunk is removed, it’s saved to disk using:

- `saveChunkToFile()` → Writes a `.zst` file under `/chunks/`
- `loadChunkFromFile()` → Loads saved chunks when needed

Contents saved:

- Block data (`uint16_t[]`)
- Vertex buffer
- Index buffer

This enables persistent world state across sessions and servers.
The vertex and index data is saved for lightning-fast chunk loading from a world save, at the cost of each chunk being quite a bit larger on file (~20-30kb)

---

## Chunk Prioritization

Chunks are prioritized by distance to the player using:

    std::sort(offsets.begin(), offsets.end(), [](a, b) {
        return glm::length(a) < glm::length(b);
    });

This ensures chunks closer to the player load first, reducing perceived latency and improving visual stability.
All chunk queues are wiped when the player moves a chunk. This keeps the threads focused on generating the closest chunks to the player at all times.

---

## Chunk Lifecycle

### Creation Flow

    [chunkCreationQueue] → chunkWorkerThread()
                                ↓
                    [meshGenerationQueue] → meshWorkerThread()
                                                  ↓
                                       [meshUploadQueue] → main thread

### Removal

Chunks beyond view distance:

- Are enqueued to `chunkRemovalQueue` from the `managerThread`
- Saved if applicable
- GPU buffers are released

---

## Summary

This system enables:

- Efficient multithreaded terrain generation
- Real-time mesh construction and rendering
- Seamless GPU uploads with minimal stalling
- Online terrain sharing with compression
- Disk persistence and fast loading

TerraLink’s chunk system is designed for speed, scalability, and a smooth player experience — whether in single-player or multiplayer mode.
