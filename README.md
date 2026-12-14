<<<<<<< HEAD
# Sentinel-2 Data Collection, EDA, and Preprocessing for Forest Change Segmentation in Kalimantan

Data pipeline for the research project **"A Comparative Analysis of Semantic Segmentation Models on Sentinel-2 Imagery for Monitoring Indonesian Tropical Forest Cover"** (IS794 Deep Learning, Universitas Multimedia Nusantara).

---

## Overview

Deforestation threatens Indonesia's tropical forests. This repository contains the code that turns raw satellite observations into a training-ready dataset for bi-temporal forest change segmentation:

1. **Data collection** of Sentinel-2 imagery through the Copernicus Data Space Ecosystem (CDSE) API.
2. **Exploratory data analysis (EDA)** of data completeness, cloud cover, valid pixels, NDVI, and temporal patterns.
3. **Preprocessing** into labeled 256×256 patches, using Hansen Global Forest Change as the label source.

Model training and evaluation code is not part of this repository.

### Key Features

- **Primary data collection** through the Sentinel Hub API on CDSE, with retry and exponential backoff for server errors.
- **Label alignment** of 30 m Hansen rasters to the 10 m Sentinel-2 pixel grid (nearest neighbour).
- **Quality masking** of clouds, cloud shadows, cirrus, snow, water, and invalid pixels using the Scene Classification Layer (SCL).
- **Ambiguity handling** that ignores loss with uncertain timing and polygon boundary pixels.
- **Spatial leakage control** with a grid-based train/validation/test split, plus a random patch split for comparison.

---

## Key Contributions

- A reproducible pipeline from API collection to model-ready patches for Kalimantan.
- Bi-temporal labels where the two images bracket the loss year, so the order of events is unambiguous.
- Two split protocols that allow the effect of spatial leakage to be measured.

---

## Research Workflow

```mermaid
flowchart TD
    A[Sample grids in Kalimantan] --> B[Collect Sentinel-2 annual composites via CDSE API]
    B --> C[Exploratory data analysis]
    C --> D[Align Hansen GFC labels to Sentinel-2 grid]
    D --> E[Build change labels and valid masks]
    E --> F[Tile into 256x256 patches]
    F --> G[Split: Protocol A random patch / Protocol B per grid]
```

| Stage | Input | Output |
|---|---|---|
| Data collection | Grid geometry, date ranges | GeoTIFF per grid per year |
| EDA | GeoTIFF images | Statistics and visualizations |
| Label alignment | Hansen `lossyear`, `treecover2000` | `.npz` label per grid |
| Preprocessing | Images and labels | `.npy` patches, `tile_index.csv`, `preproc_config.json` |

**Tools:** Python, Google Colab, Google Drive, Sentinel Hub, rasterio, GeoPandas, NumPy, pandas, SciPy, Matplotlib.

---

## Installation

### Requirements

- Python 3 (developed on Google Colab)
- A free Copernicus Data Space Ecosystem account with an OAuth client
- Enough Google Drive or local storage (the patches alone are about 22 GB)

### Setup

1. Clone the repository:
```bash
git clone https://github.com/<username>/<repository-name>.git
cd <repository-name>
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Set your CDSE credentials as environment variables (or Colab Secrets). **Never commit them to the repository.**
```bash
export SH_CLIENT_ID="your-client-id"
export SH_CLIENT_SECRET="your-client-secret"
```

```python
import os
from sentinelhub import SHConfig

config = SHConfig()
config.sh_client_id = os.environ["SH_CLIENT_ID"]
config.sh_client_secret = os.environ["SH_CLIENT_SECRET"]
config.sh_base_url = "https://sh.dataspace.copernicus.eu"
config.sh_token_url = "https://identity.dataspace.copernicus.eu/auth/realms/CDSE/protocol/openid-connect/token"
```

4. Change `PROJECT_DIR` in the notebooks to your own data folder.

---

## Dataset Preparation

### Kalimantan Sentinel-2 Forest Change Dataset

| Item | Description |
|---|---|
| Imagery source (primary, API collection) | [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu/) |
| Label source | [Hansen Global Forest Change v1.13 (GFC-2025)](https://storage.googleapis.com/earthenginepartners-hansen/GFC-2025-v1.13/download.html) |
| Area | 118 sample grids in 5 provinces of Kalimantan |
| Period | Annual composites, 2021–2025 (`leastCC` mosaicking) |
| Bands | B02, B03, B04, B08, B11, B12, SCL |
| Resolution | 10 m pixel grid |
| Raw format | GeoTIFF |
| Processed format | NumPy `.npy` patches and CSV index |
| Total patches | 13,730 (13,307 labeled, 423 for inference) |

**Grid distribution**

| Province | Grids |
|---|---|
| West Kalimantan | 38 |
| East Kalimantan | 33 |
| Central Kalimantan | 30 |
| South Kalimantan | 9 |
| North Kalimantan | 8 |

### Download

**Dataset:** [add the Google Drive, Kaggle, or Mendeley Data link]

### Data Structure

```
Dataset_Deforestation_Project/
├── kalimantan_grid.geojson
├── selected_grids_kalimantan_v4.csv
├── grid_split_kalimantan_v4.csv
├── indonesia_regency.geojson
├── island_check.json
├── raw_kalimantan_v4/
│   ├── 2021/2021_<grid_id>.tif
│   └── ... 2025/
├── hansen_tiles/
├── labels_kalimantan/<grid_id>.npz
└── patches_kalimantan_v4/
    ├── <grid_id>__<y1>_<y2>_x.npy    # 12 channels: 6 bands x 2 dates
    ├── <grid_id>__<y1>_<y2>_y.npy    # binary change label
    ├── <grid_id>__<y1>_<y2>_m.npy    # mask: 0, 1, 2
    ├── tile_index.csv
    ├── grid_split.csv
    └── preproc_config.json
