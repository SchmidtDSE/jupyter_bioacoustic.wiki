# API Reference

## JupyterAudio

The main class for creating bioacoustic review and annotation widgets.

```python
from jupyter_bioacoustic import JupyterAudio
```

### Constructor

```python
JupyterAudio(
    data=...,                   # DataFrame, file path, URL, API, SQL, or dict (required)
    data_secrets=None,          # auth for data loading ({key, value} pairs)
    data_columns=[],            # columns for clip table
    audio=...,                  # path, URL, column name, or dict (required*)
    audio_prefix='',            # prefix joined with /
    audio_suffix='',            # suffix joined with /
    audio_fallback='',          # fallback when column value is empty
    audio_secrets=None,         # auth for audio loading
    audio_sql=None,             # SQL query to resolve audio path
    audio_api=None,             # API URL to resolve audio path
    audio_property=None,        # field to extract from SQL/API response
    audio_response_index=1,     # 1-based row index for SQL/API response
    secrets=None,               # global auth fallback (data + audio)
    category_path='',           # path to categories file
    output='',                  # output file path
    prediction_column='',       # column for model predictions
    display_columns=[],         # extra columns for info card
    form_config=None,           # form layout (dict, file path, or None)
    duplicate_entries=False,    # allow multiple submissions per row
    default_buffer=3,           # buffer seconds around each clip
    capture=True,               # capture button (True/False/string)
    capture_dir='',             # directory for capture files
    inline=False,               # embed below cell vs split-right panel
    width='100%',               # inline widget width
    height=900,                 # inline widget height
    config=None,                # path to YAML/JSON config file
    **kwargs,                   # fixed columns in every output row
)
```

> \* `audio` is not required if `audio_sql` or `audio_api` is provided instead.

See [Configuration](Configuration) for full parameter documentation.

### Methods

#### `open()`

Serializes data into kernel variables and opens the widget.

```python
ja = JupyterAudio(data='detections.csv', audio='test.flac')
ja.open()
```

- In default mode, opens as a split-right panel
- With `inline=True`, embeds below the notebook cell
- Can be called multiple times (each call creates a new widget instance)

#### `output()`

Returns the output file as a pandas DataFrame. The result is cached and automatically invalidated after each submit.

```python
df_out = ja.output()    # reads output file, returns DataFrame
df_out = ja.output()    # returns cached result (no re-read)
# ... user submits a review in the widget ...
df_out = ja.output()    # cache invalidated, re-reads file
```

Returns `None` if no output path is set or the file doesn't exist yet.

### Properties

#### `source`

The input DataFrame passed as `data=`. Read-only.

```python
ja.source           # pandas DataFrame
ja.source.shape     # (1500, 11)
```

![You can access the source data and output data directly from the JupyterAudio instance](assets/analysis-county.png)


## Widget Sections

The TypeScript widget (`BioacousticWidget`) is composed of these sections, top to bottom:

| Section | Description |
|---|---|
| **Header** | Widget title ("Bioacoustic Reviewer" or "Bioacoustic Annotator") and status message |
| **Filter bar** | Text input for expression filtering (e.g. `common_name = 'Barred owl' and confidence >= 0.5`) |
| **Clip table** | Sortable, paginated table of input rows. Click to select. |
| **Pagination** | Page navigation, page size selector (5/10/20/custom) |
| **Info card** | Time range, prediction value, display columns, Prev/Next buttons |
| **Player controls** | Spectrogram type (plain/mel), buffer, start/end inputs, Update button, Capture button |
| **Spectrogram** | Canvas with spectrogram image, buffer overlay, playhead, and annotation overlays |
| **Playback bar** | Play/pause, time display, annotation position display |
| **Form** | Dynamic form built from `form_config` (or read-only review view when `duplicate_entries=False`) |

### Filter Expressions

The filter bar supports these operators:

| Operator | Example |
|---|---|
| `=` | `common_name = 'Barred owl'` |
| `!=` | `common_name != 'noise'` |
| `>`, `>=`, `<`, `<=` | `confidence >= 0.5` |
| `contains` | `common_name contains owl` |
| `and` | `common_name = 'Barred owl' and confidence >= 0.5` |

String values must be quoted with single or double quotes. Numeric values are unquoted.

### Duplicate Entry Prevention

When `duplicate_entries=False` (default):

- On load, the output file is read and matched to input rows
- A **view mode dropdown** appears in the filter bar: `pending` | `reviewed` | `all`
- Defaults to `pending` — the widget starts at the first unreviewed row
- A **↻ refresh button** re-filters the list (useful after submitting reviews in `all` mode)
- Reviewed rows appear with a dark green background and muted text (visible in `all` mode)
- Selecting a reviewed row shows a read-only key-value summary instead of the form
- A "Delete this review" button removes the row from the output file and restores the form

![TODO INSERT SCREENSHOT: View mode dropdown with pending/reviewed/all and refresh button](assets/api-view-mode.png)

![TODO INSERT SCREENSHOT: Reviewed row with faded green styling](assets/api-reviewed-row.png)

![TODO INSERT SCREENSHOT: Read-only review result with Delete button](assets/api-reviewed-detail.png)

Matching uses `pass_value` mappings (e.g. `id` → `detection_id`) when available, falling back to `start_time` + `end_time` matching.
