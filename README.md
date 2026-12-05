# math-visualization-portfolio

This graduate coursework portfolio uses R, Quarto, and GeoGebra to explore how grouping, decision thresholds, and modeling choices affect conclusions drawn from synthetic education data.

- [Read the full portfolio (PDF)](https://github.com/erinenau/math-visualization-portfolio/blob/main/Project6-R-Quarto.pdf)

## Interactive GeoGebra Applets

- [Pass-Rate Decision Threshold](https://www.geogebra.org/m/dxzq6sbc) — Adjust the target and see how it changes the classification of a fixed 76% pass rate.
- [Hexagon Rotations, Orders, and Generators](https://www.geogebra.org/m/vesb6mza) — Explore the rotations of a regular hexagon, count how many times each rotation must be applied to return to the starting position, and identify which rotations generate the full rotation group.

## Badges Earned 
![Data Visualization & Analytical Reasoning](main/data-viz-badge.png)
- [Data Visualization & Analytical Reasoning](https://github.com/erinenau/math-visualization-portfolio/blob/main/data-viz-badge.png)
- [GeoGebra Interactive Sketches](https://github.com/erinenau/math-visualization-portfolio/blob/main/q-bot-geogebra-badge.png)
- [R for Data Visualization Verification](https://github.com/erinenau/math-visualization-portfolio/blob/main/q-bot-r-badge.png)

## Project highlights

- **Campus pass rates.** Riverbend had higher pass rates in both Standard and Advanced courses, but Lakeview led after pooling the results, 76% to 66%. The report explains how different course mixes produced this reversal and how standardization provides a common basis for comparison.
- **Interactive decision threshold.** The GeoGebra applet lets readers change the target and see how it affects the classification of a fixed 76% pass rate.
- **Bayesian model checks.** The R analysis estimates a retake pass probability, compares the results under different priors, and uses a posterior predictive check to see whether the observed pass count is consistent with the fitted model.
- **Reproducibility and sensitivity.** The report documents a clean rerun, checks whether bootstrap results repeat with the same seed, and compares how the mean, median, and trimmed mean respond to replacing a high score.

## Source files

The Quarto (`.qmd`) file contains the report text and R code. The PDF contains the rendered report, including tables, figures, and interpretations.
