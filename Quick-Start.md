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


The widget can be opened in a stand alone panel, or directly in the notebook itself. You can browse the clip table, select rows, and play audio with a spectrogram.

![App Has Inline and Panel Views](assets/app-inline-panel.png)

### Visualizer only (no form)

```python
from jupyter_bioacoustic import BioacousticAnnotator

BioacousticAnnotator(
    data='detections-test.csv',
    audio='test.flac',
).open()
```

or using `inline` (within the notebook) mode

```python
BioacousticAnnotator(
    data='detections-test.csv',
    audio='test.flac',
).open(inline=True)
```

### With a review form

In this example a configuration-file-path for "review-form", is passed. The user is now able to review each clip. The data is saved to the `output` file, and may also be directly inspected using `ja.output()`

![Review Form](assets/app-no.png)


```python
ja = BioacousticAnnotator(
    data='detections-test.csv',
    audio='test.flac',
    ident_column='common_name',
    form_config='config/form-review.yaml',
    output='outputs/observations.jsonl',
)
ja.open()
```

```yaml
# config/form-review.yaml
title:
  value: 'REVIEW CLIP'
  progress_tracker: true
select:
  label: Is Valid
  column: is_valid
  required: true
  items:
    - label: 'yes'
      value: 'yes'
    - label: 'no'
      value: 'no'
      form: correction_form
textbox:
  label: notes
  column: notes
annotation:
  start_time:
    label: Start
    column: start_time
    source_value: start_time
  end_time:
    label: End
    column: end_time
    source_value: end_time
  tools: start_end_time_select
correction_form:
  - select:
      label: verified name
      column: verified_common_name
      required: true
      items:
        path: data/categories.csv
        value: common_name
  - select:
      label: verif. confidence
      column: verification_confidence
      items:
        - low
        - medium
        - high
submission_buttons:
  line: true
  next:
    label: Skip
  submit:
    label: Verify
```



### Accessing Data

```python
ja.source       # the input DataFrame
ja.output()     # the output file as a DataFrame (cached, reloads after each submit)
ja.output(force=True)  # force re-read from disk
```

![You can access the source data and output data directly from the BioacousticAnnotator instance](assets/analysis-county.png)



## Next Steps

- [Configuration](Configuration) — Full parameter reference and config file format
- [Configurable Forms](Configurable-Forms) — Build custom review and annotation forms
- [Annotation Tools](Annotation-Tools) — Interactive spectrogram marking tools
