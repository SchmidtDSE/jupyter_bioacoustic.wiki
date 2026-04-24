# Development

## Project Structure

```
jupyter_bioacoustic/
├── pyproject.toml                    # build config + pixi task definitions
├── develop.py                        # labextension symlink helper
├── generate_test_data.py             # generates detections-test.csv
├── generate_dev_data.py              # generates dev-annotate.csv / dev-review.csv
├── categories.csv                    # 51 species/class reference rows
├── categories-small.csv              # 19 species subset
├── form-review.yaml                  # example review form config
├── CONFIG_FORMS.md                   # full form config specification
├── demo/                       # analysis and map utilities (not tracked in git)
│   ├── __init__.py
│   ├── analysis.py                   # histograms, accuracy charts, choropleth maps
│   └── map_handler.py                # interactive ipyleaflet point/region selection
└── jupyter_bioacoustic/              # Python package + TypeScript source
    ├── api.py                        # BioacousticAnnotator class
    ├── __init__.py
    ├── package.json
    ├── tsconfig.json
    └── src/
        ├── index.ts                  # plugin entry point
        └── plugin.ts                 # full widget (table + player + form)
```

## Build Tasks

All tasks use [pixi](https://pixi.sh):

| Task | Command | Description |
|---|---|---|
| Setup | `pixi run setup` | Full install: jlpm → tsc → labextension build → pip install → symlink |
| Build | `pixi run build` | Rebuild TypeScript only (after source changes) |
| Lab | `pixi run lab` | Launch JupyterLab |
| Watch | `pixi run watch` | Watch TypeScript and recompile on change |
| Generate data | `pixi run generate-data` | Regenerate `detections-test.csv` |

### Development Workflow

1. Edit TypeScript in `jupyter_bioacoustic/src/plugin.ts`
2. Run `pixi run build`
3. Hard-refresh the browser (`Ctrl+Shift+R` / `Cmd+Shift+R`)

For Python-only changes (e.g. `api.py`), restart the kernel — no build step needed.

## Architecture

### Python → TypeScript Bridge

`BioacousticAnnotator.open()` serializes all configuration into kernel namespace variables:

| Variable | Content |
|---|---|
| `_BA_DATA` | Input DataFrame as JSON (records orientation) |
| `_BA_AUDIO_PATH` | Default audio file path |
| `_BA_AUDIO_COL` | Audio column name |
| `_BA_CATEGORY_PATH` | Categories file path |
| `_BA_OUTPUT` | Output file path |
| `_BA_PREDICTION_COL` | Prediction column name |
| `_BA_DISPLAY_COLS` | Display columns as JSON array |
| `_BA_DATA_COLS` | Data columns as JSON array |
| `_BA_FORM_CONFIG` | Form config as JSON |
| `_BA_CAPTURE` | Capture button label (empty = hidden) |
| `_BA_CAPTURE_DIR` | Capture directory |
| `_BA_DUPLICATE_ENTRIES` | `'true'` or `''` |
| `_BA_INSTANCE` | Reference to the BioacousticAnnotator instance |

Then triggers the widget via `display(Javascript(...))`:
- Default mode: `window._bioacousticApp.commands.execute('bioacoustic:open')`
- Inline mode: `window._bioacousticOpenInline(divId)`

### TypeScript Widget

The `BioacousticWidget` (extends Lumino `Widget`) reads kernel variables on attach via `kernel.requestExecute()` + IOPub listener, then:

1. Parses configuration
2. Builds table columns (`_configureFormForMode`)
3. Builds the dynamic form (`_buildForm`)
4. Loads output file progress (`_loadOutputFileProgress`)
5. Loads reviewed state (`_loadReviewedState`)
6. Renders table and auto-selects first row
7. Loads audio for the selected row

### Audio Processing

For each selected row, a Python snippet runs in the kernel:

1. **Read audio** — `soundfile` seeks to `start_time - buffer` and reads `duration + 2*buffer` seconds (supports local files and S3 via `boto3`)
2. **Generate spectrogram** — numpy FFT → mel filterbank (optional) → matplotlib Agg → base64 PNG
3. **Encode WAV** — `soundfile` writes a WAV segment → base64
4. Returns JSON: `{spec, wav, duration, sample_rate, freq_min, freq_max}`

No full audio files are ever loaded into the browser.

### Form System

The form is built dynamically from the config by `_buildForm()`:

1. Iterates top-level keys in order (preserving output column order)
2. For each form section (`is_valid_form`, `yes_form`, `no_form`, `annotate_form`), iterates elements and calls `_buildInputElement()` or specialized builders
3. Wires up change handlers that update `_formValues` and call `_validateForm()`
4. On submit (`_onVerify`), collects values via `_collectFormValues()` and writes via `_buildOutputCode()`

### Annotation System

Annotation tools use canvas mouse event handlers (`mousedown`, `mousemove`, `mouseup`) to manipulate time/frequency values. The spectrogram rendering pipeline (`_renderFrame`) draws annotation overlays (lines, boxes, handles) on top of the spectrogram image.

Coordinate conversions:
- Time ↔ X: linear mapping using `segLoadStart` and `segDuration`
- Frequency ↔ Y: linear for plain STFT, mel-scale for mel spectrograms, using `freqMin`, `freqMax`, and `sampleRate` returned by Python

## Dependencies

### Python (via pixi)

- `jupyterlab >= 4.0`
- `nodejs >= 18`
- `python >= 3.11`
- `numpy`, `matplotlib`, `pandas`
- `soundfile`, `boto3`, `pyyaml` (pip)

### TypeScript

- `@jupyterlab/application`
- `@jupyterlab/apputils`
- `@jupyterlab/notebook`
- `@lumino/messaging`
- `@lumino/widgets`

### Optional (demo_tools)

- `ipyleaflet` — interactive maps
- `shapely` — polygon point-in-polygon testing
- `seaborn` — analysis charts
- `requests` — fetching GeoJSON data
