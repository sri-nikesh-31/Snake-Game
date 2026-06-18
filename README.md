# Snake Game in C++

A simple console-based **Snake Game** developed in **C++** using Windows-specific libraries. The game allows the player to control a snake, collect food, grow in length, and achieve the highest score possible without colliding with itself.

---

## Features

* Real-time snake movement
* Dynamic food spawning
* Score tracking
* Snake growth after eating food
* Self-collision detection
* Console-based graphical interface
* Keyboard-controlled gameplay

---

## Technologies Used

* C++
* Object-Oriented Programming (OOP)
* Windows API
* Console Graphics

### Libraries Used

```cpp
#include <bits/stdc++.h>
#include <conio.h>
#include <windows.h>
```

---

## Controls

| Key | Action     |
| --- | ---------- |
| U   | Move Up    |
| D   | Move Down  |
| L   | Move Left  |
| R   | Move Right |

---

## Game Rules

1. Control the snake using the keyboard.
2. Eat food (`o`) to increase your score.
3. Each food consumed increases the snake's length.
4. Avoid colliding with your own body.
5. The game ends when the snake bites itself.

---

## Project Structure

```text
Snake Game
│
├── Point Structure
├── Snake Class
│   ├── Move Snake
│   ├── Change Direction
│   └── Collision Detection
│
├── Board Class
│   ├── Draw Board
│   ├── Spawn Food
│   ├── Handle Input
│   ├── Update Game State
│   └── Score Management
│
└── Main Function
```

---

## Compilation

### Using g++

```bash
g++ snake_game.cpp -o snake_game
```

---

## Running the Game

```bash
snake_game.exe
```

---

## Gameplay Preview

```text
Current Score : 5

     OOOO
        O

          o
```

* `O` → Snake Body
* `o` → Food

---

## Concepts Demonstrated

* Object-Oriented Programming
* Classes and Objects
* Arrays
* Structures
* Dynamic Memory Allocation
* Collision Detection
* Real-Time Input Handling
* Game Loop Implementation

---

## Limitations

* Windows-only implementation
* No wall collision detection
* Food may occasionally spawn on the snake's body
* Console-based graphics only

---

## Possible Improvements

* Wall collision handling
* Difficulty levels
* High score storage
* Pause and resume functionality
* Colored graphics
* Multiplayer mode
* Cross-platform support using SDL or SFML

---

## Author

**Sri Nikesh Ayinala**
Mathematics and Computing
Indian Institute of Technology Indore
