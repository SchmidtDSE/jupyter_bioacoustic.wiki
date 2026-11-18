# API Reference

---

## BioacousticAnnotator

The main class for creating bioacoustic review and annotation widgets.

```python
from jupyter_bioacoustic import BioacousticAnnotator
```

### Constructor

```python
BioacousticAnnotator(
    project=None,               # project file path or dict (fully-specified config)
    data=...,                   # DataFrame, file path, URL, API, SQL, or dict (required*)
    data_source_type=None,      # force data_value type: path/url/uri/sql/api (falsey ⇒ auto-detect)
    data_value=None,            # data source string, interpreted per data_source_type
    data_path=None,             # explicit file path (overrides data source)
    data_url=None,              # explicit URL (overrides data source)
    data_sql=None,              # explicit SQL query (overrides data source)
    data_api=None,              # explicit API endpoint (overrides data source)
    data_secrets=None,          # auth for data loading ({key, value} pairs)
    data_index_column=None,     # column that uniquely identifies each row (required with a form)
    display_columns=[],         # columns for clip table
    sort=None,                  # column to sort the clip table by (None = input order)
    sort_order='asc',           # 'asc' or 'desc'
    data_start_time='start_time',  # column name for clip start time
    data_end_time='end_time',      # column name for clip end time
    data_duration=None,         # duration column or fixed seconds
    audio=...,                  # path, URL, column name, or dict (required*)
    audio_source_type=None,     # force audio_value type: path/url/uri/column/sql/api (falsey ⇒ auto-detect)
    audio_value=None,           # audio source string, interpreted per audio_source_type
    audio_path=None,            # explicit local file path (overrides audio source)
    audio_url=None,             # explicit URL/URI (overrides audio source)
    audio_uri=None,             # alias for audio_url
    audio_column=None,          # explicit column name for per-row audio
    audio_prefix='',            # prefix joined with /
    audio_suffix='',            # suffix joined with /
    audio_fallback='',          # fallback when column value is empty
    audio_secrets=None,         # auth for audio loading
    audio_sql=None,             # SQL query to resolve audio path
    audio_api=None,             # API URL to resolve audio path
    audio_property=None,        # field to extract from SQL/API response
    audio_response_index=1,     # 1-based row index for SQL/API response
    secrets=None,               # global auth fallback (data + audio + output)
    output='',                  # output file path or sync config dict
    output_path=None,           # explicit local output path (overrides output)
    output_url=None,            # remote sync destination (overrides output.uri)
    output_uri=None,            # alias for output_url
    output_sync_button=None,    # sync button (True/False/string)
    output_recursive=None,      # recursive upload for directories
    output_secrets=None,        # auth for sync (same format as data_secrets)
    output_index_column=None,   # row-id column name in the output (defaults to data_index_column)
    description=None,           # description panel: markdown, .md/.txt path, or dict
    description_title=None,     # description panel title
    description_text=None,      # description panel markdown text
    description_path=None,      # .md/.markdown/.txt file for the description
    description_open=None,      # whether the description panel starts open
    description_height=None,    # description panel height (px)
    info_card_title='',          # info card title (supports [[column]] templates)
    project_name=None,          # widget header title (auto-derived from project filename)
    info_card_text='',          # info card text (supports [[column]] templates)
    form_config=None,           # form layout (dict, file path, or None)
    duplicate_entries=False,    # allow multiple submissions per row
    default_buffer=3,           # buffer seconds around each clip
    capture=True,               # capture button (True/False/string)
    capture_dir='',             # directory for capture files
    capture_height=None,        # capture image height in px (defaults to player_height)
    spectrogram_resolution=[1000, 2000, 4000],  # image width(s) in px
    visualizations=['linear', 'mel'],  # strings, callables, or {fn, label} dicts
    partial_download=True,      # read only the clip's bytes from remote FLAC/WAV
    width='100%',               # inline widget width
    clip_table_height=175,      # clip table height (px)
    player_height=260,          # player/spectrogram height (px)
    info_card_height=34,        # info card height (px)
    hide_info_card=False,       # hide the info card
    playlist_title=False,       # text after the playlist chevron (True = 'Playlist')
    playlist_open=True,         # playlist starts expanded
    spectrogram_title=False,    # text after the spectrogram chevron (True = 'Spectrogram')
    spectrogram_open=True,      # spectrogram starts expanded
    form_open=True,             # form starts expanded
    freq_min=None,              # initial / Reset lowest frequency (kHz)
    freq_max=None,              # initial / Reset highest frequency (kHz)
    form_panel_height=175,      # form panel height (px)
    config=None,                # path to YAML/JSON config file
    session_args=None,          # restrict allowed **kwargs (True/'*', False, or list)
    **kwargs,                   # fixed columns in every output row
)
```

