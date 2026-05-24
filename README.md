# GOESSD — Regional On-Orbit Salinization Monitoring (Hetao)

**One-page architecture + experiment matrix** — regional scope only (Hetao irrigated basin). Methodological context from Ivushkin et al. (*Remote Sensing of Environment*, 2019); **no global tiling or WoSIS-scale mapping in this phase.**

---

## System architecture (regional basin)

```mermaid
flowchart LR
  subgraph ingest [Data ingest]
    SITES["采样点.csv — SSC field sites"]
    GLCM["Gamma_GLCM — texture matrix"]
    S1["Sentinel-1 indices — vv/vh, Gamma0, RVI/DVI/SDI"]
  end

  subgraph epoch [Temporal regime]
    PRE["pre.tif — dry-season / low-salinity composite"]
    POST["post.tif — detection-time / stressed composite"]
  end

  subgraph goessd [GOESSD core]
    ENC["Encoder: GLCM+SAR tabular OR SAM raster"]
    PRIOR["Prior: GMM on normal sites / pre raster"]
    SCORE["Anomaly score — site vector or pixel map"]
  end

  subgraph out [Outputs & eval]
    MAP["Regional anomaly map"]
    MET["Site AUROC / pixel F1"]
    REP["reports/benchmark_table"]
  end

  SITES --> PRE
  GLCM --> ENC
  S1 --> ENC
  SITES --> POST
  PRE --> PRIOR
  ENC --> PRIOR
  PRIOR --> SCORE
  POST --> SCORE
  SCORE --> MAP
  SCORE --> MET
  MET --> REP
```

| Stage | Regional question | Output | Status |
|-------|-------------------|--------|--------|
| **Baseline regime** | What is “normal” salinity in Hetao this season? | `pre.tif`, normal-site subset | Tabular pseudo-grid ✓; Sentinel composites → |
| **Representation** | Which surface signature best captures salinity texture? | GLCM+SAR features; optional SAM embeddings | Site-level ✓ |
| **Prior + score** | Where do sites/pixels depart from the baseline? | Score maps, `metrics.json` | Site GMM/IForest ✓ |
| **Regional map** | Where are anomalies spatially in the basin? | GeoTIFF anomaly layer over Hetao AOI | **Next milestone** |

---

## Repository map (current folders)

```text
GFSAIT competition/
  esad/                              # SAM + GMM raster engine (optional Phase 2–3)
    configs/tgrs_benchmark.local.yaml
    esad/cli/  →  build_priors | predict | evaluate
  ARCHITECTURE.md

Soil Salinity Anomaly/
  CNN_data/                          # Source: 采样点.csv, Gamma_GLCM, CNN notebooks
  materials/
    Global Mapping of Soil Salinity Change.pdf   # Methods context (regional adaptation)
  research_soil_esad/                # GOESSD Hetao adapter
    configs/
      default.yaml                   # Hetao paths, SSC thresholds, event name
      baselines.yaml                 # site_gmm | site_iforest | cnn_residual | esad_*
      ablations.yaml
    datasets/soil_salinity/
      hetao_salinity/                # pre.tif, post.tif, label.png, sites.csv
    docs/
      ANOMALY_DEFINITION.md
      GOESSD_HETAO_REGIONAL.md       # ← this document
    experiments/
      BASELINE_MATRIX.md
      ABLATION_MATRIX.md
    reports/runs/                    # Per-run metrics + benchmark_table.csv
    research_soil_esad/
      adapters/   tabular_to_grid.py | esad_bridge.py
      pipelines/  prepare.py | run_experiment.py | report.py
```

---

## Experiment matrix (Ivushkin PDF sections → Hetao phases)

| Phase | PDF section (Ivushkin) | **Regional Hetao experiment** | Command / config | Metric |
|:-----:|------------------------|-------------------------------|------------------|--------|
| **0** | Data | Ingest field SSC + GLCM/SAR; define normal (SSC &lt; 4 dS/m) vs anomaly | `soil-esad-prepare` → `configs/default.yaml` | n sites, class balance |
| **1** | Methods | Site-level unsupervised detection on tabular features | `soil-esad-run --config configs/baselines.yaml` | Site AUROC, PR-AUC, F1 |
| **2** | Methods | Raster ESAD path on `hetao_salinity` event (SAM + GMM) | `esad_bridge` → `esad-build-priors` / `esad-predict` | Pixel F1, PR-AUC |
| **3** | Methods | Domain encoder ablation: GLCM-only vs GLCM+SAR vs SAM | `configs/ablations.yaml` | Δ AUROC vs Phase 1 |
| **4** | Study area / temporal | Real Sentinel-1/2 **epoch pairs** over Hetao AOI (dry vs stressed season) | New event folder `hetao_s2_<season>/` | Temporal-change AUROC |
| **5** | Results | Basin anomaly map + agreement with field SSC at hold-out sites | Export `outputs/scores/*.tif` + site overlay | RMSE(SSC), spatial F1 |
| **6** | Discussion | Seasonality, irrigation management, threshold sensitivity | `ablate_salinity_threshold_strict` (8 dS/m) | Robustness table |

