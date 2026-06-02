# Development

---

## Setup

```bash
git clone https://github.com/SchmidtDSE/jupyter_bioacoustic.git
cd jupyter_bioacoustic
pixi run setup   # install deps, build TypeScript, register extension
jba lab           # launch JupyterLab
```

> `jba lab` sets the IOPub data rate limit automatically. If not using the CLI, launch with `jupyter lab --ServerApp.iopub_data_rate_limit=1e10` (or set `c.ServerApp.iopub_data_rate_limit = 1e10` in `jupyter_lab_config.py`). Spectrograms are sent as base64 images over the kernel's IOPub channel, which can exceed Jupyter's default 1 MB/s rate limit.

---

## Publishing a Release

After TypeScript or Python changes:

```bash
# 1. Bump version in pyproject.toml and jupyter_bioacoustic/package.json

# 2. Production build (clean, compile, build labextension, re-link)
pixi run build-release

# 3a. Verify the extension registers
ls jupyter_bioacoustic/labextension/package.json
# 3b. Confirm extension loads, then close
pixi run jba lab

# 4. Commit everything (source changes + rebuilt labextension)
git add -A
git commit -m "v0.8.6: index columns, config-builder rework, validate() + config props"

# 5. Build the wheel (requires the `dev` pixi environment)
rm -rf dist/ build/ *.egg-info
pixi run -e dev python -m build --wheel
ls dist/*.whl

# 6. Tag and push
git tag v0.8.6
git push origin main v0.8.6

# 7. Create GitHub release with the wheel attached
gh release create v0.8.6 dist/jupyter_bioacoustic-0.8.6-py3-none-any.whl \
    --title "v0.8.6" --notes "$(cat <<'EOF'
* new features
    - configurable index columns: `data_index_column` and `output_index_column` replace the hardcoded `id` for row matching, sorting, capture filenames, and duplicate detection; `data_index_column` is required only when a form is configured (player-only views need no index)
    - `BioacousticAnnotator.validate()` — validate a config from the notebook with the same checks as `jba validate` and the config builder's Validate button
    - new config accessors: `ba.project` / `ba.config` / `ba.form` (the respective config-file dicts, or `None`) and `ba.configuration` (the fully resolved single dict, form inlined)
    - config-builder setup rework: new two-mode Setup section (create / load) replacing the Project section, plus a dedicated Description section and an output-path field
    - config-builder: output settings can split across the project and config files via index_column routing
    - multibox per-box selects support `custom_value` / "Add" entries
    - config-builder text fallbacks: column fields (index, audio, display_columns, from-file value/label) accept free text when data isn't loaded, with Enter-to-reload; added "Reload YAML" button + reload confirmation
* bug fixes
    - validation now runs against the fully resolved configuration, so a notebook `data=` argument overriding a config with a nested `data.index_column` no longer raises a false "data_index_column required" error
    - api: resolve `index_column` from nested config `data`/`output` dicts when kwargs override the raw data, and preserve nested data config for validation
    - config-builder: output path now updates the YAML preview; "Open Annotator" button hidden until a project is configured
* cleanup/refactor/other improvements
    - `ba.config` now returns the config-file contents (or `None`); use `ba.configuration` for the fully merged/resolved config
    - documented ffmpeg as a recommended prerequisite for partial downloads (README, wiki, myst, demo) and added it to the demo pixi environment
    - inline doc labels: (required)/(defaults to) tags, teal required-field labels, rename "Duplicate" → "Rename"
    - removed FormPreview.ts / ProjectSection.ts (superseded by the setup rework)
EOF
)"

# 8. Publish to PyPI
pixi run -e dev python -m twine upload dist/*.whl
```

> **Important:** The build step (2) regenerates `jupyter_bioacoustic/labextension/`, which is tracked in git. Always rebuild _before_ committing so the wheel and the tagged commit contain the same JS bundle.

> **Checklist:**
> - Bump version in both `pyproject.toml` and `jupyter_bioacoustic/package.json`
> - Verify `jupyter_bioacoustic/labextension/package.json` exists after build
> - Clean build artifacts before building (`rm -rf dist/ build/ *.egg-info`)
> - Update the wheel filename in downstream `pyproject.toml` files if the version changed

