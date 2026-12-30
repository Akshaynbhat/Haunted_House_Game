# 🏚️ The Last Lantern: 3D Haunted House

A first-person 3D horror game developed in **C++ with OpenGL, GLU and GLUT/FreeGLUT** as an individual Computer Graphics project.

## 📌 Project Overview

Explore Blackwood Manor with a flashlight, solve tasks and escape the ghosts across three chapters. Watch your **sanity**, **battery** and **stamina**: a chapter is lost if your sanity reaches zero, or if the Chapter III timer runs out.

## 🗺️ Chapters

| Chapter | Goal | Challenge |
|---|---|---|
| I: Blackwood Manor | Find 3 golden keys and escape through the iron gate | 1 patrolling ghost |
| II: The Forgotten Wing | Complete 5 room trials, collect 3 sigils, break the ritual and escape | 2 hunting ghosts and hidden floor traps |
| III: The Heart of Blackwood | Repeat the Chapter II tasks within 7 minutes | 2 hunters, the Watcher (moves only when unseen), blackouts and no map |

In Chapters II and III, ghosts hold still for 8 seconds at the start and after each solved trial. After a hit, they fall back and wait for 6 seconds.

## ✨ Features

**Gameplay**
- Flashlight that pushes ghosts back, and a UV scanner that reveals hidden clues
- Battery pickups, sprinting and collision detection
- Checklist showing finished and remaining tasks
- Map with ghost positions (Chapters I and II) and a spirit radar (Chapter III)
- Gold markers on unsolved trials and a "next step" hint (Chapters II and III)
- Intro cinematic, help card, pause and chapter restart
- Sound effects synthesised by the program (no audio files)

**Graphics**
- Planar reflections on puddles using the stencil buffer, with animated water
- Particles: rain, chimney smoke, dust and embers
- Light shafts, fog, bloom, motion blur, film grain and vignette
- Procedural textures and recursive trees
- Display lists to reuse tree and grass models
- Sky with moonlight scattering and drifting clouds
- Bezier camera paths, swinging lanterns and camera recoil

## 🎮 Keyboard Controls

| Key | Function |
|---|---|
| `W` `A` `S` `D` | Move |
| Arrow keys | Look around |
| `Space` (hold) | Sprint |
| `F` | Toggle flashlight |
| `U` | Toggle UV scanner |
| `E` | Open or close the door / interact |
| `1` to `4` | Enter the Library book code |
| `M` | Show or hide the map |
| `H` | Show or hide help |
| `P` | Pause or resume |
| `N` | Mute or unmute |
| `C` | Toggle cinematic effects |
| `R` | Restart the current chapter |
| `K` | Skip to the next chapter (demo key) |
| `Enter` | Start or continue |
| `Q` or `Esc` | Exit |

## 💻 System Requirements

- Windows or Linux
- C++ compiler (GCC or MSVC)
- OpenGL graphics support with a stencil buffer
- GLUT or FreeGLUT
- Linux sound needs `aplay` or `paplay`

## 🚀 Installation and Execution

### Windows: MSYS2 UCRT64

```bash
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-freeglut
cd /c/Users/YourUsername/Projects/HauntedHouse
g++ last_lantern.cpp -o lantern.exe -lfreeglut -lopengl32 -lglu32 -lwinmm
./lantern.exe
```

Replace the folder path with your own.

### Windows: Visual Studio Community

1. Install the **Desktop development with C++** workload.
2. Install FreeGLUT using `vcpkg`.
3. Create a C++ project and add `last_lantern.cpp`.
4. Set the platform to **x64** and choose **Build Solution**.
5. Run with **Start Without Debugging** (`Ctrl + F5`).

Do not mix MSYS2 libraries with MSVC libraries.

### Linux (Ubuntu/Debian)

```bash
sudo apt install g++ freeglut3-dev
g++ last_lantern.cpp -o lantern -lGL -lGLU -lglut -lm
./lantern
```

If the game runs slowly, press `C` to switch off most visual effects.

## 📁 Project Structure

```text
3D-Haunted-House/
├── last_lantern.cpp
└── README.md
```

## 📚 Computer Graphics Concepts Demonstrated

- 3D modelling with primitives and procedural generation
- Translation, rotation and scaling
- Perspective and orthographic projection, camera viewing transformations
- Lighting, materials, fog and texture mapping
- Blending, stencil testing, depth testing and double buffering
- Particle systems and post-processing
- Animation, simple physics and keyboard interaction

## ⚠️ Current Limitations

- No mouse control
- Models are built from basic shapes
- Ghosts move in straight lines and pass through walls
- Lighting is per-vertex, with no real-time shadows or global illumination
- No save system or scoring

## 🔮 Future Enhancements

- Mouse-based camera control
- Detailed 3D models and shader-based lighting with shadows
- Ghost pathfinding
- More levels and difficulty settings
- Scoring and saved progress

## 🧪 Testing

- Play each chapter through to its win screen.
- Check movement, looking around and wall collision.
- Check the flashlight, UV scanner, door and room trials.
- Confirm the map, radar and checklist update correctly.
- Confirm that pause, restart, mute and exit work.

## 📄 License

Developed for educational purposes as a Computer Graphics academic project. Add an open-source license if you intend to distribute the code for reuse.
