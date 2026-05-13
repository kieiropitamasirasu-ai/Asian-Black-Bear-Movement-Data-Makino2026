# Asian-Black-Bear-Movement-Data-Makino2026
GPS tracking data and HMM/dBBMM analysis of Asian black bear (Ursus thibetanus) movement in response to masting pulses.

# Movement Data of Asian Black Bears in Ashio-Nikko Mountains

## Description
This repository contains curated GPS tracking data and movement analysis results for Asian black bears (*Ursus thibetanus*) in Japan (2006–2024). These data were used to investigate experience-dependent search strategies during autumn foraging excursions.

## Data Structure
The main dataset is provided in `DFforARTICLE.csv`. To protect the privacy of the study area and individuals, coordinates have been coarsened.

### Column Definitions:
| Column | Description | Unit/Format |
| :--- | :--- | :--- |
| **x** | Longitude (coarsened to integer) | Degree (WGS84) |
| **y** | Latitude (coarsened to integer) | Degree (WGS84) |
| **UD** | Utilization Distribution value from dBBMM | 0–1 (Outside 95% UD, 95% UD (not 75%), 75% UD (not 50%), or 50% UD) |
| **step** | Step length between consecutive fixes | Meters |
| **angle** | Turning angle | Radians |
| **State** | Behavioral state inferred by HMM | Transit, Searching, or Resting |
| **ID** | Unique individual identifier | Character |
| **year** | Observation year | YYYY |
| **age** | Estimated age of the individual | Years |
| **sex** | Biological sex | Male or Female |

## Study Area & Methods
- **Location:** Ashio-Nikko Mountains, Central Japan.
- **Sampling Interval:** 2-hour intervals (subsampled and interpolated from raw GPS fixes).
- **Coordinate System:** WGS84 (converted from UTM Zone 54N).

## Citation
If you use this dataset, please cite the following paper:
> Makino, T., et al. (2026). Resource pulse–driven foraging excursions reveal experience-dependent search strategies in a large solitary mammal. *Behavioral Ecology and Sociobiology*. https://doi.org/10.XXXX/XXXXX

And the dataset itself:
> Makino, T., et al. (2026). Dataset: Asian Black Bear Movement Data. Zenodo. https://doi.org/10.5281/zenodo.XXXXX

## License
This dataset is licensed under a Creative Commons Attribution 4.0 International License (CC-BY 4.0).
