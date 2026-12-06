# Stage 1: Shared Memory and Semaphores

The first stage of the [Multiprocess Drone Simulator](../README.md). A drone is controlled from the keyboard in a terminal interface, while a server process and a watchdog process supervise the system. The processes exchange the drone process's PID through **POSIX shared memory**, synchronised with **named semaphores**, and the watchdog checks that the drone process is alive using **signals**.

## Processes

| Process | Source | Role |
|---|---|---|
| Server | `src/server.c` | Creates the shared memory and the semaphores, launches the drone UI in a new terminal with `fork` and `exec`, writes the child's PID to shared memory, waits for it to finish and cleans up |
| Drone UI | `src/main.c` | `ncurses` interface, keyboard input, drone dynamics, position and force logging |
| Watchdog | `src/watchdog.c` | Reads the PID from shared memory and periodically sends it a signal. If the signal fails, it kills the monitored process and logs the event |

## How the processes communicate

1. The server creates the shared memory object (`shm_open`, `mmap`) and two named semaphores (`sem_open`).
2. After forking the drone UI, the server writes the PID into shared memory and posts the second semaphore.
3. The watchdog waits on that semaphore, reads the PID, and posts the first one to tell the server it has finished reading (a writer/reader handshake).
4. Every 5 seconds the watchdog sends `SIGUSR1` to the PID. If the process no longer exists, the watchdog sends `SIGKILL`, logs the failure and exits.

## Drone model

The drone is a point with two degrees of freedom, mass `M` and viscous friction `K`. Each key press adds or removes a unit force on the X or Y axis, and the position is updated every 100 ms with a discrete-time (Euler) integration of the mass-damper equation. The drone is kept inside the limits of the window.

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

Pressing a direction key again increases the force in that direction.

## Requirements

- Linux
- `gcc` and `make`
- `ncurses` development package: `sudo apt-get install libncurses-dev`
- `konsole` (the server opens the drone UI in a new Konsole window; change the path in `src/server.c` to use another terminal)

## Build and run

From this folder:

```bash
make
./bin/server
```

The server opens the drone UI in a new terminal window. Then, in **another terminal**, start the watchdog from the same folder:

```bash
./bin/watchdog
```

Start the server first: the watchdog opens the shared memory and semaphores that the server creates.

`bash run.sh` does the same compilation with `gcc` and then starts the server.

Logs are written to the `Logs/` folder: `server_log.txt`, `main_log.txt` and `watchdog_log.txt`.

## Folder structure

```
stage1-shared-memory/
├── include/main.h     # UI, key handling and shared definitions
├── src/
│   ├── server.c
│   ├── main.c
│   └── watchdog.c
├── Makefile
└── run.sh
```

## Notes

- This stage keeps the data flow inside one process (the drone UI). The following stages split it into several processes: see [stage 2](../stage2-named-pipes) for named pipes and [stage 3](../stage3-tcp-sockets) for TCP sockets.
