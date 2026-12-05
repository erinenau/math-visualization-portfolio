# math-visualization-portfolio

This graduate coursework portfolio uses R, Quarto, and GeoGebra to explore how grouping, decision thresholds, and modeling choices affect conclusions drawn from synthetic education data.

- [Read the full portfolio (PDF)](project6-R-Quarto.pdf)
- [Try the interactive GeoGebra applet](https://www.geogebra.org/m/dxzq6sbc)

## Project highlights

- **Campus pass rates.** Riverbend had higher pass rates in both Standard and Advanced courses, but Lakeview led after pooling the results, 76% to 66%. The report explains how different course mixes produced this reversal and how standardization provides a common basis for comparison.
- **Interactive decision threshold.** The GeoGebra applet lets readers change the target and see how it affects the classification of a fixed 76% pass rate.
- **Bayesian model checks.** The R analysis estimates a retake pass probability, compares the results under different priors, and uses a posterior predictive check to see whether the observed pass count is consistent with the fitted model.
- **Reproducibility and sensitivity.** The report documents a clean rerun, checks whether bootstrap results repeat with the same seed, and compares how the mean, median, and trimmed mean respond to replacing a high score.

## Source files

The Quarto (`.qmd`) file contains the report text and R code. The PDF contains the rendered report, including tables, figures, and interpretations.
