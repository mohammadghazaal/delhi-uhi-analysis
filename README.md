# Urban Heat Island (UHI) Analysis of Delhi

Satellite-based study of summer ground temperature in Delhi (2015 to 2025) using Landsat 8/9 and Google Earth Engine. It checks for a long-term trend, finds what drives local heat with machine learning (XGBoost + SHAP), and maps hot and cool zones.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mohammadghazaal/delhi-uhi-analysis/blob/main/delhi_uhi_analysis.ipynb)

**Interactive map:** https://mohammadghazaal.github.io/delhi-uhi-analysis/
(The temperature layers use temporary Earth Engine links and may stop loading after some time. See the screenshot below.)

![Map screenshot](map_screenshot.png)

> Student project. Not published research.

---

## Key findings

| Question | Result |
|---|---|
| Is Delhi's summer surface temperature rising? | **No significant trend** (Mann-Kendall: LST p = 0.119, air temperature p = 0.350, LST minus air p = 0.350) |
| Why does temperature change from year to year? | Mostly weather. Mean LST ranged from 40.5 °C (2023, 72.8 mm rain) to 48.4 °C (2024, 3.7 mm rain) |
| Which model works best? | XGBoost with all 12 features: R² = 0.809, RMSE = 1.48 °C (spatial cross-validation) |
| What matters more, the algorithm or the features? | The features. XGBoost with only 3 basic features scored R² = 0.616 |
| What drives pixel temperature (SHAP)? | Top drivers: `NDBI_500m`, `MNDWI_500m`, `NDBI`. The **surroundings** (500 m averages) matter more than the pixel itself |
| Where is it hottest? | Outer north-west and south-west Delhi (Narela, Najafgarh, Alipur area), about 48 to 50 °C |
| Where is it coolest? | Central Ridge forest and Yamuna side (Wazirabad, Commonwealth Games Village), about 37 °C |
| What if greenery increased? | Model estimate: NDVI +0.1 gives about 0.54 °C average cooling, and 1.53 °C in the hottest 10% of pixels |

### Model comparison (5 km spatial cross-validation)

| Model | Features | R² | RMSE (°C) |
|---|---|---|---|
| Linear regression | all 12 | 0.776 | 1.60 |
| Random Forest | all 12 | 0.800 | 1.51 |
| XGBoost | 3 basic | 0.616 | 2.09 |
| XGBoost | all 12 | **0.809** | **1.48** |

---

## Method

```mermaid
flowchart TD
    A[Landsat 8/9 Collection 2 L2<br/>LST, NDVI, NDBI, MNDWI, albedo] --> D
    B[ERA5-Land<br/>air temperature, rain] --> D
    C[SRTM, VIIRS, Dynamic World<br/>elevation, night lights, land cover] --> D
    D[Dataset: 5,000 random 30 m pixels<br/>12 features + lat/lon]
    D --> E[Mann-Kendall trend test<br/>2015 to 2025]
    D --> F[Linear / Random Forest / XGBoost<br/>spatial CV + SHAP + what-if]
    D --> G[K-Means hot and cool zones<br/>landmarks + folium map]
    E --> H[Results, charts, CSVs, map]
    F --> H
    G --> H
```

1. **Data:** Landsat 8/9 Collection 2 Level-2 from Google Earth Engine. The same season window (1 May to 15 Jun) is used every year, 2015 to 2025. Clouds and shadows are masked. Surface temperature (LST) comes from band ST_B10.
2. **Weather control:** ERA5-Land air temperature and rain are compared with LST (LST minus air temperature).
3. **Trend test:** Mann-Kendall test on yearly LST, air temperature and LST minus air temperature.
4. **Features (12):** NDVI (greenery), NDBI (built-up), MNDWI (water), albedo, elevation (SRTM), night lights (VIIRS), Dynamic World probabilities (built, trees, bare), and 500 m neighbourhood averages of NDVI, NDBI and MNDWI.
5. **Dataset:** 5,000 random 30 m pixels from the model year (2025). Earth Engine returns at most 5,000 rows per request.
6. **Models:** Linear Regression, Random Forest and XGBoost, tested with **spatial cross-validation** (GroupKFold on 5 km blocks), so the model is tested on areas it has not seen.
7. **Explanation:** SHAP values, plus a what-if scenario that adds +0.1 NDVI.
8. **Zones and landmarks:** K-Means on the hottest and coolest 10% of pixels, with place names from geopy. For landmarks (Saket, Jamia Hamdard, GK-1, GK-2, Lajpat Nagar), the mean LST within 250 m is compared with the Delhi average for every year.
9. **Map:** interactive folium map with yearly LST layers, a change layer, hot and cool zones, and landmark pins.

