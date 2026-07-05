# Shortest Path Visualiser

## Overview

A web application that lets a user set up a grid with a start point, an end point and walls, then visualises a shortest-path algorithm finding and displaying the shortest route between the two points.

The system MUST be split into two independently runnable components:

- A **backend** exposing an HTTP API that computes the shortest path.
- A **frontend** that renders the grid, handles all user interaction, and animates the result returned by the backend.

The frontend MUST NOT compute the path itself. All pathfinding happens on the backend.

Technology choices (language, framework, build tooling) are left to the implementer, but the two components must communicate only via the HTTP API defined below.

## The grid

- The grid is **100 columns x 100 rows** (10,000 cells).
- Each cell is rendered as a **10px x 10px** square, so the full grid is 1000px x 1000px.
- Default cell appearance: **gray fill with a light blue border**.
- Cell states and colours:

| State   | Colour |
|---------|--------|
| Empty   | Gray (light blue border) |
| Start   | Green  |
| End     | Red    |
| Wall    | Black  |
| Visited (explored by the algorithm) | Purple |
| Path (final shortest path) | Yellow |

## User interaction

### Clicking

Clicking an **empty** cell assigns it a role using this precedence:

1. If no start cell exists, the clicked cell becomes the **start** (green).
2. Otherwise, if no end cell exists, the clicked cell becomes the **end** (red).
3. Otherwise, the clicked cell becomes a **wall** (black).

Clicking a cell that is already coloured (green, red or black) **unselects** it: the cell returns to the empty state. If the start is unselected, the next click on an empty cell sets the start again (per the precedence above); likewise for the end.

Constraints:

- At most **one** start cell and **one** end cell may exist at any time.
- A cell holds exactly one role: a start or end cell cannot also be a wall.

### Dragging

- Pressing the mouse button and dragging across the grid marks every empty cell passed over as a **wall** (black).
- Dragging only paints walls. It MUST NOT create or move the start or end cells, and MUST NOT overwrite existing start, end or wall cells.
- A drag that begins on an already-coloured cell MUST NOT unselect it (unselection is a click, not a drag).

### Controls

Two buttons are displayed alongside the grid:

- **Go** — starts the pathfinding visualisation.
  - MUST be disabled until **both** a start and an end cell have been marked.
  - MUST be disabled while a visualisation is running.
- **Reset** — restores the grid to its original state: all cells empty (gray), no start, no end, no walls, no visited or path colouring. If a visualisation is running, Reset stops it immediately before clearing.

While a visualisation is running, grid editing (clicking and dragging) MUST be ignored.

## Pathfinding

- Movement is **orthogonal only**: up, down, left, right. No diagonal moves.
- All moves have equal cost, so the shortest path is the one with the fewest cells. Breadth-first search satisfies this; any algorithm is acceptable provided it guarantees a shortest path under these rules.
- Walls are impassable. The path may not leave the grid.

### API contract

The backend MUST expose:

```
POST /api/shortest-path
Content-Type: application/json

{
  "width": 100,
  "height": 100,
  "start": { "x": 3, "y": 7 },
  "end":   { "x": 90, "y": 42 },
  "walls": [ { "x": 10, "y": 0 }, { "x": 10, "y": 1 }, ... ]
}
```

Coordinates are zero-based, `x` is the column, `y` is the row.

Response when a path exists (HTTP 200):

```
{
  "found": true,
  "visited": [ { "x": 3, "y": 7 }, { "x": 4, "y": 7 }, ... ],
  "path":    [ { "x": 3, "y": 7 }, ..., { "x": 90, "y": 42 } ]
}
```

- `visited` lists every cell explored by the algorithm, **in exploration order**. It includes the start cell and excludes wall cells.
- `path` lists the cells of a shortest path in order from start to end, inclusive of both.

Response when no path exists (HTTP 200):

```
{
  "found": false,
  "visited": [ ...exploration order as above... ],
  "path": []
}
```

Requests with invalid input (start/end missing, out of bounds, start equals end, start or end on a wall) MUST return HTTP 400 with a JSON error message.

## Visualisation

When the user presses **Go**:

1. The frontend sends the current grid state to the backend.
2. On response, the frontend animates the exploration: visited cells are coloured **purple** progressively, in the exact order returned in `visited`. The exploration MUST be visibly step-by-step, not painted all at once. Batching several cells per animation frame is acceptable as long as ordering is preserved and the progression is perceptible.
3. When the exploration animation completes, the cells in `path` are coloured **yellow**, marking the shortest path. Path colouring overrides the purple visited colouring.
4. The start and end cells keep their green and red colours throughout — they are never repainted purple or yellow.
5. If `found` is `false`, the exploration animation still plays, and afterwards the frontend shows a clearly visible message stating that no path exists.

After a visualisation completes, pressing Go again re-runs the algorithm on the current grid (after clearing any previous purple/yellow colouring). Editing the grid after a run is allowed and clears the purple/yellow colouring of the previous run.

## Acceptance criteria

1. The grid renders as 100x100 cells of 10px, gray with light blue borders.
2. First click on an empty cell creates the green start; second click creates the red end; subsequent clicks create black walls.
3. Clicking a green, red or black cell returns it to empty.
4. After unselecting the start, the next empty-cell click recreates the start (green), not a wall.
5. Dragging paints multiple black walls in one gesture and never affects start/end cells.
6. Go is disabled with no start or no end, and enabled when both exist.
7. Pressing Go animates purple visited cells progressively in backend-provided order, then paints the yellow shortest path.
8. The yellow path is a shortest path: no shorter orthogonal path exists for the given walls.
9. When the end is unreachable, the exploration animates and a "no path" message is shown; no yellow cells appear.
10. Reset restores the initial empty grid at any time, including mid-animation.
11. The pathfinding is performed by the backend via `POST /api/shortest-path`; disabling JavaScript-side pathfinding logic must be verifiable by inspecting that the frontend contains no search algorithm.
12. Invalid API requests receive HTTP 400.
