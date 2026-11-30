# Philosophers

A concurrent implementation of Edsger Dijkstra's classic **Dining Philosophers** problem in **C** using **POSIX threads (`pthreads`)** and **mutexes** (42 School concurrency project).

## Overview

Each philosopher runs in a dedicated thread and alternates between **eating**, **sleeping**, and **thinking**, while sharing forks (protected by mutexes) with adjacent philosophers. A dedicated monitor watches philosopher states to detect starvation accurately without data races or deadlocks.

## Build & Run

```bash
make
./philo <number_of_philosophers> <time_to_die> <time_to_eat> <time_to_sleep> [number_of_times_each_philosopher_must_eat]
```

### Arguments

| Argument | Description |
| :--- | :--- |
| `number_of_philosophers` | Number of philosophers (and forks) around the table |
| `time_to_die` (ms) | Maximum time a philosopher can survive without starting a meal |
| `time_to_eat` (ms) | Duration of eating (holding both forks) |
| `time_to_sleep` (ms) | Duration of sleeping after eating |
| `must_eat_count` *(optional)* | Stops the simulation once every philosopher has eaten at least this many times |

### Examples

```bash
# Nobody should die
./philo 5 800 200 200

# Stops after each philosopher has eaten 7 times
./philo 5 800 200 200 7

# Single philosopher cannot pick up two forks and dies after time_to_die
./philo 1 800 200 200
```

## Project Structure

```text
Philosophers/
├── Makefile
├── includes/
│   └── philo.h
└── src/
    ├── main.c        # Argument parsing, initialization & cleanup
    ├── routine.c     # Philosopher thread lifecycle
    ├── actions.c     # Fork locking, eating, sleeping & thinking
    ├── monitoring.c  # Starvation & meal-completion monitor
    └── utils.c       # High-precision timestamps & helpers
```
