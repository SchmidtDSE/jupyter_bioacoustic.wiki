# Quick Start

## Requirements

- Python >= 3.11
- JupyterLab >= 4.0
- [pixi](https://pixi.sh)

## Installation

```bash
git clone <repo-url>
cd jupyter_bioacoustic
pixi run setup   # installs deps, builds TypeScript, registers the extension
pixi run lab     # launches JupyterLab
```

## Test Files

**Download sample data from S3:**

```bash
curl -O https://dse-soundhub.s3.us-west-2.amazonaws.com/public/jupyter_bioacoustic/test_files/categories.csv
curl -O https://dse-soundhub.s3.us-west-2.amazonaws.com/public/jupyter_bioacoustic/test_files/detections-test.csv
```

Or regenerate synthetic data locally:

```bash
pixi run generate-data
```

**Download audio files (one-time)**

Audio files are not included in this repository. The user can use their own files, however, we have made a few sample files available for download.

> **These are large files. It will likely take multiple minutes per file to download.** For demo purposes, you can replace them with any FLAC audio file — the spectrograms will look different but the plugin works the same way.

#### With AWS CLI (faster)

```bash
mkdir -p audio
aws s3 cp s3://dse-soundhub/public/audio/dev/20230522_200000.flac audio/test-default.flac --no-sign-request &
aws s3 cp s3://dse-soundhub/public/audio/dev/20230524_200000.flac audio/test1.flac --no-sign-request &
aws s3 cp s3://dse-soundhub/public/audio/dev/20230525_200000.flac audio/test2.flac --no-sign-request &
aws s3 cp s3://dse-soundhub/public/audio/dev/20230526_000000.flac audio/test3.flac --no-sign-request &
wait
```

#### With curl

```bash
mkdir -p audio
curl -o audio/test-default.flac https://dse-soundhub.s3.us-west-2.amazonaws.com/public/audio/dev/20230522_200000.flac
curl -o audio/test1.flac https://dse-soundhub.s3.us-west-2.amazonaws.com/public/audio/dev/20230524_200000.flac
curl -o audio/test2.flac https://dse-soundhub.s3.us-west-2.amazonaws.com/public/audio/dev/20230525_200000.flac
curl -o audio/test3.flac https://dse-soundhub.s3.us-west-2.amazonaws.com/public/audio/dev/20230526_000000.flac
```



## Minimal Example

### Visualizer only (no form)

```python
from jupyter_bioacoustic import JupyterAudio

JupyterAudio(
    data='detections-test.csv',
    audio_path='test.flac',
    prediction_column='common_name',
).open()
```

The widget opens as a split-right panel. You can browse the clip table, select rows, and play audio with a spectrogram.

![App Has Inline and Panel Views](assets/app-inline-panel.png)

### With a review form

```python
JupyterAudio(
    data='detections-test.csv',
    audio_path='test.flac',
    prediction_column='common_name',
    form_config='form-review.yaml',
    output='observations.jsonl',
).open()
```

### Inline mode

Embed the widget directly below the notebook cell:

```python
ja = JupyterAudio(
    data='detections-test.csv',
    audio_path='test.flac',
    form_config='form-review.yaml',
    output='reviews.csv',
    inline=True,
    height=900,
)
ja.open()
```

### Accessing results

```python
ja.source       # the input DataFrame
ja.output()     # the output file as a DataFrame (cached, reloads after each submit)
```

![You can access the source data and output data directly from the JupyterAudio instance](assets/analysis-county.png)



## Next Steps

- [Configuration](Configuration) — Full parameter reference and config file format
- [Configurable Forms](Configurable-Forms) — Build custom review and annotation forms
- [Annotation Tools](Annotation-Tools) — Interactive spectrogram marking tools