---

## Repository structure

```
delhi-uhi-analysis/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── delhi_uhi_analysis.ipynb     # full notebook (run top to bottom)
├── map_screenshot.png
├── data/
│   └── delhi_uhi_dataset.csv    # 5,000 sampled pixels, 12 features + LST + lat/lon
├── results/                     # tables and charts produced by the notebook
└── docs/
    └── index.html               # interactive map (GitHub Pages)
```

---

## How to run

1. Open the notebook in Google Colab (use the badge above).
2. You need a Google account registered for [Google Earth Engine](https://earthengine.google.com/) and a Google Cloud project with the Earth Engine API enabled.
3. In the login cell, replace `YOUR-EARTH-ENGINE-PROJECT-ID` with your own project ID.
4. Click **Runtime > Run all**. After a Colab restart, always run again from the first cell.

To run locally: `pip install -r requirements.txt`, then run `earthengine authenticate` once.

---

## Limitations

- Only **one season** (May to June) is analysed, so this says nothing about winter or the monsoon.
- LST is **surface** temperature seen by the satellite, not the air temperature people feel.
- Landsat's thermal band has a native resolution of about 100 m, resampled to 30 m.
- Yearly changes follow rain and weather. The "Change" layer on the map (2023-2025 minus 2015-2017) looks mostly blue because 2023 and 2025 were wetter years, **not** because Delhi cooled.
- Cooling numbers from the what-if scenario are **model estimates**, not measured effects. The model shows association, not cause.
- NDVI looks weak in SHAP partly because it is correlated with other greenery features.
- Some automatic place names are generic (for example "Delhi" or "South").
- Landmark circles are 250 m wide, so each value averages only a few Landsat pixels.

---

## Possible extensions

- Validate LST against MODIS (MOD11A1)
- Hotspot significance with Getis-Ord Gi*
- Ward-level ranking of heat
- Validation with IMD weather station data
- Test ISRO Bhuvan data as an additional source

---

## Data sources

- USGS Landsat 8/9 Collection 2 Level-2 (`LANDSAT/LC08/C02/T1_L2`, `LANDSAT/LC09/C02/T1_L2`)
- ECMWF ERA5-Land daily aggregates (`ECMWF/ERA5_LAND/DAILY_AGGR`)
- SRTM elevation (`USGS/SRTMGL1_003`)
- VIIRS night lights (`NOAA/VIIRS/DNB/MONTHLY_V1/VCMSLCFG`)
- Google Dynamic World (`GOOGLE/DYNAMICWORLD/V1`)
- FAO GAUL administrative boundaries
- Place names: OpenStreetMap Nominatim via geopy. Map tiles: Esri.

All data are accessed through Google Earth Engine (non-commercial use).

---

## Tools

Python, Google Earth Engine, pandas, NumPy, scikit-learn, XGBoost, SHAP, pymannkendall, geopy, folium, Matplotlib.

---

## Author

**Mohammad Ghazaal**, Computer Science (AI) student, India
GitHub: [@mohammadghazaal](https://github.com/mohammadghazaal)
Email: YOUR-EMAIL-HERE
LinkedIn: YOUR-LINKEDIN-LINK-HERE

## License

MIT License. See [LICENSE](LICENSE).