> \* When `project` is set, no other config parameters may be passed (only `**kwargs` for fixed columns). `data` is not required if `data_value`, `data_path`, `data_url`, `data_sql`, or `data_api` is provided instead. Similarly, `audio` is not required if `audio_value`, `audio_path`, `audio_url`, `audio_uri`, `audio_column`, `audio_sql`, or `audio_api` is provided.

Any extra keyword argument becomes a fixed output column. If its name is close to a real parameter (for example `sort_ordr=`), the constructor warns `'sort_ordr' isn't a BioacousticAnnotator parameter, so it will be saved as an output column. Did you mean 'sort_order'?`

See [Configuration](Configuration) for full parameter documentation.

### Methods

#### `open(inline=True)`

Serializes data into kernel variables and opens the widget.

```python
ja = BioacousticAnnotator(data='detections.csv', audio='test.flac')
ja.open()                # inline (default)
ja.open(inline=False)    # new tab
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `inline` | bool | `True` | Embed below the cell (`True`) or open in a new tab (`False`). |

- Can be called multiple times (each call creates a new widget instance)

#### `validate()`

Validates the resolved configuration and returns a result dict. Runs the same checks as the `jba validate` CLI and the config builder's **Validate** button, so all three report identical errors and warnings.

```python
ba = BioacousticAnnotator(data='detections.csv', audio='test.flac',
                          data_index_column='id', form_config='form.yaml')
result = ba.validate()
# {'valid': True,
#  'errors': [],
#  'warnings': ['"output_index_column" not set — will default to "id"']}

if not result['valid']:
    print(result['errors'])
```

| Key | Type | Description |
|---|---|---|
| `valid` | bool | `True` when there are no errors. |
| `errors` | list[str] | Problems that make the config invalid. |
| `warnings` | list[str] | Non-blocking advisories. |

`open()` runs this automatically and emits any errors as warnings; call `validate()` directly to check a config without opening the widget. Note `data_index_column` is only required when a form is configured (`form_config` or a `form:` key) — a player-only view needs no index column.

#### `output(force=False)`

Returns the output file as a pandas DataFrame. The result is cached and automatically invalidated after each submit.

```python
df_out = ja.output()            # reads output file, returns DataFrame
df_out = ja.output()            # returns cached result (no re-read)
# ... user submits a review in the widget ...
df_out = ja.output()            # cache invalidated, re-reads file
df_out = ja.output(force=True)  # force re-read regardless of cache
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `force` | bool | `False` | If `True`, re-read the file even if a cached copy exists. |

Returns `None` if no output path is set or the file doesn't exist yet.

#### `sync(dest=None, recursive=None, **kwargs)`

Upload the current output file to the configured remote destination. Calls `jupyter_bioacoustic.audio.io.write()` under the hood.

```python
ba.sync()                                              # sync to configured URI
ba.sync(dest='s3://other-bucket/backup.csv')           # override destination
ba.sync(profile_name='prod', region_name='us-east-1')  # override auth
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `dest` | str | `None` | Override destination URI. Defaults to `output.uri`/`output.url`. |
| `recursive` | bool | `None` | Override the configured `output.recursive`. |
| `**kwargs` | | | Auth kwargs passed to `io.write()` (e.g. `profile_name`, `client`). Overrides `output.secrets`. |

Raises `ValueError` if no output path or destination is configured. Raises `FileNotFoundError` if the output file doesn't exist yet.

#### `describe(print_config=True)`

Print the configuration files in use and the resolved [`configuration`](#configuration) as YAML. Useful for verifying what files and settings are in effect.

```python
ja.describe()
# prints:
# ---
# **Configuration Files**
# - Project: projects/my_review.yaml
# - Config: config/review.yaml
# - Form: forms/annotation.yaml
# ---
# **Configuration**
# ... resolved configuration as YAML ...
# ---

