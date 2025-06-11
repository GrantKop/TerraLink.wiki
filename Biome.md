# Biome Struct

The `Biome` struct defines the properties, climate conditions, and terrain generation rules for a specific biome in TerraLink. Biomes are selected based on temperature, humidity, and other climate variables, and each biome provides distinct terrain shapes through procedural noise settings.

---

## Purpose

The biome system in TerraLink supports realistic and varied world generation. Biomes:

- Control how terrain is shaped and textured
- Influence block types (e.g. sand in deserts, grass in forests)
- Determine environmental blending (e.g. foliage colors, water presence)
- Enable large, blob-like biome regions with smooth transitions

---

## BiomeID

Biomes are enumerated via the `BiomeID` enum:

- _PLAINS
- _FOREST
- _DESERT
- _MOUNTAINS
- _TAIGA
- _HILLS
- _SAVANNA
- _RIVER
- _OCEAN
- _SWAMP
- _BEACH
- _MESA

These IDs are used throughout generation and rendering to identify biome regions and assign terrain rules.
(Only 5 of these IDs are currently in use)

---

## BiomeTerrain Struct

Each biome has a `BiomeTerrain` definition:

- `baseHeight` — sets the average elevation
- `octaves`, `persistence`, `lacunarity` — fractal noise parameters
- `frequency`, `amplitude` — scale and intensity of the heightmap
- `noiseOffsetX`, `noiseOffsetZ` — for spatial variation and blending

These parameters shape the biome’s terrain during height generation.

---

## Climate Fields

Each biome defines its climate envelope using:

- `minTemp`, `maxTemp` — acceptable temperature range
- `minHumidity`, `maxHumidity` — acceptable humidity range

During world generation, each block is assigned a temperature and humidity using domain-warped noise, and biomes are chosen based on the closest match.

---

## Extra Selection Variables

Additional fields used for biome matching or procedural diversity:

- `continentalness` — how far from the ocean/landmass edges this biome appears
- `erosion` — flat vs. jagged terrain shaping
- `depth` — used to bias terrain into lowlands or highlands
- `weirdness` — adds variation or exotic traits for biome uniqueness

These fields help guide biome transitions and prevent repetitive shapes.

---

## Summary

Each `Biome` struct defines:

- A unique ID and name
- Climate parameters for temperature and humidity
- A full set of procedural terrain generation values
- Additional properties for blending and matching

The biome system is designed for natural transitions and realistic diversity, with smooth per-block blending based on top N-matching biomes.