---

## Debug Mode

Set `JBA_DEBUG_MODE` to enable file-based debug logging across all Python modules.

### Launch

The easiest way is the `-d` / `--debug` flag on `jba lab`:

```bash
jba lab -d                        # logs to ./jba_debug.log
jba lab -d /tmp/my_debug.log      # logs to /tmp/my_debug.log (creates parents)
```

Or set the environment variables directly:

```bash
JBA_DEBUG_MODE=1 jupyter lab
```

Logs are written to `jba_debug.log` in the working directory. Override the location with `JBA_LOG_DIR` and `JBA_LOG_FILE`:

```bash
JBA_DEBUG_MODE=1 JBA_LOG_DIR=/tmp jupyter lab
# → logs to /tmp/jba_debug.log

JBA_DEBUG_MODE=1 JBA_LOG_DIR=/tmp JBA_LOG_FILE=custom.log jupyter lab
# → logs to /tmp/custom.log
```

A confirmation message is printed to stderr on startup:
```
[JBA] Debug mode enabled. Logs → /path/to/jba_debug.log
```

### What it logs

| Module | Logged events |
|---|---|
| `api` | Data loading (file/URL/SQL/API), audio resolution, config parsing, output sync, project save |
| `audio.io` | Read/write dispatch, backend selection |
| `audio.io_local` | Local file seeks and segment reads |
| `audio.io_aws` | S3 byte-range requests, write, list_files |
| `audio.io_gcs` | GCS blob reads, writes, list_files |
| `audio.io_https` | HTTPS downloads, partial byte-range requests, fallback warnings |
| `audio._shared` | FLAC header parsing, partial read pipeline |
| `config_builder.core` | Section updates, save/load, validation, YAML parsing, column reads |

All modules log at `DEBUG` level for routine operations (reads, lookups) and `INFO` for writes (saves, syncs). Warnings surface issues like missing files or parse failures.

---

## Testing

### Running Tests

```bash
# pixi run ts and py tests
pixi run tests

#  or TypeScript (jest + ts-jest)
cd jupyter_bioacoustic && pnpm test && cd ..

# Python (pytest)
pixi run -e test pytest tests/ -v
```

### Test Environments

| Stack | Runner | Config | Location |
|---|---|---|---|
| TypeScript | jest + ts-jest | `jupyter_bioacoustic/jest.config.js` | `jupyter_bioacoustic/src/__tests__/` |
| Python | pytest | `pyproject.toml [tool.pytest]` | `tests/` |

TypeScript tests run in Node (no DOM or Jupyter kernel). They verify that Python code-generation functions produce correct output strings.

Python tests use the `test` pixi feature (`pixi run -e test`), which adds `pytest` to the base environment. Tests that exercise audio helpers also require `soundfile` and `matplotlib` (already in the default dependencies).

### Adding Tests

- **TypeScript**: Add `*.test.ts` files under `jupyter_bioacoustic/src/__tests__/`. Tests should import from the source modules and verify the generated Python code strings contain expected fragments.
- **Python**: Add `test_*.py` files under `tests/`. Use `pytest` fixtures like `tmp_path` for file I/O tests. Import directly from `jupyter_bioacoustic.*` submodules.
- Focus on **pure logic** — functions that don't need a Jupyter kernel, DOM, or network access. The codebase separates kernel-dependent code (e.g. `setup()`, `open()`) from testable logic (e.g. parsing, validation, serialization).
- When adding a new feature, include tests and update `TESTING_PREP.md` in the project notes.

### Current Coverage

