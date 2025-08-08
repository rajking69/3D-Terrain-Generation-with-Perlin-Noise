### Procedural-Terrain-Generator-OpenGL
Procedural terrain generator using OpenGL 4.1 tessellation in modern C++. Includes water with reflection/refraction, shadows, HDR, bloom, skybox and on-screen stats. The app is built on top of a custom reusable engine located in `src/engine`.

Demo: [YouTube video](https://www.youtube.com/watch?v=KDmZJgTf-HE)

![Terrain with water reflection](screenshots/terrain2.jpg)

### Features
- **Tessellated terrain**: Heightmap-driven displacement in tessellation evaluation shader with distance-based LOD.
- **Procedural heightmap**: Multiple presets using Perlin noise and smooth noise. CPU-side normal map generation via Sobel for efficiency.
- **Water rendering**: DuDv distortion, normal mapping, reflection and refraction via off-screen framebuffers and clip planes.
- **Lighting & shadows**: Point light with shadow pass for terrain; configurable shadow map size.
- **Post-processing**: HDR, bloom, compositing, and FPS readout via font rendering (FreeType).
- **Skybox**: Cubemap-based sky.

### Tech stack
- C++17
- OpenGL 4.1 core profile
- Dependencies: GLEW, GLFW, GLM, Assimp, FreeType, stb_image

### Project layout
- `src/engine`: Reusable rendering engine (buffers, cameras, effects, renderables, scene graph, windowing)
- `src/generator`: Terrain demo application (`main.cpp`, `TerrainApp.*`)
- `build/`: Runtime output directory with binaries, shaders, textures, fonts and `config.json`
- `include/`: Third-party single-header includes (e.g., `stb_image.h`)
- `screenshots/`: Project screenshots

### How it works (high level)
- The CPU generates a 2D heightmap (noise) and derives a normal map with a Sobel-based converter.
- The GPU tessellates a base mesh; the tessellation evaluation shader displaces vertices by the heightmap; the fragment shader shades using the normal map.
- Water is rendered by rendering the scene to reflection and refraction framebuffers with appropriate clip planes, then sampling in the water shader with DuDv distortion.

### Build and run
Requirements: GPU and drivers supporting OpenGL 4.1.

Assets and config are referenced via relative paths (e.g., `shaders/...`, `textures/...`, `fonts/...`, `config.json`). Run the executable with the working directory set to `build/` (default when built by CMake here).

- Windows (MinGW, quick start)
  1) Install dependencies (e.g., via vcpkg) or place required DLLs alongside the EXE.
  2) Run `comp.bat` or:
     ```bat
     cmake -G "MinGW Makefiles" .
     mingw32-make
     ```
  3) Run: `build\terrain.exe` (ensure `build/` contains `shaders/`, `textures/`, `fonts/`, and `config.json`).

- Windows (CMake + vcpkg, MinGW or MSVC)
  1) Install vcpkg and integrate the toolchain.
  2) Install packages: `vcpkg install glew glfw3 glm assimp freetype`
  3) Configure and build:
     ```powershell
     cmake -S . -B out/build -DCMAKE_TOOLCHAIN_FILE="<path-to-vcpkg>\scripts\buildsystems\vcpkg.cmake" -DCMAKE_BUILD_TYPE=Release
     cmake --build out/build --config Release
     ```
     Binaries will still be emitted into `build/` due to `CMAKE_RUNTIME_OUTPUT_DIRECTORY`.

- Visual Studio (MSVC)
  - Open a Developer PowerShell and run CMake with the VS generator (optionally with the vcpkg toolchain):
    ```powershell
    cmake -S . -B out/msvc -G "Visual Studio 17 2022" -A x64 -DCMAKE_TOOLCHAIN_FILE="<path-to-vcpkg>\scripts\buildsystems\vcpkg.cmake"
    cmake --build out/msvc --config Release
    ```

Notes
- Ensure GLEW, GLFW, GLM, Assimp, FreeType are discoverable by CMake (`find_package(...)`). vcpkg is the simplest route on Windows.
- If shaders or textures are not found at runtime, verify you are running from `build/` so relative paths resolve.

### Controls
```
Mouse           Rotate camera
W A S D         Move (forward/left/back/right)
P / O           Polygon wireframe on / off
Y / T           Increase / decrease tessellation level
C / Z           Shadows on / off
M / N           Water on / off
= / -           Increase / decrease terrain height scale
1 2 3 4 5       Perlin presets (plain, lowlands, highlands, little mountains, mountains)
6 7 8 9 0       Smooth noise (256, 128, 64, 32, 16)
ESC             Exit
```

### Configuration (`build/config.json`)
The engine reads `config.json` from the working directory (default: `build/`). Example:
```json
{
  "windowWidth": 1920,
  "windowHeight": 1080,
  "shadowSize": 2048,
  "samples": 8,
  "cameraPitch": 0,
  "cameraYaw": -90,
  "cameraSpeed": 7,
  "cameraSensitivity": 0.1,
  "cameraFov": 45,
  "cameraFar": 1000,
  "cameraNear": 0.05,
  "shadowFar": 500,
  "anisotropy": 8
}
```

### License
See `LICENSE`.

### Credits
- Core application and engine by Stan Fortoński. The app is based on the author’s 3D engine: `3D-Engine-OpenGL-4`.
- Libraries: `GLEW`, `GLFW`, `GLM`, `Assimp`, `FreeType`, `stb_image`.

### Screenshots
![Terrain 1](screenshots/terrain1.jpg)
![Terrain 3](screenshots/terrain3.jpg)
![Terrain 4](screenshots/terrain4.jpg)
![Terrain 5](screenshots/terrain5.jpg)
![Terrain 6](screenshots/terrain6.jpg)
![Terrain 7](screenshots/terrain7.jpg)
![Terrain 8](screenshots/terrain8.jpg)
![Water 1](screenshots/water1.jpg)
![Water 2](screenshots/water2.jpg)

