# Chunk Class

The `Chunk` class is the central data structure for storing and rendering a section of the TerraLink world. It contains block data, mesh data, position, and methods for generating terrain and mesh geometry.

---

## Purpose

Chunks are fixed-size volumes (16×16×16) that form the building blocks of TerraLink’s world. Each chunk manages:

- Block data in a local array
- Its position in world space
- A `ChunkMesh` object used for rendering
- Methods for terrain generation and mesh creation
- Thread-safe flags and buffers for GPU upload

Chunks are created, updated, and destroyed dynamically as the player moves through the world.

---

## Block Storage

Each chunk holds a 1D array of `uint16_t` block IDs:

- `blocks = std::array<uint16_t, CHUNK_VOLUME>`
- Volume is defined as `(CHUNK_SIZE + 2)^3` to allow for neighbor sampling during mesh generation

Block IDs map to entries in the `BlockRegister`.

---

## Key Methods

- `generateTerrain()` – populates block data procedurally based on noise and biome
- `generateMesh(vertices, indices, getBlockIDFromNeighbor)` – generates visible faces
- `getBlockID(x, y, z)` – reads a block ID safely
- `setBlockID(x, y, z, blockID)` – updates a block value
- `makeSavableCopy()` – returns a `SavableChunk` used for disk persistence

Also includes helpers like `addBlockFaceMesh()`, `addCrossMesh()`, and `addCoveredCrossMesh()` for building different block models into the vertex buffer.

---

## ChunkPosition

The `ChunkPosition` struct uniquely identifies a chunk’s grid location using (x, y, z) coordinates.

- Used as the key in hash maps that store loaded chunks
- Implements `operator==` and a custom `std::hash<ChunkPosition>` for use in `unordered_map`

Example: chunk at world grid (4, 0, -2) has `ChunkPosition{4, 0, -2}`.

---

## ChunkMesh

Each `Chunk` owns a `ChunkMesh` object, which stores everything needed for rendering:

- `VertexArrayObject VAO` – bound during draw calls
- `std::vector<Vertex> vertices` – raw mesh data
- `std::vector<GLuint> indices` – element buffer data

Also includes flags for thread-safe rendering:

- `isUploaded` – true if sent to GPU
- `needsUpdate` – true if mesh should be regenerated
- `isEmpty` – true if no blocks are visible
- `hasNewMesh` – atomic flag for async detection of new mesh data

There is also a pair of staging buffers (`stagingVertices` and `stagingIndices`) used for thread-safe background mesh generation.

---

## SavableChunk

When a chunk is unloaded or saved to disk, its data is packed into a `SavableChunk`:

- Stores position, block data, and optionally mesh data
- Serialized using compression and stored on disk
- Can be reconstructed into a full `Chunk` later

---

## Thread Integration

Chunks are generated and meshed on background threads. When a chunk is ready:

- Block generation is queued in a `ThreadSafeQueue<ChunkPosition>`
- Mesh generation and upload are deferred until flagged
- Final VAO upload happens on the main thread for OpenGL safety

---

## Summary

The `Chunk` class is the core unit of terrain logic and rendering. It handles:

- Procedural generation of terrain and blocks
- Generation of renderable mesh data
- Uploading geometry to the GPU
- Providing a lightweight, savable form
- Tracking status across multiple threads

Combined with `ChunkMesh` and `ChunkPosition`, this system provides fast, modular terrain streaming.
