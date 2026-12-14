# Single-Pair InSAR Processing Results

## 1. Dataset

- Study area: Joshimath, Uttarakhand, India
- Satellite: Sentinel-1A
- Acquisition mode: IW
- Polarization: VV
- Pass direction: Descending
- Reference acquisition: 01 January 2022
- Secondary acquisition: 13 January 2022
- Temporal separation: 12 days
- Reference orbit: 41260
- Secondary orbit: 41435

## 2. Processing Configuration

- Processor: ASF HyP3 GAMMA 9.1.0
- Range looks: 20
- Azimuth looks: 4
- Output pixel spacing: 80 m
- Phase filter: Adaptive Filtering (ADF)
- Filter parameter: 0.6
- DEM: Copernicus GLO-30
- DEM resolution: 160 m
- Phase unwrapping: Minimum Cost Flow (MCF)
- Speckle filter: Not applied

## 3. Raster Information

- Raster dimensions: 3695 x 2919 pixels
- Coordinate reference system: EPSG:32644
- Raster resolution: 80 m
- Products generated:
  - Amplitude GeoTIFF
  - Coherence GeoTIFF
  - Unwrapped phase GeoTIFF
  - Water mask GeoTIFF
  - Color phase image and KMZ
  - Unwrapped phase image and KMZ

## 4. Joshimath AOI Coherence Statistics

AOI: 79.52–79.60 E, 30.535–30.590 N

- Valid pixels: 2527
- Mean coherence: 0.7074
- Median coherence: 0.7813
- Standard deviation: 0.2276
- Pixels with coherence >= 0.5: 80.73%
- Pixels with coherence >= 0.7: 61.54%

## 5. Unwrapped Phase Statistics

For pixels with coherence >= 0.5:

- Valid pixels: 2040
- Minimum phase: -18.9219 radians
- Maximum phase: -12.1114 radians
- Mean phase: -14.2439 radians
- Median phase: -14.1326 radians
- Standard deviation: 0.7475 radians

## 6. Exploratory Relative LOS Displacement

An exploratory phase-to-LOS conversion was performed using the median unwrapped phase within the AOI as a provisional reference.

- Reference phase: -14.1326 radians
- Minimum relative LOS: -8.92 mm
- Maximum relative LOS: +21.14 mm
- Mean relative LOS: +0.49 mm
- Median relative LOS: 0.00 mm
- Standard deviation: 3.30 mm

These are provisional relative phase-derived values. They are not validated ground displacement measurements and must not be interpreted as a deformation rate.

## 7. Figures

- `results/figures/01_joshimath_coherence.png`
- `results/figures/02_joshimath_unwrapped_phase.png`
- `results/figures/03_exploratory_relative_LOS_displacement.png`

## 8. Limitations

- Only one interferometric pair has been processed.
- The analysis is descending-track only.
- A multi-temporal SBAS time series has not been generated.
- Atmospheric and residual topographic effects may influence phase.
- Phase-unwrapping errors may affect the results.
- The exploratory LOS map uses an AOI median reference, not a verified stable reference point.
- No validated velocity or acceleration estimates are available.

## 9. Current Project Status

A preliminary single-pair InSAR processing and exploratory analysis has been completed for the Joshimath area. Multi-temporal SBAS processing, ascending-track integration, atmospheric correction, and deformation-rate estimation remain future work.

## 10. ASF Product Identification

- ASF product: `S1AA_20220101T004348_20220113T004347_VVP012_INT80_G_ueF_180D.zip`
- Reference Sentinel-1A scene: `S1A_IW_SLC__1SDV_20220101T004348_20220101T004415_041260_04E75B_9AAB`
- Secondary Sentinel-1A scene: `S1A_IW_SLC__1SDV_20220113T004347_20220113T004414_041435_04ED42_4A7A`
- ASF product size: approximately 94.81 MB
- Processing platform: ASF HyP3 On-Demand
