# ⚔️ Segment Tree Arena

[![C++17](https://img.shields.io/badge/C%2B%2B-17-blue)](https://en.cppreference.com/)
[![CMake](https://img.shields.io/badge/Build-CMake-brightgreen)](https://cmake.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)

A high-performance interactive battle simulation arena that utilizes parallel segment trees to execute and track range operations in real-time combat simulation environments with $O(\log N)$ time complexity.

## 🎯 Features

- **Multi-Functional Segment Trees**  
  Efficiently tracks and executes multiple simultaneous operations including Range Sum, Max, Min, GCD, and LCM across soldier stats.
- **Combat Simulation Engine**  
  Designed to manage real-time updates and queries for 100k soldiers per team.
- **Strategic Game Dynamics**  
  Engaging attack/defense gameplay loop featuring interactive tactical choices and special mathematical challenge rounds (GCD/LCM).
- **Modular Code Design**  
  Clean and organized code architecture separating tree building, querying, and updating logic.
- **Boundary & Input Validation**  
  Automatic safety checks for combat range inputs and index validation.

---

## 📂 Project Architecture

```
Segment-Tree-Arena/
├── BuildOperations.cpp   # Tree construction algorithms
├── QueryOperations.cpp   # Range operation query implementations
├── UpdateOperations.cpp  # Real-time point modification logic
├── SegmentTree.cpp       # Segment Tree initialization
├── SegmentTree.h         # Core data structure declarations
├── TreeOperations.h      # Template functions for operations
├── Utils.h               # Utility functions
├── CMakeLists.txt        # Build system configuration
└── main.cpp              # Arena simulation entry point
```

---

## ⚔️ Simulation Dynamics

### Core Battle Flow

```
Team A Attacks (100 rounds)
├── Define attack boundaries [start, end]
├── Select defense boundaries for Team B
├── Compute total damage: AttackSum - DefenseSum
└── Refresh soldier statistics

Team B Counterattacks (100 rounds)
├── Switch roles (Team B attacks)
└── Apply identical damage resolution logic

Special Rounds (Every 10th round)
├── GCD Match: Evaluate greatest common divisors
├── LCM Match: Evaluate least common multiples
└── Distribute bonus points to the dominant team
```

### Complex Operations

```cpp
// Damage resolution example
int netDamage = segtree.querySumAttack(l, r) - enemyTree.querySumHealth(def_l, def_r);

// Special round GCD comparison
if (segtree.queryGcdAttack(gcd_l, gcd_r) > enemyTree.queryGcdHealth(gcd_def_l, gcd_def_r)) {
    teamScore += 50;
}
```

---

## 📦 Build and Run

### Prerequisites
- A C++17 compatible compiler (GCC, Clang, or MSVC)
- CMake 3.10 or higher

### Build Instructions
```bash
# Clone the repository
git clone https://github.com/mdeepakreddy456/Segment-Tree-Arena.git
cd Segment-Tree-Arena

# Generate build files and compile
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build .
```

### Run Simulation
```bash
./SegmentTreeGame
```

*Note: The executable reads soldier parameters from the `data/team1.txt` and `data/team2.txt` directories (not included in the repository).*

---

## 📊 Performance Statistics

| Operation | Time Complexity | 100k Elements (ms) |
|---|---|---|
| Tree Initialization | $O(N)$ | ~42 |
| Range Sum Query | $O(\log N)$ | ~0.003 |
| Point Updates | $O(\log N)$ | ~0.005 |
| Full Game Loop | $O(M \log N)$ | ~580 |

---

## 📜 License & Author Info

This project is licensed under the MIT License.

**Author:** Deepak Reddy  
**Email:** [mdeepakreddy456@gmail.com](mailto:mdeepakreddy456@gmail.com)  
**GitHub:** [mdeepakreddy456](https://github.com/mdeepakreddy456)
