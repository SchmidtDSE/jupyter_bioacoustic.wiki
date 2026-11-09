# Audio IO

The `jupyter_bioacoustic.audio` module provides a unified interface for reading, writing, and listing files across local, S3, GCS, and HTTPS backends.

```python
from jupyter_bioacoustic.audio import io
```

The router (`io.py`) dispatches to the appropriate backend based on the URI scheme. All backends share the same function signatures. Backend libraries are imported lazily. `boto3` and `requests` are always installed; `google-cloud-storage` is only needed for `gs://` (`pip install "jupyter-bioacoustic[gcs]"`).

---

## Module Layout

```
jupyter_bioacoustic/audio/
├── __init__.py       # re-exports: read, read_segment, write, list_files, clear_cache
├── io.py             # router — dispatches by URI scheme
├── _shared.py        # caching, read_segment_remote (cache → partial → full download), upload helpers
├── _partial.py       # FLAC / WAV byte-range readers and header parsing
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


### `io.read_segment(path, start_sec, dur_sec, partial=True, fallback=True, **kwargs)`

Read a decoded audio segment. Returns a numpy array and sample rate.

| Parameter | Type | Description |
|---|---|---|
| `path` | str | Audio file path/URI |
| `start_sec` | float | Start time in seconds |
| `dur_sec` | float | Duration in seconds |
| `partial` | bool | For remote files, read just the segment's bytes (FLAC and WAV) instead of downloading the whole file (default `True`). |
| `fallback` | bool | For remote files, if the partial read fails (or the format can't be range-read), download the whole file into the local cache instead (default `True`). If `False`, raise. |
| `**kwargs` | | Backend-specific auth |

**Returns:** `(raw, sr)` — `raw` is a 2D `float32` numpy array (samples × channels), `sr` is the sample rate.

```python
raw, sr = io.read_segment('s3://bucket/recording.flac', start_sec=100, dur_sec=15)
raw, sr = io.read_segment('https://example.com/audio.flac', start_sec=0, dur_sec=5)
raw, sr = io.read_segment('local_file.flac', start_sec=30, dur_sec=10)
```

**Partial reads:** for a remote file the order is: local cache (if the whole file was downloaded before) → partial read → full download (if `fallback`). The partial read detects the format from the file's first bytes:

- **FLAC:** reads STREAMINFO, estimates the byte range for the window, and starts decoding at the first frame header verified by a chain of CRC-8-checked frame headers, so the samples are exactly those a full-file read gives.
- **WAV / RF64** (PCM int or IEEE float): uncompressed, so the window's byte range is exact.

Decoding uses `soundfile`; no ffmpeg is needed. Multi-hour recordings load in seconds.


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

### `io.clear_cache()`

Delete the local cache of full remote downloads (and the remembered FLAC/WAV headers used by partial reads). Returns the number of cached files deleted.

When a remote file can't be range-read, `read_segment` downloads it once into `<system temp dir>/jba_audio_cache/` and reads later clips from that copy. A cached copy is re-downloaded after 24 hours, and the oldest copies are deleted once the cache passes 2 GiB. Call `io.clear_cache()` after replacing a remote file to pick up the change right away.

```python
from jupyter_bioacoustic.audio import io
io.clear_cache()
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

## Internal Helpers (`_shared.py`, `_partial.py`)

These are used by the backend modules and not part of the public API:

| Function | Description |
|---|---|
| `_shared.cache_path(url_or_uri)` | Deterministic cache path in `<system temp dir>/jba_audio_cache/` for a URL/URI (MD5 hash) |
| `_shared.read_segment_remote(path, start, dur, *, partial, fallback, get_size, ...)` | Remote `read_segment` logic shared by the S3/GCS/HTTPS backends: cache → partial → full download (written atomically) |
| `_shared.ensure_parent_dirs(path)` | Create parent directories for a file path |
| `_partial.parse_flac_header(data)` | Parse the FLAC STREAMINFO block. Returns `(sample_rate, duration)` |
| `_partial.read_remote_partial(start, dur, get_size, get_range)` | Read a time window from FLAC or WAV using only a file-size and a byte-range callable |
| `_partial.segment_frames(start, dur, sr)` | The `(first_frame, n_frames)` a window covers — shared with local reads so both return the same samples |

---

## Visualizations Module

The `jupyter_bioacoustic.utils.visualizations` module provides spectrogram rendering functions and utilities. Each function takes `(mono, sr, width)` and returns a dict compatible with the widget's visualization interface.

```python
from jupyter_bioacoustic.utils import visualizations as vis
```

### Built-in Functions

| Name | Description |
|---|---|
| `spectrogram` (string name `'linear'`) | Linear STFT magnitude spectrogram |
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
| `render_png(S, width=2000, height=None, matrix_scale=None, dynamic_range_db=80, cmap='magma')` | Render a 2D matrix to PNG bytes with dB normalization and colormap |
| `normalize_db(S, dynamic_range_db=80, matrix_scale='linear')` | Convert to dB (unless already dB) and normalize to 0..1 |
| `mel_filterbank(sr, fft, n_mels, f_min, f_max)` | Mel filterbank matrix used by `mel` |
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
