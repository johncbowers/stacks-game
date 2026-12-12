# Stacks

## Goals and implemented requirements
A planning puzzle on an ICERM-inspired stepped cube. Transfer cubes between edge-adjacent columns, keeping a fixed 13-cube inventory and a valid plane partition, to match a target. Implemented: 3 × 3 columns of height 0–3, source/destination selection by top faces or labeled buttons, gold legal selections, red blocked selections, hover highlights and pointer cursors, translucent green destination cube previews, persistent board-bottom live feedback, generated difficult puzzles, exact optimal par, shortest-path hint, move count, undo, restart, and adjustable orthographic camera elevation. Player instructions explain selecting a top cube, edge-sharing destinations (including empty positions), the two back-to-front directions, allowed equal heights, and the three-cube height cap.

## Mathematics and algorithms
Heights h[i][j] are integers in [0,3], nonincreasing in both indices, with total volume 13. There are exactly 83 such states (enumerated at initialization). A move transfers one cube from column a to b with Manhattan grid distance one; the final state must satisfy bounds and monotonicity. Transfers are atomic; intermediate removal need not be separately exposed. Every edge is reversible. This restricted move graph need not be connected.

Enumerate all states and their legal transfer edges. For each candidate target, breadth-first search gives exact shortest distances within its connected component. To detect greedy-solvable starts, search outward from the target along edges that never decrease L1 height mismatch. Reversing these routes gives exactly the starts admitting a solution with nonincreasing mismatch. Exclude all such starts and all starts less than 10 moves away. Randomly choose among the remaining ordered start/target pairs. Every generated puzzle therefore requires at least one strict mismatch increase, even allowing any number of plateau moves. This is stronger than rejecting a particular greedy policy, but does not claim to defeat every conceivable heuristic. All puzzles are reachable by construction.

A hint chooses a neighbor whose exact target distance is one less. Par is the shortest distance from the original start. Restart restores that start; undo restores both state and move count, including after restart. No free additions/removals or empty-pile reset remain.

Cube-pile boundaries have the standard lozenge-tiling interpretation. The renderer shows top and visible side faces rather than an explicit hexagon tiling. Projection is `s*(i-j, (i+j)*sin(elevation) - sqrt(2)*k*cos(elevation))`. Screen basis rows `(1,-1,0)` and `(sin(e),sin(e),-sqrt(2)*cos(e))` are perpendicular and both have length sqrt(2), so this is a uniformly scaled orthographic camera for every slider angle (20–45 degrees). Default elevation is asin(1/sqrt(3)) ≈35.2644 degrees, giving equal projected unit-edge lengths 2s/sqrt(3) and 120-degree axis angles. The previous `(i-j, (i+j)/2 - scale*k)` formula distorted cubes and has been replaced. Legal transfers pair a removal and addition; they are not single lozenge flips.

## Correctness criteria and testing
Run `node test.cjs` from this project folder. Tests exhaustively verify 83 states, volume, monotonicity, all graph-edge inverses and two-unit L1 state changes. For every eligible puzzle they verify reachability, exact par >=10, and absence of any nonincreasing-mismatch solution. Interaction regression checks cover idle instructions, blocked source highlighting/reselection, legal destination lists, cancellation, side-wall occlusion in hit testing, hover/cursor reset, and message persistence across redraws. Variety tests verify all previous pairs admit alternatives, 100 consecutive selections change both start and target, simulated reload excludes the stored pair, and storage failure leaves generation working. Tests also solve a puzzle in exactly par moves, reject a nonadjacent transfer, and check undo, restart, solved hint and unsolved hint. These passed after the rule change.

Manual browser QA remains outstanding. Select columns on both canvas and buttons; check gold/red selection, hover, translucent previews and cancellation, invalid destinations, occluded top-face picking, keyboard focus after redraw, hint instructions, and restart/undo. Compare source/destination grid indices with heights shown in both piles.

