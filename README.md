# Catch The Embers

A browser game in plain JavaScript: move the flask to catch falling embers, avoid the cursed skulls, and grab the blue souls for an extra life.

**▶ Play it:** https://salim-marwani.github.io/2d-game-javascript/

![Gameplay screenshot](docs/screenshot.jpg)

## How to play

- **← / →** move the flask
- Embers: **+10 points**
- Skulls: **−1 life**
- Blue souls: **+1 life** (max 3)
- Three difficulty levels (Easy, Normal, Hard). Objects fall faster the longer you survive.
- Your best score is saved in the browser (`localStorage`).

## How it works

- Rendering uses the **DOM only**: each falling object is a `<div>` moved through CSS positions, with no canvas and no game engine.
- A `requestAnimationFrame` loop moves the objects and checks **collisions** between each object and the flask with `getBoundingClientRect()` overlap.
- Objects spawn on a timer (60% embers, 35% skulls, 5% souls), and a difficulty multiplier increases over time to raise the fall speed.
- Particle bursts and floating "+10" / "−1 Life" text give feedback on each catch.
- The layout and menus use HTML/CSS and Bootstrap 5.

## Run locally

There's no build step. Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000   # then open http://localhost:8000
```

---

2nd-year academic project, IIT Sfax.
