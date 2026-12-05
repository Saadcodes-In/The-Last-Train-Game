# 🚂 The Last Train

**CS-1002 Programming Fundamentals (AI & DS) – Semester Project**

A deterministic, text-based rescue and exploration game written in **C++** (no classes). The player explores a **5-floor building (20 rooms)**, rescues an injured passenger and a cat, finds clue digits to open a security cabinet, repairs the lifts, and prepares the last train, all before **Energy** or **Time** runs out.

![Game screenshot](docs/ConsoleUI.png)

## 👥 Team

 Saad | [@saadcodes-in](https://github.com/saadcodes-in) |
 Muhammad Adil | adil-2007

## 🎯 Objective

Reach the train, with everything done in time:

1. Rescue the **Injured Passenger** (needs the Medical Kit)
2. Secure the **Cat** (needs the Cat Carrier)
3. Find the **3 clue digits**, unlock the **Cabinet**, and get the **Train Key**
4. Install the **Fuse** at the Control Panel and collect the **Lift Pass** to repair Lift 2
5. **Prepare and board the train** at F5-R2

If Energy or Time reaches **0**, the mission fails.

## 🏢 Building Overview

| Floor | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| **5** | Security Room | Train Boarding Platform | Storage Room | Observation Deck |
| **4** | First Aid Station | Medical Room | Maintenance Corridor | Office |
| **3** | Stairwell Annex | Security Vestibule | Animal Room | Control Room |
| **2** | Lounge | Archive | Lab | Meeting Room |
| **1** | Entrance Lobby | Reception | Waiting Area | Utility Room |

**Connections**
- **Doors (D):** open passage between rooms
- **Windows (W):** passable, but cost more
- **Locked Door (L):** F3-R1 ↔ F3-R2, needs the **Master Key**
- **Wall (#):** F4-R2 and F4-R3 have no passage
- **Stairs:** S1 (F1-R1 ↔ F2-R1), S2 (F2-R1 ↔ F3-R1), S3 (F4-R1 ↔ F5-R1)
- **Lift 1:** F1 and F2, rooms R2/R3, always works
- **Lift 2:** F2-R4, F4-R4, F5-R4 (skips Floor 3). Needs the Fuse and the Lift Pass. Before repair, the **Emergency Access Card** gives 3 emergency trips

## 🎮 Commands

| Command | Action |
|---|---|
| `move F#-R#` (or `go`) | Move to a connected room |
| `inspect` (or `search`, `look`) | Search the current room |
| `collect <symbol>` (or `pick`, `take`) | Pick up an item |
| `use <symbol>` | Use an item (key, kit, fuse...) |
| `unlock <code>` | Enter the cabinet code |
| `board` | Board the prepared train |
| `status` / `inventory` | Show the dashboard |
| `map` | Show the building map |
| `objectives` | Show the objectives checklist |
| `save` / `load` | Save or load the game |
| `help` | List all commands |
| `quit` (or `exit`) | Save and exit |

## ⚡ Resources and Scoring

Energy and Time start at **100** and **50**, and stay between 0 and 100. Rejected or invalid actions cost nothing.

| Action | Energy | Time |
|---|---|---|
| Move (door / stairs) | -2 | -1 |
| Window | -3 | -2 |
| Lift journey | -4 | -3 |
| Inspect a room | -1 | -1 |
| Pick up an item | -1 | -1 |
| Use an item / puzzle | -1 | -1 |
| Energy Pack (x2) | +25 | 0 |
| Emergency Toolkit | +15 | 0 |
| Observation Token | 0 | +15 |

**Maximum score: 520 points**

| Objective | Points |
|---|---|
| Master Key | +10 |
| Each clue digit (x3) | +10 |
| Cabinet unlocked | +30 |
| Train Key | +10 |
| Passenger rescued | +100 |
| Cat secured | +100 |
| Fuse installed | +20 |
| Lift Pass collected | +20 |
| Train prepared and boarded | +100 |
| Full mission victory bonus | +100 |

## 📁 Project Structure

```
PF-Project-TheLastTrain-{RollNo1}-{RollNo2}/
├── include/        Header files (config.h, state.h, level.h, simulator.h,
│                   physics.h, switches.h, logger.h, util.h, viewer_iface.h)
├── src/core/       Source files (main_core.cpp, level.cpp, simulator.cpp,
│                   physics.cpp, switches.cpp, logger.cpp, util.cpp,
│                   viewer_iface_core.cpp)
├── data/           building.txt, initial-state.txt, test input files
├── out/            savegame.txt, game_summary.txt (sample run included)
├── docs/           Project_Diagram.jpg, Flowchart.png, ConsoleUI.png
└── README.md
```

## 🔧 Build

Requires **g++ with C++17 or newer**. Run this from the project root:

```bash
g++ -std=c++17 -Wall -Wextra -Iinclude src/core/*.cpp -o last_train
```

The code compiles without warnings.

## ▶️ Run

```bash
./last_train          # Linux / macOS
last_train.exe        # Windows
```

Run it from the **project root**, so the relative paths (`data/` and `out/`) work.

1. Choose **1) New game** or **2) Load saved game**.
2. For a new game, pick a starting room (if the start file does not set one).
3. Type commands. Type `help` to see them all.
4. When the game ends (win or lose), the report is written to `out/game_summary.txt`.

## 💾 Files

| File | Purpose |
|---|---|
| `data/building.txt` | ASCII map and room contents. Read at launch, never changed |
| `data/initial-state.txt` | Starting values (Energy, Time, Score, inventory, objectives) |
| `out/savegame.txt` | Saved game snapshot (position, resources, inventory, trips, objectives, rooms) |
| `out/game_summary.txt` | Final report: score, resources left, objectives, action log |

## ✅ Verify Determinism

The same start state and the same commands always give the same result. To check it:

```bash
./last_train < data/<your-test-input>.txt > run1.txt
./last_train < data/<your-test-input>.txt > run2.txt
diff run1.txt run2.txt        # no output means both runs are identical
```

Also compare the two `out/game_summary.txt` files from the two runs. They should be the same.

## 🧠 Concepts Used

- 1D, 2D and 3D arrays (map, connections, room contents)
- Pointers, references, and C-strings
- Functions split into modules (map loading, movement, items, rendering, saving)
- File input and output with `fstream`
- Input validation and bounds checking
- Game state, objectives, and win and lose conditions
- Action log (audit trail) and a final summary report

## 📌 Release

Tagged release: `v1.0.{RollNo}`

## 📄 License and Academic Note

This is a university course project. Please do not copy it for submission in any course.ports (`game_summary.txt`).
- `docs/`: Blueprint diagrams (`Project_Diagram.jpg`) and documentation.


