# Checker Methodology

## Purpose

BedMatrix is a planning aid for comparing crop placement in a raised bed or balcony planter. It brings several practical considerations into one view: companion-planting relationships, directional canopy shade, and broad root-depth categories.

The checker is deterministic: the same bed arrangement and selected sun-facing edge should produce the same evaluation in the same application version. It does not use an AI model to invent or infer planting advice at runtime.

## Inputs represented by the planner

- Crop positions on a grid. The interface describes one square as one foot.
- Crop-specific information used by the application, including plant family, canopy/height context, and root-depth category.
- Direct neighboring relationships represented in the Pairing Ledger.
- A selected sun-facing edge (north, east, south, or west) for the directional shade preview.

## Reading the result

Treat the score and visual markers as navigation aids, not as a guarantee of harvest quality. Inspect the selected crop, its direct neighbors, the explanation for each flagged relationship, and the corresponding evidence label in the Pairing Ledger. A warning should prompt a closer look at spacing, disease history, airflow, and local growing conditions.

The ledger distinguishes stronger guidance from relationships that are labeled as extension guidance or have mixed evidence. Do not interpret every listed pairing as a universally proven biological rule.

## What the model does not calculate

- Hour-by-hour solar position, latitude, season, or neighboring structures.
- Exact canopy geometry or measured light intensity.
- Actual root growth, soil moisture, nutrient uptake, or underground root overlap.
- Local weather, microclimate, cultivar-specific behavior, or pest pressure.
- Guaranteed pest suppression, disease prevention, or yield outcomes.

The shade preview is a directional approximation. Root-depth bands are broad categories. Companion planting does not replace crop rotation, mature plant spacing, airflow, irrigation, soil care, or region-specific advice.

## Evidence standard

Use the in-app Pairing Ledger and the linked university/cooperative-extension references as the basis for individual recommendations. A source should only be cited for the claim it actually supports. Where evidence is mixed, incomplete, or context-dependent, retain that uncertainty in the wording rather than turning it into a universal rule.

## Responsible use

Before planting, verify mature spacing, days to maturity, sun requirements, watering needs, and regional suitability for the specific variety. When in doubt, prioritize local extension guidance and crop-specific instructions over a generalized layout score.
