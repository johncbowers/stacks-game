# Stacks

A browser puzzle about stepped surfaces. Move 13 cubes between neighboring columns to match a target. Every generated puzzle requires making the height mismatch worse somewhere along the solution.

## Play

Open `index.html` in a browser. No installation, build step, server, or internet connection is required.

1. Click a column's top face or its labeled button to select a source.
2. Click an edge-adjacent destination to transfer one cube. The resulting heights must decrease along both grid directions and remain between 0 and 3.
3. Match all nine target heights. **Par** is the exact minimum number of transfers from the starting position.

Click the selected source again to cancel. **Hint** suggests a move on a shortest solution. **Undo** reverses an action; **Restart puzzle** restores the original puzzle; **New puzzle** chooses another one. The surface-view slider changes only the drawing's vertical scale.

## Publish on GitHub Pages

Create an empty GitHub repository named `stacks` (or another name). Upload the **contents of this folder** to its root, including `.nojekyll` and `.github/workflows/test.yml`. If using GitHub Desktop, create or clone the repository locally, copy these contents into it, then commit and push.

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, then select your publishing branch (usually `main`) and **/(root)**. Save. GitHub will display the published address after deployment. For a repository named `stacks` under `johncbowers`, the expected URL is https://johncbowers.github.io/stacks/ . This repository has not yet been created or published by this preparation.

The application has no parent-folder links or external runtime dependencies and works under any repository URL prefix. The included GitHub Actions workflow runs the tests; publishing uses Pages' branch deployment.

## Test and develop

With Node.js 22 or newer, run:

```sh
npm test
```

No `npm install` is necessary. Tests enumerate the 83 legal volume-13 surfaces, validate every legal transfer and all generated challenge pairs, solve a puzzle optimally, and check restart, undo, and hints. They use a DOM/canvas stub; browser visual and interaction QA remains outstanding.

Read `PROJECT.md` before changing the rules or renderer. `index.html` contains the complete application; `test.cjs` is its standalone test runner. `.github/workflows/test.yml` provides CI.

## Artwork

An independent mathematical puzzle inspired by ICERM's blue cube artwork. It does not reproduce the exact logo or imply ICERM endorsement.
