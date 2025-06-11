# TerraLink Wiki

Welcome to the internal documentation for **TerraLink**, a procedural terrain engine built in C++ with OpenGL. TerraLink supports multithreaded terrain generation, real-time mesh streaming, and multiplayer networking using a custom UDP/TCP protocol.

This wiki serves as a detailed reference for how major systems in the engine work, if anyone is interested

## What Is TerraLink?

TerraLink is a sandbox-style terrain engine where the world is built from procedurally generated chunks. It uses a modular and performance-focused architecture with separate systems for chunk generation, rendering, networking, and saving. The engine supports:
- Singleplayer (offline) mode
- Client mode for connecting to dedicated servers
- Dedicated servers with persistent terrain saves

## Why is TerraLink?

Around January of 2023, I began to take an interest in OpenGL and computer graphics. Over the course of the next academic year, I learned the basics of OpenGL online and through a handful of courses I took at university.

TerraLink began as a way for me to further explore computer graphics and networking. I wanted to build my own system and create something that other people could experience and use. I also wanted to better understand how real-time terrain generation works, how rendering pipelines are structured, and how data can be streamed efficiently across a network.

At the same time, I needed 5 additional elective credits to complete my degree. Turning this into a CS406 independent study project gave me the time to achieve my goal in a meaningful and structured way.

### Original Project Proposal
Attached here is the original proposal I submitted to the university, outlining what I planned to complete within 10 weeks. As of now, I have taken about 12 weeks (2 weeks of prep before the term) and around ~350-400 hours total on this project.

- [CS406 Project Proposal - Grant Kopczenski.pdf](https://github.com/user-attachments/files/20683517/CS406.Project.Proposal.-.Grant.Kopczenski.pdf)

---

## Key System Documentation

### Core Systems
- [[Multithreaded Chunk Generation]]  
  How terrain chunks are generated, meshed, and uploaded using background threads and a work queue system.

- [[Networking and Chunk Streaming]]  
  Describes the client-server architecture and how chunks are requested, sent, and stored using UDP.

- [[Block and Biome Registration]]  
  Shows how block types, textures, and biome data are registered and queried during generation and rendering.

- [[Rendering Pipeline]]  
  Overview of OpenGL and OpenAL usage, including VAO/VBO setup, shaders, and music and sound initialization.

### Important Classes, Objects, and Structs
- [[Thread Safe Queues]]
A lightweight, blocking work queue used throughout the engine to safely coordinate work between background threads (e.g., for chunk generation, mesh upload, and saving). Prevents contention and keeps threads efficient.

- [[Shader]]
Wraps OpenGL shader compilation and program linking. Used to set uniforms like lighting, fog, camera matrices, and more. Includes methods like `use()`, `setUniform()`, and `deleteShader()`.

- [[Chunk]]
Represents a chunk of the world grid. Holds block data (`std::array<uint16_t, CHUNK_VOLUME>`), mesh data (vertex/index buffers), and OpenGL resources (VAO). Each chunk has a position, upload state, and generation status.

- [[Player]]
Stores player state, including position, movement, camera, and input. Handles player physics, collision detection, and interaction with the world. Also responsible for generating and following the camera matrix used for rendering.

- [[Biome]]
Represents the environmental parameters for a region of terrain. Includes attributes like temperature, humidity, height noise settings, and default block types for the surface and underground layers. Used during terrain generation to blend terrain features based on climate.

---

## Build & Install

For build instructions, dependencies, and packaging, refer to the main [README](https://github.com/GrantKop/terralink#readme) in the repository. All external libraries are managed via [vcpkg](https://github.com/microsoft/vcpkg), and common build tasks are handled by a [Makefile](https://github.com/GrantKop/TerraLink/blob/main/Makefile).

**--OR--**
Here is the installer for the [Latest Release](https://github.com/GrantKop/TerraLink/releases/tag/v0.6.0-alpha)

---

## Author

Created by **Grant Kopczenski** as part of CS406 Projects (Remote Procedural Terrain Generation) at Oregon State University.

## Credits

- **Textures** by *Sarah Luginbill*  
  Custom-made texture assets used for blocks in the terrain system.

- **Music** generated using [Suno AI](https://suno.com)  
  Background tracks were created with Suno’s AI music platform.

- **Sound Effects** from [Freesound.org](https://freesound.org/)  
  Various sound effects (e.g. Block placement, destruction, and walk sounds) were sourced and adapted from Freesound under Creative Commons licenses.

## License

TerraLink is licensed under the MIT License. You can read more [here](https://github.com/GrantKop/TerraLink/blob/main/LICENSE)

