# Asian-Black-Bear-Movement-Data-Makino2026
GPS tracking data and HMM/dBBMM analysis of Asian black bear (Ursus thibetanus) movement in response to masting pulses.

# Movement Data of Asian Black Bears in Ashio-Nikko Mountains

## Description
This repository contains curated GPS tracking data and movement analysis results for Asian black bears (*Ursus thibetanus*) in Japan (2006–2024). These data were used to investigate experience-dependent search strategies during autumn foraging excursions.

## Data Structure
The main dataset is provided in `DFforARTICLE.csv`. 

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
