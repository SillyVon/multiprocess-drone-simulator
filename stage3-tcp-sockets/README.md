# Stage 3: TCP Sockets

The third stage of the [Multiprocess Drone Simulator](../README.md). The obstacle generator and the target generator become **network clients** that connect to the main process over **TCP sockets**, so they can run on **different computers**. The main process acts as the server and handles each client in its own **thread**. The messages follow a custom text protocol (see [`protocol-0.1.pdf`](protocol-0.1.pdf)). The drone UI and the motion process still communicate locally through named pipes.


## Processes

| Process | Source | Role |
|---|---|---|
| Server | `src/server_.c` | Forks and launches the main, motion and watchdog processes, then waits for them |
| Main / UI + socket server | `src/main.c` | `ncurses` interface, keyboard input, and a TCP server on port 3000 that accepts the two clients, one thread per client |
| Motion dynamics | `src/motion_dynamics.c` | Forces, drone position, repulsive forces from obstacles and collisions |
| Obstacle generator (client) | `src/obstacles_spawner.c` | Connects to the server, then sends a new set of 20 random obstacles every 10 seconds |
| Target generator (client) | `src/target_numbers.c` | Connects to the server, sends 20 random targets and generates a new set when the server sends `GE` |
| Watchdog | `src/watchdog.c` | Reads the PIDs of the main and motion processes from `Logs/pid_logs.txt` and signals them every 2 seconds. If a process stops responding, it kills them and logs the event |

## How the processes communicate

```mermaid
flowchart LR
    S[server] -- fork + exec --> M[main / UI + TCP server]
    S -- fork + exec --> D[motion dynamics]
    S -- fork + exec --> W[watchdog]
    O["obstacle generator<br/>(any computer)"] -- "TCP :3000" --> M
    T["target generator<br/>(any computer)"] -- "TCP :3000" --> M
    M -- "FIFO: key press, obstacles" --> D
    D -- "FIFO: drone position" --> M
    W -. "SIGUSR2" .-> M
    W -. "SIGUSR2" .-> D
```

| Link | Mechanism | Content |
|---|---|---|
| Main to Motion | Named pipes `/tmp/input_fifo`, `/tmp/obstacle_motion` | Key press, obstacle positions |
| Motion to Main | Named pipe `/tmp/coordinates_fifo` | Drone position |
| Clients to Main | TCP, port 3000 | Protocol messages (below) |
| Watchdog to Main and Motion | Signal `SIGUSR2` | Liveness check |

### Message protocol

All messages are null-terminated strings, and **every message is echoed back** by the receiver. A client session looks like this (target client):

| From | Message | Meaning |
|---|---|---|
| Target | `TI` | Identification (`OI` for the obstacle client) |
| Server | `TI` | Echo |
| Server | `100.000,20.000` | Size of the playing field |
| Target | `100.000,20.000` | Echo |
| Target | `T[2]12.500,3.000\|40.250,9.750` | List of 2 targets, positions separated by `\|` (`O[...]` for obstacles) |
| Server | same message | Echo |
| Server | `GE` | Game end: all targets collected, send a new set |
| Server | `STOP` | The session is over |

The full specification is in [`protocol-0.1.pdf`](protocol-0.1.pdf).

## Drone model, obstacles and targets

- **Dynamics:** a point with mass and viscous friction, updated with a discrete-time (Euler) integration, with one unit of force per key press.
- **Repulsive forces:** obstacles near the drone push it away, in the style of Latombe/Khatib potential fields. Moving into an obstacle stops the drone.
- **Targets:** the drone collects a target by moving onto it. When all targets are collected, the server sends `GE` and the target client sends a new set.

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
| `Q` | Quit (the server sends `STOP` to the connected target client) |

## Requirements

- Linux
- `gcc` and `make`
- `ncurses` development package: `sudo apt-get install libncurses-dev`
- `konsole` and `terminator` (the server opens its windows with them; change the names in `src/server_.c` to use others)
- For the network demo: two computers on the same local network

## Build

On **every computer** that runs part of the system, from this folder:

```bash
make
```

`make` first deletes and recreates `bin/` and `Logs/`, so don't keep anything in them. To clear only the logs between runs, use `make refresh`.

## Run

### On one computer

Terminal 1, start the server (it opens the UI, the motion process and the watchdog):

```bash
./bin/server_new
```

Then, in two more terminals, start the clients:

```bash
./bin/target 127.0.0.1 3000
./bin/obstacle 127.0.0.1 3000
```

### On two computers

1. On the computer running the server, find its IP address on the local network:

   ```bash
   hostname -I
   ```

2. Start the server there: `./bin/server_new`. Make sure the firewall allows incoming connections on port 3000.
3. On the other computer, build the project with `make`, then start one or both clients with the server's IP address:

   ```bash
   ./bin/target <server-ip> 3000
   ./bin/obstacle <server-ip> 3000
   ```

The server accepts exactly two clients (one target generator and one obstacle generator). Run everything from the stage folder, because the executables and the log files are found with relative paths.

Logs are written to the `Logs/` folder, one file per process.

## Flow charts

- [Server](flow_chart/server/server.jpeg)
- [Main](flow_chart/main/main.jpeg) and [client handler](flow_chart/main/handle_client()_main.jpeg)
- [Motion dynamics](flow_chart/motion/motion.jpeg)
- [Obstacle generator](flow_chart/obstacles/obstacles.jpeg)
- [Target generator](flow_chart/targets/target_numbers.jpeg)

## Folder structure

```
stage3-tcp-sockets/
├── include/main.h
├── src/
│   ├── server_.c
│   ├── main.c
│   ├── motion_dynamics.c
│   ├── obstacles_spawner.c
│   ├── target_numbers.c
│   └── watchdog.c
├── flow_chart/
├── protocol-0.1.pdf
└── Makefile
```

## Notes

- Previous stages: [stage 1](../stage1-shared-memory) (shared memory and semaphores) and [stage 2](../stage2-named-pipes) (named pipes).
- Semaphores are not used in this stage. The processes that need to cooperate across machines communicate over TCP, and the watchdog finds the PIDs through a log file.
- Limitations: the threads share some global data without locks, messages use fixed 1024-byte buffers, and the clients must be started by hand.
