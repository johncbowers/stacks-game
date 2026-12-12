# Stacks

## Goals and implemented scope
Plane-partition transfer puzzle in 3×3×3, 4×4×4 or 5×5×5 boxes. Select top of a stack, then an edge-adjacent destination to move one cube while preserving the stepped shape. Default 3×3×3 retains exact original puzzle generation. Changing size starts a new puzzle. Inventory is floor(n³/2): 13,32,62 cubes. New puzzle, Undo, Restart, Hint, help, solved banner, accessible column buttons and orthographic elevation control are implemented. Flat neutral product interface preserves blue board colors, selection/blocked colors and translucent green destinations.

## Mathematical definitions
State is n² integer heights in [0,n], nonincreasing along both grid indices: h[i,j]>=h[i+1,j] and h[i,j]>=h[i,j+1]. Total inventory is fixed. A move transfers one unit between columns at grid Manhattan distance one and validates the resulting state atomically. Every move is reversible. The fixed-volume graph need not be connected. Stepped boundaries correspond to lozenge-tiling surfaces; this renderer draws piles, not a complete hexagon tiling or single-flip game.

## Generation and hints
**3×3×3:** enumerate exactly 83 volume-13 states. Construct all legal transfer edges, BFS exact distances, and filter out starts that can reach their target without ever increasing L1 target-height mismatch (including plateau moves). Retain distance>=10. There are 184 ordered start/goal pairs. Display true optimal par and use shortest-path hints.

**4×4×4 and 5×5×5:** no exhaustive state graph. Grow a valid target using legal additions until inventory is reached, then perform a bounded random walk in the transfer graph, preferring unvisited states. Erase loops, retain a sufficiently separated encountered state, and reverse its recorded path to obtain a guaranteed legal route home. Generation does not promise non-greedy necessity or optimality. Never display par on these boards; Hint explicitly says Recorded route. On player deviation prepend the inverse of the player's move to the known route; when following its first step, drop it. Thus the route remains valid from the current state, possibly retracing detours. Undo/Restart restore state, count and matching route. New puzzle clears history. Undo disables with empty history; Restart disables at the starting state; Hint disables at the target.

Last start/target is remembered separately by size in `stacks.lastPuzzle.v2.N`. Size 3 excludes both previous start and target from sampling. Large sizes retry to avoid repeats but cannot promise indefinite unique play. Unavailable storage degrades to session memory. No save-game recovery.

## Rendering / UI decisions
`index.html` holds core styles, markup and all JS. `ui.css` contains designer-created flat UI overrides: one title/settings row, compact play toolbar, board, bottom status, small selection key. Rules are in ? dialog. More contains elevation, puzzle metadata and collapsed column controls; buttons keep focus through redraw. The two local files must be deployed together; no external dependencies or build step.

Both playable and target piles draw separate unit-cube side faces with white seams. Gold/red marks top cube selection; ghost green cubes preview legal destinations. Hover marks the actual clickable face. Side walls block picking of obscured tops. Only top faces/base cells initiate picks; previews don't intercept events. Blocked stacks remain selected and can be replaced/cancelled. Accessible column labels include current and target heights.

Projection s*(i−j,(i+j)*sin(e)−sqrt(2)*k*cos(e)) has orthogonal equal-norm screen rows, so all elevations are true orthographic views. Default asin(1/sqrt(3)) is isometric. `pileFrame` fits the entire n³ box to fixed view rectangles, preserving proportions. Mobile uses tall 840×1180 layout with target above the larger playable pile. Pointer conversion shares logical dimensions. Fit never scales one coordinate independently.

## Files, run and testing
- `index.html`, `ui.css`: static app.
- `test.cjs`: dependency-free Node/VM tests; `npm test` (no install).
- `README.md`, `package.json`, `.nojekyll`, `.github/workflows/test.yml`: standalone documentation/testing/Pages/CI.

Tests pass original exhaustive 83-state/184-challenge checks, volumes, inverse edges, mismatch necessity, par, optimal solve, hint/reset/undo, repeated-start exclusion, hover/status, unit-cube side geometry and true projection. New tests cover n=4/5 target/start validity and volume, replay of every recorded route, repeated puzzle generation, deviations/undo/Restart route recovery, solved detection, no false par, correct hint wording and returning to the exact small-board implementation. Browser verification is recorded separately after deployment; tests alone do not verify appearance or physical touch use.

## Completed and outstanding tasks / limitations
Completed size options, scalable reachable scrambles, honest hints/par behavior, dynamic renderer, flat designer CSS, help/keyboard controls and extended tests. Outstanding: browser/mobile visual checks, saved games/sharing, advanced solvers, stronger large-board difficulty guarantees, optional board orbit/zoom. Large-board hints can be long and retrace player moves; they are not shortest solutions. Painter occlusion remains approximate; some tops require a different elevation or the accessible column controls. No guarantee all large-board starts force a mismatch increase. Generation is bounded but synchronous.

## Deployment
Repo https://github.com/johncbowers/stacks-game ; Pages main/root at https://johncbowers.github.io/stacks-game/ . Open index.html with adjacent ui.css or use a static server. Push app, CSS, docs and tests together. Actual source/Pages status must be checked before claiming deployment.

## Current verification / publication status (2026-12-12)
All dependency-free Node/VM tests pass for this revision. Actual Canvas output was captured using a native Canvas harness and visually inspected for desktop and phone proportions; this exercises renderer code, not browser layout or pointer delivery. Real-browser testing could not be completed: no browser executable is installed locally, installation is blocked, and the separate cloud browser cannot reach the local server. Physical-device touch QA is outstanding.

Changes are committed locally. GitHub push was attempted and failed because this workspace has no credentials; the existing published game is still the earlier version. A recovery bundle includes source and git patches. Apply/push those commits from an authenticated checkout, run the tests again, then check Pages before marking deployment verified.
