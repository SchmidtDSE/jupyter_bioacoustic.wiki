# Development

## Project Structure

```
jupyter_bioacoustic/
├── pyproject.toml                    # build config + pixi task/env definitions
├── myst.yml                          # MyST documentation site config
├── myst/                             # MyST documentation sections
├── demo/                             # demo notebooks, data, and configs
├── assets/                           # images for documentation
└── jupyter_bioacoustic/              # Python package + TypeScript source
    ├── __init__.py
    ├── api.py                        # BioacousticAnnotator class
    ├── utils/
    │   ├── __init__.py
    │   ├── audio.py                  # audio loading (local, S3, partial download)
    │   └── visualizations.py         # spectrogram rendering functions + registry
    ├── package.json
    ├── tsconfig.json
    └── src/
        ├── index.ts                  # JupyterLab plugin entry point
        ├── plugin.ts                 # BioacousticWidget (main orchestrator)
        ├── kernel.ts                 # KernelBridge (Python execution helper)
        ├── python.ts                 # Python code generation templates
        ├── py_chunks.ts              # chunked Python execution for large ops
        ├── styles.ts                 # CSS styles and color constants
        ├── types.ts                  # TypeScript interfaces and types
        ├── util.ts                   # shared utilities (config parsing, truthy checks)
        ├── py/                       # standalone Python scripts (run via kernel)
        │   └── gen_chunks.js         # build-time script for chunk generation
        └── sections/
            ├── ClipTable.ts          # sortable/filterable data table
            ├── FormPanel.ts          # dynamic form builder + submit logic
            ├── InfoCard.ts           # clip metadata display
            └── Player.ts            # spectrogram canvas, audio playback, annotations
```

## Build Tasks

