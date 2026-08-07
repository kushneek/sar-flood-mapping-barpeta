# SAR-Based Flood Extent Mapping — Barpeta District, Assam

2022 monsoon flood (June–July), Sentinel-1 SAR change detection.
7-day applied project — NRSC/ISRO internship application.

## Objective

Generate a flood inundation extent map for Barpeta district, Assam, during the
June–July 2022 monsoon flood using Sentinel-1 SAR data, quantify the flooded
area in km², and validate the result against an independent NRSC reference
product rather than assuming the output is correct.

## Why SAR

Optical sensors (Sentinel-2, Landsat) cannot see through cloud cover, and
monsoon flood events are, by definition, cloud-covered. SAR penetrates cloud
cover, which is why NRSC's own Disaster Management Support division uses SAR
(RISAT, Sentinel-1) as the primary sensor for operational flood mapping in
India. This project replicates that operational logic at district scale.

## Result

| Metric | Value |
|---|---|
| SAR-derived flooded area | **634.09 km²** |
| Reference (NRSC Flood Hazard Zonation Atlas of Assam, 2025 — Barpeta, 2022, annual) | 602.29 km² |
| Difference | 5.3% |
| Flood-date acquisition window | 22–30 June 2022 |
| Pre-flood baseline window | 1 April – 15 May 2022 |
| Orbit pass | Descending |
| Speckle filter | Focal median, 100 m radius |

The 5.3% gap is discussed in the full report, not treated as noise — see
**Discrepancy Analysis and Limitations** below.

## Figures

**Figure 1 — Backscatter Histograms (Otsu Threshold Sanity Check)**

![Backscatter histograms](C:/Users/ASUS/OneDrive/Documents/ML Project/sar-flood-mapping-barpeta/output/figures/histogram_sanity_check.png)

Pre-flood (left) and flood-date (right) VH backscatter distributions, both
clearly bimodal, with Otsu-selected thresholds (red lines) placed at the
trough between water and land peaks. The flood-date water peak (left hump)
is visibly larger than the pre-flood water peak, confirming a real flood
signal.

**Figure 2 — Flood Extent Map**

![Flood extent map](C:/Users/ASUS/OneDrive/Documents/ML Project/sar-flood-mapping-barpeta/output/figures/flood_extent_map.png)

Detected flood extent (blue) overlaid on Barpeta district. The Brahmaputra
channel is correctly excluded (black) via the pre-flood water mask. The
scattered, non-contiguous speckle pattern across the district interior —
rather than extent concentrated near the river and floodplain — is the
visual basis for the double-bounce/residual-speckle discussion below.

## Data

| Data | Source | Purpose |
|---|---|---|
| Sentinel-1 GRD (VH, IW mode) | Google Earth Engine / Copernicus | Pre-flood and flood-date backscatter |
| Barpeta district boundary | GADM | AOI definition |
| Flood Hazard Zonation Atlas of Assam (1998–2023) | NRSC / ISRO, 2025 | Ground-truth validation |

## Methodology

1. **AOI and data acquisition** — Sentinel-1 GRD filtered to VH, IW mode, single
   orbit direction, clipped to Barpeta district.
2. **Speckle filtering** — focal median filter (100 m radius) to suppress SAR
   speckle noise.
3. **Thresholding** — Otsu's method applied per-image to select a
   scene-adaptive water/land threshold, not a copied literature value.
4. **Binary water classification** — pre-flood and flood-date water masks.
5. **Change detection** — flood extent = flood-date water AND NOT pre-flood
   water, excluding the Brahmaputra channel and permanent wetlands.
6. **Area quantification** — flooded area from pixel counts × pixel area.
7. **Validation** — compared against the NRSC atlas reference figure.
8. **Limitations documentation** — discrepancies investigated and reported,
   not hidden.

Full methodology and reasoning: [`report/SAR_Flood_Mapping_Barpeta_Report.docx`](C:/Users/ASUS/OneDrive/Documents/ML Project/sar-flood-mapping-barpeta/report/SAR_Flood_Mapping_Barpeta_Report.pdf)

## Discrepancy Analysis and Limitations

Two distinct sources of divergence from the reference figure were identified:

1. **Annual-cumulative vs. single-event-peak comparison.** The atlas figure is
   a full-season total; this project captures a single peak-date snapshot, so
   some gap is expected in principle.
2. **Residual speckle noise / possible double-bounce false positives.** The
   flood extent map shows a speckled, non-contiguous pattern across the
   district interior rather than extent concentrated near the river and
   floodplain — consistent with double-bounce scattering over vegetated and
   mixed land cover. Increasing the speckle filter radius (50 m → 100 m)
   reduced the discrepancy (8.0% → 5.3%) but did not eliminate the pattern,
   indicating this is a genuine limitation of single-polarization,
   threshold-based classification for this scene rather than a tunable
   parameter.

Additional limitations (two-date snapshot vs. flood progression, single
global threshold, no separate terrain correction) are detailed in the full
report.

## Repository Structure

```
sar-flood-mapping-barpeta/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── sar_flood_pipeline.ipynb
├── data/
│   └── boundaries/              # Barpeta district shapefile (GADM)
├── outputs/
│   ├── figures/                 # histogram_sanity_check.png, flood_extent_map.png
│   └── results/
│       └── area_statistics.json # final run parameters and results (below)
└── report/
    └── SAR_Flood_Mapping_Barpeta_Report.docx
```

## Tools

Python · Google Earth Engine (earthengine-api) · geemap · geopandas ·
scikit-image (Otsu thresholding) · matplotlib

## Setup

```bash
pip install -r requirements.txt
```

Requires an approved, registered Google Earth Engine account and Cloud
Project. See [Earth Engine registration](https://code.earthengine.google.com).

## Final Run Parameters (`outputs/results/area_statistics.json`)

```json
{
  "flood_area_km2": 634.09,
  "atlas_reference_km2": 602.29,
  "difference_pct": 5.3,
  "flood_date_window": "2022-06-22 to 2022-06-30",
  "pre_flood_window": "2022-04-01 to 2022-05-15",
  "orbit_pass": "DESCENDING",
  "speckle_filter_radius_m": 100,
  "pre_flood_threshold_db": -20.48,
  "flood_date_threshold_db": -20.59
}
```

## Relevance to NRSC

This project mirrors the operational workflow used by NRSC's Disaster
Management Support division for real flood events — same sensor class (SAR)
for the same reason (cloud penetration during monsoon flooding), validated
against an NRSC-produced reference product. It demonstrates the ability to
identify, diagnose, and honestly report a real classification limitation
rather than present an unexamined result.