```

Mask values: `0` cloud, shadow, water, or no data; `1` clear but outside forest or ambiguous; `2` used for loss and metrics.

---

## Usage

Run the notebooks in order:

1. `notebooks/01_data_scraping.ipynb`
2. `notebooks/02_eda.ipynb`
3. `notebooks/03_preprocessing.ipynb`

### Preprocessing Configuration

| Parameter | Value | Meaning |
|---|---|---|
| `TC_MIN` | 30 | Minimum tree cover in 2000 (%) to count as forest |
| `PATCH_SIZE` | 256 | Patch size in pixels |
| `MIN_VALID_FRAC` | 0.60 | Minimum fraction of clear pixels |
| `NEG_KEEP` | 0.40 | Fraction of patches without deforestation that are kept |
| `BOUNDARY_IGNORE_PX` | 2 | Ignored ring around loss polygons |
| `OVERLAP_MIN_POS` | 200 | Minimum positive pixels for extra overlapping train patches |
| `SEED` | 42 | Random seed |

---

## Results

### Change Labels per Image Pair

| Pair (t1–t2) | Positive pixels | Positive share | Area (ha) |
|---|---|---|---|
| 2021–2023 | 3,122,773 | 0.691% | 31,228 |
| 2022–2024 | 6,669,740 | 1.477% | 66,697 |
| 2023–2025 | 5,706,715 | 1.263% | 57,067 |

Positive pixels make up 1.144% of all pixels, so the classes are highly imbalanced. Accuracy alone is not informative for this dataset; use F1, IoU, precision, recall, or PR-AUC.

### Dataset Splits

| Protocol | Train | Validation | Test |
|---|---|---|---|
| A: random patch (80:10:10) | 10,645 | 1,330 | 1,332 |
| B: per grid (patches) | 11,654 | 841 | 812 |
| B: per grid (grids) | 89 | 14 | 15 |

Protocol A places patches from the same location in different splits, so its results are expected to be optimistic.

### Limitations

- Labels come from Hansen GFC (Landsat, 30 m), not from manual annotation of Sentinel-2 images.
- Acquisition dates of the annual mosaics are not stored.
- Labeled image pairs are two years apart, so regrowth may hide some forest loss.
- The forest mask excludes previously lost areas, including those that have regrown.
- The data covers sample grids only, not all of Kalimantan.

---

## Project Structure

```
.
├── notebooks/
│   ├── 01_data_scraping.ipynb
│   ├── 02_eda.ipynb
│   └── 03_preprocessing.ipynb
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

---

## Citation

```bibtex
@misc{behindthelayers2026,
  title  = {A Comparative Analysis of Semantic Segmentation Models on Sentinel-2 Imagery
            for Monitoring Indonesian Tropical Forest Cover},
  author = {Goodsky, Vivica Challinda and Michella, Julytha David and Zenithalya, Zara},
  year   = {2026},
  howpublished = {\url{https://github.com/<username>/<repository-name>}}
}
```

---

## Acknowledgments

- **Big Data Lab, Information Systems Study Program, Universitas Multimedia Nusantara (UMN).**
- Monika Evelin Johan, S.Kom., M.M.S.I., course lecturer.
- Contains modified Copernicus Sentinel data (2021–2025).
- Hansen, M. C., et al. (2013). High-resolution global maps of 21st-century forest cover change. *Science*, 342(6160), 850–853. Source: Hansen/UMD/Google/USGS/NASA.

---

## Contact

**Team Behind the Layers**: Vivica Challinda Goodsky, Julytha David Michella, Zara Zenithalya

- Open an issue on GitHub
- Email: vivica.challinda@student.umn.ac.id

---

## License

This project is released under the MIT License. See [LICENSE](LICENSE) for details. The license covers the code only, Sentinel-2 and Hansen data remain subject to their providers' terms.
=======
# Deforestation_Detection
>>>>>>> 6a4616fe2abfa39402dd14a3dfc9ea83bdae8662
