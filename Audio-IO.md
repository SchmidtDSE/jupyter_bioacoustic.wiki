# Audio IO

The `jupyter_bioacoustic.audio` module provides a unified interface for reading, writing, and listing files across local, S3, GCS, and HTTPS backends.

```python
from jupyter_bioacoustic.audio import io
```

The router (`io.py`) dispatches to the appropriate backend based on the URI scheme. All backends share the same function signatures. Dependencies (`boto3`, `google-cloud-storage`, `requests`) are imported lazily — only the backend you use needs to be installed.

---

## Module Layout

```
jupyter_bioacoustic/audio/
├── __init__.py       # re-exports: read, read_segment, write, list_files
├── io.py             # router — dispatches by URI scheme
├── _shared.py        # FLAC header parsing, caching, partial-read helpers
├── io_local.py       # local filesystem
├── io_aws.py         # S3 (boto3)
├── io_gcs.py         # GCS (google-cloud-storage)
└── io_https.py       # HTTPS (requests) — read-only
```

---

## Functions

### `io.read(src, dest=None, start_byte=None, end_byte=None, **kwargs)`

Read a file from any supported source.

| Parameter | Type | Description |
|---|---|---|
| `src` | str | Local path, `s3://`, `gs://`, or `https://` URL |
| `dest` | str or None | Local destination path. If `None`, returns raw bytes |
| `start_byte` / `end_byte` | int or None | Optional byte-range |
| `platform` | str | Force backend: `'aws'`, `'gcs'`, `'https'`, `'local'` |
| `**kwargs` | | Backend-specific auth (see [Authentication](#authentication)) |

**Returns:** `dest` path (str) if `dest` provided, else `bytes`.

```python
# Download to local file
io.read('s3://bucket/data.csv', dest='local.csv')

# Read raw bytes
data = io.read('s3://bucket/data.csv')

# Byte-range read
header = io.read('s3://bucket/audio.flac', start_byte=0, end_byte=4095)
```


### `io.read_segment(path, start_sec, dur_sec, partial=True, **kwargs)`

Read a decoded audio segment. Returns a numpy array and sample rate.

| Parameter | Type | Description |
|---|---|---|
| `path` | str | Audio file path/URI |
| `start_sec` | float | Start time in seconds |
| `dur_sec` | float | Duration in seconds |
| `partial` | bool | Use byte-range requests for remote files (default `True`). Requires ffmpeg/pydub. |
| `**kwargs` | | Backend-specific auth |

**Returns:** `(raw, sr)` — `raw` is a 2D `float32` numpy array (samples × channels), `sr` is the sample rate.

```python
raw, sr = io.read_segment('s3://bucket/recording.flac', start_sec=100, dur_sec=15)
raw, sr = io.read_segment('https://example.com/audio.flac', start_sec=0, dur_sec=5)
raw, sr = io.read_segment('local_file.flac', start_sec=30, dur_sec=10)
```

**Partial downloads:** For remote files, the FLAC header (4 KB) is fetched first to determine sample rate and duration. Then only the estimated byte range (with 25% padding) is downloaded and decoded via pydub/ffmpeg. This means multi-hour recordings load in seconds. If partial download fails (e.g. no ffmpeg), falls back to downloading and caching the full file.


### `io.write(src, dest, recursive=False, overwrite=True, **kwargs)`

Write a file or directory to any supported destination.

| Parameter | Type | Description |
|---|---|---|
| `src` | str | Local file or directory path |
| `dest` | str | Destination path/URI (local, `s3://`, `gs://`) |
| `recursive` | bool | Upload directory contents recursively |
| `overwrite` | bool | Overwrite existing files (default `True`) |
| `**kwargs` | | Backend-specific auth |

**Returns:** Destination path/URI (str).

```python
# Single file to S3
io.write('output.csv', 's3://bucket/project/output.csv')

# Directory upload (e.g. partitioned parquet)
io.write('output_dir/', 's3://bucket/project/output/', recursive=True)

# Local copy
io.write('output.csv', 'backup/output.csv')
```

> **Note:** HTTPS destinations are not supported (`io_https.write()` raises `NotImplementedError`).


### `io.list_files(path, recursive=False, **kwargs)`

List files at a path or prefix.

| Parameter | Type | Description |
|---|---|---|
| `path` | str | Local directory, S3 prefix (`s3://bucket/prefix/`), or GCS prefix (`gs://bucket/prefix/`) |
| `recursive` | bool | Include subdirectories |
| `**kwargs` | | Backend-specific auth |

**Returns:** Sorted list of full paths/URIs.

```python
files = io.list_files('s3://bucket/audio/', recursive=True)
files = io.list_files('local_dir/')
```

---

## Authentication

Each backend accepts auth kwargs passed through the `**kwargs` of any function.

### S3 (boto3)

Uses boto3 defaults (env vars, `~/.aws/credentials`, IAM role). Override with:

| Kwarg | Description |
|---|---|
| `profile_name` | Named AWS profile from `~/.aws/credentials` |
| `region_name` | AWS region |
| `client` | Pre-configured `boto3` S3 client (bypasses session creation) |

```python
io.read('s3://bucket/key.flac', dest='local.flac', profile_name='my-profile')
io.write('local.csv', 's3://bucket/output.csv', region_name='us-west-2')
```

### GCS (google-cloud-storage)

Uses Application Default Credentials (`GOOGLE_APPLICATION_CREDENTIALS`, `gcloud auth`). Override with:

| Kwarg | Description |
|---|---|
| `project` | GCP project ID |
| `credentials` | Credentials object |
| `client` | Pre-configured `google.cloud.storage.Client` |

```python
io.read('gs://bucket/key.flac', dest='local.flac', project='my-project')
```

### HTTPS (requests)

| Kwarg | Description |
|---|---|
| `cookies` | Dict of cookies |
| `auth` | Tuple `(user, password)` for Basic auth |
| `token` | Bearer token string (auto-wrapped as `Authorization: Bearer <token>`) |
| `headers` | Dict of custom headers |
| `timeout` | Request timeout in seconds (default 120) |
| `verify` | SSL verification (default `True`) |

```python
io.read('https://example.com/data.csv', dest='local.csv', token='my-api-token')
raw, sr = io.read_segment('https://example.com/audio.flac', 0, 5, cookies={'session': 'abc123'})
```

---

## Internal Helpers (`_shared.py`)

These are used by the backend modules and not part of the public API:

| Function | Description |
|---|---|
| `cache_path(url_or_uri)` | Generate a deterministic cache path in `/tmp/jba_audio_cache/` from a URL/URI (MD5 hash) |
| `parse_flac_header(data)` | Parse FLAC STREAMINFO block from raw header bytes. Returns `(sample_rate, duration)` |
| `read_remote_partial(...)` | Orchestrate a partial byte-range download: fetch header → estimate bytes → download range → decode with pydub |
| `ensure_parent_dirs(path)` | Create parent directories for a file path |

---

## Visualizations Module

The `jupyter_bioacoustic.utils.visualizations` module provides spectrogram rendering functions and utilities. Each function takes `(mono, sr, width)` and returns a dict compatible with the widget's visualization interface.

```python
from jupyter_bioacoustic.utils import visualizations as vis
```

### Built-in Functions

| Name | Description |
|---|---|
| `linear` / `spectrogram` | Linear STFT magnitude spectrogram |
| `mel` | Mel-scale filterbank spectrogram |
| `log_frequency` | Logarithmically resampled STFT |
| `bandpass` | Frequency-band extraction (`f_lo`, `f_hi` kwargs) |
| `waveform` | Amplitude waveform (returns `png_bytes`) |

All accept `(mono, sr, width)` and return:

```python
{
    'matrix': np.ndarray,       # 2D array (freq × time) — OR —
    'png_bytes': bytes,         # raw PNG image bytes
    'freq_min': float,
    'freq_max': float,
    'freq_scale': str|callable, # 'linear', 'mel', 'log', or fn(f, fmin, fmax) → 0..1
    'matrix_scale': str,        # 'linear' (default) or 'db'
}
```

### Utility Functions

| Function | Description |
|---|---|
| `render_png(matrix, width, cmap, matrix_scale, dynamic_range_db)` | Render a 2D matrix to PNG bytes with dB normalization and colormap |
| `plot(viz_dict, cmap, **kwargs)` | Render any viz dict as a matplotlib figure. Returns `(fig, ax)` |

### Usage

```python
# In the widget
BioacousticAnnotator(
    ...,
    visualizations=['linear', 'mel', 'log_frequency', vis.bandpass],
).open()

# Standalone
result = vis.log_frequency(mono, sr, 2000)
fig, ax = vis.plot(result, cmap='inferno')
```

See [Custom Visualizations](Configuration#custom-visualizations) for writing your own visualization functions.