**Phase 1 (current baseline, seed 42):**

| Experiment | ROC-AUC | PR-AUC | Best F1 |
|------------|---------|--------|---------|
| `site_iforest` | 0.587 | 0.336 | 0.429 |
| `site_gmm` | 0.552 | 0.374 | 0.435 |
| `cnn_residual` | 0.352 | 0.200 | 0.405 |

---

## Anomaly modes (Hetao)

| Mode | Definition | ESAD artifact | Phase |
|------|------------|---------------|-------|
| Absolute severity | SSC ≥ 4.0 dS/m | `label.png`, `sites.csv` | **1** (primary now) |
| Temporal change | Dry-season `pre` → stressed `post` | `pre.tif` / `post.tif` | **4** |
| Embedding outlier | Low density under normal-only prior | GMM on normal subset | **1–2** |

---

## Data contracts (Hetao event)

```text
datasets/soil_salinity/hetao_salinity/
  pre.tif       # Mean composite of normal (low-SSC) sites — baseline regime
  post.tif      # All-site or stressed-season composite — detection time
  label.png     # Binary mask: SSC ≥ threshold (default 4.0 dS/m)
  sites.csv     # Per-site SSC, label, coordinates, feature columns
```

**Next data upgrade (Phase 4):** replace pseudo 64×64 grids with georeferenced Sentinel composites clipped to Hetao AOI (`CNN_data/` + external S1/S2 stacks).

---

## CLI workflow (one page)

```powershell
# Soil Salinity Anomaly / research_soil_esad
soil-esad-prepare --config configs/default.yaml
soil-esad-run     --config configs/baselines.yaml
soil-esad-report  --runs-dir reports/runs

# Optional — GFSAIT competition / esad (raster path)
cd "...\GFSAIT competition\esad"
python -m esad.cli.build_priors --config configs/hetao_salinity.local.yaml
python -m esad.cli.predict
python -m esad.cli.evaluate
```

---

## Success criteria (regional portfolio)

| Criterion | Target |
|-----------|--------|
| Reproducibility | Fixed seed → identical `metrics.json` |
| Site detection | AUROC ≥ 0.60 on held-out Hetao sites |
| Raster detection | Pixel F1 ≥ 0.50 when real masks exist |
| Regional product | Single basin anomaly GeoTIFF + site validation overlay |
| Encoder choice | GLCM+SAR ≥ SAM on salinity texture (ablation) |

---

## Manuscript outline (regional, Ivushkin-informed)

| Ivushkin section | **Hetao GOESSD section** |
|------------------|--------------------------|
| Introduction | Irrigated-basin salinization; on-orbit anomaly monitoring rationale |
| Study area | Hetao irrigation district, Inner Mongolia |
| Data | ~64 SSC sites; Sentinel-1; GLCM texture |
| Methods | Baseline regime + ESAD-style prior/scoring (not global RF) |
| Results | Site benchmarks → basin anomaly map |
| Discussion | Seasonality, irrigation, limits of point sampling |
| Conclusion | Path to operational regional monitoring (no global claim) |

---



# ESAD — General On-Orbit Earth Surface Anomaly Detection

Research package refactored from the original `ESAD` codebase. ESAD builds **SAM-based feature priors** from pre-event imagery and scores post-event images for **pixelwise anomaly detection**.

## Layout

```text
esad/
  esad/              # importable library
    config/          # defaults + YAML loader
    data/            # I/O, band presets, dataset discovery
    models/          # SAM feature encoder
    features/        # extraction + spatial filters
    priors/          # GMM, agglomerative, isolation-forest
    detection/       # anomaly scoring
    eval/            # F1 sweep, object IoU, TGRS object benchmark
    baselines/       # CEMB/EEMB, raw RGB, PyOD pixel baselines
    cli/             # experiment entry points
  vendor/SAM/        # vendored Segment Anything Model
  configs/           # example run configs
  tests/
```

## Install

### Option A — conda (recommended for GDAL + reproducible NumPy / SciPy)

From the `esad/` directory:

```bash
conda env create -f environment.yml
conda activate esad
```

Install **CPU** PyTorch first (avoids multi‑gigabyte CUDA wheels from PyPI; skip or replace for GPU):

```bash
python -m pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install -e ".[dev]"
```

Then set the SAM checkpoint (unless you set `sam_checkpoint` in YAML):

```bash
export ESAD_SAM_CHECKPOINT=/path/to/sam_vit_h_4b8939.pth   # Linux / macOS
set ESAD_SAM_CHECKPOINT=C:\path\to\sam_vit_h_4b8939.pth   # Windows cmd (use set "VAR=..." if path has spaces)
```

