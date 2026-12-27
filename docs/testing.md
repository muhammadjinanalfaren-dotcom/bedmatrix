# Manual QA Checklist

This checklist records what should be verified before calling a release stable. Items are a test plan, not a claim that every device/browser combination has already passed.

## Core planner

- [ ] Page loads from the GitHub Pages URL over HTTPS.
- [ ] Planner section and bed illustration render without horizontal overflow.
- [ ] A crop can be selected and placed in an empty grid square.
- [ ] A placed crop can be selected and inspected.
- [ ] Moving a crop updates the displayed arrangement and evaluation.
- [ ] Add/remove, undo, and redo controls behave consistently.
- [ ] Auto-arrange does not leave invalid or duplicate placements.
- [ ] Copy plan produces readable output.
- [ ] Export JSON produces valid JSON that can be parsed.

## Evaluation and guidance

- [ ] Neighbor markers match the explanation shown for the selected crop.
- [ ] Pairing Ledger filters and evidence labels work.
- [ ] Changing the sun-facing edge updates the directional shade preview.
- [ ] Root-depth information is visible and understandable.
- [ ] The Model Limits section is reachable and readable.

## Rendering modes

- [ ] 3D mode starts when WebGL and the module CDN are available.
- [ ] Orbit/zoom interaction works without trapping page scrolling.
- [ ] Switching between 3D and 2D does not lose the current bed state.
- [ ] 2D mode remains usable if the Three.js module fails to load.
- [ ] Fullscreen entry and exit restore the page layout correctly.

## Mobile and lifecycle

- [ ] Test at a narrow phone viewport in portrait orientation.
- [ ] Buttons and crop targets are large enough to use by touch.
- [ ] The page does not unexpectedly scroll sideways.
- [ ] Backgrounding the browser and returning to the page does not leave the renderer frozen.
- [ ] Minimizing/restoring the browser or switching tabs does not break the planner.
- [ ] Reloading restores locally saved bed arrangement and sun direction.

## Browser coverage

Test at least one current Chromium-based browser and, where possible, one alternative browser. Record device, browser version, date, and any reproducible failure when reporting a bug.

## Reporting a failure

Include the exact steps, expected result, actual result, browser/device, and whether the issue occurs in both 2D and 3D modes. Avoid sharing private information in screenshots or logs.
