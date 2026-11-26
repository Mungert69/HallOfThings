# Halls of the Things — original-maze v3

An unofficial Linux reimplementation of the ZX Spectrum game *Halls of the
Things*, written in C with SDL2. This build uses the original 16×16 room-maze
topology and adds eight-way aiming, high-resolution rendering, and smoothly
animated movement for the player, enemies, and projectiles.

## Build and run on Debian 13

From the repository root, install a C compiler, CMake, pkg-config, and the SDL2
development headers:

```sh
sudo apt update
sudo apt install build-essential cmake pkg-config libsdl2-dev
```

Configure, compile, and run the core tests:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

Start the game from a terminal in your graphical desktop session:

```sh
./build/halls-original-maze-v3
```

## Choose a maze and starting floor

The game starts on floor 1 with a time-based seed by default. Pass a seed to
replay the same maze, and optionally pass a starting floor from 0 through 7.

```sh
./build/halls-original-maze-v3 12345
./build/halls-original-maze-v3 12345 0
```

Floor 0 is open-plan. Floors 1–7 use the generated room maze. Seeds are
repeatable within this port, which uses its own random-number generator.

## Controls

| Key | Action |
| --- | --- |
| Arrow keys | Move and aim. Hold two for diagonal movement. |
| Space or S | Swing the sword |
| Enter or A | Fire an arrow |
| F | Cast a homing fireball |
| L | Cast lightning that reflects off walls |
| E | Heal |
| K | Pick up an item manually |
| D | Drop treasure |
| 1 | Show status |
| H | Toggle the controls overlay |
| C | Toggle the cheat overlay, including ring counts and the golden-key floor |
| R | Refill resources for testing |
| Esc | Quit |

Your last aiming direction stays set when you stop moving. Items are picked up
automatically when you walk over them and have capacity.

## Source and development

- `src/main.c` handles the SDL window, input, and rendering.
- `src/game.c` contains gameplay and maze generation.
- `src/sprites.h` contains the port’s sprite bitmaps.
- `tests/test_game.c` exercises maze topology, movement, weapons, and pickups.

Release builds optimize the executable for size. Configure with
`-DHALLS_SMALL_BINARY=OFF` to disable release stripping and size optimization.

## Original game and source references

The original ZX Spectrum game and source are © Simon Brattel, Martin Horsley,
and Neil Mottershead. The maze generator in this port is a C translation of the
topology routines from the original Spectrum assembly.
[Original source (halls.asm)](https://www.desdes.com/products/oldfiles/halls.asm) ·
[Design Design archive](https://www.desdes.com/products/oldfiles/) ·
[Maze port notes](reference/original/ORIGINAL_MAZE_PORT.md) ·
[Source and attribution notice](LICENSE-NOTICE.md)

The original Spectrum files are optional reference material and are excluded
from Git. The build and tests use only the checked-in project files and the
system dependencies listed above. The
[reference notes](reference/original/README.md) describe the original archive
and the optional download script.
