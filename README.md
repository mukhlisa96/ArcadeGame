

## 🏓 Pong Game (Python Turtle)

This project is a classic **Pong Game** implemented in Python using the built-in `turtle` graphics module.
Two players control paddles to bounce a ball back and forth while scoring points when the opponent misses.

---

### 🎮 Game Features

* Two-player paddle controls
* Ball movement with increasing speed
* Collision detection with walls and paddles
* Real-time score tracking
* Smooth animation using screen updates

---

### 🧩 Project Structure

```
pong_game/
│
├── main.py          # Main game loop (this file)
├── paddle.py        # Paddle class (movement controls)
├── ball.py          # Ball class (movement & collision logic)
├── scoreboard.py    # Score display
```

---

### ⌨️ Controls

| Player       | Key | Action    |
| ------------ | --- | --------- |
| Right Paddle | ↑   | Move Up   |
| Right Paddle | ↓   | Move Down |
| Left Paddle  | W   | Move Up   |
| Left Paddle  | S   | Move Down |

---

### ▶️ How It Works

1. The game screen is initialized with a black background
2. Two paddles, a ball, and a scoreboard are created
3. The game loop:

   * Updates the screen
   * Moves the ball
   * Detects collisions with walls and paddles
   * Updates scores when a paddle misses
4. The game continues until the window is closed

---

### 🧠 Key Concepts Used

* Object-Oriented Programming (OOP)
* Event-driven keyboard controls
* Collision detection
* Game loops and timing (`time.sleep`)
* Screen optimization using `tracer(0)`

---

### 🏁 Scoring Rules

* Right player scores when the left paddle misses
* Left player scores when the right paddle misses
* Ball resets to center after each point

---

If you’d like, I can also:

* Create a **GitHub-style README with badges**
* Add **difficulty levels**
* Optimize ball speed progression
* Review or refactor your game logic
