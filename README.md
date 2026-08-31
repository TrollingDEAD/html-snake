🐍 Neon Snake
A polished, single‑file HTML5 Snake game with smooth 60 fps gameplay, procedural sound effects, particle bursts, and unique power‑ups. No dependencies – just open and play.

✨ Features
Fluid 60 fps rendering with a clean, dark neon aesthetic.

Procedural sound effects (Web Audio) for eating, power‑ups, movement, and game over.

Particle system that erupts on food collection and death.

Power‑up system – golden star fruits that grant +3 points and a satisfying visual/sound reward.

Dynamic difficulty – the snake speeds up as your score grows.

High‑score persistence using localStorage.

Responsive design – plays great on desktop, tablet, and mobile.

Touch controls with on‑screen directional buttons.

Pause / resume via Spacebar or on‑screen button.

Full‑screen support (browser‑dependent).

🎮 How to Play
Start – Press any key, click/tap the canvas, or hit the Start Game button.

Control – Use the Arrow Keys or WASD to steer the snake.

Eat – Collect regular red fruits for +1 point.

Power‑up – Collect golden star fruits for +3 points (they appear every third meal).

Avoid – Walls and your own tail. Collision ends the game.

Pause – Press Space or the Pause button (mobile).

Restart – After game over, click/tap to restart.

🖥️ Installation & Running
This is a single self‑contained HTML file. No build tools or servers are required.

Option 1 – Download and open locally

Save the index.html file to your computer.

Double‑click it to open in your browser.

Option 2 – Run a local server (optional, for best performance)

Using Python: python -m http.server then visit http://localhost:8000.

Using Node.js: npx serve then open the provided URL.

🧠 Technical Architecture
The game is built with vanilla JavaScript, Canvas 2D, and the Web Audio API.

Game Loop
RequestAnimationFrame drives a fixed‑time‑step update with interpolation.

The snake moves at a variable interval that shortens as the score increases (max speed at ~60ms).

Input is queued to prevent missed turns.

Sound Manager
Uses an AudioContext to generate short, synthesized tones.

eat – ascending sine sweep.

powerup – two‑tone harmonic sequence.

gameover – descending sawtooth.

move – soft click‑like sine blip.

All sounds are lightweight and require no external assets.

Particle System
Each particle has position, velocity, lifetime, decay, size, color, and gravity.

Emitted on food collection and death, with varying colours (red for regular, gold for power‑up, pink for death).

Particles are updated and rendered each frame with fading opacity.

State Management
Clear states: ready, playing, paused, gameover, won.

The overlay UI adapts to each state.

Input Handling
Keyboard: Arrow keys, WASD, Space.

Touch: on‑screen grid buttons (auto‑shown on touch devices).

Canvas click/tap for start/resume.

🎨 Customization
You can tweak various parameters directly inside the SnakeGame class.

Variable	Description	Default
gridSize	Number of cells per side	20
baseInterval	Starting speed (ms per tick)	160
minInterval	Maximum speed (ms per tick)	60
foodColor	Colour of regular food	#ff6b6b
goldenColor	Colour of power‑up food	#ffd93d
Particle counts and speeds	Adjust inside emit() calls	varies
To change the snake's appearance, modify the drawing code inside _draw().

📱 Responsive & Mobile
The canvas maintains a 1:1 aspect ratio.

On screens smaller than 600 px, the UI scales down and touch controls appear.

Touch buttons are large enough for thumbs and provide haptic‑like feedback.

The game is fully playable on iOS and Android.

🧪 Compatibility
Works in all modern browsers (Chrome, Firefox, Safari, Edge).

Web Audio requires user interaction to start (handled automatically).

localStorage is used for high scores – if disabled, the game still runs (high score will not persist).

📄 License
This project is released under the MIT License – feel free to use, modify, and distribute.

🙌 Credits
Created as a demonstration of a polished single‑file HTML game.
Sound design uses the Web Audio API, visuals are drawn on Canvas.

Enjoy the game! 🚀

