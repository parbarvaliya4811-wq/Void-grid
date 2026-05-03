# The Physics Collection: Orbit & Void-Grid

A collection of professional-grade, zero-dependency web physics simulations exploring gravitational mechanics and spacetime manifold deformation. Built entirely with vanilla JavaScript and the HTML5 Canvas API.

### Overview
Orbit challenges players to guide a particle core to a destination wormhole. You cannot steer the core. Instead, you click/tap to place massive "Gravity Wells" that alter the core's trajectory in real-time. 

### Key Features
* **True Newtonian Math:** Uses the Inverse Square Law to calculate gravitational pull based on mass and distance.
* **Verlet Stability:** Ensures the core maintains a smooth trajectory even when accelerated to high velocities by multiple planetary bodies.
* **Procedural Architect:** 100 unique sectors generated using a seeded mathematical function, introducing "Dead Star" hazards as you progress.
* **Persistence:** Uses `localStorage` to save your exact sector automatically.

---

## Project 2: VOID-GRID (Elastic Manifold)
**Genre:** Non-Euclidean Mesh Puzzler  
**Physics Engine:** Mesh Deformation & Kinetic Momentum  

### Overview
Void-Grid is a tactile experience designed for touchscreens. You exist on an elastic spacetime fabric. Touching the screen "dents" the grid, creating a physical slope that your player core slides into. You must warp the mesh to navigate around moving barriers and reach the sector gate.

### Key Features
* **Real-Time Manifold Deformation:** Calculates the elastic tension and snap-back of thousands of connected grid vertices at 60FPS.
* **Sequential Lane Algorithm:** Obstacles are procedurally generated in strict mathematical lanes to ensure a 100% fair, non-overlapping path through all 100 sectors.
* **Game State Locks:** Advanced collision matrix that prevents multi-frame trigger bugs, ensuring levels progress perfectly from 01 to 100.
* **Touch-Native UX:** Built with `passive: false` event listeners to provide a flawless, jitter-free mobile experience.

---

## Technical Specifications
* **Languages:** HTML5, CSS3, Vanilla JavaScript (ES6+).
* **Rendering:** HTML5 `<canvas>` with optimized sub-stepping rendering loops.
* **Dependencies:** None. Completely standalone single-file architectures.

## How to Run
1. Download `orbit_final.html` or `void_grid_final.html`.
2. Open the file in any modern web browser (Chrome, Safari, Firefox).
3. **Note:** Void-Grid is highly recommended to be played on a touchscreen device or a mobile emulator for the intended tactile experience.

---
*Developed as a high-performance web-physics showcase.*
