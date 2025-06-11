# Block and Biome Registration

This page explains how TerraLink defines and registers custom blocks and biomes using JSON configuration files, C++ registries, and an automatic texture atlas builder.

---

## Block Registration

All blocks in TerraLink are registered using the `BlockRegister` system. This system loads block definitions from JSON files, parses their properties and models, and stores them as instances of the `Block` class.

### Block Properties

Each block is defined by:

- **Name / Type**: Identified by string (e.g., `"stone"`)
- **Model**: Determines how the block is rendered
  - `"block_full"`: Cube with identical or side-based textures
  - `"cross"`: X-shaped transparent models (e.g., grass and flowers)
  - `"covered_cross"`: Cross model embedded inside 2 additional slanted faces, used for the dead bush
- **Textures**: A mapping of face names to texture names
- **Solid / Transparent / Air**: Flags for collision and rendering behavior

---

### Example Block JSON

```json
{
  "model": "block_full",
  "block_type": "stone",
  "solid": true,
  "transparent": false,
  "textures": {
    "all": "stone"
  }
}
```

---

## How Block Registration Works

Block registration is handled by the `BlockRegister` class, which loads block definitions from JSON files and links them to GPU-ready data like models and textures.

### Registration Steps

1. **Initialization**  
   `BlockRegister::loadBlocks()` is called during game startup to begin loading all blocks.

2. **Block Map Parsing**  
   It iterates over all JSON files in the block registry directory and parses them using `nlohmann::json`.

3. **Property Assignment**  
   For each block:
   - Reads metadata: `block_type`, `model`, `solid`, `transparent`, etc.
   - Stores textures and state names
   - Assigns a unique ID from the `BLOCKTYPE` enum

4. **Model Linking**  
   The block is linked to its rendering model via `linkModelToBlock()` which dispatches to:
   - `link_block_full()`
   - `link_cross()`
   - `link_covered_cross()`
   - etc.

5. **Index Mapping**  
   The block is added to:
   - `blocks` vector
   - `nameToIndexMap` for fast lookup by name

---

## Texture Atlas Generation

The `Atlas` class builds a unified OpenGL texture from all individual block textures. This minimizes texture binds and improves performance.

### Process Overview

1. **Texture Scanning**  
   Loads all `.png` files in the texture directory using `stb_image`.

2. **Atlas Size Calculation**  
   `Atlas::findLargestAtlas()` determines the smallest power-of-two square (e.g., 512x512) that can fit all textures.

3. **Texture Packing**  
   Textures are copied into grid slots in a larger buffer. Each texture is assigned an `(x, y)` atlas coordinate.

4. **Texture Map Creation**  
   A map is created:  
   `"texture_name" → (atlasX, atlasY)`

5. **OpenGL Upload**  
   The packed texture buffer is uploaded as a `Texture` object.

---

## Linking Atlas to Blocks

Once the atlas is built, `Atlas::linkBlocksToAtlas()` associates atlas UV coordinates with each block’s model.

- Uses `textureMap` to find UV offsets for each named texture
- Applies correct UVs per face for `block_full`, `cross`, `covered_cross`, etc.
- Each block’s model gets its final GPU-ready vertex data

This step ensures that all blocks share a single texture efficiently, with correct UV mapping.

---

## Biome Registration

Biome data is stored in a static registry defined in `BiomeRegistry`.

### Accessing Biomes

Each biome is represented as a [[Biome]] struct with attributes like name, temperature, and terrain settings.

Access functions:

```cpp
const Biome& BiomeRegistry::getBiome(int biomeID);
const std::array<Biome, NUM_BIOMES>& BiomeRegistry::getAllBiomes();
```

---

### Biome Properties

Each biome in TerraLink is defined using a fixed set of parameters stored in a `Biome` struct. These properties control both the visual appearance and the terrain shape of regions where that biome appears.

**Key biome attributes:**

- **Name**: Human-readable name (e.g., `"plains"`, `"desert"`, `"taiga"`)
- **Height Noise Parameters**: Controls terrain elevation and roughness
- **Temperature / Humidity**: Used in climate-based biome selection
- **Block Types**: Defines which blocks appear on the surface, underground, or at depth

These properties are used during chunk generation to influence:

- Surface block placement (e.g., grass, sand, snow)
- Elevation variation (flat vs mountainous)
- Biome blending and transitions based on climate maps

---

## Summary

The block and biome registration system in TerraLink is designed for flexibility and performance:

- **Data-driven** — Blocks and biomes are loaded from JSON and structs, allowing easy expansion
- **Atlas-optimized** — Textures are packed into a single GPU-efficient atlas
- **Model-flexible** — Supports block types like crosses, ores, and custom faces
- **Biome-aware** — Terrain generation is influenced by climate, elevation, and biome blending

This system forms the foundation for scalable, rich terrain rendering with minimal runtime overhead.
