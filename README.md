# Decadal Vegetation & Canopy Health Assessment of Tadoba-Andhari Tiger Reserve (2015–2025)

[![Power BI](https://img.shields.io/badge/Power%20BI-Interactive%20Dashboard-F2C811?logo=powerbi&logoColor=black)](dashboard/TATR_Vegetation_Dashboard_2015_2025.pbix)
[![PDF Report](https://img.shields.io/badge/Report-5--Page%20PDF-EC1C24?logo=adobeacrobatreader&logoColor=white)](dashboard/TATR_Vegetation_Dashboard_2015_2025.pdf)
[![Sensor](https://img.shields.io/badge/Sentinel--2-MSI%2010m%20%7C%202015--2025-2E7D32)]()

---

## 1. What This Project Is

This project is an **end-to-end Earth Observation (EO), spatial statistics, and interactive Business Intelligence (BI) pipeline** built to quantify long-term forest canopy dynamics across **Tadoba-Andhari Tiger Reserve (TATR)** over an 11-year window (**2015–2025**).

Rather than stopping at raw satellite imagery, the workflow bridges **remote sensing physics** with **decision-ready analytics**:
1. **Multi-Spectral Satellite Extraction:** Processed cloud-free **Sentinel-2 MSI (10 m)** surface reflectance scenes across two benchmark phenological windows every year—**March** (dry pre-monsoon) and **November** (peak post-monsoon)—computing four complementary vegetation and moisture indices (**NDVI, EVI, SAVI, NDWI**).
2. **Spatial Hotspot & Land-Cover Modeling:** Quantified pixel-level decadal change ($\Delta\text{NDVI}_{2025-2015}$), validated land-cover class transitions (sq. km), and applied **Getis-Ord $G_i^*$ spatial autocorrelation** to separate statistically significant canopy recovery clusters from localized degradation zones.
3. **Interactive Power BI Decision Dashboard:** Engineered a 5-page **Power BI** analytical model (`11 custom DAX measures`) allowing conservation planners and researchers to slice decadal trends, seasonal amplitudes, and core-vs.-buffer spatial patterns interactively.

---

## 2. About TATR & How It Connects to Our Project

### Study Area Profile
* **Geography & Conservation Status:** Situated in the **Chandrapur district** of eastern Maharashtra (`20°04'N–20°25'N`, `79°13'E–79°33'E`), TATR is Maharashtra's oldest and largest national park ecosystem. Formed by uniting **Tadoba National Park (1955)** and **Andhari Wildlife Sanctuary (1986)**, it was notified as India's **41st Project Tiger Reserve**.
* **Core–Buffer Landscape (~1,727 sq. km):** Comprises **625.4 sq. km of Critical Tiger Habitat (Core Zone)** buffered by **1,101.77 sq. km of multiple-use Buffer Zone**, serving as a critical central Indian wildlife source population and dispersal corridor.
* **Forest Composition:** Classified as **Southern Tropical Dry Deciduous Forest** (Champion & Seth Type 5A), dominated by **Teak (*Tectona grandis*)**, **Bamboo (*Dendrocalamus strictus*)**, *Ain* (*Terminalia elliptica*), *Dhaora* (*Anogeissus latifolia*), and riparian zones along the Andhari River, Tadoba Lake, and Irai reservoir backwaters.

### Why TATR's Ecology Directly Shapes Our Methodology
* **Solving the Dry-Deciduous Phenology Problem:** In a tropical dry-deciduous forest like TATR, trees shed nearly all leaves in March–May and flush rapidly after the monsoon. Comparing a single arbitrary date across years confuses natural seasonal leaf-fall with actual deforestation. By pairing **March (leaf-off baseline)** and **November (peak greenness)** every year from 2015 to 2025, our pipeline isolates true multi-year structural recovery from seasonal phenology.
* **Correcting for Dry-Season Soil Background (`SAVI` & `EVI`):** During dry March conditions, exposed reddish-brown forest soil distorts standard NDVI. We paired **SAVI** (to suppress bare-soil brightness) with **EVI** (to prevent signal saturation in dense post-monsoon bamboo/teak stands).
* **Monitoring Core Protection vs. Buffer Edge Pressure (`Getis-Ord Gi*`):** Because TATR is divided into strictly protected core compartments and human-interface buffer villages, spatial hotspot clustering directly tests whether conservation management is driving interior greening while identifying peripheral edge zones experiencing grazing, fire, or anthropogenic stress.

---

## 3. Key Insights Uncovered (2015–2025)

1. **Sustained Net Canopy Greening (+12.84% NDVI Gain):**
   * Reserve-wide mean NDVI rose from **0.4158 in 2015** to **0.4692 in 2025** (`ΔNDVI = +0.0534`), confirming net decade-long canopy regeneration across TATR's teak-bamboo ecosystem.
2. **Co-Recovery of Canopy Density & Foliar Moisture:**
   * Structural canopy vigour (**EVI**) increased **+12.37%** (`0.2998 → 0.3369`) and soil-adjusted greenness (**SAVI**) rose **+12.40%**, proving that the greening trend reflects genuine biomass/leaf-area gain rather than soil background artifacts.
   * Canopy water content (**NDWI**) improved **+21.39%** (`-0.3128 → -0.2459`), indicating reduced canopy moisture stress and stronger post-monsoon water retention by 2025.
3. **Pronounced +128% Seasonal Phenological Amplitude:**
   * Peak post-monsoon (**November**) NDVI averages **0.659**, more than double the dry pre-monsoon (**March**) baseline of **0.289** (`Δ = +0.370`), quantifying the sharp monsoon-driven pulse that governs herbivore forage and habitat cover in TATR.
4. **Core Recovery Hotspots vs. Peripheral Edge Vulnerability:**
   * **Getis-Ord $G_i^*$** spatial clustering ($p < 0.01$) reveals that high-confidence **greening hotspots** are concentrated within interior core compartments (benefiting from strict habitat protection and meadow/waterhole management), whereas localized **browning coldspots** cluster along outer buffer margins and linear infrastructure edges—pinpointing exact priority zones for targeted fire-line and buffer restoration.

---

## 4. Interactive Power BI Dashboard (5 Pages)

Download [`dashboard/TATR_Vegetation_Dashboard_2015_2025.pbix`](dashboard/TATR_Vegetation_Dashboard_2015_2025.pbix) to explore all slicers (`Year`, `Month`, `Product_Level`) dynamically in Power BI Desktop, or view the static [`dashboard/TATR_Vegetation_Dashboard_2015_2025.pdf`](dashboard/TATR_Vegetation_Dashboard_2015_2025.pdf).

### Page 1 — Executive Overview & Decadal Summary
![Page 1 - Executive Overview](figures/dashboard_screenshots/page1_executive_overview.png)

### Page 2 — Multi-Index Spectral Trajectory (2015–2025)
![Page 2 - Spectral Trends](figures/dashboard_screenshots/page2_spectral_trends.png)

### Page 3 — Canopy Vigour & Soil-Adjusted Dynamics (EVI & SAVI)
![Page 3 - Canopy Vigour](figures/dashboard_screenshots/page3_canopy_vigour.png)

### Page 4 — Seasonal Phenology & Canopy Moisture Stress (NDWI)
![Page 4 - Seasonal Moisture](figures/dashboard_screenshots/page4_seasonal_moisture.png)

### Page 5 — Spatial Hotspot & Core–Buffer Degradation Modeling
![Page 5 - Spatial Hotspots](figures/dashboard_screenshots/page5_spatial_hotspots.png)

---

## 5. Spatial GIS & Getis-Ord $G_i^*$ Hotspot Analysis

![Spatial GIS Hotspot Maps](figures/Task4_Spatial_GIS_Hotspot_Maps.png)

### Land-Cover Class Area Comparison (2015 vs. 2025)

![Classified Area Comparison](figures/TATR_Classified_Area_Comparison.png)

* **GeoTIFF Change Raster Included:** [`data/TATR_NDVI_Change_2025_minus_2015.tif`](data/TATR_NDVI_Change_2025_minus_2015.tif) (10 m resolution decadal $\Delta\text{NDVI}$ surface ready for QGIS / ArcGIS Pro).

---

## 6. Spectral Indices Reference

| Index | Full Name | Sentinel-2 Formulation | Ecological Role in TATR |
| :--- | :--- | :--- | :--- |
| **NDVI** | Normalized Difference Vegetation Index | `(B8 - B4) / (B8 + B4)` | Overall photosynthetic greenness & canopy extent |
| **EVI** | Enhanced Vegetation Index | `2.5 * (B8 - B4) / (B8 + 6*B4 - 7.5*B2 + 1)` | Dense canopy structural vigour without saturation |
| **SAVI** | Soil-Adjusted Vegetation Index | `1.5 * (B8 - B4) / (B8 + B4 + 0.5)` | Minimizes bare-soil brightness in dry March deciduous stands |
| **NDWI** | Normalized Difference Water Index | `(B3 - B8) / (B3 + B8)` | Canopy leaf water content & seasonal moisture stress |

---

## 7. Repository Structure

```text
├── .gitignore
├── README.md
├── dashboard/
│   ├── TATR_Vegetation_Dashboard_2015_2025.pbix    # Interactive Power BI file (embedded data + 11 DAX measures)
│   └── TATR_Vegetation_Dashboard_2015_2025.pdf     # 5-page exported executive report
├── data/
│   ├── TATR_Master_Validated_2015_2025.csv         # Master zonal spectral dataset (NDVI, EVI, SAVI, NDWI)
│   ├── TATR_Validated.csv                          # Validated observation table
│   ├── TATR_Seasonal_Comparison.csv                # March vs. November seasonal summary
│   ├── TATR_Classification_Quality.csv             # Land-cover accuracy metrics
│   ├── TATR_Area_Validation.csv                    # Class-wise area validation (sq. km)
│   └── TATR_NDVI_Change_2025_minus_2015.tif        # Decadal NDVI change GeoTIFF (2025 minus 2015)
└── figures/
    ├── Task4_Spatial_GIS_Hotspot_Maps.png          # 5-panel GIS & Getis-Ord Gi* hotspot figure
    ├── TATR_Classified_Area_Comparison.png         # Decadal land-cover class area comparison
    └── dashboard_screenshots/                      # High-DPI previews of all 5 Power BI pages
