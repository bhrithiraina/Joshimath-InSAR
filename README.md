# Multi-Track SBAS-InSAR Monitoring of Active Slope Creep Along the Joshimath–Badrinath Corridor

## 1. Project Overview

This project investigates the application of Multi-Temporal Interferometric Synthetic Aperture Radar (MT-InSAR) techniques for monitoring surface deformation and active slope movement along the Joshimath–Badrinath corridor in Chamoli district, Uttarakhand, India.

The project uses the Small Baseline Subset (SBAS-InSAR) approach to estimate Line-of-Sight (LOS) displacement and deformation velocity from multi-temporal Sentinel-1 SAR observations.

The processing workflow is based on the MintPy package, following the IIRS/ISRO technical tutorial on InSAR data processing for urban deformation.

## 2. Problem Statement

Joshimath is situated in a geologically sensitive Himalayan region characterized by steep terrain, complex geology and historical slope instability.

Monitoring ground deformation over time can help identify spatial patterns of surface movement and provide useful information for understanding slope instability.

Conventional ground-based monitoring can be spatially limited. Satellite-based SAR interferometry provides an opportunity to observe surface displacement over broader areas and across multiple observation dates.

## 3. Project Objectives

- Study surface deformation around Joshimath using Sentinel-1 SAR observations.
- Develop an SBAS-InSAR processing workflow using MintPy.
- Estimate temporal Line-of-Sight displacement.
- Generate mean LOS velocity maps.
- Examine spatial and temporal patterns of surface movement.
- Evaluate processing limitations, uncertainty and data quality.

## 4. Study Area

**Location:** Joshimath, Chamoli district, Uttarakhand, India.

**Region:** Joshimath–Badrinath corridor, NH-7.

**Approximate study-area extent:**
- Latitude: 30.535° N to 30.590° N
- Longitude: 79.520° E to 79.600° E

The study region includes urban settlements and surrounding Himalayan slopes.

## 5. Data and Inputs

The planned analysis will use:

- Sentinel-1 SAR observations.
- Suitable acquisition geometry and temporal coverage.
- Digital Elevation Model (DEM) data.
- SAR interferometric products and coherence information.
- Geographic reference and processing configuration files.

The dataset will be selected according to availability, coverage, quality and local processing constraints.

## 6. Methodology

The planned processing workflow is:

1. Sentinel-1 SAR data acquisition.
2. SAR preprocessing and preparation of interferometric products.
3. Interferogram network assessment.
4. Phase unwrapping and coherence assessment.
5. SBAS network inversion using MintPy.
6. Displacement time-series estimation.
7. Mean LOS velocity estimation.
8. Geocoding and visualization.
9. Interpretation of deformation patterns and limitations.

## 7. Software and Tools

- Ubuntu 24.04 LTS
- Windows Subsystem for Linux 2 (WSL2)
- Python 3.11
- Miniforge / Mamba
- MintPy 1.6.4
- Sentinel-1 SAR data
- Git and GitHub

## 8. Repository Structure

```text
Joshimath-InSAR/
├── data/
│   ├── raw/
│   ├── dem/
│   └── processed/  (local data, excluded from Git)
├── results/
│   ├── figures/
│   │   ├── 01_joshimath_coherence.png
│   │   ├── 02_joshimath_unwrapped_phase.png
│   │   └── 03_exploratory_relative_LOS_displacement.png
│   └── tables/
│       └── 01_single_pair_insar_results.md
├── .gitignore
└── README.md
```

## 9. Outputs Achieved

The preliminary analysis has generated:

- Sentinel-1A descending-track interferometric pair (12-day separation).
- Coherence assessment for the Joshimath area.
- Unwrapped phase analysis.
- Exploratory relative LOS displacement map.
- Three analysis figures.
- A numerical results summary.

Refer to `results/figures/` and `results/tables/` for the outputs.

Multi-temporal displacement time series, validated LOS velocity and acceleration maps, and ascending-descending coupling have not yet been generated.

## 10. Scope and Limitations

This project estimates satellite Line-of-Sight surface displacement. LOS measurements do not independently provide complete three-dimensional ground movement.

Results may be affected by atmospheric delays, temporal and spatial decorrelation, phase-unwrapping errors, DEM inaccuracies, vegetation and radar viewing geometry.

Satellite-derived deformation measurements alone cannot establish the cause of slope movement or predict a landslide.

## 11. Project Status

**Completed:**
- Project repository and InSAR processing environment setup.
- Sentinel-1A data selection and ASF HyP3 GAMMA processing of one descending-track pair.
- Coherence and unwrapped phase analysis.
- Exploratory relative LOS displacement calculation.
- Results documentation and visualisation.

**Pending / Future Work:**
- Multi-temporal SBAS processing using MintPy.
- Additional interferometric pairs and network inversion.
- Ascending-track data acquisition and multi-track integration.
- Atmospheric and residual topographic corrections.
- Validated displacement time series, velocity and acceleration estimation.

**Current Status:** Preliminary single-pair InSAR analysis. This is not yet a completed multi-track SBAS deformation study.
