# El Oro Landsat Crop Monitoring — public methodology and TIFF provenance

**Study site:** Hacienda Pozo de Piedra, Machala, El Oro, Ecuador  
**Study period:** selected Landsat acquisitions in 2000–2026, with substantial temporal gaps  
**Most recent observation analyzed:** November 24, 2026  
**Product:** research-grade candidate field-inspection areas based on local greenness departures; **not a verified crop disease or yield model**

[View the bilingual portfolio case study](../projects/el-oro-crop-monitoring.html) · [Download the 152-TIFF input inventory](../assets/data/el-oro-input-tif-inventory.csv)

## What the source files actually were

Two separate experiments were carried out:

| Analysis | Actual TIFFs read | Mapping from raw/source files to results |
| --- | --- | --- |
| **Clear-date whole-farm Landsat analysis** | **85** archived cropped USGS Landsat Collection 2 Level-2 acquisition TIFFs, from 2000 to 2026 | Each date had 778 fully valid farm pixels on a common 30 m grid. The red and near-IR digital numbers were converted to surface reflectance and used to compute NDVI. The model estimated each pixel's typical departure from its acquisition's farm median. The latest output is a 4-band GeoTIFF containing observed NDVI, predicted reference, residual and candidate mask. |
| **Earlier monthly-composite analysis** | **55** monthly composite GeoTIFFs with complete farm coverage from 2015–2026, with gaps | The anomaly script read monthly composite **band 7 (pixel median NDVI)** and **band 9 (count of valid source dates)**. It fit a calendar-weighted historical pixel reference from prior years and wrote a 5-band output (observed, reference, residual, date count, inspection class). |
| **Annual reference context** | **12** annual composites, 2015–2026 | Reference imagery only, **not** read by either anomaly scoring script. |

The companion [CSV inventory](../assets/data/el-oro-input-tif-inventory.csv) names every tracked TIFF in these groups (85 + 55 + 12 = 152) and includes the **full USGS product ID** for each clear-date acquisition. Full source products can be searched through [USGS EarthExplorer](https://earthexplorer.usgs.gov/). The original scene extraction was sourced from the **Microsoft Planetary Computer's USGS Landsat Collection 2 Level-2 archive**, not necessarily downloaded interactively through EarthExplorer.

The clear-date set contains **1 Landsat 5**, **14 Landsat 7**, **48 Landsat 8**, and **22 Landsat 9** acquisitions, selected after QA and full-farm coverage screening. Some historical years have no qualifying image.

## Worked input-to-output example: November 24, 2026

**USGS Landsat product identifier**:

~~~text
LC09_L2SP_010062_20261124_20261125_02_T2
~~~

**Repository-relative cropped input TIFF used**:

~~~text
clear-sky/inputs/source_images/2026/LC09_L2SP_010062_20261124_02_T2.tif
~~~

The cropped TIFF includes digital-number red, near-infrared and QA bands. For each valid farm pixel, surface reflectances and NDVI are calculated as:

~~~text
red = red_DN × 0.0000275 − 0.2
nir = nir_DN × 0.0000275 − 0.2
NDVI = (nir − red) / (nir + red)
~~~

Across the accepted pixels, the farm median NDVI was **0.77319** on this date. The model compares each pixel's difference from the same-date farm median against its median historical relative value over **all previous accepted acquisitions**, not just the last image. The first **10** accepted dates form an initial history. The alert threshold was calibrated using the bottom **5%** of residuals on **24 clear dates in 2017–2023**, producing a fixed cutoff of **−0.1058286 NDVI** for assessment on **31 held-out dates in 2024–2026**.

Four or more edge-connected cells crossing the cutoff form a **single-date scouting candidate**. A repeat-evidence check requires at least four connected current cells each to have been similarly low on a qualifying earlier observation in the previous **32 days**.

On November 24, 2026, the analysis identified **27 Landsat cells ≈ 2.43 ha** of single-date candidate area. The prior qualifying complete-farm observation was **October 14, 2026**, a **41-day gap**: repeat evidence could **not** be assessed. The November source is **Tier 2**, so location alignment should be verified before interpreting small features.

The figure below is the **original analytical output**, not a concept illustration:

![November 24, 2026 — original farm NDVI, local residual and candidate map](../images/pozo-de-piedra-clear-sky-november-2026.png)

## Why the older November output looks different

The older experiment used **55 monthly median NDVI TIFFs**, not just the 85 independently complete-date inputs, and estimated a **seasonally weighted** pixel reference from earlier years. Low residual pixels had to have **2 or more contributing dates in that month** and form an edge-connected cluster of **4 or more**. Its documented threshold was around **−0.1572 NDVI**.

That analysis flagged **4 areas**, totaling **65 30 m cells ≈ 5.85 ha**. Those zones were geographically disjoint from the latest clear-date candidate, so the methods should not be described as corroborating one another.

![November 2026 — original 55-composite model's four inspection zones](../images/pozo-de-piedra-monthly-inspection-2026.png)

## Performance and interpretation

| Evaluation | Result | What it does **not** establish |
| --- | --- | --- |
| Whole-farm clear-date holdout, **31 dates** | Average spatial NDVI-reference absolute residual **0.02518**, versus **0.03878** for farm-median-only reference | No independent disease, yield or plot-level accuracy |
| Monthly-composite holdout, **21 months** | Mean absolute error **0.0516** with calendar weights, **0.0514** with an unweighted pixel baseline, **0.0637** farm-median-only | Seasonal weighting did not outperform the unweighted comparator; no agronomic validation |
| Persistence, **32-day** operational window | Of **31** clear-date held-out observations, **22** had a usable recent comparison; **6** had repeated candidate clusters | Absence of a check is not evidence of absence of a problem |

The detected signal is a **local anomaly in greenness relative to the rest of the farm**, not a diagnosis. Uniform farm-wide greenness declines can be masked by the method. Cloud/haze QA, mixed Landsat sensors, image registration and 30 m pixel effects are additional uncertainties.

The fixed farm boundary is from a **historical 2016 Ecuadorian banana cadastre**, approximately **69.78 ha** in geometric area, with **778** pixel centers in the analysis mask. It has not been independently surveyed for every historical year. Inspection of the actual field, higher-quality follow-up imagery and agronomic measurements remain necessary.

## Reproducibility boundary and data access

The **complete set of 85 archived cropped acquisition TIFFs**, the **55 derived monthly TIFFs**, output rasters and analysis scripts are retained in the project research repository. The original **1,037 raw Landsat scenes** used in the older extraction were not all retained there as complete source packages. As a result, the older anomaly model can be rerun from its saved composites, but its upstream raw compositing cannot be fully regenerated from the committed files alone.

This public portfolio publishes **the exact TIFF inventory and processing methodology** so that readers can see what was used without claiming the cropped rasters or all private research code are openly downloadable here. USGS product IDs support independent lookup of original Landsat products.

**Authoritative product references:**
- [USGS Landsat Collection 2 surface reflectance](https://www.usgs.gov/landsat-missions/landsat-collection-2-surface-reflectance)
- [USGS Landsat quality assessment bands](https://www.usgs.gov/landsat-missions/landsat-collection-2-quality-assessment-bands)
- [USGS EarthExplorer](https://earthexplorer.usgs.gov/)
