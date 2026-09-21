# Geomorphology-Prior-Artificial-Intelligence-for-River-Cross-Section-Reconstruction
<img width="4977" height="2798" alt="方法示意图_EN" src="https://github.com/user-attachments/assets/3de1fce7-3217-41c8-98e2-106d67562c17" />

## Intelligent River Cross-Section Extraction, Reconstruction, and Discharge Estimation (GPAI-RCS)

This repository provides an intelligent workflow for river cross-section processing and its application results. The workflow combines surveyed or digitized cross-section profiles, remotely sensed geomorphic parameters, digital elevation model (DEM) and water information extracted with Google Earth Engine (GEE), and deep-learning-based retrieval of similar reference sections. It supports cross-section classification, reconstruction, and subsequent discharge estimation.


The repository is intended to include cross-section and discharge-estimation results for three application groups: **Chinese stations**, **GRDC international stations**, and **stations in conflict-affected and low-income regions**. Before making the repository public, verify the license and sharing conditions for every source dataset as described in [Data Use and Sharing Restrictions](#data-use-and-sharing-restrictions).

> Project authors, affiliation, manuscript title, release version, DOI, and preferred citation will be added when the paper and dataset are formally released.

## Workflow Overview

```mermaid
flowchart LR
    A[Raw digital cross-section TXT] --> B[Step00\nStandardization and deduplication]
    B --> C[Step02\nCross-section morphology classification]
    D[Cross-section point CSV] --> E[Step01\nGEE geomorphic parameter extraction]
    C --> F[Step10\nJoint parameter-profile embedding\nand similar-section retrieval]
    E --> F
    G[Target transect Shapefile] --> H[Step20\nGEE DEM and water extraction]
    F --> I[Step30\nTarget cross-section reconstruction]
    H --> I
    I --> J[Cross-section and discharge results]
```

The complete workflow can be run from the integrated graphical user interface (GUI) or from reproducible command-line interfaces (CLIs).

## Repository Contents

The following GitHub layout is recommended. `code/` and `data/` are suggested public directory names. If the existing Chinese directory names are retained, update the paths in the commands below accordingly.

```text
.
├─ code/
│  ├─ Step00_Digital_River_File_Preprocessing.py
│  ├─ Step01_GEE_River_Parameter_Extraction.py
│  ├─ Step02_River_Channel_Type_Classification.py
│  ├─ Step10_River_Section_Parameter_Prediction.py
│  ├─ Step20_GEE_DEM_Water_Extraction.py
│  ├─ Step30_River_Section_Generation.py
│  └─ Step100_Integrated_River_Section_Workflow_GUI.py
├─ data/
│  ├─ china_24_stations/                 # Chinese-station cross-sections and discharge results
│  ├─ grdc_24_stations/                  # Derived results and metadata for 24 GRDC stations
│  └─ conflict_poverty_18_stations/      # Results for 18 conflict-affected/low-income-region stations
├─ README.md
└─ LICENSE                                # Add an explicit license before public release
```

### Code Modules

| File | Purpose |
|---|---|
| `Step00_Digital_River_File_Preprocessing.py` | Identifies digital cross-section TXT files; standardizes file names, deduplicates, and copies files to a separate output directory. |
| `Step01_GEE_River_Parameter_Extraction.py` | Extracts seven-dimensional hydrological and geomorphic parameters from Sentinel-2 and DEM data through GEE. |
| `Step02_River_Channel_Type_Classification.py` | Identifies the main channel, extracts morphological features, and performs hierarchical cross-section classification. |
| `Step10_River_Section_Parameter_Prediction.py` | Trains or loads a joint parameter-profile embedding model and retrieves similar reference cross-sections. |
| `Step20_GEE_DEM_Water_Extraction.py` | Extracts DEM elevations and multi-temporal water states along a target transect. |
| `Step30_River_Section_Generation.py` | Reconstructs a target cross-section by combining a similar reference profile with target DEM and water constraints. |
| `Step100_Integrated_River_Section_Workflow_GUI.py` | Integrated GUI for parameter configuration, background processing, logs, and result display. |

## Data Description

Each data package should include a `metadata.csv` or `README.md` documenting, at minimum, station/cross-section IDs, coordinate reference system, temporal coverage, source data, processing date, variable units, and license status. The table below describes the recommended public contents.

| Data package | Coverage | Recommended contents | Content not automatically suitable for public release |
|---|---:|---|---|
| `china_24_stations` | 24 stations | Transect lines, reconstructed profiles (CSV/TXT), cross-section quality-control results, discharge-estimation results, and summary metrics | Unlicensed raw hydrological observations or files containing sensitive locations/contact information |
| `grdc_24_stations` | 24 stations | Station inventory, transect/reconstruction results, model-derived discharge products, evaluation metrics, and processing scripts | GRDC-downloaded raw discharge time series or the original GRDC download package |
| `conflict_poverty_18_stations` | 18 stations | Transect lines, derived DEM/water tables, reconstructed profiles, discharge-estimation and calibration results, and quality-control records | Data restricted by source terms, site-security considerations, or collaboration agreements |

### Common File Formats and Fields

| File type | Key contents |
|---|---|
| Digital cross-section TXT | The first two lines contain the hydraulic header; subsequent rows contain distance and elevation in metres. |
| Step01 input CSV | Cross-section ID, longitude, latitude, and other point-location information; coordinates are in degrees. |
| Step01 output CSV | Valley-development stage, landform type, floodplain type, incision ratio, channel gradient, sinuosity, width-to-depth ratio, and quality fields. |
| Step20 output CSV | `point_id`, `longitude`, `latitude`, `dem_elevation`, and date-sorted `water_status_YYYY-MM-DD` fields. |
| Step30 output CSV | `Distance` and `Elevation`; the process also produces TXT profiles with the reference hydraulic header and PNG figures. |
| Discharge-result CSV | Provide variable definitions, units, time basis, calibration method, and missing-value codes. |

## Environment Setup

Python 3.10 or later is recommended. Create an isolated environment and install the dependencies:

```powershell
conda create -n gpai-rcs python=3.10 -y
conda activate gpai-rcs
pip install numpy pandas scipy matplotlib scikit-learn torch earthengine-api geopandas shapely tqdm pytest
```

`Step01` and `Step20` require an authorized Google Earth Engine account and a valid GEE project ID. The project ID is not included in this repository. For initial authentication, run:

```powershell
earthengine authenticate
```

Python installations on Windows commonly include Tkinter. If the GUI does not launch, install the Tk graphical components compatible with the active Python environment.

## Quick Start

### Clone the Repository

```powershell
git clone https://github.com/<YOUR_GITHUB_USERNAME>/Geomorphology-Prior-Artificial-Intelligence-for-River-Cross-Section-Reconstruction.git
cd Geomorphology-Prior-Artificial-Intelligence-for-River-Cross-Section-Reconstruction
```

### Launch the GUI

```powershell
cd code
python Step100_Integrated_River_Section_Workflow_GUI.py
```

Set the input/output directories, GEE project ID, date range, and model settings in the interface. The GUI does not embed personal file paths or a fixed GEE project ID.

### Command Line

Every processing step supports `--help`. The examples below use placeholder paths and a placeholder project ID that must be replaced with local values:

```powershell
python code/Step00_Digital_River_File_Preprocessing.py `
  --input-dir "raw_sections" --output-dir "standardized_sections"

python code/Step01_GEE_River_Parameter_Extraction.py `
  --input-csv "section_points.csv" --output-csv "section_parameters.csv" `
  --project-id "YOUR_GEE_PROJECT" --start-date "2020-01-01" --end-date "2023-12-31"

python code/Step02_River_Channel_Type_Classification.py `
  --input-dir "standardized_sections" --output-csv "channel_types.csv" --plot-dir "channel_plots"

python code/Step10_River_Section_Parameter_Prediction.py train `
  --csv-path "section_parameters.csv" --txt-dir "standardized_sections" --save-dir "model_output"

python code/Step10_River_Section_Parameter_Prediction.py query `
  --model-path "model_output/best_model.pth" --csv-path "section_parameters.csv" `
  --txt-dir "standardized_sections" --query-csv "query_parameters.csv" --output-csv "similar_sections.csv"

python code/Step20_GEE_DEM_Water_Extraction.py `
  --shapefile "target_transect.shp" --output-csv "dem_water.csv" `
  --project-id "YOUR_GEE_PROJECT" --start-date "2020-01-01" --end-date "2023-12-31" `
  --distance-interval 10

python code/Step30_River_Section_Generation.py `
  --reference-pattern "standardized_sections/*.txt" --reference-id "REFERENCE_ID" `
  --dem-water-csv "dem_water.csv" --water-depth 2 --output-dir "reconstructed_sections" `
  --query-id "TARGET_ID"
```

## Reproducibility Notes

- The Step10 query-feature order is fixed: valley-development stage, landform type, floodplain type, incision ratio, channel gradient, sinuosity, and width-to-depth ratio. A model checkpoint must match the feature order, normalization statistics, and model shape used during training.
- Step01 and Step20 results depend on GEE access date, image availability, cloud threshold, and project permissions. Save all processing parameters, execution dates, and GEE collection IDs for every formal analysis.
- Step30 results depend on the reference profile, target DEM/water table, water depth, weights, smoothing settings, and random seed. Release the associated parameter table with reconstructed profiles.
- Run every step first on a small subset and verify units, coordinate reference system, temporal coverage, and output fields before full batch processing.

## Data Use and Sharing Restrictions

1. **Do not upload raw GRDC discharge data.** GRDC requires users to accept its data-sharing conditions, and its terms prohibit redistribution of downloaded raw data to unauthorized third parties or the general public. This repository should contain only permitted derived analysis products, station metadata, and reproducible code, with source attribution in the metadata. See the [GRDC Data Portal Terms of Use](https://grdc.bafg.de/data/data_portal/).
2. Before release, review the data-provider, collaboration, remote-sensing-product, and basemap licenses for Chinese stations and stations in conflict-affected or low-income regions. Remove raw observations, precise coordinates, or other restricted fields where necessary.
3. Add a `LICENSE` or `LICENSES` file to every data package and choose an explicit repository license before publication. Without an explicit license, code and data remain copyright-protected and third parties do not automatically receive reuse rights.
4. When using repository outputs, cite this project, the associated paper, GRDC where applicable, and the original data providers.

## Verification

From the `code/` directory, run:

```powershell
python -m pytest tests -q
python -m py_compile `
  Step00_Digital_River_File_Preprocessing.py `
  Step01_GEE_River_Parameter_Extraction.py `
  Step02_River_Channel_Type_Classification.py `
  Step10_River_Section_Parameter_Prediction.py `
  Step20_GEE_DEM_Water_Extraction.py `
  Step30_River_Section_Generation.py `
  Step100_Integrated_River_Section_Workflow_GUI.py
```

## Citation

Replace the following placeholder after the paper and dataset DOI are released:

```text

```
