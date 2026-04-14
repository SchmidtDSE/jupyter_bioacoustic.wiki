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

Download sample data from S3:

```bash
curl -O https://dse-soundhub.s3.us-west-2.amazonaws.com/public/jupyter_bioacoustic/test_files/test.flac
curl -O https://dse-soundhub.s3.us-west-2.amazonaws.com/public/jupyter_bioacoustic/test_files/categories.csv
curl -O https://dse-soundhub.s3.us-west-2.amazonaws.com/public/jupyter_bioacoustic/test_files/detections-test.csv
```

Or regenerate synthetic data locally:

```bash
pixi run generate-data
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

![TODO INSERT SCREENSHOT: Widget opened in split-right panel mode with a spectrogram loaded](assets/quick-start-panel.png)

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

![TODO INSERT SCREENSHOT: Widget embedded inline below a notebook cell](assets/quick-start-inline.png)

### Accessing results

```python
ja.source       # the input DataFrame
ja.output()     # the output file as a DataFrame (cached, reloads after each submit)
```

## Next Steps

- [Configuration](Configuration) — Full parameter reference and config file format
- [Configurable Forms](Configurable-Forms) — Build custom review and annotation forms
- [Annotation Tools](Annotation-Tools) — Interactive spectrogram marking tools
