# 🚀 RocketLearn

**Learn Java by flying through the solar system.**

RocketLearn is an educational space-shooter quiz game built in Java. Questions about programming appear on screen, the answers fall as asteroids, and you steer your rocket and shoot the right one. Answer well to travel from Earth out across the solar system, and finally face **The Star** and its fifty questions at the end of the journey.

It was built as a group project at **National University – Las Piñas**.

---

## 📸 Screenshots

![RocketLearn main menu](screenshots/main-menu.png)

| Shoot the right answer | Plan your route |
|---|---|
| ![Answer asteroids falling toward the rocket](screenshots/gameplay.png) | ![Select Level screen with the planets](screenshots/select-level.png) |

---

## ✨ Features

- **Shoot the right answer.** Every question's choices fall as asteroids, each one randomly shaped and colored for the planet you're on.
- **A journey across 9 destinations.** Earth, Mars, Jupiter, Saturn, Uranus, Neptune, Venus and Mercury each have their own look and a gameplay twist (a shorter timer, heavier gravity, less friction and more), plus a space fact when you arrive. The Star waits at the end.
- **81 built-in questions across 9 topics:** Programming Basics, Variables & Types, Operators, Conditionals, Switch Statements, Loops, Arrays, Flowcharts and Algorithms.
- **Learn from mistakes.**
  - *Explain mode* shows why an answer was wrong.
  - *The Notebook* keeps every question you've missed so you can reread and drill it until it sticks.
- **Flight School:** a short guided first flight that teaches steering, shooting, boosting, slowing and power-ups.
- **Daily Flight:** ten questions a day, the same ten for everyone on that date, so a class can compare scores.
- **Power-ups:** Shield, Freeze and 50/50.
- **Rewards:** medals for each planet, plus eight unlockable rocket paint jobs and engine trails.
- **Pilot profiles:** each player on a shared computer keeps their own save, which is ideal for a school computer lab.
- **High scores:** a top-five table of the best runs.

### 🍎 For teachers

- **Use your own questions.** Put a plain-text `questions.txt` beside the game to replace the built-in questions. No Java and no recompiling are needed. If the file has a mistake, the game lists every problem with its line number in `questions_errors.txt`.
- **Results export.** Export a player's results as a spreadsheet, with accuracy per topic, each planet finished with its medal, and every question answered.

### ♿ Accessibility

- **Read aloud.** Questions can be read out with the computer's own voice for players who find reading hard.
- **Controller support.** Xbox-style controllers work with no extra libraries.
- **Rebindable keys** and **graphics quality settings**, so the game stays smooth on slower machines.

---

## 🎮 Controls

| Action | Keyboard | Controller |
|---|---|---|
| Steer | `A` / `D` or `←` / `→` | Left stick |
| Shoot | `Space` | `A` |
| Boost | `W` or `↑` | — |
| Slow down | `S` or `↓` | — |
| Show/hide question panel | `Tab` | `Back` |
| Pause / back | `Esc` | `Start` / `B` |
| Fullscreen | `F11` | — |

Keyboard controls can be changed in **Settings**.

---

## ▶️ How to run

### Option 1: Download and play (easiest)

1. Install **Java 22 or newer** (for example, [Eclipse Temurin](https://adoptium.net/)).
2. Download **`RocketLearn-1.1.0.jar`** from the [latest release](https://github.com/mclianmalvar/RocketLearn/releases/latest).
3. Double-click it, or run:

```bash
java -jar RocketLearn-1.1.0.jar
```

### Option 2: Build from source

**Requirement:** JDK **22 or newer**. The controller support uses Java's Foreign Function & Memory API, which became final in Java 22. RocketLearn has no other libraries or dependencies.

```bash
# 1. Clone the repository
git clone https://github.com/mclianmalvar/RocketLearn.git
cd RocketLearn

# 2. Compile
javac -d out src/rocketlearn/*.java

# 3. Run
java -cp out rocketlearn.RocketLearn
```

On Windows, you can run the same commands in Command Prompt or PowerShell.

To check a teacher's `questions.txt` for mistakes without opening the game:

```bash
java -cp out rocketlearn.QuestionFile check
```

---

## 📁 Project structure

| Path | What it is |
|---|---|
| `src/rocketlearn/RocketLearn.java` | Entry point and main game loop |
| `src/rocketlearn/QuestionBank.java` | The built-in questions and their explanations |
| `src/rocketlearn/Planet.java` | The destinations and their gameplay traits |
| `src/rocketlearn/QuestionFile.java` | Loads a teacher's `questions.txt` |
| `src/rocketlearn/ResultsExport.java` | Exports results for teachers |
| `screenshots/` | Images used in this README |

---

## 🛠️ Built with

- **Java**, with **Swing / Java 2D** for all graphics, which are drawn in code.
- **Java Foreign Function & Memory API** for Windows XInput controller support.
- No external libraries.
