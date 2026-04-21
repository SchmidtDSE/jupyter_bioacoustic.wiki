# Demo

Example notebooks are included in the `demo/` directory of the extension repository. They demonstrate review and annotation workflows with synthetic bioacoustic data.

## Setup

### 1. Install with demo dependencies

The demo requires additional packages (ipyleaflet, shapely, seaborn, requests) that are not needed for the core extension.

**With pixi:**
```bash
pixi run -e demo lab
```
This launches JupyterLab with the demo dependencies. The working directory is set to `demo/`.

**With pip:**
```bash
pip install -e ".[demo]"
cd demo
jupyter lab --ServerApp.iopub_data_rate_limit=1e10
```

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

Open `simple-example.ipynb` from the JupyterLab file browser. The notebook demonstrates both review and annotation workflows.

## Demo contents

```
demo/
├── simple-example.ipynb              # Review + annotation demo notebook
├── config/
│   ├── dev-config-geo-review-simple.yaml
│   └── dev-config-geo-annotate-simple.yaml
├── data/
│   ├── dev-review.csv                # 1500 synthetic detections
│   ├── dev-annotate.csv              # 1500 synthetic clips
│   ├── categories.csv                # 51 species reference
│   └── categories-small.csv          # 19 species subset
├── audio/                            # Downloaded FLAC files (not tracked)
├── outputs/                          # Generated at runtime (not tracked)
└── spectrograms/                     # Captured PNGs (not tracked)
```

## Regenerating synthetic data

The input datasets are synthetic. To regenerate:

```bash
pixi run python demo/scripts/generate_dev_data.py
```
