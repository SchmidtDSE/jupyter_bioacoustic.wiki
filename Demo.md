# Demo

Example notebooks are included in the `demo/` directory of the extension repository. They demonstrate player, annotation, review, custom visualization, and data source workflows.

---

## Setup

### 1. Install with demo dependencies

The demo requires additional packages (ipyleaflet, shapely, seaborn, requests, duckdb, librosa) that are not needed for the core extension.

**With jba CLI:**
```bash
cd demo
jba lab
```
This launches JupyterLab with the data-rate limit pre-configured. Install demo dependencies first with `pip install -e ".[demo]"` or use the `demo` pixi environment.

**With pip:**
```bash
pip install -e ".[demo]"
cd demo
jupyter lab --ServerApp.iopub_data_rate_limit=1e10
```

> `jba lab` sets this automatically. The flag is needed because spectrograms are sent as base64 images over the kernel's IOPub channel, which can exceed Jupyter's default 1 MB/s rate limit. Alternatively, set `c.ServerApp.iopub_data_rate_limit = 1e10` in `jupyter_lab_config.py`.

### 2. Download audio files (one-time)

Audio files are not included in the repository (they are large FLAC files, ~50-100 MB each).

> **These are large files. It will likely take multiple minutes per file to download.** For demo purposes, you can replace them with any FLAC audio file — the spectrograms will look different but the plugin works the same way.

**With AWS CLI (faster):**

```bash
cd demo
mkdir -p audio
aws s3 cp s3://dse-soundhub/public/audio/dev/20230522_200000.flac audio/test-default.flac --no-sign-request &
aws s3 cp s3://dse-soundhub/public/audio/dev/20230524_200000.flac audio/test1.flac --no-sign-request &
aws s3 cp s3://dse-soundhub/public/audio/dev/20230525_200000.flac audio/test2.flac --no-sign-request &
aws s3 cp s3://dse-soundhub/public/audio/dev/20230526_000000.flac audio/test3.flac --no-sign-request &
wait
```

**With curl:**

```bash
cd demo
mkdir -p audio
curl -o audio/test-default.flac https://dse-soundhub.s3.us-west-2.amazonaws.com/public/audio/dev/20230522_200000.flac
curl -o audio/test1.flac https://dse-soundhub.s3.us-west-2.amazonaws.com/public/audio/dev/20230524_200000.flac
curl -o audio/test2.flac https://dse-soundhub.s3.us-west-2.amazonaws.com/public/audio/dev/20230525_200000.flac
curl -o audio/test3.flac https://dse-soundhub.s3.us-west-2.amazonaws.com/public/audio/dev/20230526_000000.flac
```

### 3. Open a demo notebook

Open any notebook from the JupyterLab file browser.

---

## Notebooks

| Notebook | Description |
|---|---|
| `simple-examples.ipynb` | Player, annotation, and review workflows with progressively complex configs |
| `visualizations.ipynb` | Built-in visualization types, standalone usage, custom functions (matrix and PNG return) |
| `visualizations-3rd_party.ipynb` | Integrating OpenSoundscape, Librosa, and SciPy as custom visualizations |
| `data-parameter-examples.ipynb` | Data sources: file paths, DataFrames, SQL (DuckDB), API, dict form, per-row audio |
| `geo-analysis-example.ipynb` | Geographic analysis with ipyleaflet maps and county-level filtering |

---

## Directory Structure

```
demo/
├── simple-examples.ipynb
├── visualizations.ipynb
├── visualizations-3rd_party.ipynb
├── data-parameter-examples.ipynb
├── geo-analysis-example.ipynb
├── config/
│   ├── review-simple.yaml
│   ├── simple-examples-3b.yaml
│   ├── simple-examples-3c.yaml
│   ├── simple-examples-3c2.yaml
│   ├── annotate-multibox.yaml
│   └── forms/
│       ├── simple-examples-3a.yaml
│       └── simple-examples-3c2.yaml
├── data/
│   ├── annotate-data.csv           # 1500 synthetic detections
│   ├── review-data.csv             # 1500 synthetic review clips
│   ├── categories.csv              # 51 species reference
│   └── categories-small.csv        # 19 species subset
├── audio/                           # Downloaded FLAC files (not tracked)
└── outputs/                         # Generated at runtime (not tracked)
```