| Area | Test File | What's Covered |
|---|---|---|
| Data type detection, secrets, file reading, audio type, project merging | `tests/test_api.py` | `_detect_data_type`, `_detect_audio_type`, `_resolve_secrets`, `_read_data`, `_merge_project_over_config` |
| Audio handler dispatch, cache paths, FLAC headers | `tests/test_audio.py` | `io._handler`, `cache_path`, `parse_flac_header` |
| Config builder paths, YAML prep, get/merge, validation, sections, file ops | `tests/test_config_builder.py` | `_ensure_ext`, `_prep_for_yaml`, `_resolve_path`, `ConfigBuilder.*` |
| Mono conversion, dB normalization, WAV encoding, mel filterbank, freq scale, output row CRUD, select item loading, PNG save | `tests/test_kernel_helpers.py` | `_to_mono`, `_normalize_db`, `_encode_wav`, `_mel_filterbank`, `_resolve_freq_scale`, `count/read/write/delete_output_row`, `load_select_items`, `save_png` |
| STFT, spectrogram, mel transform | `tests/test_visualizations.py` | `_stft`, `spectrogram`, `mel` |
| Utility functions | `src/__tests__/util.test.ts` | `fmtTime`, `escPy`, `parseAccuracyConfig`, `isTruthyValue` |
| Config validation, session_args filtering | `tests/test_validation.py` | `validate_config`, `_filter_session_args` |
| Python code generators | `src/__tests__/python.test.ts` | All `python.ts` and `config_builder/python.ts` exports |

---

## Project Structure

```
jupyter_bioacoustic/
├── pyproject.toml                       # build config + pixi task/env definitions
├── myst.yml                             # MyST documentation site config
├── myst/                                # MyST documentation sections
├── demo/                                # demo notebooks, data, and configs
├── assets/                              # images for documentation
└── jupyter_bioacoustic/                 # Python package + TypeScript source
    ├── py files: BioacousticAnnotator API and kernel helpers
    ├── audio/                           # audio I/O: local, S3, GCS, HTTPS, partial download
    ├── config_builder/                  # config builder backend: core, validation, notebook template
    ├── utils/                           # spectrogram rendering and visualization functions
    └── src/                             # TypeScript source
        ├── ts files: plugin entry, widget orchestrator, kernel bridge, styles, types, utilities
        ├── sections/                    # annotator UI: clip table, player, form panel, info card
        └── config_builder/              # config builder UI: panel, file browser, YAML editor, docs
            └── sections/               # builder sections: project, data, audio, output, app, form
```

---

## Build Tasks

All tasks use [pixi](https://pixi.sh):

| Task | Command | Description |
|---|---|---|
| Setup | `pixi run setup` | Full install: jlpm → tsc → labextension build → pip install → symlink |
| Build | `pixi run build` | Rebuild TypeScript only (after source changes) |
| Lab | `jba lab` | Launch JupyterLab (sets IOPub rate limit) |
| Watch | `pixi run watch` | Watch TypeScript and recompile on change |
| Build (release) | `pixi run build-release` | Production build: clean, compile (no source maps), build labextension, re-link |
| MyST | `pixi run -e mystmd myst start` | Launch MyST documentation site |

### Development Workflow

1. Edit TypeScript in `jupyter_bioacoustic/src/`
2. Run `pixi run build`
3. Hard-refresh the browser (`Ctrl+Shift+R` / `Cmd+Shift+R`)

For Python-only changes (e.g. `api.py`, `utils/`), restart the kernel — no build step needed.

---

## Architecture

### Python → TypeScript Bridge

`BioacousticAnnotator.open()` serializes all configuration into kernel namespace variables:

| Variable | Content |
|---|---|
| `_BA_DATA` | Input DataFrame as JSON (records orientation) |
| `_BA_AUDIO` | Audio config dict as JSON (type, value, prefix, suffix, fallback, secrets) |
| `_BA_OUTPUT` | Output file path |
| `_BA_INFO_CARD_TITLE` | Info card title template |
| `_BA_APP_TITLE` | Widget title |
| `_BA_INFO_CARD_TEXT` | Info card text template |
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
2. **Generate spectrogram** — for built-in types (`linear`, `mel`): numpy STFT → optional mel filterbank → base64 PNG via `render_png()`. For custom visualizations: calls the registered Python function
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

---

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
| `test` | Test runner (adds pytest) |
| `dev` | Development tools (adds build/lint tooling) |
