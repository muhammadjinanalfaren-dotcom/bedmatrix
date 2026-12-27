# BedMatrix

**Plan a raised bed before you plant.**

BedMatrix is a browser-based field guide and layout checker for raised beds and balcony planters. It brings companion-planting relationships, canopy shade, and root-depth considerations into one visual workspace.

**Live app:** [Open BedMatrix](https://muhammadjinanalfaren-dotcom.github.io/bedmatrix/).

The checker uses explicit, inspectable rules drawn from published university and cooperative-extension resources. It is designed to make planting trade-offs easier to see—not to replace local growing guidance or claim that companion planting guarantees pest protection.

## What it does

- **Raised-bed blueprint** — place crops on a measured grid and inspect their positions.
- **Neighbor checks** — review direct planting relationships and distinguish conflicts, cautions, and beneficial pairings.
- **Canopy and shade preview** — change the sun-facing edge (north, east, south, or west) to inspect directional shade.
- **Root-depth context** — compare shallow and deep root zones when evaluating nearby crops.
- **Pairing ledger** — browse the rules and the mechanism behind each relationship.
- **Transparent limitations** — see what the checker models and what still requires a gardener's judgment.

## How the checker is intended to be used

1. Open the raised-bed planner.
2. Add crops to the grid. The planner uses a one-square-to-one-foot scale.
3. Select a plant to inspect its neighbors, canopy, and root-depth context.
4. Change the sun-facing edge to review the directional shade preview.
5. Open the pairing ledger to inspect the rule and its evidence before making a decision.

Treat the result as a planning aid. Check the mature spacing and growing requirements for your variety and region before planting.

## Project documentation

- [Architecture](docs/architecture.md) — application structure, rendering flow, and browser dependencies.
- [Methodology](docs/methodology.md) — how the planting checks should be interpreted and where the model stops.
- [Testing checklist](docs/testing.md) — practical checks for desktop, mobile, 2D, and 3D behavior.
- [Contributing](CONTRIBUTING.md) — scope and standards for changes.

## Evidence and references

The project draws on the following public extension resources:

- [UC Master Gardeners of San Diego County — Companion Planting Chart](https://ucanr.edu/site/uc-master-gardener-program-san-diego-county/article/companion-planting-chart)
- [University of Arizona Cooperative Extension — Companion Planting](https://extension.arizona.edu/sites/default/files/attachment/CompanionPlantingApr2023.pdf)
- [Nebraska Extension — Vegetable Gardening (G2189)](https://extensionpubs.unl.edu/publication/g2189/na/pdf/view)
- [Oregon State University Extension — Vegetable Gardening](https://extension.oregonstate.edu/sites/extd8/files/documents/1/vegetablegardening2011.pdf)

A source supports only the guidance it actually discusses. Some planting relationships have mixed or limited evidence; BedMatrix labels these as extension guidance rather than presenting them as settled scientific guarantees. See the in-app Pairing Ledger for rule-level context.

## Model limits

BedMatrix is a simplified planning model.

- Shade is represented directionally from the selected compass edge; it is not a latitude-aware, hour-by-hour solar simulation.
- The layout does not model nearby buildings, fences, seasonal sun angles, or local microclimates.
- Root-depth categories are broad planning bands, not live measurements of soil competition.
- Companion planting does not provide immunity from pests or disease.
- Crop rotation, mature spacing, airflow, irrigation, soil conditions, and local climate remain important.

Use local extension advice and crop-specific growing instructions for final planting decisions.

## Run locally

The project is a static browser app. Open `index.html` in a modern browser, or visit the [live GitHub Pages site](https://muhammadjinanalfaren-dotcom.github.io/bedmatrix/). No package installation or build command is required for the standalone version. The 3D view loads Three.js modules from a CDN, so an internet connection is required for 3D mode; the 2D planner is the fallback if 3D initialization fails.

## Project status

BedMatrix is an evolving project. The repository is the source of truth for implementation and documentation; features should be considered available only when they are present in the checked-in application.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).
