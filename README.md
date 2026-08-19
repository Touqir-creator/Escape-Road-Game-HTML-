# 🚗 Escape Road

> **Escape the chaos of coding as well as from the cops.** 🚓💨

**Escape Road** is a browser-based arcade-style driving game built with **HTML, CSS, and JavaScript**. The goal is simple: keep driving, avoid obstacles, collect power-ups, and survive for as long as possible while your score keeps increasing.

## 🎮 About the Game

Escape Road is designed around a fast-paced endless-road gameplay experience. As the game progresses, the difficulty increases, requiring quicker reactions and better timing to avoid incoming obstacles.

The game includes a real-time game loop that continuously updates the player, obstacles, power-ups, score, difficulty, and background animation.

## ✨ Features

* 🚗 Player-controlled vehicle
* 🚧 Dynamic obstacles
* ⚡ Collectible power-ups
* 🛡️ Shield ability for protection
* 🐌 Time-slowing power-up
* 📈 Score and score multiplier system
* 🔥 Increasing difficulty as the game progresses
* 🌆 Parallax background effect
* 💥 Collision detection
* 🔄 Game restart system
* 🎯 Continuous real-time gameplay using `requestAnimationFrame()`
* ⌨️ Keyboard-based controls

## 🕹️ Controls

| Key                     | Action  |
| ----------------------- | ------- |
| `Space`                 | Jump    |
| `Space` after Game Over | Restart |

## 🛠️ Technologies Used

* **HTML5** for the game structure
* **CSS3** for styling and visual presentation
* **JavaScript** for gameplay logic, animations, collision detection, scoring, obstacles, power-ups, and game state management
* **HTML5 Canvas** for rendering the game

## ⚙️ Game Mechanics

### Obstacles

Obstacles are generated continuously and move across the game area. The player must avoid them to stay alive.

### Power-Ups

Power-ups appear during gameplay and provide temporary advantages, including:

* **Shield:** Protects the player from collisions.
* **Time Slow:** Temporarily slows down the game.

### Scoring

The player's score continuously increases during gameplay. A score multiplier system adds another layer of progression.

### Difficulty

The game dynamically increases its difficulty by adjusting gameplay parameters such as obstacle speed and spawn intervals, making longer runs progressively harder.

## 🔄 Game Loop

The game uses JavaScript's `requestAnimationFrame()` to continuously:

1. Update the player
2. Update obstacles
3. Update power-ups
4. Generate new obstacles
5. Generate power-ups
6. Check collisions
7. Update difficulty
8. Increase the score
9. Remove objects that leave the screen
10. Render the updated game state

## 📁 Project Structure

```text
Escape-Road-Game-HTML-
│
├── index.html
├── Escape Road.javascript
└── README.md
```

## 🚀 How to Run

1. Clone this repository.
2. Open the project folder.
3. Open `index.html` in a modern web browser.
4. Start playing and try to survive as long as possible.

No additional installation or dependencies are required for the basic game.

## 🎯 Project Purpose

This project was created as a practical JavaScript game-development project to explore:

* Canvas-based game development
* JavaScript game loops
* Object movement and animation
* Collision detection
* Game state management
* Dynamic difficulty
* Power-up mechanics
* Keyboard event handling
* Real-time score systems

## 🚧 Future Improvements

Some ideas for future versions include:

* 🚓 Police AI and pursuit mechanics
* 🚘 Multiple playable vehicles
* 🗺️ Different road environments
* 🔊 Sound effects and background music
* 🏆 High-score leaderboard
* 📱 Better mobile controls
* 🎨 More vehicle and obstacle animations
* 💰 Coins and an in-game reward system
* 🌙 Multiple game environments

## 🌐 Live Demo

Play the game online through the **GitHub Pages deployment** linked to this repository.

## 👨‍💻 Developer

**Touqir Creator**

Built as a hands-on project to practice and improve frontend and JavaScript development.

---

⭐ If you enjoyed the game, consider giving the repository a star!
**Escape the road. Avoid the cops. Beat your high score. 🚗💨**

