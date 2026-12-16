<p align="left">
<img src="mapbiomas-agua-es.png" alt="MapBiomas Agua" width="500">
</p>

# MapBiomas Bolivia — Water
MapBiomas Water maps surface water dynamics across Bolivia. Collection 4 provides a monthly 30 m surface water time series (1985–2025) and derived annual products, built from Landsat imagery in Google Earth Engine. The data supports water-resource management, aquatic-ecosystem analysis, and the assessment of natural and human-driven change.

Classification runs independently in 31 regions, each adapted to its biome's spectral, topographic, and hydrological conditions. A fuzzy classification is then refined with biome-specific masks, a temporal frequency filter, and targeted recovery and remapping rules, before integration into a national map.

The general methodology is described in [**MapBiomas Water Algorithm Theoretical Basis Documents (ATBD)**](https://bolivia.mapbiomas.org/wp-content/uploads/sites/5/2026/09/ATBD_MapBiomas_Water_Bolivia_col4_EN.pdf)

## Methodological Steps
All scripts run in Google Earth Engine (JavaScript).

Step0 - The modules build the Landsat 5/7/8/9 Collection 2 surface reflectance collection, mask clouds (with a brightness-based cloud score or the QA band), and compute Spectral Mixture Analysis fractions (vegetation, soil, cloud, shade, and snow in the Andes) along with water indices.

Step1 - Fuzzy classification: each of the 31 regions is classified separately. The water probability of each pixel comes from fuzzy rules on the SMA fractions, and the detection thresholds change with terrain (HAND) and with distance to thin rivers. Gaps are filled using 5-month, multi-year and annual probabilities, and spectral, slope and shadow rules remove false water.

Step2 - Biome masks: commission errors are removed with rules specific to each biome, based on annual SMA statistics, MapBiomas land cover, elevation and thin rivers.

Step3 - Temporal frequency filter: across 1985–2025, pixels that are almost always water are filled in, and water pixels with very low long-term frequency are removed.

Step4 - Recovery and remapping: after visual review, wrongly removed water is recovered and persistent errors are remapped, both within polygons.

Step5 - National integration: regional results are mosaicked, clipped to the national boundary and reduced to a binary monthly water mask. 


## Public data
| Product | Earth Engine asset |
|---|---|
| Monthly water | `projects/mapbiomas-public/assets/bolivia/water/collection4/mapbiomas_bolivia_collection4_water_monthly_v1` |
| Annual water | `projects/mapbiomas-public/assets/bolivia/water/collection4/mapbiomas_bolivia_collection4_water_v1` |
| Annual water bodies | `projects/mapbiomas-public/assets/bolivia/water/collection4/mapbiomas_bolivia_collection4_water_bodies_v1` |
| Annual glacier | `projects/mapbiomas-public/assets/bolivia/water/collection4/mapbiomas_bolivia_collection4_glacier_v1` |
| Annual snow | `projects/mapbiomas-public/assets/bolivia/water/collection4/mapbiomas_bolivia_collection4_snow_v1` |
| Glacier and snow | `projects/mapbiomas-public/assets/bolivia/water/collection4/mapbiomas_bolivia_collection4_glaciar_and_snow_v1` |


## Contact
MapBiomas Bolivia | mapbiomas.bolivia@gmail.com 