All tasks use [pixi](https://pixi.sh):

| Task | Command | Description |
|---|---|---|
| Setup | `pixi run setup` | Full install: jlpm → tsc → labextension build → pip install → symlink |
| Build | `pixi run build` | Rebuild TypeScript only (after source changes) |
| Lab | `pixi run lab` | Launch JupyterLab (default environment) |
| Demo | `pixi run -e demo lab` | Launch with demo dependencies |
| Watch | `pixi run watch` | Watch TypeScript and recompile on change |
| MyST | `pixi run -e mystmd myst start` | Launch MyST documentation site |

### Development Workflow

1. Edit TypeScript in `jupyter_bioacoustic/src/`
2. Run `pixi run build`
3. Hard-refresh the browser (`Ctrl+Shift+R` / `Cmd+Shift+R`)

For Python-only changes (e.g. `api.py`, `utils/`), restart the kernel — no build step needed.

## Architecture

### Python → TypeScript Bridge

`BioacousticAnnotator.open()` serializes all configuration into kernel namespace variables:

| Variable | Content |
|---|---|
| `_BA_DATA` | Input DataFrame as JSON (records orientation) |
| `_BA_AUDIO` | Audio config dict as JSON (type, value, prefix, suffix, fallback, secrets) |
| `_BA_OUTPUT` | Output file path |
| `_BA_IDENT_COL` | Identifying column name |
| `_BA_APP_TITLE` | Widget title |
| `_BA_DISPLAY_COLS` | Display columns as JSON array |
| `_BA_DATA_COLS` | Data columns as JSON array |
| `_BA_FORM_CONFIG` | Form config as JSON |
| `_BA_CAPTURE` | Capture button label (empty = hidden) |
| `_BA_CAPTURE_DIR` | Capture directory |
| `_BA_SPEC_RESOLUTIONS` | Resolution options as JSON array |
| `_BA_VIZ_META` | Visualization metadata as JSON array |
| `_BA_DUPLICATE_ENTRIES` | `'true'` or `''` |
| `_BA_DEFAULT_BUFFER` | Buffer seconds |
| `_BA_INSTANCE` | Reference to the BioacousticAnnotator Python instance |

Then triggers the widget via `display(Javascript(...))`:
- Inline mode (default): `window._bioacousticOpenInline(divId)`
- Panel mode: `window._bioacousticApp.commands.execute('bioacoustic:open')`

### TypeScript Widget Architecture

The `BioacousticWidget` (extends Lumino `Widget`) is the main orchestrator. It:

1. Reads kernel variables via `KernelBridge`
2. Parses configuration
3. Instantiates four section components:

| Section | File | Responsibility |
|---|---|---|
| `ClipTable` | `sections/ClipTable.ts` | Table rendering, sorting, filtering (GUI builder), pagination, keyboard navigation, duplicate entry view modes |
| `InfoCard` | `sections/InfoCard.ts` | Clip metadata display, prev/next buttons |
| `Player` | `sections/Player.ts` | Spectrogram canvas rendering, audio playback, zoom/pan, annotation tool overlays (time_select, start_end, bounding_box, multibox), capture |
| `FormPanel` | `sections/FormPanel.ts` | Dynamic form building from config, validation, submit/delete logic, progress tracking, output file I/O |

Communication between sections uses Lumino signals (e.g. `ClipTable` emits row selection → `Player` loads audio → `FormPanel` populates source values).

### Audio Processing Pipeline

For each selected row, `python.ts` generates a Python snippet that runs in the kernel:

1. **Read audio** — `soundfile` seeks to `start_time - buffer` and reads `duration + 2*buffer` seconds
2. **Generate spectrogram** — for built-in types (`plain`, `mel`): numpy STFT → optional mel filterbank → base64 PNG via `render_png()`. For custom visualizations: calls the registered Python function
3. **Encode WAV** — `soundfile` writes a WAV segment → base64
4. Returns JSON: `{png_bytes, wav, duration, sample_rate, freq_min, freq_max, freq_scale}`

For remote audio (`s3://`, `https://`, `gs://`), partial byte-range downloads fetch only the needed segment (requires ffmpeg).

### Form System

`FormPanel.ts` builds forms dynamically from the config:

1. Iterates top-level keys in declaration order (preserving output column order)
2. For each element, calls the appropriate builder (select, textbox, checkbox, number, annotation, pass_value, fixed_value, title, etc.)
3. Wires change handlers that update internal state and call validation
4. Handles conditional sections via `form:` references on select items
5. On submit, collects all values and writes to the output file via kernel execution
6. Manages duplicate entry state (matching output rows to input rows, delete functionality)

### Annotation System

`Player.ts` handles annotation tools via canvas mouse events:

- **Coordinate mapping**: Time ↔ X (linear), Frequency ↔ Y (depends on `freq_scale`: linear, mel, or log)
- **Tools**: `time_select`, `start_end_time_select`, `bounding_box`, `multibox`
- **Rendering**: `_renderFrame()` composites the spectrogram image, buffer overlays, playhead, and annotation overlays on each animation frame
- **Multibox**: maintains an array of boxes, each with optional per-box form values

## Dependencies

### Python (core)

- `jupyterlab >= 4.0`
- `python >= 3.11`
- `numpy`, `matplotlib`, `pandas`
- `soundfile`, `pyyaml`

### Python (optional)

- `boto3` — S3 audio access
- `pydub` + `ffmpeg` — partial byte-range downloads
- `duckdb` — SQL queries for data loading
- `requests` — URL/API data loading

### TypeScript

- `@jupyterlab/application`
- `@jupyterlab/apputils`
- `@jupyterlab/notebook`
- `@lumino/messaging`
- `@lumino/widgets`
- `@lumino/signaling`

### Pixi Environments

| Environment | Purpose |
|---|---|
| `default` | Core extension development |
| `demo` | Demo notebooks (adds ipyleaflet, shapely, duckdb, librosa, seaborn) |
| `mystmd` | Documentation site (adds mystmd) |
| `dev` | Development tools (adds build/lint tooling) |
