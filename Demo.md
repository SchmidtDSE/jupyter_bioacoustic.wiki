# Demo

Example notebooks are included in the `demo/` directory of the extension repository. They demonstrate player, annotation, review, custom visualization, and data source workflows.

---

## Setup

### 1. Install with demo dependencies

The demo uses packages that the core extension doesn't need: ipyleaflet, shapely, seaborn, duckdb and librosa.

**With pixi** (the `demo` environment has all of them):
```bash
cd demo
pixi run -e demo jba lab
```
This launches JupyterLab inside the `demo` pixi environment with the data-rate limit pre-configured.

**With pip** (the `[demo]` extra has ipyleaflet, shapely and seaborn; add duckdb and librosa yourself):
```bash
pip install -e ".[demo]" duckdb librosa
cd demo
jupyter lab --ServerApp.iopub_data_rate_limit=1e10
```

> `jba lab` sets this automatically. The flag is needed because spectrograms are sent as base64 images over the kernel's IOPub channel, which can exceed Jupyter's default 1 MB/s rate limit. Alternatively, set `c.ServerApp.iopub_data_rate_limit = 1e10` in `jupyter_lab_config.py`.

### 2. Audio

No download is needed. The demo data (`data/detections.N-dse.csv`) has an `audio_url` column pointing at public recordings in the `dse-soundhub` S3 bucket, and the annotator reads just each clip's bytes over HTTPS.

### 3. Open a demo notebook

Open any notebook from the JupyterLab file browser.

---

## Notebooks

| Notebook | Description |
|---|---|
| `simple-examples.ipynb` | Player, annotation, and review workflows with progressively complex configs |
| `visualizations.ipynb` | Built-in visualization types, standalone usage, custom functions (matrix and PNG return) |
| `visualizations-3rd_party.ipynb` | Integrating OpenSoundscape, Librosa, and SciPy as custom visualizations |
| `data-collection-example.ipynb` | Collecting new annotations with a data-collection form |
| `sync-example.ipynb` | Syncing the output file to S3 (sync button and `ba.sync()`) |
| `multilabel-example.ipynb` | Several labels per clip with `multiselect`: tags saved as names, ids or one-hot columns, tags per multibox box, and tags with every annotation tool |

A geographic-analysis example (ipyleaflet maps, county filtering, model-accuracy plots) lives in the separate [jupyter_bioacoustic_demo](https://github.com/SchmidtDSE/jupyter_bioacoustic_demo) repository.

---

## Directory Structure

```
demo/
├── simple-examples.ipynb
├── visualizations.ipynb
├── visualizations-3rd_party.ipynb
├── data-collection-example.ipynb
├── sync-example.ipynb
├── multilabel-example.ipynb
├── soundhub_detections.py          # helper used by the notebooks
├── annotator_config/               # jba-style config tree (see CLI / Projects)
│   ├── projects/                   # simple-examples-3.yaml, sync_example.yaml
│   ├── config/                     # simple-examples-3, data-collection-example, sync_example
│   └── forms/                      # simple-examples-3, data-collection-example, sync_example
├── data/
│   ├── detections.N-dse.csv        # detections with public audio URLs
│   └── species_counts.N-dse.csv    # species list for select items
└── outputs/                        # generated at runtime (not tracked)
```
