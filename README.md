# 🐦 Flappy Bird Clone (Pygame)

Hello, I'm Rohit jangir.
A custom **Flappy Bird clone** built using **Pygame**.  
The game includes smooth animations, sound effects, background music, scoring system, and a restart/game-over screen with gradient overlays.  

---

## 🎮 Game Overview
- The player controls a bird that can **flap upward** using the **UP Arrow key**.
- Press **SPACE** to start the game.
- The goal is to **navigate through pipes** without colliding.
- Score increases by successfully passing through pipes.
- The game ends when:
  - The bird collides with a pipe
  - The bird touches the ground or flies out of the screen
- A **Game Over screen** with restart option appears after a crash.
- Background music plays continuously, with additional **flap, point, hit, and die** sound effects.

---

## 📌 Features
- Smooth **bird flap animation** with gravity-based movement
- Procedurally generated **pipes with gaps**
- **Collision detection** for pipes and boundaries
- **Scoring system** with digit sprites
- **Game start & restart screen** with gradient overlays
- **Background music & sound effects**

---

## 🛠️ Libraries Used
- **[pygame](https://www.pygame.org/)** → Core game engine (sprites, sound, rendering, events)
- **sys** → For handling exit events
- **random** → For randomizing pipe positions

---

## 🎵 Assets
- **Sprites**: Bird, pipes, background, ground, and digit images.
- **Audio**: Flap, point, hit, die, game start sound, and looping background music.

> ⚠️ Make sure you have the `sprites/` and `audio/` folders inside your project directory with the required assets.

---

## ▶️ How to Run
1. Install Python (>=3.8 recommended).
2. Install dependencies:
   ```bash
   pip install pygame

3. run the ```main.py``` file, it will take to you to game
4. to close the game, close the game window.