## Rendering
Both the playable pile and target render side faces separately for each unit cube, with white horizontal seams instead of full-height fused side rectangles. Selection and hover colors extend onto the top cube’s two side faces only, so the movable piece is visually distinct from lower cubes. Side faces still block picking of hidden tops; move rules and geometry are unchanged. Automated rendering-geometry checks verify 26 unit-height side faces for the 13 cubes, nine clickable column tops, and legal destination behavior after selection. Projection tests verify equal-norm orthogonal camera rows across the elevation range, equal edge lengths and 120-degree axes at the isometric default, and scene bounds for the full 3 × 3 × 3 box. Visual browser QA remains outstanding.

## Interaction decisions
The DOM live-status message sits inside the board panel directly below the canvas, rather than in the sidebar. Blocked stacks stay selected in red until cancelled or replaced. Legal source selection is gold and all legal destination cubes are drawn as translucent dashed green overlays. Click the existing top face or empty base beneath a preview, rather than its elevated ghost face. Preview geometry does not intercept pointer hits. Pick testing walks the painter order including opaque side walls so hidden top faces cannot be clicked through foreground walls. Hover redraws preserve action/hint messages. Column buttons share selection styling and are updated without replacement.

## Known limitations and unresolved questions
No exact ICERM logo tiling, direct rhombus flips, transfer animation, larger board, saved progress, or sharing. Difficulty is measured by optimal length and compulsory mismatch increase, not user testing. The generator has 184 eligible ordered pairs (54 distinct starts and 24 distinct targets). New puzzle excludes both the previous start and previous target, then samples uniformly from the remaining pairs; older puzzles can recur. Last pair is persisted under localStorage key `stacks.lastPuzzle.v1`, so reload also excludes it. If browser storage is unavailable, session-only exclusion still works but cannot survive a reload. A visible puzzle number distinguishes the ordered pairs. Side walls use painter ordering; actual browser occlusion must be inspected. Column buttons are created once and updated in place so selection redraws preserve keyboard focus. The elevation slider changes camera elevation, not cube proportions. All target and start states have 13 cubes.

## Code organization and decisions
- `README.md`: player rules, standalone setup, and GitHub Pages publishing instructions.
- `test.cjs` and `package.json`: standalone dependency-free tests via `npm test`.
- `.github/workflows/test.yml`: Node 22 CI on push/PR/manual trigger. `.nojekyll`: plain static Pages publishing.
- `index.html` contains all markup, CSS, and JavaScript. No build, dependencies, downloads, assets, or network calls are required. Each project can be copied and run independently.
- Canvas 2D renders the geometry, with explicit mathematical transforms rather than a 3D library. This makes the prototype portable and its mathematics inspectable. Canvas backing resolution is twice its logical 840 × 620 size; CSS scales it responsively.
- DOM controls expose settings and a live status message. The header uses an in-page rules link; the app has no dependency on the workshop gallery.
- Artwork is an ICERM-inspired blue cube, not a traced or exact official logo. Source visual reference: https://icerm.brown.edu/about/nsf/reports/2017Final.pdf (cover). Do not claim institutional endorsement.

## Run, test, deploy
Open this project's `index.html` directly in a current browser; no server is needed. Optionally run `python3 -m http.server 8000` from this project folder, then visit `http://localhost:8000/`. Publish this folder’s contents at a repository root using GitHub Pages branch deployment; follow README.md. No repository has been created and no deployment has been performed.

From the repository root run `node test.cjs`. The dependency-free runner extracts each inline script, supplies a minimal DOM/canvas stub, runs initial rendering and control smoke tests, and checks the mathematical invariants described below. This checks logic, not browser rendering or real pointer behavior.

Automated logic tests passed on 2026-12-10 (execution date). Browser visual verification remains outstanding: local server binding was denied by the environment and browser file navigation was blocked by policy. Do not describe this as browser-tested. Manually inspect desktop and narrow-screen layout, real canvas painting, focus, pointer/touch handling, and all controls before presenting.

## Development status and next steps
- [x] Self-contained playable prototype and responsive controls.
- [x] Persistent project context and automated mathematical/control checks.
- [x] Standalone Stacks naming, navigation, tests, CI, and publishing documentation.
- [ ] Browser visual and interaction QA, including mobile and keyboard accessibility.
- [ ] Decide whether exact logo geometry is required and obtain suitable source artwork.
- [ ] User feedback and refinement before workshop use.

Keep this file as current project context, not a conversation log. Update implemented behavior, tests and limitations whenever source changes.
