# Project Falcon

Clear every arrow from a three-dimensional shape. Drag to turn the shape,
then tap or click an arrow whose route to the edge is clear. Removing one
arrow can open a path for another on a different face.

## Play locally

The game uses browser modules and includes Three.js in `vendor/`. No package
installation or build step is required. From the repository root, start a
local HTTP server. For example, with Python 3 installed, run

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [the game](http://127.0.0.1:8000/) in a browser with WebGL support.
Stop the server with Ctrl+C.

## Rules

![A clear route lets the arrow leave. A blocked route costs one chance. Removing the blocking arrow opens the path.](docs/architecture.svg)

- Follow the arrowhead to see which way a path exits. A different arrow
  occupying the continuation blocks the move.
- Each round starts with three chances. A blocked move costs one. Losing
  the last chance restarts the current round.
- Clear all three rounds to finish. Select **Again** to play from the start.

## Code map

| File | Responsibility |
| --- | --- |
| [index.html](index.html) | Page layout, progress indicators and local module imports |
| [main.js](main.js) | Scene rendering, rotation gestures, animations and round transitions |
| [hit.js](hit.js) | Resolving pointer taps to paths |
| [rules.js](rules.js) | Shapes, routes, occupied cells, remaining chances and win conditions |
