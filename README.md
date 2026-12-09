# Artifical_life

A C++ console artificial life simulation modeling the evolution of simple digital bacteria on a 2D ASCII grid.

> **Historical note:** Built in **November 2021 at age 14** as an early deep dive into C++ object-oriented programming, polymorphism, `std::unique_ptr`, and the Factory Method / Abstract Factory design pattern. The source code is kept intact as originally written.

---

## How the Simulation Works

The simulation runs an endless real-time tick loop in the Windows console, rendering a **20×20 toroidal ASCII world** every 100 ms:

| Symbol | Entity | Description |
| :---: | --- | --- |
| `B` | **Bacterium** | Starts with `20` energy (`live_pointer`) and a 64-instruction cyclic genome |
| `\|` | **Food** | `10` spawned on the map; grants `+10` energy on contact and relocates randomly |
| `-` | **Poison** | `4` spawned on the map; deals `-5` energy damage on contact and relocates randomly |
| *(space)* | **Empty cell** | Open space on the toroidal grid |

### Life Cycle & Toroidal World

- **Population:** `10` bacteria spawn at random `(x, y)` coordinates, each owning a genome of `64` polymorphic commands (`std::vector<std::unique_ptr<command>>`).
- **Execution loop:** On every tick, each living bacterium executes the command at its current `command_register`, then calls `bacterium::update()`:
  - If `live_pointer <= 0`, the bacterium dies (`live = false`).
  - Otherwise, `command_register` advances by `1` (wrapping back to `0` after index `63`) and `live_pointer` decreases by `1` (metabolic cost).
- **Toroidal wrap-around:** Moving past any edge of the `20×20` grid wraps seamlessly to the opposite side.
- **Collisions:** After moving, each bacterium is checked against all `food` and `poison` entities (`eat::crossing`). Overlapping an item triggers its polymorphic `effect()` and teleports it to a new random cell (`eat::relocation`).

### Command Set (Genome Instructions)

Every bacterium's 64-slot genome is populated with instances of `command` subclasses created via factory objects:

| Command | Class | Behavior |
| --- | --- | --- |
| **Move** (`0`) | `command_move` | Moves the bacterium by 1 cell in a direction (`0`–`7`) chosen when the command is created. |
| **Grab** (`1`) | `command_grab` | Reaches into an adjacent cell in its stored direction (`0`–`7`); if an item is there, consumes its value and relocates it. |
| **Go-To / Jump** (`2`) | `command_go_to` | Adds a stored offset (`0`–`63`) to `command_register` modulo `64`, creating loops and branches inside the genome. |
| **Photosynthesis** (`3`) | `command_photosynthesis` | Passively restores `+2` energy (`HOW_MANY_LIVE_POINTERS_GIVE_PHOTOSYNTHESIS`). |
| **No-op** *(fallback)* | `command_non` | Does nothing; acts as the default fallback command in `make_random_command()`. |

### Generational Evolution

Natural selection is handled by `create_a_new_generation()` in `main.cpp`:

1. **Trigger:** Once `8` of the `10` bacteria have died (`HOW_MANY_BACTERS_NEED_TO_DIED_A_NEW_GENERATION`), a new generation begins.
2. **Cloning survivors:** The surviving bacteria's 64-command genomes are copied over the dead slots so the next generation inherits the behaviors that lasted longest.
3. **Mutation:** `ALL_BACTERIUMS_START / 2` (`5`) random `(bacterium, gene_slot)` positions are replaced with freshly generated random commands from `make_random_command()`.
4. **Reset:** All `10` bacteria are revived (`live = true`) with `20` energy for the next round.

---

## Architecture & File Breakdown

The project uses an abstract factory / factory-method hierarchy (`fabric_command`) to decouple genome generation from concrete `command` subclasses, alongside polymorphic `eat` items managed via `std::unique_ptr`.

```text
main.cpp
 ├── setting.h            (simulation constants: grid size, energy, population, symbols)
 ├── bacterium.h / .cpp   (bacterium state: position, energy, command register, life tick)
 ├── command.h / .cpp     (abstract command + move, grab, go_to, photosynthesis, non)
 ├── fabric_command.h/.cpp(abstract fabric_command + concrete factories returning unique_ptr<command>)
 └── food.h / .cpp        (base eat class + food and poison subclasses)
```

| File | Responsibility |
| --- | --- |
| `main.cpp` | World initialization, random command generation via static factories, main tick loop, toroidal boundary wrapping, generational cloning/mutation, and ASCII console rendering. |
| `setting.h` | Compile-time constants (`HEIGHT`, `WIDTH`, `ALL_BACTERIUMS_START`, `HOW_MANY_COMMAND`, energy values, and ASCII skins). |
| `bacterium.h`, `bacterium.cpp` | `bacterium` class tracking `(x, y)`, `live_pointer` (energy), `command_register`, and `live` status, with per-tick metabolic decay in `update()`. |
| `command.h`, `command.cpp` | Abstract `command` interface (`do_something()`) and its five concrete implementations (`command_move`, `command_grab`, `command_go_to`, `command_photosynthesis`, `command_non`). |
| `fabric_command.h`, `fabric_command.cpp` | Abstract `fabric_command` base class (`make_command()`) and five concrete factory subclasses producing `std::unique_ptr<command>`. |
| `food.h`, `food.cpp` | Polymorphic `eat` base class (`relocation()`, `crossing()`, virtual `effect()`) with `food` (`+10`) and `poison` (`-5`) subclasses. |

---

## Building & Running

This project targets **Windows** because `main.cpp` uses `<windows.h>` (`Sleep(100)`) and `system("cls")` to animate the console grid. Any C++14 (or newer) Windows compiler works (required for `std::make_unique`).

### Using MinGW / g++

```powershell
g++ -std=c++14 main.cpp bacterium.cpp command.cpp fabric_command.cpp food.cpp -o artificial_life.exe
.\artificial_life.exe
```

### Using MSVC (`cl`) from Developer PowerShell

```powershell
cl /EHsc /std:c++14 main.cpp bacterium.cpp command.cpp fabric_command.cpp food.cpp /Fe:artificial_life.exe
.\artificial_life.exe
```

Press `Ctrl+C` in the terminal to stop the simulation.

---

## Reflection

Written at age 14, this repository captures the moment I started moving beyond single-file procedural scripts into structured C++ — splitting code across headers and translation units, experimenting with `std::unique_ptr` ownership, and applying GoF design patterns (Factory Method / Abstract Factory) to a problem I genuinely wanted to see come alive in the terminal. Looking back, the raw naming and quirks are part of what makes it a meaningful milestone in my engineering roots.
