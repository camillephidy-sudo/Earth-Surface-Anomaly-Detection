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
