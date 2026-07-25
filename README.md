<p align="center">
  <img src="strangerthingshed.png" width="500" alt="Stranger Things title art">
</p>

# Stranger Things Grid Game

A side-scrolling, grid-based Java game inspired by Stranger Things — search for Will while dodging monsters in the forest. Built in 2017, one of my earliest programming projects.

<p align="center">
  <img src="intro.png" width="550" alt="Game instructions screen">
</p>

---

## Premise & gameplay

You pick a character — the default sprite, Dustin, Lucas, or Eleven — and scroll through an auto-generated forest, moving up and down to grab collectibles and avoid hazards while searching for Will.

<p align="center">
  <img src="dustin.gif" width="90" alt="Dustin sprite">
  &nbsp;&nbsp;
  <img src="lucas.gif" width="90" alt="Lucas sprite">
  &nbsp;&nbsp;
  <img src="eleven.gif" width="90" alt="Eleven sprite">
</p>
<p align="center"><em>Playable character sprites</em></p>

**Game loop (`Game.java`):**
- `play()` runs the main loop while `!isGameOver`, ticking roughly every 100ms
- Each tick: reads input via `handleKeyPress()`, checks loss conditions via `isGameOver()`, updates the on-screen title/score via `updateTitle()`
- Every 300ms, `scrollLeft()` shifts the entire grid left (clearing anything scrolled off-screen) and `populateRightEdge()` spawns new collectibles/hazards on the right edge — the core of the side-scrolling effect

**Controls:** arrow keys (keycode 38 = up, 40 = down), bounds-checked so the character can't move off the grid. Movement triggers `handleCollision()` to resolve whatever's in the new cell.

**Scoring / health:**

<p align="center">
  <img src="get.gif" width="70" alt="Health pickup">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="avoid2.gif" width="70" alt="Monster hazard">
</p>

| Sprite | Effect |
|---|---|
| `get.gif` | +5 health |
| `get2.gif` | **Win condition** — this represents Will; collecting it ends the game |
| `avoid.gif` | -5 health |
| `avoid2.gif` (pictured above) | -20 health — the bigger monster hazard |

- Score formula: `timesGet - (timesAvoid * 3)`, functioning as the health/lose meter
- Losing triggers when health drops below zero, checked every tick in `isGameOver()`

**Audio:** `gamemusic1.wav` loops continuously as background music; four separate `.wav` effects play on specific collision events.

**Setting:** the scrolling backdrop is a night-time forest scene bordering a chain-link fence — a nod to the Hawkins National Laboratory fence from the show.

<p align="center">
  <img src="background1.gif" width="500" alt="Forest background art">
</p>

---

## Outcomes

<p align="center">
  <img src="end.png" width="420" alt="Win screen - You found Will">
  &nbsp;&nbsp;
  <img src="gameover.jpg" width="420" alt="Game over screen">
</p>
<p align="center"><em>Win screen (left) vs. game over screen (right)</em></p>

---

## Architecture

Rather than using a game engine, the rendering and input system is built from scratch on top of Swing:

**`Grid.java`** — a custom `JComponent` subclass that is the whole display/interaction layer:
- Backed by a `Cell[][]` 2D array
- Implements `KeyListener` and `MouseListener` directly
- Exposes **polling-based** input (`checkLastKeyPressed()`, `checkLastLocationClicked()`) instead of pure event callbacks, so the game loop can ask "what happened since I last checked" on its own schedule
- `paintComponent()` handles the actual rendering — drawing each cell's color or image, plus gridlines
- Includes `loadImage()`, `setImage()`, `save()`/`load()` for image persistence, and `showMessageDialog()` for simple popups

**`Cell.java`** — a minimal data holder per grid square: a `color` and an `imageFileName`, with plain getter/setter access. A cell renders as either a flat color or an image, decided by whichever is set.

**`Location.java`** — a small row/column value object (`getRow()`, `getCol()`, `equals()`, `toString()`) used throughout `Grid` to reference positions on the board.

**`Color.java`** — a hand-rolled RGB color type (red/green/blue ints, `equals()`, `toString()`) built instead of just using `java.awt.Color` — reimplementing a basic value object from first principles.

---

## What this repo demonstrates

- Real-time game loop design with independently-timed updates (100ms movement/input tick vs. 300ms scroll/spawn tick)
- Custom 2D rendering on top of Swing (`JComponent`, `paintComponent`, `BufferedImage`)
- Polling-based input handling layered over Java's event-listener model
- Basic collision detection tied to a scoring/health system
- Value-object design (`Location`, `Color`) built from scratch rather than reached for off the shelf — early but genuine OOP fundamentals
