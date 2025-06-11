# Rendering Pipeline

This page documents TerraLink's real-time rendering system, including frame processing, chunk rendering, UI overlay, and shader management. The pipeline is built around modern OpenGL with VAOs, shaders, and texture atlases.

---

## Game Loop Structure

The `Game::gameLoop()` function drives the rendering pipeline:

1. Compute `deltaTime`
2. Clear color and depth buffers
3. Call `tick()` to handle simulation and logic
4. Call `render()` to draw the 3D world
5. Call `renderUI()` for on-screen HUD
6. Swap buffers and poll input

This loop runs until the GLFW window is closed.

---

## Frame Update (`tick()`)

Each frame, `tick()` handles:

- Uploading a fixed number of chunk meshes (`uploadChunkMeshes(15)`)
- Unloading distant chunks from memory
- Uploading chunks to the in-game map system (if applicable)

This keeps the world state and rendering synced with player movement.

---

## World Rendering (`render()`)

The 3D world is rendered chunk by chunk:

- Uses `shaderProgram` (Default [[Shader]] object for all blocks)
- Applies camera matrix and camera position uniforms
- Binds the block atlas texture
- Iterates over all active chunks
- For each chunk:
  - Checks that the mesh is uploaded and valid
  - Binds the chunk’s VAO
  - Draws the chunk using `glDrawElements`

The result is a real-time, block-based 3D world rendered from chunk mesh data.

---

## Chunk Mesh Format

Each chunk mesh contains:

- A VAO (`VertexArrayObject`)
- Vertex buffer (`std::vector<Vertex>`)
- Index buffer (`std::vector<GLuint>`)

These buffers are uploaded once per chunk and reused every frame until the chunk is destroyed or rebuilt.

---

## Shader Setup

### Block Shader

- Loaded from `shaders/block.vert` and `block.frag`
- Uniforms include:
  - `cameraMatrix`
  - `camPos`
  - `lightDir`, `lightColor`
  - `fogColor`, `fogDensity`
  - `foliageColor`

### UI Shader

- Renders the crosshair using `shaders/ui.vert` and `ui.frag`
- Uses an orthographic projection

### Wireframe Shader

- Used to draw an outline around the currently highlighted block
- Uses a lightweight vertex+fragment shader pair

---

## UI Rendering (`renderUI()`)

The crosshair is rendered in screen space:

- Uses orthographic projection
- Scales with window height
- Draws a 2D textured quad in the center of the screen
- Disables depth test and enables blending for transparency

This function is frame-rate independent and does not interfere with 3D rendering.

---

## Block Outline

When the player is looking at a solid block:

- `renderBlockOutline()` draws a wireframe box around it
- Uses a cube VAO with `GL_LINES`
- Slightly expands and offsets the box to avoid z-fighting
- Applies the full MVP matrix from the player's camera

This helps players precisely target blocks for breaking or placing.

---

## Audio Integration

During `loadAssets()` and `render()`, the audio manager:

- Initializes music and sound
- Loads music tracks from disk
- Updates active sources each frame (`AudioManager::update(deltaTime)`)

---

## Summary

TerraLink’s rendering system combines:

- Efficient VAO-based chunk drawing
- Cross-platform OpenGL shaders
- Real-time camera-driven rendering
- Scalable fog, lighting, and biome-specific visuals
- Modular UI and debug visuals

It runs smoothly within a centralized game loop, with all assets and rendering logic initialized in `Game::init()` and torn down cleanly in `Game::shutdown()`.
