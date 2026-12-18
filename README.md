# Porcupinefish–Frigatebird Predation: Code and Data

Code and data supporting a nature note describing a magnificent frigatebird (*Fregata magnificens*) observed capturing a porcupinefish (Diodontidae) on the Pacific coast of Panama (08 December 2025, Amador Causeway).

Article Title: Observation of a magnificent frigatebird (*Fregata magnificens*) capturing a porcupinefish (Diodontidae)
Article DOI: 10.1002/ece3.74954

This data is also deposited at [https://doi.org/10.17617/3.LB8PRQ](https://doi.org/10.17617/3.LB8PRQ).

## Contents

```
code/
  porcupine-measure-code.ipynb   analysis notebook
  Figure-1.png                   manuscript Figure 1 (full 6-panel figure)
  porcupine_size.pdf             boxplot: horizontal vs. vertical axis lengths (per-panel figure)
  porcupine_size_avg.pdf         boxplot: average estimated diameter (per-panel figure)

measured-images/fiji-tifs/
  porcupine_measures.csv         Fiji/ImageJ measurement output
  _VHS####_m.tif                 10 source photographs, annotated in Fiji with the measured line ROIs
```

### `code/porcupine-measure-code.ipynb`
Loads `porcupine_measures.csv`, reshapes it to one row per image, computes the summary statistics reported in the manuscript Results, and generates the boxplots corresponding to Figure 1f (horizontal/vertical axis lengths and their average).

### `measured-images/fiji-tifs/`
The 10 selected photographs (one per porcupinefish sighting) with the two perpendicular line ROIs used to measure body diameter, plus the Fiji measurement export for those ROIs.

## `porcupine_measures.csv` columns

| Column | Description |
|---|---|
| Area, Mean, Min, Max | Fiji's default per-ROI output columns; not used in the analysis |
| Angle | Angle of the measured line (degrees); not used in the analysis |
| Length | Line length in mm, after scaling (see Methods below) |
| Filename | Source `.tif` the measurement was taken from |
| Porcupinefish-diameter | Which body axis the row measures: `horizontal` or `vertical` |

## Measurement method

For each of 10 photographs in which the frigatebird was flying approximately perpendicular to the photographer, two perpendicular lines were drawn across the inflated porcupinefish in Fiji/ImageJ (horizontal and vertical axis). Pixel lengths were converted to mm using the frigatebird's culmen length (120 mm, based on the adult female *F. magnificens* value of 119.8 ± 3.1 mm reported in Hailer et al. 2011) as the scale reference. Body diameter was estimated as the mean of the two axes per fish, approximating the inflated body as a slightly compressed sphere.
