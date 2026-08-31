# 🐍 Neon Snake

<p align="center">
  <strong>A modern, polished Snake game built with pure HTML5, CSS & JavaScript.</strong>
  <br>
  No frameworks. No dependencies. No build process.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-Game-orange?style=for-the-badge&logo=html5" alt="HTML5">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-yellow?style=for-the-badge&logo=javascript" alt="JavaScript">
  <img src="https://img.shields.io/badge/Canvas-2D-blue?style=for-the-badge" alt="Canvas">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License">
</p>

---

## 🎮 About

**Neon Snake** is a modern take on the classic Snake game, designed to feel responsive, polished and satisfying while remaining incredibly lightweight.

The entire game lives inside a **single HTML file**. There are no external libraries, frameworks, assets or build tools required.

Just open the file and play.

The game combines classic Snake mechanics with:

- ✨ Neon-style visuals
- 💥 Particle effects
- 🔊 Procedurally generated sound effects
- ⭐ Special power-ups
- 📈 Dynamic difficulty
- 💾 Persistent high scores
- 📱 Mobile touch controls
- 🖥️ Responsive fullscreen gameplay

---

## ✨ Features

### 🐍 Classic Snake Gameplay

Guide the snake around the arena, collect food and grow as long as possible.

But be careful:

> **Hit the wall or your own tail and the game is over.**

The snake becomes progressively faster as your score increases, making every additional point more challenging.

### ⭐ Power-Ups

Every third food item can spawn a special **Golden Star**.

| Food | Points | Effect |
|------|:------:|--------|
| 🍎 Regular Fruit | `+1` | Grow the snake |
| ⭐ Golden Star | `+3` | Bonus points + special effects |

Power-ups are accompanied by unique particles and sound effects.

### 💥 Particle Effects

The game features a lightweight particle system for visual feedback.

Particles are generated when:

- 🍎 Food is collected
- ⭐ A power-up is collected
- 💀 The player dies

Particles have their own position, velocity, lifetime, decay and size, allowing effects to remain smooth without external assets.

### 🔊 Procedural Audio

No audio files are required.

All sound effects are generated at runtime using the **Web Audio API**.

| Event | Sound |
|-------|-------|
| Movement | Soft sine blip |
| Food | Ascending tone |
| Power-up | Two-tone harmonic sequence |
| Game Over | Descending tone |

This keeps the entire game completely self-contained.

### 📈 Dynamic Difficulty

The game gets faster as your score increases.

```text
Starting speed    → 160 ms
Maximum speed     →  60 ms
```

The result is a simple difficulty curve:

**Easy to learn → increasingly difficult → surprisingly addictive.**

### 💾 High Scores

Your best score is stored locally using `localStorage`.

No account.

No server.

No database.

Your browser remembers your high score automatically.

---

## 🕹️ Controls

### Desktop

| Action | Keyboard |
|--------|----------|
| Move Up | `↑` / `W` |
| Move Down | `↓` / `S` |
| Move Left | `←` / `A` |
| Move Right | `→` / `D` |
| Pause / Resume | `Space` |
| Start | Any key / Click |
| Restart | Click / Tap |

### 📱 Mobile

On touch devices, an on-screen directional controller automatically appears.

The game is designed to remain fully playable on smaller screens.

---

## 🚀 Getting Started

There is **nothing to install**.

### Option 1 — Open directly

Download the repository and open:

```text
html-snake.html
```

in any modern web browser.

That's it.

### Option 2 — Clone the repository

```bash
git clone https://github.com/TrollingDEAD/html-snake.git
cd html-snake
```

Then open `html-snake.html`.

### Option 3 — Local web server

For development, you can also run a simple local server:

```bash
python -m http.server
```

Then open:

```text
http://localhost:8000
```

---

## 🧠 Technical Overview

Neon Snake deliberately avoids frameworks and external dependencies.

The game is implemented using:

- **HTML5** — Application structure
- **CSS3** — Interface and responsive layout
- **Vanilla JavaScript** — Game logic
- **Canvas 2D** — Rendering
- **Web Audio API** — Procedural audio
- **localStorage** — High-score persistence

### Game Loop

Rendering is driven by `requestAnimationFrame()`.

The game uses a fixed movement interval while rendering independently, allowing visual effects and particles to remain smooth even when the snake's movement speed changes.

```text
Input
  ↓
Game State
  ↓
Fixed Movement Update
  ↓
Collision Detection
  ↓
Game Logic
  ↓
Canvas Rendering
  ↓
Particles & Effects
```

### Game States

The game maintains several explicit states:

```text
READY
  ↓
PLAYING ←→ PAUSED
  ↓
GAME OVER
  ↓
RESTART
```

A separate `WON` state is also available for future gameplay extensions.

---

## 🎨 Customization

Most gameplay parameters can be adjusted directly inside the `SnakeGame` implementation.

| Parameter | Description | Default |
|-----------|-------------|:-------:|
| `gridSize` | Grid size | `20` |
| `baseInterval` | Starting movement interval | `160ms` |
| `minInterval` | Maximum speed | `60ms` |
| `foodColor` | Regular food color | `#ff6b6b` |
| `goldenColor` | Power-up color | `#ffd93d` |

Particle behaviour can also be customized through the particle emission and update logic.

Want a different snake design?

The snake rendering can be modified directly inside the Canvas drawing code.

---

## 📱 Browser Compatibility

Neon Snake is designed for modern browsers supporting:

- HTML5 Canvas
- ES6+ JavaScript
- Web Audio API
- localStorage
- Touch Events

Tested / intended to work with:

- Chrome
- Firefox
- Microsoft Edge
- Safari
- Mobile browsers on Android and iOS

If `localStorage` is unavailable, the game itself will continue to work — only high-score persistence will be affected.

---

## 📁 Project Structure

The project intentionally keeps its structure extremely simple:

```text
html-snake/
├── html-snake.html    # Complete game
├── README.md          # Documentation
└── LICENSE            # MIT License
```

No `node_modules`.

No build directory.

No dependency tree.

No configuration hell.

Just Snake. 🐍

---

## 🛠️ Roadmap

Potential future improvements:

- [ ] Additional power-ups
- [ ] Multiple game modes
- [ ] Difficulty selection
- [ ] Custom themes
- [ ] Leaderboard support
- [ ] More particle effects
- [ ] Additional sound effects
- [ ] Improved accessibility
- [ ] PWA support
- [ ] Offline installation

---

## 🤝 Contributing

Contributions, ideas and improvements are welcome.

If you have an idea for a new feature or find a bug:

1. Open an issue
2. Describe the problem or idea
3. Fork the repository
4. Create a feature branch
5. Submit a pull request

Keep it simple and keep it fun. 🐍

---

## 📄 License

This project is licensed under the **MIT License**.

See [`LICENSE`](LICENSE) for the complete license text.

---

## 👤 Author

Created by **TrollingDEAD**

GitHub:  
https://github.com/TrollingDEAD

---

<p align="center">
  <strong>🐍 Eat. Grow. Survive.</strong>
  <br>
  <sub>How long can you keep the snake alive?</sub>
</p>