# Guildhall AI — prototype

A first visual prototype for **Guildhall AI**: a cozy village that makes an AI workforce feel present, understandable, and connected to its work.

## Run it

Open `index.html` in a modern browser. It is a standalone prototype and does not need a build step or dependencies.

## In this prototype

- A responsive, illustrated isometric village with five clickable departments.
- Three distinct guild members with status indicators and animated idle sprites.
- A command bar that starts a simulated commission workflow: Lyra researches, Rowan writes, Finn crafts, and the guild returns a completed scroll to Town Hall for review.
- A live village activity feed, progress indicator, and map zoom controls.

The village movements are deliberately driven by the simulated workflow in this prototype. They are not yet connected to real AI sessions or agent activity. The next technical milestone is to replace the inline SVG scene with a PixiJS renderer and connect each character's state and destination to actual orchestration events.
