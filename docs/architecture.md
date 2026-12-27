# Application Architecture

## Overview

BedMatrix is delivered as a standalone static web application. The current implementation lives in the root-level `index.html`; its interface, styles, and application logic are embedded in that file. There is no package manifest or build step required for the current standalone version.

## Main interface areas

- **Raised-Bed Plan** — the interactive planting workspace.
- **Pairing Ledger** — a browsable explanation of planting relationships and their evidence labels.
- **Why Beds Fail** — context for neighbor, shade, and root-zone conflicts.
- **Model Limits** — explicit boundaries of the checker.

## Rendering modes

The planner has two visual representations:

- **3D mode** uses Three.js `0.160.0` and `OrbitControls`. The application loads the modules at runtime from a CDN, trying jsDelivr first and esm.sh as a fallback.
- **2D mode** uses an inline SVG bed representation. It is also the fallback when the 3D module cannot be loaded.

The 3D renderer uses WebGL. Browser support, device capability, network access to the module CDN, and available graphics resources can affect whether 3D mode starts successfully.

## State and browser storage

The current bed arrangement and selected sun direction are persisted in browser `localStorage` using the keys `bedmatrix` and `bedmatrix-sun`. This storage is local to the browser profile and device; it is not a cloud account or synchronization service.

## Deployment

GitHub Pages serves the static site from the repository root on the `main` branch. The entry point is `index.html`.

## Maintenance note

Keep the standalone app runnable without a bundler unless a deliberate migration is proposed. If the application is later split into modules or assets, update this document and the local-run instructions in the README in the same change.
