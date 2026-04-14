# charity: water Dash

A simple browser game inspired by charity: water’s mission to bring clean water to communities around the world.

Players move between lanes, avoid obstacles, collect water drops and jerry cans, and complete a five-stop campaign across different villages. The game is built with plain HTML, CSS, and JavaScript, with all visuals rendered on an HTML5 canvas.

## Overview

This project is a single-page arcade-style runner. The player travels through a campaign route, completing village-based objectives while managing lives, score, and resource collection.

Each level introduces a new location, mission target, and pacing. The interface includes a route map, HUD, overlays for start/completion/game over states, difficulty selection, touch controls, and lightweight sound effects.

## Features

- Five-level campaign progression
- Mission-based gameplay by location
- Three difficulty modes: Easy, Normal, Hard
- Keyboard and touch controls
- Canvas-rendered runner gameplay
- Score, lives, drops, and jerry can tracking
- Milestone messages and level completion overlays
- Mute toggle with generated sound effects
- Responsive UI styled around the charity: water brand

## Built With

- **HTML5** for page structure
- **CSS3** for layout, styling, and responsive design
- **Vanilla JavaScript** for game logic, rendering, input handling, and audio
- **HTML5 Canvas** for the game scene and animations
- **Web Audio API** for simple generated sound effects

## How to Run

No build tools or package installation are required.

1. Download or clone the repository.
2. Open `index.html` in a browser.
3. Click **Start Campaign** to begin.

For the smoothest experience, use a modern browser such as Chrome, Edge, or Safari.

## Controls

### Desktop
- **Left Arrow** or **A** = move left
- **Right Arrow** or **D** = move right
- **Space** = start, continue, or restart when overlays are visible

### Mobile / Touch
- Use the **Left** and **Right** touch buttons below the canvas.

## Gameplay

The player moves across three lanes while the world scrolls forward.

During each run, the goal is to:
- avoid hazards like rocks, barriers, markers, and mud
- collect water drops and jerry cans
- complete each village mission
- unlock and finish the full campaign route

Obstacle collisions can reduce lives or slow the player down. Missing collectibles lowers efficiency, which affects score growth over time.

The campaign includes these locations:
- Village in Kenya
- Rural Uganda
- Northern Tanzania
- Zambia Community Route
- Final Celebration Village in Ethiopia

## Project Structure

```text
index.html   # App layout, HUD, overlays, buttons, canvas, and footer links
style.css    # Visual design, layout, responsiveness, and component styling
script.js    # Game state, level system, rendering, controls, audio, and progression logic