# Rolling Ball Adventure

A 3D rolling ball game built with **C++, OpenGL, and GLUT** for the **Graphics and Interactive Techniques** course project.

Guide the ball through an interactive arena, collect every key, and reach the finish line before time runs out. Clicking the terrain raises part of the surface to influence the ball's movement.

## Screenshots

### Starting screen

<img src="screenshots/start.png" alt="Rolling Ball Adventure starting screen" width="760">

### Gameplay

<img src="screenshots/gameplay.png" alt="Rolling Ball Adventure gameplay" width="760">

## Features

- A 3D grid-based arena with textured surfaces
- Ball movement and simple physics
- Terrain that can be raised with a mouse click
- Collectible keys and a finish line
- Walls, moving obstacles, and an oil area that affects movement
- A countdown timer, win condition, and game-over screen
- A main menu and an in-game controls screen

## Objective

Collect all keys scattered across the arena, then guide the ball to the finish before the timer expires. Keep the ball on the playable surface.

## Controls

| Input | Action |
| --- | --- |
| `S` | Start the game from the main menu |
| `K` | Open the controls screen |
| `C` | Return to the main menu from the controls screen |
| `↑` / `↓` | Move the camera forward or backward |
| `←` / `→` | Rotate the camera |
| Left mouse click | Raise part of the arena surface |
| `R` | Restart from the result screen |
| `M` | Return to the main menu from the result screen |
| `Q` | Quit the game |

## Technology

- C++
- OpenGL, GLU, and GLUT/FreeGLUT
- BMP textures

## Project structure

| Path | Purpose |
| --- | --- |
| `main.cpp` | Main loop, game state, terrain, and interface |
| `Object.cpp` / `Object.h` | Game objects and their definitions |
| `Kamera.cpp` / `Kamera.h` | Camera movement and rotation |
| `BmpLoader.h` | BMP texture loading |
| `BMP/` | Game textures |
| `Makefile.win` | Windows build configuration |

## Running the project

The source code requires a C++ compiler and the OpenGL, GLU, and GLUT/FreeGLUT libraries. Use a Windows C++ development environment configured with those libraries and the included `Makefile.win`.

Keep the `BMP/` directory alongside the game when running it so its textures can be found. The repository also includes Windows executable files; they may require the appropriate runtime libraries on your machine.

## Credits

This is a **collaborative course project**. This repository is a fork of [franx-hlmmm/Tugas_Besar_GTI](https://github.com/franx-hlmmm/Tugas_Besar_GTI), maintained here by [HydraFish](https://github.com/HydraFish) as a record of the team's work. The fork does not imply that one person created the entire game.
