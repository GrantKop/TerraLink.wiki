# Player Class

The `Player` class manages the player’s movement, physics, camera, and interaction with the world. It is the central interface for all client-side player behavior, including block placement, flying, walking, jumping, and updating the camera.

---

## Purpose

The `Player` class represents a single client-controlled character in TerraLink. It is responsible for:

- Tracking position and velocity
- Handling physics-based or free-fly movement
- Updating the player’s camera
- Interacting with blocks (placing, breaking, selecting)
- Triggering sound effects like footsteps

The class is singleton-based, with `Player::setInstance()` and `Player::instance()` used to access the global player object.

---

## Key Features

- `glm::vec3 playerPosition` – the current position of the player’s base
- `Camera camera` – used for rendering view and mouse look
- `selectedBlockID` – the currently selected block for placement
- `moveWithCollision()` – moves the player while checking for collisions with blocks
- `update()` – per-frame update logic including gravity, jump control, and input
- `getHighlightedBlock()` – the block the player is currently looking at (via raycast)

---

## Movement Modes

The player can switch between:

- **Walk mode** (`gameMode = 0`)  
  Uses AABB collision with blocks, jump logic, sprinting, and gravity

- **Fly mode** (`gameMode = 1`)  
  No collision; free directional camera control with vertical motion

Switching is handled with the `N` key.

---

## Camera Control

The player owns a `Camera` object that handles:

- Orientation via mouse look
- Position updates during fly mode
- Perspective updates (FOV zoom when sprinting)

---

## Physics Parameters

- `verticalVelocity` – Y velocity used for jumping or falling
- `acceleration`, `jumpSpeed`, `jumpCooldown` – determine movement responsiveness
- `onGround` – tracks whether the player is touching the ground
- `distanceSinceLastStep` – used to trigger walk sounds at intervals

---

## Interaction and Input

- Left click breaks the targeted block
- Right click places the selected block if not intersect with the player
- Middle click picks the block being looked at
- Scroll wheel cycles through block types
- ESC unlocks the mouse; clicking again re-locks it

All interactions are raycast-based using the player’s camera and passed through the `World` API.

---

## World Awareness

- `getChunkPosition()` returns the current chunk the player is in
- `syncViewDistance(int)` updates fog and render settings from the server
- Movement checks for collision using `World::collidesWithBlockAABB()`
- Interactions go through `World::getBlockIDAtWorldPosition()` and `World::setBlockAtWorldPosition()`

---

## Audio Integration

Footstep sounds play based on terrain underfoot and stride length, triggered in `update()` when walking on solid ground. Block break and place sounds use:

- `AudioManager::playBlockSound(type, position, cameraPosition, "break")`

---

## Block Targeting

Using `Camera::raycastToBlock()`, the player can detect which block is under their crosshair. This is stored in:

- `std::optional<glm::ivec3> highlightedBlock`
- `glm::ivec3 highlightedNormal`

These are used for placing blocks on the correct adjacent face.

---

## Summary

The `Player` class encapsulates all logic and data needed to represent a moving player in the world, including:

- AABB collision movement and jump physics
- Fly camera support
- Fog and FOV syncing
- Full block interaction system
- Sound effects for footsteps and block changes

It is accessed globally via `Player::instance()` and updated once per frame by the main loop.
