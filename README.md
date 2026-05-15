# 🧱 Brick Breaker — Assembly Language

A fully-featured **Brick Breaker** arcade game written entirely in **x86 MASM Assembly Language**, developed as the Final Project for *Computer Organization & Assembly Language (COAL)* — Fall 2024 at **FAST-NUCES, Islamabad**.

---

## 🎮 Game Overview

A classic brick-breaker experience built from scratch using low-level x86 assembly. The player controls a paddle at the bottom of the screen to bounce a ball upward and destroy rows of colored bricks. The game features multiple levels of increasing difficulty, sound effects, a high-score leaderboard, and smooth real-time gameplay — all rendered in the Windows console.

<br>

## ✨ Features

| Feature | Description |
|---|---|
| **3 Difficulty Levels** | Progressively harder layouts with smaller paddles, unbreakable bricks, and multi-hit bricks |
| **ASCII Art UI** | Stylish title screen, menus, level banners, and game-over screen rendered with ASCII art |
| **Sound Effects & Music** | Background music and sound effects for each level and game-over using the Windows `PlaySound` API |
| **Lives System** | 3 lives per game — lose a life when the ball falls below the paddle |
| **Scoring System** | Color-coded bricks award different point values (Cyan = 1, Yellow = 2, Green = 3, Pink = 4) |
| **High Score Board** | Persistent leaderboard — top 5 player names and scores saved to file |
| **Special Bricks** | Randomly placed special bricks and unbreakable (fixed) bricks in higher levels |
| **Pause / Resume** | Pause the game mid-play and choose to resume or return to the main menu |
| **Real-time Input** | Responsive paddle control using keyboard input during gameplay |

<br>

## 🕹️ Controls

| Key | Action |
|-----|--------|
| `A` / `a` | Move paddle **left** |
| `D` / `d` | Move paddle **right** |
| `P` / `p` | **Pause** the game |

<br>

## 📂 Project Structure

```
BrickBreaker-Coal/
├── main.asm              # Complete game source code (~5,300 lines of assembly)
├── Project1.sln          # Visual Studio solution file
├── Project1.vcxproj      # Visual Studio project file
├── Project1.vcxproj.filters
├── menuSound.wav         # Main menu background music
├── level1.wav            # Level 1 background music
├── level2.wav            # Level 2 background music
├── level3.wav            # Level 3 background music
├── gameoverSound.wav     # Game over sound effect
├── G.txt                 # Player names data file
├── FileName.txt          # Auxiliary data file
├── .gitignore            # Git ignore rules
└── README.md             # This file
```

<br>

## 🏗️ Technical Details

- **Language:** x86 MASM (Microsoft Macro Assembler)
- **Libraries:** Irvine32 library, Windows `winmm.lib` (for `PlaySound` API)
- **Platform:** Windows Console (32-bit)
- **IDE:** Microsoft Visual Studio
- **Rendering:** Direct console output using `GotoXY`, `WriteChar`, `WriteString`, and `SetTextColor`
- **Input Handling:** Real-time keyboard polling via `ReadKey` for responsive paddle movement
- **Audio:** WAV playback through the Win32 `PlaySound` function

### Architecture Highlights

- **Ball Physics** — Directional velocity (`ballDx`, `ballDy`) with wall/brick/paddle collision detection
- **Brick Grid** — 5 rows of bricks with per-brick status tracking (active, hit count, unbreakable)
- **Color System** — Bricks are randomly color-assigned; each color maps to a different score value
- **File I/O** — High scores and player names are persisted across sessions using file read/write operations

<br>

## 🚀 How to Run

### Prerequisites

1. **Microsoft Visual Studio** (2019 or later recommended)
2. **Irvine32 library** installed and configured ([Irvine Assembly Language Site](http://www.asmirvine.com/))
3. **MASM** (included with Visual Studio via the C++ Desktop Development workload)

### Steps

1. Clone this repository:
   ```bash
   git clone https://github.com/HussnainShah72/BrickBreaker-Coal.git
   ```
2. Open `Project1.sln` in Visual Studio.
3. Ensure the Irvine32 library paths are correctly configured in the project properties.
4. Build the solution (**Ctrl + Shift + B**).
5. Run the project (**F5** or **Ctrl + F5**).

> **Note:** Make sure the `.wav` sound files are in the same directory as the executable for audio to work.

<br>

## 🎯 Gameplay Levels

| Level | Description |
|-------|-------------|
| **Level 1** | Standard brick layout, full-size paddle, normal ball speed |
| **Level 2** | New brick arrangement, **shorter paddle**, increased difficulty |
| **Level 3** | Complex layout with **unbreakable bricks**, **multi-hit bricks** (3 hits to destroy), and special bricks |

<br>

## 👨‍💻 Developers

| Name | Roll Number | Section |
|------|-------------|---------|
| **Uzair Majeed** | 23i-3063 | SE-B |
| **Hussnain Haider** | 23i-0695 | SE-B |

<br>

## 🎓 Course Information

- **Course:** Computer Organization & Assembly Language (COAL)
- **Semester:** Fall 2024
- **Institution:** National University of Computer & Emerging Sciences (FAST-NUCES), Islamabad

<br>

## 📄 License

This project was developed for academic purposes as part of a university course. Feel free to use it as a learning reference for x86 assembly language programming.
