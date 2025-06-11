# TerraLink Wiki

Welcome to the internal documentation for **TerraLink**, a procedural terrain engine built in C++ with OpenGL. TerraLink supports multithreaded terrain generation, real-time mesh streaming, and multiplayer networking using a custom UDP/TCP protocol.

This wiki serves as a detailed reference for how major systems in the engine work — useful for contributors, maintainers, and future development.

---

## What Is TerraLink?

TerraLink is a sandbox-style terrain engine where the world is built from procedurally generated chunks. It uses a modular and performance-focused architecture with separate systems for chunk generation, rendering, networking, and saving. The engine supports:
- Singleplayer (offline) mode
- Client mode for connecting to dedicated servers
- Dedicated servers with persistent terrain saves

---

## Why is TerraLink?

Around January of 2023, I began to take an interest in OpenGL and computer graphics. Over the course of the next academic year, I learned the basics of OpenGL online and through a handful of courses I took at university.

TerraLink began as a way for me to further explore computer graphics and networking. I wanted to build my own system and create something that other people could experience and use. I also wanted to better understand how real-time terrain generation works, how rendering pipelines are structured, and how data can be streamed efficiently across a network.

At the same time, I needed 5 additional elective credits to complete my degree. Turning this into a CS406 independent study project gave me the time to achieve my goal in a meaningful and structured way.

---

## Key System Documentation

### Core Systems
- [[Multithreaded Chunk Generation]]  
  How terrain chunks are generated, meshed, and uploaded using background threads and a work queue system.

- [[Networking and Chunk Streaming]]  
  Describes the client-server architecture and how chunks are requested, sent, and stored using UDP and TCP.

- [[Chunk Saving and Persistence]]  
  Explains when and how chunk data is serialized and compressed with Zstandard for permanent storage.

- [[Block and Biome Registration]]  
  Shows how block types, textures, and biome data are registered and queried during generation and rendering.

- [[Rendering Pipeline]]  
  Overview of OpenGL usage including VAO/VBO setup, shaders, transparent vs. opaque geometry, and frustum culling.

---

## Build & Install

For build instructions, dependencies, and packaging, refer to the [main README](https://github.com/GrantKop/terralink#readme) in the repository. All external libraries are managed via [vcpkg](https://github.com/microsoft/vcpkg), and common build tasks are handled by a `Makefile`.

---

## License

TerraLink is licensed under the MIT License.

---

## Author

Created by **Grant Kopczenski** as part of CS406 (Remote Procedural Terrain Generation) at Oregon State University.

## Credits

- **Textures** by *Sarah Luginbill*  
  Custom-made texture assets used for blocks in the terrain system.

- **Music** generated using [Suno AI](https://suno.com)  
  Background tracks were created with Suno’s AI music platform.

- **Sound Effects** from [Freesound.org](https://freesound.org/)  
  Various sound effects (e.g. Block placement, destruction, and walk sounds) were sourced and adapted from Freesound under Creative Commons licenses.

