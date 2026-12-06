# Stage 2: Named Pipes

The second stage of the [Multiprocess Drone Simulator](../README.md). The system is split into **six processes**, each running in its own terminal window. The processes exchange data through **named pipes (FIFOs)**, while the server and the watchdog still share the process IDs through **POSIX shared memory and semaphores**. This stage also adds obstacles, targets and collision avoidance.


## Processes

| Process | Source | Role |
|---|---|---|
| Server | `src/server_.c` | Forks and launches the five other processes, stores their PIDs in shared memory, waits for them to finish and cleans up |
| Main / UI | `src/main.c` | `ncurses` interface: reads the keyboard, sends the key to the motion process, receives the drone position and draws the drone, obstacles and targets |
| Motion dynamics | `src/motion_dynamics.c` | Turns key presses into forces, updates the drone position, applies repulsive forces from the obstacles and detects collisions |
| Obstacle generator | `src/obstacles_spawner.c` | Creates 10 random obstacles and sends a new set every 5 seconds |
| Target generator | `src/target_numbers.c` | Creates 9 random targets (numbers 1 to 9) and sends them once at start-up |
| Watchdog | `src/watchdog.c` | Reads the PIDs from shared memory and checks every 5 seconds that all processes are alive. If one is missing, it kills the others and logs the event |

## How the processes communicate

```mermaid
flowchart LR
    S[server] -- fork + exec --> M[main / UI]
    S -- fork + exec --> D[motion dynamics]
    S -- fork + exec --> O[obstacle generator]
    S -- fork + exec --> T[target generator]
    S -- fork + exec --> W[watchdog]
    S -. "shared memory (PIDs)" .-> W
    M -- "key press" --> D
    D -- "drone position" --> M
    O -- "obstacles" --> M
    O -- "obstacles" --> D
    T -- "targets" --> M
```

| Named pipe | From | To | Content |
|---|---|---|---|
| `/tmp/input_fifo` | Main | Motion | One character with the key pressed (a space when no key is pressed) |
| `/tmp/coordinates_fifo` | Motion | Main | Drone position (`x`, `y`) |
| `/tmp/obstacle_coordinates` | Obstacle generator | Main | Array of obstacle positions |
| `/tmp/obstacle_motion` | Obstacle generator | Motion | Array of obstacle positions |
| `/tmp/numbers_coordinates` | Target generator | Main | Array of targets (position and value) |

The server and the watchdog are synchronised with two named semaphores: the server writes the five PIDs into shared memory and posts the second semaphore, and the watchdog waits on it before reading. The watchdog then checks each PID with `kill(pid, 0)`, which tests that the process exists without disturbing it.

## Drone model, obstacles and targets

- **Dynamics:** the drone is a point with mass `M` and viscous friction `K`. Each key press adds a unit force, and the position is updated with a discrete-time (Euler) integration of the mass-damper equation.
- **Repulsive forces:** each obstacle within a distance `RHO` of the drone pushes it away. The force grows as the drone gets closer, between `ETA_MIN` and `ETA_MAX`, in the style of Latombe/Khatib potential fields.
- **Collisions:** if the drone gets within one unit of an obstacle, its forces are set to zero.
- **Targets:** the drone collects a target by moving onto it, and the number disappears from the screen.

## Controls

| Key | Action |
|---|---|
| `E` | North |
| `C` | South |
| `S` | West |
| `F` | East |
| `R` | North-east |
| `W` | North-west |
| `X` | South-west |
| `V` | South-east |
| `D` | Stop the drone |
| `Z` | Reset the drone to the start |
| `Q` | Quit |

## Requirements

- Linux
- `gcc` and `make`
- `ncurses` development package: `sudo apt-get install libncurses-dev`
- `konsole` (the server opens one Konsole window per process; change the name in `src/server_.c` to use another terminal)

## Build and run

From this folder:

```bash
make
./bin/server_new
```

The server opens five windows: the UI, the motion process, the obstacle generator, the target generator and the watchdog. Run the server **from this folder**, because the executables and log files are found with relative paths.

`bash run.sh` compiles everything with `gcc` and starts the server.

If an earlier run crashed, remove the leftovers before starting again:

```bash
rm -f /dev/shm/pids_shared_memory /dev/shm/sem.pid_path_* /tmp/input_fifo /tmp/coordinates_fifo /tmp/obstacle_coordinates /tmp/obstacle_motion /tmp/numbers_coordinates
```

Each process writes its own log to the `Logs/` folder.

## Folder structure

```
stage2-named-pipes/
├── include/main.h          # UI, drawing and shared definitions
├── src/
│   ├── server_.c
│   ├── main.c
│   ├── motion_dynamics.c
│   ├── obstacles_spawner.c
│   ├── target_numbers.c
│   └── watchdog.c
├── Makefile
└── run.sh
```

## Notes

- Previous stage: [stage 1](../stage1-shared-memory) uses shared memory and semaphores with a single UI process.
- Next stage: [stage 3](../stage3-tcp-sockets) replaces the obstacle and target pipes with TCP sockets, so those generators can run on other computers.
