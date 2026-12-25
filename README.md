# Flappy Bird in C++ and SFML 3

A small Flappy Bird clone in one C++ file. The bird, pipes, gravity and collisions are written from scratch, and SFML handles the window, drawing and keyboard.

<img src="docs/gameplay.gif" width="300" alt="The bird flying through gaps between green pipes">

## Controls

| Key | Action |
|---|---|
| `Space` | Start, flap, resume or restart |
| `P` | Pause |
| `Esc` | Quit |

You get 10 points for each pipe you pass. **The score is shown in the terminal**, not in the game window, so keep the terminal visible while you play. The high score lasts until you close the game.

## Build and run

You need a C++17 compiler, CMake 3.22 or newer, and [SFML 3](https://www.sfml-dev.org/download/). On Windows, download the SFML package that matches your version of Visual Studio.

```powershell
git clone https://github.com/waqaramd55/FlappyBird-CPP-SFML.git
cd FlappyBird-CPP-SFML
cmake -S . -B build -DCMAKE_PREFIX_PATH="C:/path/to/SFML" -DSFML_STATIC_LIBRARIES=ON
cmake --build build --config Release
.\build\Release\FlappyBird.exe
```

Replace `C:/path/to/SFML` with the folder where you unzipped SFML. On Linux, run `./build/FlappyBird` at the end.

## How it works

The game loop runs at 60 frames per second and moves between four states:

```mermaid
stateDiagram-v2
    [*] --> Start
    Start --> Playing: Space
    Playing --> Paused: P
    Paused --> Playing: Space
    Playing --> GameOver: Hit a pipe or the ground
    GameOver --> Playing: Space
```

- **Physics:** gravity adds 0.5 to the bird's speed every frame, and a flap sets it to -8.
- **Pipes:** a new pair appears about every 1.4 seconds with a 150-pixel gap at a random height.
- **Collisions:** the bird's bounding box is checked against each pipe.

All of the code is in [`main.cpp`](main.cpp).

## Ideas for later

- Show the score in the game window
- Add sprites and sound
- Save the high score to a file
