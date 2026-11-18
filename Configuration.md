# Configuration

`BioacousticAnnotator(...)` accepts a number of parameters giving the user control over how the annotator works. The parameters fall into four groups:

* [Data Parameters](#data-parameters) — input data source, schema, columns, and authentication
* [Audio Parameters](#audio-parameters) — audio file source, per-row resolution, prefix/suffix, and authentication
* [Output Parameters](#output-parameters) — output file path, remote sync, and authentication
* [Application Parameters](#application-parameters) — display, forms, visualizations, capture, and keyboard shortcuts

---

**Dict and Top-Level Parameters**

The `data`, `audio`, and `output` parameters each accept either a simple string or a dict with explicit keys (e.g. `path`, `url`, `secrets`). Every dict key is also available as a top-level parameter prefixed with `data_`, `audio_`, or `output_` (e.g. `audio_url`, `output_secrets`). 

```python
# Dict form
BioacousticAnnotator(
    audio={'url': 's3://bucket/recording.flac', 'secrets': {'key': 's3_access_key_id', 'value': 'env:AWS_KEY'}},
)

# Equivalent top-level form
BioacousticAnnotator(
    audio_url='s3://bucket/recording.flac',
    audio_secrets={'key': 's3_access_key_id', 'value': 'env:AWS_KEY'},
)
```

**NOTE**: Top-level parameters override their dict counterparts.

--- 

**Secrets**

Authentication is configured via `data_secrets`, `audio_secrets`, and `output_secrets` (all using the same `{key, value}` format). The global `secrets` parameter acts as a fallback for all three. To opt a specific group out of the global fallback, set its secrets to `false`:

```python
BioacousticAnnotator(
    secrets={'key': 'Authorization', 'value': 'env:TOKEN'},
    audio_secrets=False,    # audio will NOT use the global secrets
    ...
)
```

Precedence: explicit `data_secrets` > global `secrets` > `data.secrets` dict key (same for audio and output).

---

**Config File**

For the simple configurations, or during setup the user can pass the configuration parameters directly

```python
ba = BioacousticAnnotator(
    data=df,
    audio_column='audio_uri',
    info_card_text='[[confidence]] | [[rank]]'
    ...)
ba.open()
```

For more advanced configurations it is suggested that to use a configurtion file. Config files create a cleaner code-base, and make it easy to use the same setup across mulitple users and/or projects. Note the `form_config` parameter can be passed directly in `config` or as seperate configuration file (allowing different projects to use the same forms).

Here is an example:

```python
ba = BioacousticAnnotator(
    data=df,
    data_index_column='id',
    audio_column='audio_uri',
    config='config/example-config.yaml')
ba.open()
```

```yaml
# config/example-config.yaml
info_card_title: '[[common_name]]'
info_card_text: '[[confidence]] | [[rank]]'
output: observations.jsonl
form_config: 'config/forms/example-config.yaml'
```

```yaml
# config/forms/example-config.yaml
form:
  - select:
      label: Is Valid
      column: is_valid
      required: true
      items:
        - value: 'yes'
        - value: 'no'
          form: correction_form
dynamic_forms:
  correction_form:
    - select:
        label: corrected species
        column: corrected_common_name
        required: true
        items:
          path: "data/categories.csv"
          value: "common_name"
          filter_box: true
          not_available: 'Unknown Species'
```

Because this config has a form, `data_index_column` must be set (here in the notebook; it can also go in the config file).

Supported formats: `.json`, `.yaml`, `.yml`. No extension is treated as YAML.

---

## Data Parameters

> Parameters below are available as top-level `data_`-prefixed params or as keys (without the prefix) in a `data` dict. See [Dict and Top-Level Parameters](#dict-and-top-level-parameters).

| Parameter | Type | Default | Description |
|---|---|---|---|
| `data` | DataFrame / str / dict | *required** | Input data. String: file path (`.csv`, `.parquet`, `.json`, `.jsonl`/`.ndjson`), URL, `api::url`, or SQL (`SELECT ...`). Dict: `{value (+source_type)\|path\|url\|uri\|api\|sql, secrets, index_column, start_time, end_time, duration}`. See [Data Sources](#data-sources). |
| `data_source_type` | str | `None` | Forces how `data_value` is interpreted: `path`, `url`, `uri`, `sql`, or `api`. Falsey/omitted ⇒ auto-detect (like a bare `data` string). |
| `data_value` | str | `None` | Data source string, interpreted per `data_source_type` (auto-detected when `data_source_type` is falsey). Can be used instead of or to override `data`. |
| `data_path` | str | `None` | Explicit file path for data (no auto-detection). Can be used instead of or to override `data`. |
| `data_url` | str | `None` | Explicit URL for data (no auto-detection). Can be used instead of or to override `data`. |
| `data_sql` | str | `None` | Explicit SQL query for data (no auto-detection). Can be used instead of or to override `data`. |
| `data_api` | str | `None` | Explicit API endpoint for data (no auto-detection). Can be used instead of or to override `data`. |
| `data_index_column` | str | `None` | Column that uniquely identifies each input row. **Required whenever a form is configured**; without a form (player-only view) it can be omitted. Written as the first column of every output row. Dict key: `data.index_column`. |
| `data_secrets` | dict, list, or `false` | `None` | Auth for data loading. `{key, value}` pairs. Value: `env:VAR`, `dialog`, or literal. Set to `false` to opt out of global `secrets` fallback. See [Data Secrets](#data-secrets). |
| `data_start_time` | str | `'start_time'` | Column name for clip start time (if different from `start_time`). See [Time Columns](#time-columns). |
| `data_end_time` | str | `'end_time'` | Column name for clip end time (if different from `end_time`). See [Time Columns](#time-columns). |
| `data_duration` | str or number | `None` | Duration column name or fixed number of seconds. When set, `end_time` is computed as `start_time + duration`. See [Time Columns](#time-columns). |

> \* `data` is not required if `data_value`, `data_path`, `data_url`, `data_sql`, or `data_api` is provided.

### Data Sources

The `data` parameter accepts multiple source types. When `data` is a bare string (or `data_value` / a `data` dict's `value` with no `source_type`), the type is auto-detected:

| Pattern | Type | Example |
|---|---|---|
| Contains `SELECT ` (case-insensitive) | SQL query | `data="SELECT * FROM 'data.parquet' LIMIT 100"` |
| Starts with `api::` | API endpoint | `data="api::https://api.example.com/detections"` |
| Starts with `http://`, `https://`, `s3://`, `gs://` | URL | `data="https://example.com/detections.csv"` |
| Otherwise | Local file path | `data="detections.csv"` |

#### `source_type` + `value` vs. explicit keys

There are three equivalent ways to give the `data` source. Pass **exactly one** source specifier:

1. **`value` (+ optional `source_type`)** — `value` holds the source string. A falsey/omitted `source_type` auto-detects it with the table above; an explicit `source_type` (`path`, `url`, `uri`, `sql`, `api`) forces the type and skips detection.
2. **An explicit key** — `path`, `url`, `uri`, `api`, or `sql` declares the type directly (no detection).
3. **A bare string** — shorthand for `value` with no `source_type`.

```python
# Auto-detected — equivalent to data='SELECT * FROM ...'
BioacousticAnnotator(data={'value': "SELECT * FROM 'detections.parquet'"}, audio='test.flac').open()

# Forced via source_type — interpreted as a URL regardless of its shape
BioacousticAnnotator(data={'value': 'detections.csv', 'source_type': 'url'}, audio='test.flac').open()

# Explicit key — always treated as a local file path, no detection
BioacousticAnnotator(data={'path': 'detections.csv'}, audio='test.flac').open()
```

`data_value` and `data_source_type` are the top-level equivalents of the `value` and `source_type` dict keys:

```python
BioacousticAnnotator(data_value='https://example.com/detections.csv', audio='test.flac').open()
BioacousticAnnotator(data_value='detections.csv', data_source_type='path', audio='test.flac').open()
```

#### URL auto-detection

When `data` is a URL, the response type is detected automatically:
- `Content-Type: application/json` → parsed as JSON array → DataFrame
- JSONL/NDJSON content → parsed line by line
- Otherwise → downloaded as a file and read based on extension

#### SQL queries (duckdb)

SQL queries are executed via [duckdb](https://duckdb.org/) (must be installed: `pip install duckdb`):

```python
BioacousticAnnotator(
    data="SELECT * FROM 'detections.parquet' WHERE confidence > 0.5",
    audio='test.flac',
).open()
```

#### API endpoints

Force API mode with the `api::` prefix:

```python
BioacousticAnnotator(
    data="api::https://api.example.com/v1/detections?project=1",
    data_secrets={'key': 'Authorization', 'value': 'env:API_TOKEN'},
    audio='audio_url',   # column in the API response
).open()
```

### Data Secrets

`data_secrets` provides authentication for data loading. Pass a dict or list of dicts:

```python
data_secrets={'key': 'Authorization', 'value': 'Bearer my-token'}

data_secrets=[
    {'key': 'session_id', 'value': 'env:SESSION_ID'},
    {'key': 'api_key', 'value': 'dialog'},
]

# Shorthand: when the env var name matches the key, omit `value`
data_secrets={'key': 'API_TOKEN'}   # reads os.environ['API_TOKEN']
```

#### Value resolution

| Form | Behavior |
|---|---|
| `{key: 'NAME'}` (no `value`) | Shorthand for `env:NAME` — reads `os.environ['NAME']`. Raises error if not set. |
| `{key: 'NAME', value: 'env:VAR'}` | Reads `os.environ['VAR']`. Raises error if not set. |
| `{key: 'NAME', value: 'dialog'}` | Prompts the user for input via `getpass` (masked, like a password field). |
| `{key: 'NAME', value: '...'}` | Used as-is (literal value). |

#### How secrets are applied

| Data type | Mechanism |
|---|---|
| URL / API | Passed as HTTP cookies: `requests.get(url, cookies={key: value})` |
| SQL (duckdb) | Common S3 keys (`s3_access_key_id`, etc.) are set via `SET` commands. Others are set as environment variables. |

### Time Columns

By default, the widget expects `start_time` and `end_time` columns in the input data. Use `data_start_time` and `data_end_time` to map different column names, or `data_duration` to compute end times automatically.

```python
BioacousticAnnotator(
    data='detections.csv',
    audio='test.flac',
    data_start_time='begin_sec',
    data_end_time='finish_sec',
).open()

BioacousticAnnotator(
    data='detections.csv',
    audio='test.flac',
    data_start_time='offset',
    data_duration='length',       # column name
).open()

BioacousticAnnotator(
    data='detections.csv',
    audio='test.flac',
    data_duration=5.0,            # 5 seconds per clip
).open()
```

In YAML config:

```yaml
data: detections.csv
data_start_time: begin_sec
data_duration: length
```

Or using the dict form:

```yaml
data:
  path: detections.csv
  start_time: begin_sec
  duration: length
```

---

## Audio Parameters

> Parameters below are available as top-level `audio_`-prefixed params or as keys (without the prefix) in an `audio` dict. See [Dict and Top-Level Parameters](#dict-and-top-level-parameters).

| Parameter | Type | Default | Description |
|---|---|---|---|
| `audio` | str or dict | *required** | Audio source. String: local path, URL/URI, or column name ([auto-detected](#auto-detection-string)). Dict: `{value (+source_type)\|path\|url\|uri\|column\|sql\|api, prefix, suffix, fallback, secrets, property, response_index}`. |
| `audio_source_type` | str | `None` | Forces how `audio_value` is interpreted: `path`, `url`, `uri`, `column`, `sql`, or `api`. Falsey/omitted ⇒ auto-detect (path / URL / column). |
| `audio_value` | str | `None` | Audio source string, interpreted per `audio_source_type` (auto-detected when it is falsey). Same as passing a bare string to `audio`. |
| `audio_path` | str | `None` | Explicit local file path for audio. Can be used instead of or to override `audio`. |
| `audio_url` | str | `None` | Explicit URL/URI for audio (s3://, gs://, https://). Can be used instead of or to override `audio`. |
| `audio_uri` | str | `None` | Alias for `audio_url`. |
| `audio_column` | str | `None` | Explicit column name for [per-row audio](#per-row-audio-column-mode) paths. Can be used instead of or to override `audio`. |
| `audio_prefix` | str | `''` | Prefix added to audio paths (joined with `/`). For URLs, inserted after the protocol. See [Prefix and suffix](#prefix-and-suffix). |
| `audio_suffix` | str | `''` | Suffix appended to audio paths (joined with `/`). See [Prefix and suffix](#prefix-and-suffix). |
| `audio_fallback` | str | `''` | Fallback path/URL used when `audio` is a column name and the row value is empty. See [Per-row audio](#per-row-audio-column-mode). |
| `audio_secrets` | dict, list, or `false` | `None` | Auth for audio loading (same format as `data_secrets`). Set to `false` to opt out of global `secrets` fallback. See [Audio Secrets](#audio-secrets). |
| `audio_sql` | str | `None` | SQL query to resolve audio path. Requires `audio_property`. See [Audio from SQL or API](#audio-from-sql-or-api). |
| `audio_api` | str | `None` | API URL to resolve audio path. Requires `audio_property`. See [Audio from SQL or API](#audio-from-sql-or-api). |
| `audio_property` | str | `None` | Field/column to extract from SQL/API response as the audio path. See [Audio from SQL or API](#audio-from-sql-or-api). |
| `audio_response_index` | int | `1` | 1-based row index for SQL/API response (1 = first row). See [Audio from SQL or API](#audio-from-sql-or-api). |

> \* `audio` is not required if `audio_value`, `audio_path`, `audio_url`, `audio_uri`, `audio_column`, `audio_sql`, or `audio_api` is provided.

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
BioacousticAnnotator(
    data='detections.csv',
    audio='file',                      # column name
    audio_fallback='default.flac',     # used when row value is empty
).open()
```

### Prefix and suffix

`audio_prefix` and `audio_suffix` are joined to the path with `/`:

```python
# Local paths: prefix/value/suffix
BioacousticAnnotator(audio='site-a.flac', audio_prefix='recordings/2024').open()
# → recordings/2024/site-a.flac

# URLs: prefix inserted after protocol
BioacousticAnnotator(audio='s3://bucket/key.flac', audio_prefix='project-1').open()
# → s3://project-1/bucket/key.flac

# Column mode: prefix/suffix applied to the column VALUE
BioacousticAnnotator(audio='filename', audio_prefix='audio').open()
# row['filename'] = 'test.flac' → audio/test.flac
```

### `source_type` + `value` vs. explicit keys

Like [data](#source_type--value-vs-explicit-keys), audio takes its source three ways (pass exactly one specifier):

1. **`value` (+ optional `source_type`)** — a falsey/omitted `source_type` auto-detects; an explicit `source_type` (`path`, `url`, `uri`, `column`, `sql`, `api`) forces the type.
2. **An explicit key** — `path`, `url`, `uri`, `column`, `sql`, or `api` (no detection).
3. **A bare string** — shorthand for `value` with no `source_type`.

```python
# Explicit key — always treated as a per-row column, no detection
BioacousticAnnotator(
    data='detections.csv',
    audio={
        'column': 'audio_path',
        'prefix': 'audio',
        'fallback': 'audio/default.flac',
    },
).open()

# Forced via source_type — 'recording.flac' is treated as a column, not a path
BioacousticAnnotator(
    data='detections.csv',
    audio={'value': 'recording', 'source_type': 'column'},
).open()
```

`audio_value` and `audio_source_type` are the top-level equivalents of the `value` and `source_type` dict keys.

> **Note:** the "no detection" rule also applies to the top-level keys: `audio_path`, `audio_url` / `audio_uri` and `audio_column` force their type, with or without an `audio` dict. Only a bare `audio` string (or `audio_value` without `audio_source_type`) is auto-detected. `audio_sql` / `audio_api` always run the query.

### Audio from SQL or API

When the audio path itself needs to be resolved from a database or API, use the `sql` or `api` key in the audio dict (or the top-level `audio_sql` / `audio_api` parameters). The query/request is executed at init time and the `property` field is extracted from the result.

**Dict form:**

```python
BioacousticAnnotator(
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
BioacousticAnnotator(
    data='detections.csv',
    audio_api='https://api.example.com/v1/recordings?site=A',
    audio_property='file_url',
    audio_response_index=1,
).open()
```

The resolved audio path is then auto-detected as a URL, column name, or local path and handled accordingly. Top-level `audio_sql`, `audio_api` and `audio_response_index` override the audio dict's values. `audio_property` only fills in a missing `property`: if the dict already has one, the dict value is used.

### Audio Secrets

Audio loading can require authentication, just like data loading. Use `audio_secrets` (same format as `data_secrets`) or the global `secrets` parameter as a fallback:

```python
BioacousticAnnotator(
    data='detections.csv',
    audio='s3://private-bucket/recordings/site-a.flac',
    audio_secrets={'key': 's3_access_key_id', 'value': 'env:AWS_KEY'},
).open()
```

Or in the audio dict:

```python
BioacousticAnnotator(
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

### S3 / GCS audio

S3 URIs (`s3://bucket/key`) and GCS URIs (`gs://bucket/key`) are supported. S3 uses `boto3` — ensure your AWS credentials are configured:

```python
BioacousticAnnotator(audio='s3://my-bucket/recordings/site-a.flac').open()
```

### HTTPS audio

HTTPS URLs are also supported:

```python
BioacousticAnnotator(audio='https://example.com/recordings/site-a.flac').open()
```

### Partial byte-range downloads

By default (`partial_download=True`), remote FLAC and WAV files (S3, HTTPS, GCS) are read with **byte-range requests**, so only the bytes of the requested clip are transferred:

- **FLAC:** the header is fetched for the sample rate and length, the byte range for the clip is estimated, and the read starts at the first verified frame boundary in that range. Samples outside the clip are trimmed exactly.
- **WAV / RF64:** the sample data is uncompressed, so the exact byte range for the clip is computed from the header.

Multi-hour recordings load in seconds. No ffmpeg is needed — decoding uses `soundfile`.

If the format can't be range-read (for example MP3), or a range read fails, the whole file is downloaded once into the local cache and the clip is read from there.

To disable partial downloads and always use the full-file cache:

```python
BioacousticAnnotator(audio='...', partial_download=False).open()
```

### Standalone audio utilities

The audio IO module can be used independently for reading, writing, and listing files across local, S3, GCS, and HTTPS backends. See [Audio IO](Audio-IO) for the full module reference.

```python
from jupyter_bioacoustic.audio import io

# Read audio segment (returns numpy array + sample rate)
raw, sr = io.read_segment('s3://bucket/key.flac', start_sec=100, dur_sec=15)

# Write a file to S3
io.write('local.csv', 's3://bucket/output/local.csv', profile_name='my-profile')

# List files
files = io.list_files('s3://bucket/prefix/', recursive=True)
```

---

## Output Parameters

> Parameters below are available as top-level `output_`-prefixed params or as keys (without the prefix) in an `output` dict. See [Dict and Top-Level Parameters](#dict-and-top-level-parameters).

| Parameter | Type | Default | Description |
|---|---|---|---|
| `output` | str or dict | `''` | Output file path or sync config dict. String: local path (`.csv`, `.parquet`, `.jsonl`). Dict: `{path, uri/url, sync_button, recursive, secrets, index_column}`. When a `form_config` is set and no output is provided, defaults to `outputs/annotation_output-YYMMDD_HHMM.csv`. |
| `output_path` | str | `None` | Explicit local output file path. Overrides `output` string or `output.path` dict key. |
| `output_url` | str | `None` | Remote sync destination (S3 URI, GCS URI, etc.). Overrides `output.uri`/`output.url` dict key. |
| `output_uri` | str | `None` | Alias for `output_url`. |
| `output_sync_button` | bool or str | `None` | Show a [sync button](#sync-button). `true` shows "Sync", a string sets the label, `false` hides it. Overrides `output.sync_button` dict key. Defaults to "Sync" when a sync URI is configured. |
| `output_recursive` | bool | `None` | Passed to `io.write()` for uploading directories (e.g. partitioned parquet). Overrides `output.recursive` dict key. |
| `output_secrets` | dict, list, or `false` | `None` | Auth for [sync](#programmatic-sync) uploads. Same `{key, value}` format as `data_secrets`. Set to `false` to opt out of global `secrets` fallback. Overrides `output.secrets` dict key. |
| `output_index_column` | str | `data_index_column` | Name of the row-identifier column in the output file (the value is the input row's `data_index_column` value). Overrides `output.index_column`. |

### Sync button

When configured, a sync button appears in the bottom-right of the form panel. Clicking it uploads the current output file to the remote URI, overwriting the remote copy.

> A sync button requires a sync destination — enabling `sync_button` (or `output_sync_button`) without an `output.uri`/`output.url` raises a validation error.

```yaml
output:
    path: outputs/reviews.csv
    uri: s3://my-bucket/project/reviews.csv
    sync_button: Sync to S3
    secrets:
        - key: profile_name
          value: env:AWS_PROFILE
```

Or with top-level parameters:

```yaml
output_path: outputs/reviews.csv
output_url: s3://my-bucket/project/reviews.csv
output_sync_button: Sync to S3
output_secrets:
    - key: profile_name
      value: env:AWS_PROFILE
```

### Programmatic sync

`ba.sync()` uploads the output file to the configured remote destination. This is useful for scripted workflows or syncing after a batch of annotations.

```python
ba = BioacousticAnnotator(data=df, audio='test.flac', output={
    'path': 'outputs/reviews.csv',
    'uri': 's3://my-bucket/project/reviews.csv',
})
ba.open()

# ... user reviews clips ...

# Sync to configured URI
ba.sync()

# Override destination
ba.sync(dest='s3://backup-bucket/reviews.csv')

# Override auth
ba.sync(profile_name='prod', region_name='us-east-1')
```

See [API Reference](API-Reference#syncdestnone-recursivenone-kwargs) for the full method signature.

### Sync (YAML examples)

Here is a complete config file with sync enabled:

```yaml
# config/sync-review.yaml
info_card_title: '[[common_name]]'
display_columns: [common_name, confidence, start_time]
output:
    path: outputs/reviews.csv
    uri: s3://my-bucket/project/reviews.csv
    sync_button: Sync to S3
    secrets:
        - key: profile_name
          value: env:AWS_PROFILE

data_index_column: id

form_config:
    title:
        value: REVIEW
        progress_tracker: true
    form:
        - select:
            label: Is Valid
            column: is_valid
            required: true
            items: ['yes', 'no']
    submission_buttons:
        line: true
        submit:
            label: Verify
```

> **Note:** the button is shown by default whenever a sync URI is configured. Set `sync_button: false` (or `output_sync_button=False`) to hide it; `ba.sync()` still works from the notebook.

---

## Application Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `secrets` | dict or list | `None` | Global auth — fallback for `data_secrets`, `audio_secrets`, and `output_secrets`. Each can opt out by setting to `false`. |
| `project` | str or dict | `None` | Project file path or dict. When set, no other config parameters may be passed (only `**kwargs`). Supports a nested `config:` key for base config inheritance. See [Projects](#projects). |
| `info_card_title` | str | `''` | Info card title — supports `[[column_name]]` and `[[kwarg_name]]` templates. Kwarg templates are resolved at init; column templates are resolved per-row. Used for capture filenames. |
| `project_name` | str | `None` | Widget header title. When `None`: auto-derived from project filename (Titlized) if `project` is a string, otherwise `'Jupyter Bioacoustic'`. |
| `info_card_text` | str | `''` | Info card text — supports `[[column_name]]` and `[[kwarg_name]]` templates. Kwarg templates are resolved at init; column templates are resolved per-row. |
| `display_columns` | list[str] | `[]` | Columns for the clip table. When empty, all data columns are shown. |
| `sort` | str | `None` | Column to sort the clip table by on load. When `None` (default), the clip table preserves the input/file order. Users can still re-sort by clicking column headers. |
| `sort_order` | str | `'asc'` | Sort direction when `sort` is set — `'asc'` or `'desc'`. |
| `description` | str or dict | `None` | Collapsible description panel above the widget. Markdown text, a path to a `.md`/`.markdown`/`.txt` file, or a dict `{title, text, path, open, height}`. |
| `description_title`, `description_text`, `description_path`, `description_open`, `description_height` | | `None` | The `description` dict keys as top-level parameters (they override the dict). |
| `form_config` | dict or str | `None` | Form layout config. Pass a Python dict, a path to a YAML/JSON file, or include as `form_config:` key in the main config. When omitted, no form is shown. See [Configurable Forms](Configurable-Forms). |
| `duplicate_entries` | bool | `False` | When `False`, each input row can only be submitted once. See [Duplicate Entry Prevention](#duplicate-entry-prevention). When `True`, the same row can be submitted multiple times. |
| `default_buffer` | int or float | `3` | Default buffer time in seconds added before and after each clip when loading audio. Users can adjust this in the player controls. |
| `capture` | bool or str | `True` | Show a [Capture](#spectrogram-capture) button to save spectrogram PNGs. `False` hides it. A string sets the button label (e.g. `'Save Spectrogram'`). |
| `capture_dir` | str | `''` | Directory prefix for [capture](#spectrogram-capture) filenames. Created automatically if it doesn't exist. |
| `capture_height` | int | `None` | Capture image height in pixels. Defaults to `player_height` if not set. |
| `spectrogram_resolution` | int or list | `[1000, 2000, 4000]` | Spectrogram image width in pixels. A list provides a dropdown selector; a single integer sets a fixed resolution. See [Spectrogram Zoom](#spectrogram-zoom). |
| `visualizations` | list | `['linear', 'mel']` | Visualization types for the spectrogram dropdown. Built-in strings: `'linear'`, `'mel'`, `'log_frequency'`, `'bandpass'`, `'waveform'`. Also accepts callables or `{fn, label}` dicts. See [Custom Visualizations](#custom-visualizations). |
| `partial_download` | bool | `True` | Use [byte-range reads](#partial-byte-range-downloads) for remote FLAC/WAV audio (S3, HTTPS, GCS). Set to `False` to always download and cache the full file. |
| `width` | int or str | `'100%'` | Widget width when inline. Integer = pixels, string = CSS value. |
| `clip_table_height` | int | `175` | Height in pixels of the clip table section. |
| `player_height` | int | `260` | Height in pixels of the player section. **IMPORTANT:** This sets the height of your spectrogram/visualization canvas. The rendered image resolution adjusts to match. |
| `info_card_height` | int | `34` | Height in pixels of the info card section. |
| `hide_info_card` | bool | `False` | Hide the info card (the row at the top of the playlist). The playlist's collapse toggle then gets a slim row of its own. See [Layout and Collapsible Sections](#layout-and-collapsible-sections). |
| `playlist_title` | bool or str | `False` | Text after the playlist's collapse chevron (in the info card). `False` = none, `True` = `'Playlist'`, or any string. |
| `playlist_open` | bool | `True` | Whether the playlist (filter bar + clip table) starts expanded. |
| `spectrogram_title` | bool or str | `False` | Text after the spectrogram's collapse chevron (in the play row). `False` = none, `True` = `'Spectrogram'`, or any string. |
| `spectrogram_open` | bool | `True` | Whether the spectrogram (controls + canvas) starts expanded. |
| `form_open` | bool | `True` | Whether the form starts expanded. Collapsed, it shows only its title row. |
| `freq_min` | float | `None` | Lowest frequency (**kHz**) shown when the spectrogram opens and after **Reset**. Default: the bottom of the spectrogram. See [Spectrogram Zoom](#spectrogram-zoom). |
| `freq_max` | float | `None` | Highest frequency (**kHz**) shown when the spectrogram opens and after **Reset**. Default: the top of the spectrogram. Must be greater than `freq_min`. |
| `form_panel_height` | int | `175` | Height in pixels of the form panel section. Excluded from the total widget height when no `form_config` is set. |
| `config` | str | `None` | Path to a JSON or YAML config file. Any parameter above can be set in the file. Explicit arguments always take precedence. |
| `session_args` | bool, str, or list | `None` | Controls which `**kwargs` are accepted. `true` or `'*'` allows all (default). `false` disallows all. A list like `['reviewer', 'date']` allows only those names, and a single name like `'reviewer'` allows just that one. Disallowed kwargs are stripped with a warning. |
| `**kwargs` | | | Any extra keyword arguments are written as [fixed columns](#fixed-values-via-kwargs) in every output row. For example `annotation_date=20260429, annotator_id=1234`. A name close to a real parameter (e.g. `sort_ordr`) gives a "Did you mean" warning. |

### Projects

A **project** is a fully-specified configuration file that bundles all settings into a single YAML file. When `project` is set, no other config parameters may be passed (only `**kwargs` for fixed output columns). Projects can also be opened directly from the JupyterLab launcher tile without writing any code.

```python
BioacousticAnnotator('projects/my_review.yaml').open()
BioacousticAnnotator('projects/my_review.yaml', annotator_id=1234).open()
```

For the full guide — including project vs config differences, nested config inheritance, saving projects from Python and the UI, and the launcher tile workflow — see [Projects and Launcher](Projects-and-Launcher).

### Layout and Collapsible Sections

From top to bottom the annotator shows: the description, the **playlist** (info card, filter bar, clip table), the **spectrogram** (play row, controls, view bar, canvas) and the **form**. Each of the last three collapses with a ▾ / ▸ chevron at the start of the row it keeps:

| Section | Chevron in | Collapsed, still shows |
|---|---|---|
| Playlist | the info card | the info card (Prev / Next still work) |
| Spectrogram | the play row | the play row (▶ still plays) |
| Form | its title / progress row (a slim row of its own when the form has none) | that row |

With `side_form: true` in the form config, the form sits **beside** the spectrogram instead of below it, with a draggable divider; see [Side Form](Configurable-Forms#side-form).

```yaml
playlist_title: true          # "▾ Playlist" (default: just ▾)
spectrogram_title: Spectrogram (kHz)
playlist_open: false          # start collapsed
form_open: true
hide_info_card: true          # no info card; the playlist toggle gets a slim row
```

### Spectrogram Capture

The Capture button saves a PNG of the current spectrogram view (including buffer overlays and annotation markers, but not the playhead).

<img src="assets/btn-save-spectrogram.png" height="40px">


```python
BioacousticAnnotator(
    ...,
    capture='Save Spectrogram',     # custom button label
    capture_dir='spectrograms',     # save to spectrograms/ directory
).open()
```

The filename is auto-generated from the `info_card_title` template. For example, with `info_card_title: '[[common_name]]'` and a row where `common_name='Olive-sided flycatcher'`, the filename becomes `olive-sided-flycatcher.YYYYMMDD-HHMM.png`. A save dialog lets you edit the filename before saving.


### Spectrogram Zoom

The spectrogram supports interactive zoom and pan for inspecting details in the frequency-time domain.

**Keyboard shortcuts:**
- `+` / `=` — zoom in (centered on current view)
- `-` / `_` — zoom out
- `0` — reset (to `freq_min` / `freq_max` when set, else the full view)

**Frequency range:** `freq_min` / `freq_max` (kHz) set the frequency window the spectrogram opens with, and the one **Reset** (or `0`) returns to. Any frequency zoom you make (Freq min / max boxes, zoom box, pan, `+` / `-`) is **kept when you move to another clip** or change Type / Res; the time zoom resets for each clip.

```python
BioacousticAnnotator(..., freq_min=1, freq_max=8).open()   # open on 1–8 kHz
```

**Mouse:**
- **Zoom to selection** — click the ⬚ button in the view bar, then draw a rectangle on the spectrogram. On release, the view zooms to that region. The tool deactivates automatically after each use.
- **Click and drag** — pan the view when zoomed in (only when no annotation tool is active)

A view bounds bar below the controls shows the current time and frequency ranges. These update live as you zoom and pan.

**Re-render for higher quality:** Client-side zoom crops the existing spectrogram image, which can lose resolution at high zoom levels. To get a sharp view of the zoomed region, select a higher resolution from the **Res** dropdown and click **Update** to re-render at the current view bounds.

```python
# Fixed resolution (no dropdown)
BioacousticAnnotator(..., spectrogram_resolution=4000).open()

# Resolution options (dropdown selector, 2000 selected by default)
BioacousticAnnotator(..., spectrogram_resolution=[1000, 'selected::2000', 4000]).open()
```


### Custom Visualizations

The `visualizations` parameter controls which spectrogram types appear in the dropdown. It accepts a list mixing built-in strings and custom callables.

```python
# Built-in only (default)
BioacousticAnnotator(..., visualizations=['linear', 'mel']).open()

# With a custom function
BioacousticAnnotator(..., visualizations=['linear', 'mel', my_custom_viz]).open()

# With a custom label
BioacousticAnnotator(..., visualizations=[
    'linear', 'mel',
    {'fn': my_custom_viz, 'label': 'My Visualization'},
]).open()
```

> **Note:** Custom callables cannot be specified in YAML config files — they must be passed as constructor parameters.

#### Callable Signature

```python
def my_viz(mono: np.ndarray, sr: int, width: int) -> dict:
```

- `mono` — 1D float32 audio array
- `sr` — sample rate
- `width` — requested image width in pixels (from the resolution dropdown)

#### Return Dict

The function must return a dict with either `png_bytes` or `matrix`:

**Return a matrix** (uses the built-in dB normalization + magma colormap):

```python
def my_spectrogram(mono, sr, width):
    # ... compute 2D magnitude array ...
    return {
        'matrix': magnitude_2d,     # 2D numpy array (freq × time)
        'freq_min': 0.0,
        'freq_max': sr / 2.0,
        'freq_scale': 'linear',     # 'linear', 'mel', 'log', or callable
        'matrix_scale': 'linear',   # 'linear' (default) or 'db'
    }
```

Set `matrix_scale` to `'db'` if the matrix values are already in decibels (e.g. from OpenSoundscape or librosa's `power_to_db`). This skips the redundant `20 * log10()` conversion so the output matches the source library's native appearance. If omitted, the renderer auto-detects: matrices with negative values are assumed to be in dB.

**Return PNG bytes** — use `vis.render_png()` for custom colormaps/dynamic range, or render with matplotlib directly for full layout control:

```python
def my_visualization(mono, sr, width):
    fig, ax = plt.subplots(figsize=(width/100, 5), dpi=100)
    # ... custom rendering ...
    buf = io.BytesIO()
    fig.savefig(buf, format='png', dpi=100, bbox_inches='tight', pad_inches=0)
    plt.close(fig)
    return {
        'png_bytes': buf.getvalue(),
        'freq_min': 0.0,
        'freq_max': sr / 2.0,
        'freq_scale': 'linear',
    }
```

#### Frequency Scale

The `freq_scale` field controls how the y-axis labels and annotation coordinates map to the image:

| Value | Mapping |
|---|---|
| `'linear'` | Linear frequency (default) |
| `'mel'` | Mel scale |
| `'log'` | Logarithmic scale |
| `callable` | Custom: `fn(freq, freq_min, freq_max) → 0..1 fraction`. Pre-computed as a 256-point LUT. |

Example custom scale:

```python
def sqrt_scale(freq, freq_min, freq_max):
    return (np.sqrt(freq) - np.sqrt(freq_min)) / (np.sqrt(freq_max) - np.sqrt(freq_min))

def my_viz(mono, sr, width):
    return {
        'matrix': magnitude_2d,
        'freq_min': 0.0,
        'freq_max': sr / 2.0,
        'freq_scale': sqrt_scale,   # callable
    }
```

#### Built-in Visualizations Module

The `jupyter_bioacoustic.utils.visualizations` module provides ready-to-use visualization functions and utilities:

**Functions** (all take `mono, sr, width`):

| Name | Description |
|---|---|
| `spectrogram` (string name `'linear'`) | Linear STFT |
| `mel` | Mel-scale spectrogram |
| `log_frequency` | Log-resampled STFT |
| `bandpass` | Frequency-band extraction |
| `waveform` | Amplitude waveform (PNG) |

All can be referenced by string name in the `visualizations` parameter (e.g. `'log_frequency'`).

**Utilities:**

- `render_png(S, width, height=None, matrix_scale=None, dynamic_range_db=80, cmap='magma')` — renders a 2D matrix to PNG bytes with dB normalization and colormap. Useful for custom visualizations that compute their own matrix but want standard rendering.
- `mel_filterbank(sr, fft, n_mels, f_min, f_max)` and `normalize_db(S, dynamic_range_db=80, matrix_scale='linear')` — the building blocks the built-in `mel` and rendering use.
- `plot(viz_dict, cmap, **kwargs)` — renders any viz dict as a matplotlib figure. Returns `(fig, ax)`. Handles `freq_scale` for correct axis labels on log/mel spectrograms.

**Standalone usage:**

```python
from jupyter_bioacoustic.utils import visualizations as vis

result = vis.log_frequency(mono, sr, 2000)
fig, ax = vis.plot(result, cmap='inferno')
```


### Keyboard Shortcuts

The annotator can be driven from the keyboard. Click anywhere in the widget first; most shortcuts then work wherever the focus is.

#### Anywhere in the widget

| Key | Action |
|---|---|
| `k` / `j` | Next / previous clip. Not while typing in a text, number or filter box, or when the focused form item gives the key a [hot key](Configurable-Forms#hot-keys). |
| `Shift+Tab` | Move to the next section: description → playlist (clip table) → spectrogram (canvas) → form → … A collapsed section focuses its ▾ / ▸. |
| `Tab` | Jump into the form (from the playlist or spectrogram). |

When the widget is inline in a notebook, these keys don't reach JupyterLab (`j` / `k` don't move notebook cells).

Section shortcuts below are active when that section has focus.

#### Spectrogram

| Key | Action |
|---|---|
| `+` / `=` | Zoom in |
| `-` / `_` | Zoom out |
| `0` | Reset zoom to full view |
| Arrow keys | Pan when zoomed in |
| Drag playhead | Scrub through audio (works while playing or paused) |
| `Space` | Toggle play / pause |
| `Shift+Space` | Play from beginning |
| `Delete` / `Backspace` | Remove the active multibox entry or fixed_duration region |
| `Left` / `Right` (arrow) | Nudge the fixed_duration region by 0.05 seconds |

#### Clip Table

| Key | Action |
|---|---|
| `Up` / `Down` | Move highlight to previous / next row (preview only, does not load audio) |
| `Enter` | Select and load the highlighted row |
| `Left` / `Right` | Select and load the previous / next row (immediate, skips highlight) |

#### Form

The form is a list of **items**: each top-level element, a whole [`row` / `column` / `grid`](Configurable-Forms#layout-row-column-grid), and the Submit / Skip row (text, titles and lines are skipped). The focused item gets a light grey background. Clicking anywhere on an item — including the empty space beside a row's buttons — focuses it, so its hot keys work right away.

| Key | Action |
|---|---|
| `Tab` / `→` | Next item (wraps around). `Tab` also leaves a text box. |
| `←` | Previous item |
| `Enter` | On a row / column / grid (or a text box's label): step into it — `←` / `→` then move between its controls |
| `Esc` | Step back out of a container or a text box |
| `Enter` / `Space` | On a button, toggle or checkbox: click it |
| `Enter` | Anywhere else (except text boxes): submit, when all required fields are filled |
| hot keys | A button's `hot_key` or a select's `hot_keys`, while that item (or its row / column / grid) has focus. See [Hot Keys](Configurable-Forms#hot-keys). |

After a submit, focus returns to the form's first item for the next clip.

#### Select Filter Box

When a select has `filter_box: true` and the filter input is focused:

| Key | Action |
|---|---|
| `Up` / `Down` | Move selection highlight in the dropdown |
| `Enter` | Confirm the highlighted option, collapse the list, and clear the filter |


### Duplicate Entry Prevention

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
- Each clip keeps **exactly one entry** in the output: re-submitting a clip (e.g. after deleting its review) replaces its earlier rows in one atomic write instead of adding more
- After the **last clip** is submitted it switches to its read-only summary, and a notice shows how many clips are reviewed (*All done: 12 of 12 clips reviewed*). If some were skipped, a **Go to clip N (first not reviewed)** button jumps there. With `duplicate_entries=True` the form resets instead and the notice says the last clip was submitted

```python
BioacousticAnnotator(
    ...,
    duplicate_entries=False,    # default — each row reviewed once
).open()

# To allow multiple submissions per row:
BioacousticAnnotator(
    ...,
    duplicate_entries=True,
).open()
```

![Reviewed row showing faded green styling in the table](assets/list-all.png)

![Panel For Reviewed Entry](assets/panel-reviewed.png)


### Filter Builder

The filter bar provides a GUI for building filters without typing expressions. Select a column, operator, and value, then click **+ Add**. Multiple filters are combined with AND logic.

<img src="assets/filter-form.png" height="125px">

Column types are auto-detected from the data:

| Column type | Available operators |
|---|---|
| **Numeric** (float/int) | `=`, `!=`, `>=`, `<=`, `>`, `<`, `is null`, `is not null`, `is empty`, `is not empty` |
| **Date** (YYYY-MM-DD) | `equals`, `not equals`, `on or after`, `on or before`, `after`, `before`, `is null`, `is not null`, `is empty`, `is not empty` |
| **String** | `equals`, `not equals`, `starts with`, `ends with`, `contains`, `is null`, `is not null`, `is empty`, `is not empty` |

Column types are auto-detected from the data values. A column is detected as a date if all non-empty values match `YYYY-MM-DD` format. Date comparisons use lexicographic string ordering (which is correct for ISO date format).

Active filters appear as **dismissable chips** below the filter bar. Click the **x** on any chip to remove it, or use **Clear all** to reset.


### Fixed Values via kwargs

Any unrecognised keyword argument is written as a fixed column in every output row:

```python
BioacousticAnnotator(
    data=df,
    audio='test.flac',
    data_index_column='id',
    form_config='form.yaml',
    output='reviews.csv',
    reviewer_name='brookie guzder-williams',
    review_date=20260413,
).open()
```

Every submitted row will include `reviewer_name` and `review_date`. This is equivalent to adding `fixed_value` entries at the end of the form config.

Because any unknown name becomes a column, a misspelled parameter would silently turn into one. To catch that, a kwarg whose name is close to a real parameter triggers a warning, e.g. `sort_ordr='desc'` → `'sort_ordr' isn't a BioacousticAnnotator parameter, so it will be saved as an output column. Did you mean 'sort_order'?`

#### kwargs in templates

Kwarg values can also appear in `[[...]]` templates — in the output path, `info_card_title`, `info_card_text`, and `form_config` labels/text. Kwarg templates are resolved once at init, while column templates are resolved per-row in the TypeScript UI.

```python
BioacousticAnnotator(
    data=df,
    audio='test.flac',
    output='review.[[reviewer_name]].[[%Y%m%d]].csv',
    info_card_title='[[common_name]] reviewed by [[reviewer_name]]',
    reviewer_name='alice',
).open()
# output resolves to: review.alice.20260527.csv
# info_card_title per row: "Robin reviewed by alice"
```

Resolution order: date templates (`[[%Y%m%d]]`) → kwarg templates (`[[reviewer_name]]`) → column templates left for per-row resolution.

#### Default values in templates

Use `[[key || default]]` to provide a fallback when a placeholder can't be resolved. Whitespace around `key` and `default` is trimmed.

```python
BioacousticAnnotator(
    data=df,
    audio='test.flac',
    info_card_title='[[common_name || Unknown species]]',
    info_card_text='reviewer: [[reviewer_name || anonymous]]',
).open()
# If common_name column exists: resolved per-row (e.g. "Robin")
# If common_name column is missing: "Unknown species"
# reviewer_name is not a kwarg or column: "anonymous"
```

Resolution at init time: if the key matches a kwarg, the kwarg value is used (default is ignored). If the key matches a source data column, the placeholder is preserved for per-row resolution in the UI. Otherwise the default value is returned.

At display time (per-row): if the column value exists, it is used. Otherwise the default is shown.

#### Restricting kwargs with `session_args`

By default any kwargs are accepted. Use `session_args` to restrict which names are allowed:

```yaml
# In a config or project file:
session_args: false              # disallow all kwargs
session_args: ['reviewer', 'date']  # allow only these
session_args: reviewer           # allow only this one
session_args: true               # allow all (default)
```

```python
# Or as a Python parameter:
BioacousticAnnotator(
    'project.yaml',
    session_args=['reviewer', 'date'],
    reviewer='alice',   # allowed
    site='north',       # stripped with a warning
).open()
```

Disallowed kwargs are silently stripped from the form — they will not appear in the output. A `UserWarning` is emitted listing the stripped names.