ja.describe(print_config=False)   # file list only
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `print_config` | bool | `True` | Also print the resolved configuration. |

### Properties

#### `source`

The input DataFrame passed as `data=`. Read-only.

```python
ja.source           # pandas DataFrame
ja.source.shape     # (1500, 11)
```

#### `configuration`

The fully resolved configuration as one dict: project + config file + constructor arguments, with the form inlined as `form_config` (no file-path references). The index columns are kept inside the `data` / `output` dicts. This is what `validate()` checks and `describe()` prints. Read-only (returns a new dict each time).

```python
ja.configuration
# {'audio': 'test.flac', 'data': {'path': 'detections.csv', 'index_column': 'id'},
#  'output': {'path': 'reviews.csv', 'index_column': 'id'}, 'form_config': {...}, ...}
```

#### `config`

The contents of the config file (or dict) passed as `config=` (or referenced by the project), as loaded — **not** merged with the project or constructor arguments. `None` if no config was used. Use [`configuration`](#configuration) for the merged view.

```python
ja.config      # {'audio': 'test.flac', 'form_config': 'forms/review.yaml', ...}
```

#### `project`

The contents of the project file (or dict), as loaded. `None` if no project was used.

#### `form`

The resolved form configuration dict (loaded from `form_config`, whether a path or a dict). `None` if there is no form.

#### `sync_uri`

The resolved remote destination that [`sync()`](#syncdestnone-recursivenone-kwargs) uploads the output file to, taken from `output.uri`/`output.url` (or the `output_uri`/`output_url` constructor args). Empty string when no sync destination is configured.

```python
ja.sync_uri    # 's3://my-bucket/reviews.csv'
```

#### `project_path`

Path to the project file, if loaded from a file. Returns `None` if no project file was used or if a dict was passed instead. Read-only.

```python
ja = BioacousticAnnotator(project='projects/example.yaml')
ja.project_path     # 'projects/example.yaml'

ja = BioacousticAnnotator(data='data.csv', audio='audio.flac')
ja.project_path     # None
```

#### `config_path`

Path to the configuration file, if loaded from a file. Returns `None` if no config file was used or if a dict was passed instead. Read-only.

```python
ja = BioacousticAnnotator(config='config/review.yaml')
ja.config_path      # 'config/review.yaml'

ja = BioacousticAnnotator(project='projects/example.yaml')  # project references config file
ja.config_path      # 'config/nested_config.yaml'
```

#### `form_path`

Path to the form configuration file, if loaded from a file. Returns `None` if no form config file was used or if a dict was passed instead. Read-only.

```python
ja = BioacousticAnnotator(form_config='forms/annotation.yaml')
ja.form_path        # 'forms/annotation.yaml'

ja = BioacousticAnnotator(project='projects/example.yaml')  # project/config references form file
ja.form_path        # 'forms/nested_form.yaml'
```

---

## Widget Sections

The TypeScript widget (`BioacousticWidget`) is composed of these sections, top to bottom:

| Section | Description |
|---|---|
| **Header** | Widget title (configurable via `project_name`, default "Jupyter Bioacoustic") and status message |
| **Filter bar** | GUI filter builder — column, operator, and value dropdowns with dismissable filter chips |
| **Clip table** | Sortable, paginated table of input rows. Click or keyboard navigate to select. |
| **Pagination** | Page navigation, page size selector (5/10/20/custom) |
| **Info card** | Time range, prediction value, display columns, Prev/Next buttons |
| **Player controls** | Spectrogram type (linear/mel), resolution selector, buffer, Update button, Capture button |
| **View bounds** | Current time and frequency range display (updates with zoom/pan), Reset Zoom button |
| **Spectrogram** | Canvas with spectrogram image, buffer overlay, playhead, annotation overlays, and zoom/pan support |
| **Playback bar** | Play/pause (Space to toggle, Shift+Space to restart), time display, annotation position display |
| **Form** | Dynamic form built from `form_config` (or read-only review view when `duplicate_entries=False`). Enter to submit. |

See [Keyboard Shortcuts](Configuration#keyboard-shortcuts) for the full reference.

---

## Utilities

### `print_md(value)`

Display a markdown string in the notebook output. Convenience wrapper around `IPython.display.Markdown`.

```python
from jupyter_bioacoustic import print_md

print_md('**bold text** and _italics_')
```
