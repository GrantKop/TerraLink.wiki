# Shader Class

The `Shader` class is a foundational utility in TerraLink used to manage OpenGL shaders. It handles shader loading, compilation, linking, and uniform updates, making it easier to use GLSL programs without verbose OpenGL boilerplate.

---

## Purpose

The shader system enables dynamic, real-time rendering by:

- Compiling GLSL vertex and fragment shaders from a file
- Linking them into a single shader program
- Binding the active shader during rendering
- Setting uniform values such as transformation matrices, lighting, fog, and more

This class is used for rendering terrain, UI overlays, wireframe outlines, and other visual effects.

---

## Constructor

```cpp
Shader(const std::string& vertexShaderPath,
       const std::string& fragmentShaderPath,
       std::string geometryShaderPath = "");
```

- Loads and compiles shaders from disk  
- Links them into a GPU program  
- Optionally accepts a geometry shader path (currently unused)  
- If compilation fails, shader `ID` is set to `0`

---

## Key Methods

### Shader Control

- **use()**  
  Activates the shader program for rendering.

- **deleteShader()**  
  Deletes the shader program from GPU memory.

---

### Matrix Uniforms

- **setMat4(name, mat)** – sets a mat4 uniform
- **setMat3(name, mat)** – sets a mat3 uniform
- **setUniform4(name, mat4)** – alias for setMat4
- **setUniform3(name, mat3)** – alias for setMat3

---

### Vector Uniforms

- **setVec4(name, vec4)** – sets a vec4 uniform
- **setVec3(name, vec3)** – sets a vec3 uniform
- **setUniform4(name, vec4)** – alias
- **setUniform3(name, vec3)** – alias

---

### Scalar Uniforms

- **setFloat(name, float)** – sets a float uniform
- **setInt(name, int)** – sets an int uniform
- **setUniform1b(name, bool)** – sets a boolean flag as int

---

## Internal Helpers

### readFile()

Reads the entire contents of a GLSL shader file from disk.

### genShader()

Compiles a single shader (vertex or fragment) from source.

### genShaderProgram()

Links a vertex + fragment shader pair into a working GPU shader program. Also deletes the intermediate shader objects after linking.

---

## Example Usage

- Load block rendering shader from file  
- Activate it  
- Set camera and lighting uniforms

Used every frame during world rendering, UI rendering, and block outline pass.

---

## Summary

The `Shader` class provides a clean, reusable interface for GPU shader programs. It supports:

- Easy GLSL loading and error logging
- Uniform binding for camera, lighting, fog, and texture state
- Centralized control of all shader-based rendering in TerraLink

This class powers all graphical output in the engine — from terrain to HUD to debug outlines.
