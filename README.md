# MLB Call-Up Decision Model

A front-office style decision model comparing a Triple-A prospect vs. current MLB starter to determine who should hold the Opening Day role.

## Objective
Create a data-driven framework to answer:
> Does the prospect provide an immediate upgrade over the current starter?

## Model Components
- Performance scoring (wRC+, OBP, OPS weighted)
- Age and development adjustments
- Reliability scaling for sample size
- Readiness Index comparing players on same scale
- Upgrade recommendation output

## Output
The model produces a clear front-office decision:
- Start MLB player
- Call up prospect
- Platoon/monitor scenario

Includes visual comparison charts and projection-based readiness scores.

## Tools
R, dplyr, ggplot2, Statcast/AAA data

## Purpose
Designed to simulate real MLB roster decision-making using modern analytics and projection logic.
