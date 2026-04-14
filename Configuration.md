# Configuration

## Parameters

All parameters can be passed directly to `JupyterAudio()` or set in a YAML/JSON config file.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `data` | DataFrame or str | *required* | Input data. Pass a DataFrame or a file path (`.csv`, `.parquet`, `.jsonl`, `.ndjson`). Must contain `id`, `start_time`, `end_time` columns. |
| `audio_path` | str | `''` | Default audio file path. Local path or `s3://bucket/key`. Used when `audio_column` is not set or the row value is empty. |
| `audio_column` | str | `''` | Column in `data` containing per-row audio file paths. Rows with empty values fall back to `audio_path`. At least one of `audio_path` or `audio_column` is required. |
| `category_path` | str | `''` | Path to a categories file (e.g. `categories.csv`) used to populate select dropdowns. |
| `output` | str | `''` | Path where rows are appended on each submit. Format inferred from extension (`.csv`, `.parquet`, `.jsonl`). Parent directories are created automatically. |
| `prediction_column` | str | `''` | Column holding the model's predicted class. When set, the widget title becomes "Bioacoustic Reviewer", the prediction is shown prominently in the info card, and it's used in capture filenames. |
| `display_columns` | list[str] | `[]` | Extra columns to show in the player info card. |
| `data_columns` | list[str] | `[]` | Ordered list of columns to display in the clip table. When empty, columns are auto-derived from `prediction_column`, `display_columns`, or all data columns. |
| `form_config` | dict or str | `None` | Form layout config. Pass a Python dict, a path to a YAML/JSON file, or include as `form_config:` key in the main config. When omitted, no form is shown. See [Configurable Forms](Configurable-Forms). |
| `duplicate_entries` | bool | `False` | When `False`, each input row can only be submitted once. Reviewed rows are visually faded in the table, show read-only results instead of the form, and offer a "Delete this review" button. When `True`, the same row can be submitted multiple times. |
| `default_buffer` | int or float | `3` | Default buffer time in seconds added before and after each clip when loading audio. Users can adjust this in the player controls. |
| `capture` | bool or str | `True` | Show a Capture button to save spectrogram PNGs. `False` hides it. A string sets the button label (e.g. `'Save Spectrogram'`). |
| `capture_dir` | str | `''` | Directory prefix for capture filenames. Created automatically if it doesn't exist. |
| `inline` | bool | `False` | Embed the widget below the cell instead of opening a split-right panel. |
| `width` | int or str | `'100%'` | Widget width when inline. Integer = pixels, string = CSS value. |
| `height` | int or str | `900` | Widget height when inline. Integer = pixels, string = CSS value. |
| `config` | str | `None` | Path to a JSON or YAML config file. Any parameter above can be set in the file. Explicit arguments always take precedence. |
| `**kwargs` | | | Any extra keyword arguments are written as fixed columns in every output row. |

## Config File

Any parameter can be set in a YAML or JSON file:

```yaml
# config.yaml
data: detections.csv
audio_path: recordings/site-a.flac
category_path: categories.csv
prediction_column: common_name
display_columns: [confidence, rank]
output: observations.jsonl

form_config:
  is_valid_form:
    - is_valid_select: true
    - textbox:
        label: notes
  submission_buttons:
    next:
      label: Skip
    submit:
      label: Verify
```

Load it with:

```python
JupyterAudio(config='config.yaml').open()
```

Override any value at call time:

```python
JupyterAudio(audio_path='recordings/site-b.flac', config='config.yaml').open()
```

Supported formats: `.json`, `.yaml`, `.yml`. No extension is treated as YAML.

![TODO INSERT SCREENSHOT: Example YAML config file alongside the running widget](assets/config-file.png)

## Per-Row Audio Files

Use `audio_column` when each row in your dataset points to a different audio file:

```python
JupyterAudio(
    data='detections.csv',
    audio_column='file',            # column containing audio paths
    audio_path='fallback.flac',     # optional fallback for empty values
).open()
```

Resolution order:
1. If `audio_column` is set and the row has a non-empty value, use that path
2. Otherwise fall back to `audio_path`
3. If neither is available, an error is shown

![TODO INSERT SCREENSHOT: Widget showing different audio file names in the data table](assets/per-row-audio.png)

## Spectrogram Capture

The Capture button saves a PNG of the current spectrogram view (including buffer overlays and annotation markers, but not the playhead).

```python
JupyterAudio(
    ...,
    capture='Save Spectrogram',     # custom button label
    capture_dir='spectrograms',     # save to spectrograms/ directory
).open()
```

The filename is auto-generated from `prediction_column` and `display_columns` values. For example, a row with `common_name='Olive-sided flycatcher'` and `confidence=0.347` produces `olive-sided-flycatcher.confidence_0p347.png`. A save dialog lets you edit the filename before saving.

![TODO INSERT SCREENSHOT: Capture button in the player controls bar](assets/capture-button.png)

## Duplicate Entry Prevention

By default (`duplicate_entries=False`), each input row can only be submitted once:

- Reviewed rows appear with a muted green background in the clip table
- Selecting a reviewed row shows a read-only summary of the submitted data instead of the form
- A "Delete this review" button lets you remove the review and re-do it
- A **view mode dropdown** appears in the filter bar with three options: `pending`, `reviewed`, `all`
  - Defaults to `pending` — only unreviewed rows are shown
  - `reviewed` — shows only completed rows
  - `all` — shows everything (reviewed rows are faded)
- A **refresh button** (↻) next to the dropdown re-filters the list after new submissions
- On load, the widget starts at the first pending row

```python
JupyterAudio(
    ...,
    duplicate_entries=False,    # default — each row reviewed once
).open()

# To allow multiple submissions per row:
JupyterAudio(
    ...,
    duplicate_entries=True,
).open()
```

![TODO INSERT SCREENSHOT: Reviewed row showing faded green styling in the table](assets/duplicate-reviewed.png)

![TODO INSERT SCREENSHOT: View mode dropdown showing pending/reviewed/all with refresh button](assets/duplicate-view-mode.png)

![TODO INSERT SCREENSHOT: Read-only review result view with Delete button](assets/duplicate-readonly.png)

## Fixed Values via kwargs

Any unrecognised keyword argument is written as a fixed column in every output row:

```python
JupyterAudio(
    data=df,
    audio_path='test.flac',
    form_config='form.yaml',
    output='reviews.csv',
    reviewer_name='brookie guzder-williams',
    review_date=20260413,
).open()
```

Every submitted row will include `reviewer_name` and `review_date`. This is equivalent to adding `fixed_value` entries at the end of the form config.

## S3 Audio

S3 URIs (`s3://bucket/key`) are supported via `boto3`. Ensure your AWS credentials are configured before passing an S3 path:

```python
JupyterAudio(
    data='detections.csv',
    audio_path='s3://my-bucket/recordings/site-a.flac',
).open()
```
