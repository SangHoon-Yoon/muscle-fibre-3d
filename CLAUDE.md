# Notes for Claude

Interactive 3D teaching model of a skeletal muscle fibre and excitation–contraction coupling. Published with GitHub Pages from the root of `main`, and shown in a frame on the 3D Physiology website.

## How it is built

- Everything is in `index.html`: HTML, CSS and one script. No build step, no package manager.
- three.js r128 and its OrbitControls load from public content delivery networks. Keep that version unless a change needs a newer one.
- One scene unit is 0.5 µm along the fibre. The fibre runs along x. `S.L` is the sarcomere length in scene units.
- `PARTS` holds each structure, its colour and its description. `VIEWS` holds the camera views along the bottom. `STEPS` holds the ten contraction steps; everything in the animation is a function of `S.G` (step number plus progress).
- The random number generator is seeded, so the ions look the same on every load. Changing the order of `rnd()` calls moves them.
- The page must work inside a frame on another site: do not break out of frames or depend on the top window.

## Writing style

- Plain, full sentences for students. Avoid abbreviations in on-page text, or spell them out the first time.
- Keep the notes under the panel true: if something is simplified or exaggerated, say so there.

## Checking a change

- Serve the folder (`python3 -m http.server`) and open it. Check every view button, every part switch, the sarcomere length slider across its range, and all ten contraction steps.
- For a headless check, save a screenshot with Chrome (`--headless=new --use-angle=swiftshader --enable-unsafe-swiftshader --screenshot`) and look at it.

## Working together

Changes go on a branch and through a pull request, which the other author reviews before merging.
