# Pixels & People: Mapping California Wildfire Impacts

## Description

This repository contains files related to the final blog post project "Pixels and People: Mapping California Wildfire Impacts" for EDS220, part of the UCSB MEDS 2027 graduate program. In this project, two analyses were performed to compare the after-effects of the 2025 Eaton and Palisades Wildfires in Los Angeles, CA:

 **Analysis 1:** Visualization of Palisades and Eaton burn scar areas using both true color and false color (SWIR - burn scar highlighting) Landsat 8 Collection 2 Level-2 satellite imagery.

 **Analysis 2:** Spatial mapping comparison of EJI socioeconomic census tract-level data - specifically percent racial/ethnic minority and lack of internet access - between the Palisades and Eaton Fires.

CALFIRE fire perimeter data was used to confirm the recorded boundaries of these two fires in 2025.

![Photo from the Eaton Fire (Toohey 2025).](images/eaton.jpeg)

## Highlights

1) True color (RGB) image generation using Landsat 8 data.
2) False color (SWIR, NIR, red) image and map generation using Landsat 8 data, with CALFIRE fire perimeter data overlay to confirm burn areas.
3) Choropleth map showing EJI estimated percent racial/ethnic minority in burn area census tracts.
4) Choropleth map showing EJI estimated percent without internet in burn area census tracts.

The below directory tree maps out the layout of this repository:

```
.
├── .gitignore
├── data                            # All data in .gitignore file
│   ├── California_Historic_Fire_Perimeters_7724575715026190580
│   ├── EJI_2024_California
│   ├── landsat8-2025-02-23-palisades-eaton.nc
│   └── MetadataFRAP_CAHistoricalFirePerimeters.pdf
├── images                          # Image used in notebook and README.md
│   └── eaton.jpeg
├── pixels_people_wildfireca.ipynb  # Analysis Notebook
└── README.md
```

## Data

See the **About the Data** section in the notebook in this repository for additional data details.

California Department of Forestry and Fire Protection. (2026). California fire perimeters (1950+) (Version firep25_1) [Data set]. California State Geoportal. [https://gis.data.ca.gov/maps/c3c10388e3b24cec8a954ba10458039d/about](https://gis.data.ca.gov/maps/c3c10388e3b24cec8a954ba10458039d/about)

Centers for Disease Control and Prevention, & Agency for Toxic Substances and Disease Registry. (2024). 2024 Environmental Justice Index [Data set]. U.S. Department of Health and Human Services. [https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html](https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html)

Earth Resources Observation and Science (EROS) Center. (2020). Landsat 8-9 Operational Land Imager / Thermal Infrared Sensor Level-2, Collection 2 [dataset]. U.S. Geological Survey. [https://doi.org/10.5066/P9OGBGM6](https://doi.org/10.5066/P9OGBGM6)

## Authors

Sophia Soriano - [GitHub](https://github.com/ssoriano22), [LinkedIn](https://www.linkedin.com/in/smsoriano22/)

## Acknowledgements

[EDS220](https://meds-eds-220.github.io/MEDS-eds-220-course/) - [UCSB MEDS 2027](https://bren.ucsb.edu/masters-programs/master-environmental-data-science)

## References

California Department of Forestry and Fire Protection. (2026). California fire perimeters (1950+) (Version firep25_1) [Data set]. California State Geoportal. [https://gis.data.ca.gov/maps/c3c10388e3b24cec8a954ba10458039d/about](https://gis.data.ca.gov/maps/c3c10388e3b24cec8a954ba10458039d/about)

California Governor's Office of Emergency Services. (2026, January 7). A year after the LA fires: Pacific Palisades and Altadena communities recover. Cal OES News. [https://www.news.caloes.ca.gov/a-year-after-the-la-fires-pacific-palisades-and-altadena-communities-recover/](https://www.news.caloes.ca.gov/a-year-after-the-la-fires-pacific-palisades-and-altadena-communities-recover/)

Castleman, T., Ellis, R., & Toohey, G. (2025, September 25). 'Perfect storm' caused botched evacuations during deadly Eaton fire, investigation finds. Los Angeles Times. [https://www.latimes.com/california/story/2025-09-25/l-a-county-release-investigation-into-botched-altadena-evacuations](https://www.latimes.com/california/story/2025-09-25/l-a-county-release-investigation-into-botched-altadena-evacuations)

Centers for Disease Control and Prevention, & Agency for Toxic Substances and Disease Registry. (2024). 2024 Environmental Justice Index [Data set]. U.S. Department of Health and Human Services. [https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html](https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html)

County of Los Angeles. (2025). Key facts about the Eaton and Palisades fires [Fact sheet]. [https://lacounty.gov/emergency/key-facts-about-the-eaton-and-palisades-fires/](https://lacounty.gov/emergency/key-facts-about-the-eaton-and-palisades-fires/)

Earth Resources Observation and Science (EROS) Center. (2020). Landsat 8–9 Operational Land Imager / Thermal Infrared Sensor Level-2, Collection 2 [Data set]. U.S. Geological Survey. [https://doi.org/10.5066/P9OGBGM6](https://doi.org/10.5066/P9OGBGM6)

Toohey, G., Winton, R., Ellis, R., Castleman, T., & Jarvie, J. (2025, September 25). The Eaton fire: How the system failed Altadena. Los Angeles Times. [https://www.latimes.com/california/story/2025-09-25/the-eaton-fire-how-the-system-failed-altadena](https://www.latimes.com/california/story/2025-09-25/the-eaton-fire-how-the-system-failed-altadena)