**Disk space:** if `conda env create` fails with **No space left on device** (errno 28), run `conda clean -a -y` or set `CONDA_PKGS_DIR` to a folder on a larger drive, then retry.

GPU: the conda env does not install CUDA PyTorch. Install matching `torch` / `torchvision` from the [PyTorch install matrix](https://pytorch.org/get-started/locally/) into the same environment, then verify with `python -c "import torch; print(torch.cuda.is_available())"`.

### Option B — pip only

```bash
cd esad
pip install -e .
```

GDAL is required for GeoTIFF I/O. Install via conda-forge or your OS package manager, e.g.:

```bash
conda install -c conda-forge gdal
```

Download the SAM ViT-H checkpoint and point to it:

```bash
export ESAD_SAM_CHECKPOINT=/path/to/sam_vit_h_4b8939.pth
```

## Dataset

Place events under `tgrs_dataset/<event_name>/` (or set `ESAD_DATASET_ROOT` — see `configs/tgrs_benchmark.yaml`):

- `pre.tif` — pre-event image
- `post.tif` — post-event image
- `label.png` — optional binary label for evaluation

### Config paths (step 3)

`configs/tgrs_benchmark.yaml` documents reproduction. Summary:

| Mechanism | Purpose |
|-----------|---------|
| `dataset_root: "${ESAD_DATASET_ROOT}"` | If the env var is **set**, it becomes the dataset root; if **unset**, the default `./tgrs_dataset` is used. |
| `sam_checkpoint: "${ESAD_SAM_CHECKPOINT}"` | Same pattern; falls back to `None` so `FeatureEncoder` can still read **`ESAD_SAM_CHECKPOINT`** at runtime. |
| Literal paths | Uncomment / edit the Windows examples in the YAML header if you prefer files over env vars. |

## Run an experiment

```bash
# 1. Build priors from pre-event images
esad-build-priors --config configs/tgrs_benchmark.yaml

# 2. Score post-event images
esad-predict --config configs/tgrs_benchmark.yaml

# 3. Evaluate against labels
esad-evaluate --config configs/tgrs_benchmark.yaml

# 4. (Optional) Object-level IoU matrices — migrated from legacy object_experiment.py
esad-object-eval --config configs/tgrs_benchmark.yaml --output-dir ./outputs/object_eval
```

Each stage writes `run_log.json` (timestamp, git commit, parameters) under the output directory.

### Legacy script migration (step 1)

| Legacy (`ESAD_TGRS-main/`) | New location |
|----------------------------|----------------|
| `appendix_comparison.py` — cosine/euclidean RGB | `esad.baselines.raw_pixel` |
| `appendix_comparison.py` — KNN / IForest / GMM / PCA / HBOS on pixels | `esad.baselines.pyod_pixel.fit_predict_pyod` |
| `appendix_comparison.py` / `feature_image.py` — CEMB / EEMB on SAM features | `esad.baselines.embedding_change` |
| `object_experiment.py` — score maps + object IoU | `esad.eval.tgrs_object` + `esad.cli.object_eval` |
| `comparison_models/seasonal_comparison.py` | Not migrated (figure-specific); use `embedding_change` + your own IO loop |

YAML: `event_band_overrides` sets **pre** (`pre.tif`) composites for prior fitting; `event_detection_band_overrides` sets **post** (`post.tif`) composites for `esad-predict` and object eval (e.g. `co_mudslide`: `l7_fire` vs `fire`).

## Python API

```python
from esad.models.sam_encoder import FeatureEncoder
from esad.priors.build import build_prior
from esad.detection.scoring import predict_event

encoder = FeatureEncoder(checkpoint_path="sam_vit_h_4b8939.pth")
build_prior("tgrs_dataset/paradise_fire/pre.tif", "outputs/priors/paradise_fire", encoder)
score = predict_event(
    "tgrs_dataset/paradise_fire/post.tif",
    "outputs/priors/paradise_fire",
    encoder,
    output_path="outputs/scores/paradise_fire.npy",
)
```

## Scoring modes

| Mode | Description |
|------|-------------|
| `only_rep` | Nearest prior component L1 distance |
| `std` | Distance normalized by component std (default) |
| `p_weighted` | Std + mixture weight normalization (GMM priors) |

## Prior methods

| Method | CLI value | Artifacts |
|--------|-----------|-----------|
| Gaussian mixture (BIC) | `gmm` | `prior_file_ctr.npy`, `prior_file_var.npy`, `prior_file_pweight.npy` |
| Agglomerative clustering | `agg` | centers + stds |
| Isolation forest | `iforest` | `isolation_forest_model.pkl` |

## Tests

```bash
pip install -e ".[dev]"
pytest tests/
```
