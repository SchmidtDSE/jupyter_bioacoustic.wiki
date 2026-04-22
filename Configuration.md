# Configuration

## Parameters

All parameters can be passed directly to `JupyterAudio()` or set in a YAML/JSON config file.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `data` | DataFrame / str / dict | *required** | Input data. String: file path, URL, `api::url`, or SQL (`SELECT ...`). Dict: `{path\|url\|uri\|api\|sql, secrets, columns}`. See [Data Sources](#data-sources). |
| `data_path` | str | `None` | Explicit file path for data. Can be used instead of or to override `data`. |
| `data_url` | str | `None` | Explicit URL for data. Can be used instead of or to override `data`. |
| `data_sql` | str | `None` | Explicit SQL query for data. Can be used instead of or to override `data`. |
| `data_api` | str | `None` | Explicit API endpoint for data. Can be used instead of or to override `data`. |
| `data_secrets` | dict or list | `None` | Auth for data loading. `{key, value}` pairs. Value: `env:VAR`, `dialog`, or literal. See [Data Secrets](#data-secrets). |
| `data_columns` | list[str] | `[]` | Columns for the clip table. When empty, auto-derived from `prediction_column`, `display_columns`, or all data columns. |
| `audio` | str or dict | *required* | Audio source. String: local path, URL/URI, or column name (auto-detected). Dict: `{path\|url\|uri\|column\|sql\|api, prefix, suffix, fallback, secrets, property, response_index}`. See [Audio Configuration](#audio-configuration). |
| `audio_prefix` | str | `''` | Prefix added to audio paths (joined with `/`). For URLs, inserted after the protocol. |
| `audio_suffix` | str | `''` | Suffix appended to audio paths (joined with `/`). |
| `audio_fallback` | str | `''` | Fallback path/URL used when `audio` is a column name and the row value is empty. |
| `audio_secrets` | dict or list | `None` | Auth for audio loading (same format as `data_secrets`). |
| `audio_sql` | str | `None` | SQL query to resolve audio path. Requires `audio_property`. |
| `audio_api` | str | `None` | API URL to resolve audio path. Requires `audio_property`. |
| `audio_property` | str | `None` | Field/column to extract from SQL/API response as the audio path. |
| `audio_response_index` | int | `1` | 1-based row index for SQL/API response (1 = first row). |
| `secrets` | dict or list | `None` | Global auth — fallback for both `data_secrets` and `audio_secrets`. |
| `category_path` | str | `''` | Path to a categories file (e.g. `categories.csv`) used to populate select dropdowns. |
| `output` | str | `''` | Path where rows are appended on each submit. Format inferred from extension (`.csv`, `.parquet`, `.jsonl`). Parent directories are created automatically. When a `form_config` is set and no output is provided, defaults to `review_output-YYMMDD_HHMM.csv` (if `prediction_column` is set) or `annotation_output-YYMMDD_HHMM.csv`. |
| `prediction_column` | str | `''` | Column holding the model's predicted class. When set, the widget title becomes "Bioacoustic Reviewer", the prediction is shown prominently in the info card, and it's used in capture filenames. |
| `display_columns` | list[str] | `[]` | Extra columns to show in the player info card. |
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
audio: recordings/site-a.flac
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
JupyterAudio(audio='recordings/site-b.flac', config='config.yaml').open()
```

Supported formats: `.json`, `.yaml`, `.yml`. No extension is treated as YAML.

## Data Sources

The `data` parameter accepts multiple source types. The type is auto-detected from the string:

| Pattern | Type | Example |
|---|---|---|
| Contains `SELECT ` (case-insensitive) | SQL query | `data="SELECT * FROM 'data.parquet' LIMIT 100"` |
| Starts with `api::` | API endpoint | `data="api::https://api.example.com/detections"` |
| Starts with `http://`, `https://`, `s3://`, `gs://` | URL | `data="https://example.com/detections.csv"` |
| Otherwise | Local file path | `data="detections.csv"` |

### URL auto-detection

When `data` is a URL, the response type is detected automatically:
- `Content-Type: application/json` → parsed as JSON array → DataFrame
- JSONL/NDJSON content → parsed line by line
- Otherwise → downloaded as a file and read based on extension

### SQL queries (duckdb)

SQL queries are executed via [duckdb](https://duckdb.org/) (must be installed: `pip install duckdb`):

```python
JupyterAudio(
    data="SELECT * FROM 'detections.parquet' WHERE confidence > 0.5",
    audio='test.flac',
).open()
```

### API endpoints

Force API mode with the `api::` prefix:

```python
JupyterAudio(
    data="api::https://api.example.com/v1/detections?project=1",
    data_secrets={'key': 'Authorization', 'value': 'env:API_TOKEN'},
).open()
```

## Data Secrets

`data_secrets` provides authentication for data loading. Pass a dict or list of dicts:

```python
# Single secret
data_secrets={'key': 'Authorization', 'value': 'Bearer my-token'}

# Multiple secrets
data_secrets=[
    {'key': 'session_id', 'value': 'env:SESSION_ID'},
    {'key': 'api_key', 'value': 'dialog'},
]
```

### Value resolution

| Value | Behavior |
|---|---|
| `env:VAR_NAME` | Reads `os.environ['VAR_NAME']`. Raises error if not set. |
| `dialog` | Prompts the user for input via `getpass` (masked, like a password field). |
| Anything else | Used as-is (literal value). |

### How secrets are applied

| Data type | Mechanism |
|---|---|
| URL / API | Passed as HTTP cookies: `requests.get(url, cookies={key: value})` |
| SQL (duckdb) | Common S3 keys (`s3_access_key_id`, etc.) are set via `SET` commands. Others are set as environment variables. |

## Audio Configuration

The `audio` parameter is flexible — it accepts a local path, URL/URI, column name, or a dict for explicit control.

### Auto-detection (string)

When `audio` is a string, the type is auto-detected:

| Pattern | Detected as | Example |
|---|---|---|
| Starts with `http://`, `https://`, `s3://`, `gs://` | URL/URI | `audio='s3://bucket/recordings/site-a.flac'` |
| Contains no `/` and no `.` | Column name | `audio='audio_path'` |
| Otherwise | Local path | `audio='recordings/site-a.flac'` |

### Per-row audio (column mode)

When `audio` is detected as a column name, each row's value in that column is used as the audio path:

```python
JupyterAudio(
    data='detections.csv',
    audio='file',                      # column name
    audio_fallback='default.flac',     # used when row value is empty
).open()
```

### Prefix and suffix

`audio_prefix` and `audio_suffix` are joined to the path with `/`:

```python
# Local paths: prefix/value/suffix
JupyterAudio(audio='site-a.flac', audio_prefix='recordings/2024').open()
# → recordings/2024/site-a.flac

# URLs: prefix inserted after protocol
JupyterAudio(audio='s3://bucket/key.flac', audio_prefix='project-1').open()
# → s3://project-1/bucket/key.flac

# Column mode: prefix/suffix applied to the column VALUE
JupyterAudio(audio='filename', audio_prefix='audio').open()
# row['filename'] = 'test.flac' → audio/test.flac
```

### Explicit dict form

For full control (no auto-detection), pass a dict with exactly one of `path`, `url`, `uri`, `column`, `sql`, or `api`:

```python
JupyterAudio(
    data='detections.csv',
    audio={
        'column': 'audio_path',
        'prefix': 'audio',
        'fallback': 'audio/default.flac',
    },
).open()
```

### Audio from SQL or API

When the audio path itself needs to be resolved from a database or API, use the `sql` or `api` key in the audio dict (or the top-level `audio_sql` / `audio_api` parameters). The query/request is executed at init time and the `property` field is extracted from the result.

**Dict form:**

```python
JupyterAudio(
    data='detections.csv',
    audio={
        'sql': "SELECT file_path FROM recordings WHERE site = 'A' LIMIT 1",
        'property': 'file_path',
        'response_index': 1,   # 1-based (default: 1 = first row)
    },
).open()
```

**Top-level params (equivalent):**

```python
JupyterAudio(
    data='detections.csv',
    audio_api='https://api.example.com/v1/recordings?site=A',
    audio_property='file_url',
    audio_response_index=1,
).open()
```

The resolved audio path is then auto-detected as a URL, column name, or local path and handled accordingly. Top-level params (`audio_sql`, `audio_api`, `audio_property`, `audio_response_index`) override values in the audio dict.

### Audio Secrets

Audio loading can require authentication, just like data loading. Use `audio_secrets` (same format as `data_secrets`) or the global `secrets` parameter as a fallback:

```python
JupyterAudio(
    data='detections.csv',
    audio='s3://private-bucket/recordings/site-a.flac',
    audio_secrets={'key': 's3_access_key_id', 'value': 'env:AWS_KEY'},
).open()
```

Or in the audio dict:

```python
JupyterAudio(
    data='detections.csv',
    audio={
        'api': 'https://api.example.com/v1/audio',
        'property': 'url',
        'secrets': [
            {'key': 'Authorization', 'value': 'env:API_TOKEN'},
        ],
    },
).open()
```

**Precedence:** explicit `audio_secrets` param > global `secrets` param > `audio.secrets` dict key.

### S3 / GCS audio

S3 URIs (`s3://bucket/key`) and GCS URIs (`gs://bucket/key`) are supported. S3 uses `boto3` — ensure your AWS credentials are configured:

```python
JupyterAudio(audio='s3://my-bucket/recordings/site-a.flac').open()
```

S3 audio uses **partial byte-range downloads** — only the FLAC header (4KB) and the estimated byte range for the requested segment are downloaded, not the entire file. Multi-hour recordings load in seconds.

### HTTPS audio

HTTPS URLs are also supported:

```python
JupyterAudio(audio='https://example.com/recordings/site-a.flac').open()
```

> **Note:** When loading audio from an HTTPS URL, the **entire file is downloaded on first access** (there is no byte-range seeking for HTTP). The file is cached locally so subsequent segments from the same recording load instantly. Expect a wait the first time you load a large file.


## Spectrogram Capture

The Capture button saves a PNG of the current spectrogram view (including buffer overlays and annotation markers, but not the playhead).

<img src="assets/btn-save-spectrogram.png" height="40px">


```python
JupyterAudio(
    ...,
    capture='Save Spectrogram',     # custom button label
    capture_dir='spectrograms',     # save to spectrograms/ directory
).open()
```

The filename is auto-generated from `prediction_column` and `display_columns` values. For example, a row with `common_name='Olive-sided flycatcher'` and `confidence=0.347` produces `olive-sided-flycatcher.confidence_0p347.png`. A save dialog lets you edit the filename before saving.

## Duplicate Entry Prevention

By default (`duplicate_entries=False`), each input row can only be submitted once:

![Pending Audio Samples Needing Review](assets/list-pending.png)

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

![Reviewed row showing faded green styling in the table](assets/list-all.png)

![Panel For Reviewed Entry](assets/panel-reviewed.png)


## Filter Builder

The filter bar provides a GUI for building filters without typing expressions. Select a column, operator, and value, then click **+ Add**. Multiple filters are combined with AND logic.

<img src="assets/filter-form.png" height="125px">

Column types are auto-detected from the data:

| Column type | Available operators |
|---|---|
| **Numeric** (float/int) | `=`, `!=`, `>=`, `<=`, `>`, `<`, `is null`, `is not null`, `is empty`, `is not empty` |
| **String** | `equals`, `not equals`, `starts with`, `ends with`, `contains`, `is null`, `is not null`, `is empty`, `is not empty` |

Active filters appear as **dismissable chips** below the filter bar. Click the **x** on any chip to remove it, or use **Clear all** to reset.


## Fixed Values via kwargs

Any unrecognised keyword argument is written as a fixed column in every output row:

```python
JupyterAudio(
    data=df,
    audio='test.flac',
    form_config='form.yaml',
    output='reviews.csv',
    reviewer_name='brookie guzder-williams',
    review_date=20260413,
).open()
```

Every submitted row will include `reviewer_name` and `review_date`. This is equivalent to adding `fixed_value` entries at the end of the form config.

