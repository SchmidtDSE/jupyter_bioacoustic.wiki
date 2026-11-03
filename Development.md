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

# 2. Production build + wheel — MUST be one pixi invocation. `build-wheel`
#    rebuilds the prod labextension and builds the wheel back-to-back so the
#    dev-env editable reinstall can't clobber a stale bundle into the wheel.
pixi run -e dev build-wheel
ls dist/*.whl

# 2b. VERIFY the wheel's labextension is intact (its `load` bundle is actually
#     inside the wheel). Do NOT proceed past a failure here.
pixi run -e dev python -c "import zipfile,glob,json; z=zipfile.ZipFile(glob.glob('dist/*.whl')[0]); pj=[n for n in z.namelist() if n.endswith('jupyter-bioacoustic/package.json')][0]; d=json.loads(z.read(pj)); load=d['jupyterlab']['_build']['load']; assert any(n.endswith(load) for n in z.namelist()), f'BROKEN: {load} missing from wheel'; print('wheel OK:', d['version'], load)"

# 3a. Verify the extension registers
ls jupyter_bioacoustic/labextension/package.json
# 3b. Confirm extension loads, then close
pixi run jba lab

# 4. Commit the source changes + rebuilt labextension. Not `git add -A`: the tree
#    usually holds untracked files (.jupyter/, demo outputs, scratch configs).
git add -u
git add jupyter_bioacoustic/labextension    # plus any new source files, by path
git status                                  # check nothing unexpected is staged
git commit -m "v0.9.3: desktop installer (macOS/Windows downloads)"

# 5. Tag and push
git tag v0.9.3
git push origin main v0.9.3

# 5b. Build the desktop installer downloads (unsigned). ONLY needed when installer/
#     changed since the last release — otherwise the existing release assets keep working,
#     because the app pulls jupyter-bioacoustic from PyPI within the >=0.9,<1.0 constraint
#     (a plain plugin release needs no new zips). Runs on macOS; fetches the pinned pixi
#     per platform; needs librsvg + imagemagick for the icons.
rm -rf installer/dist                        # clear stale zips so only fresh builds attach
brew install librsvg imagemagick             # one-time
bash installer/icon/make-icons.sh            # AppIcon.icns/.ico + tray.png
bash installer/macos/make-dist.sh            # → installer/dist/JupyterBioacoustic-macos-{arm64,x86_64}.zip
bash installer/windows/make-dist-win.sh      # → installer/dist/JupyterBioacoustic-windows-x86_64.zip
ls installer/dist/*.zip
# Signed .pkg / Windows .exe come from CI (installer/ci/build-installers.yml), not from here.

# 6. Create the GitHub release with the wheel + installer downloads attached
gh release create v0.9.3 \
    dist/jupyter_bioacoustic-0.9.3-py3-none-any.whl \
    installer/dist/JupyterBioacoustic-macos-arm64.zip \
    installer/dist/JupyterBioacoustic-macos-x86_64.zip \
    installer/dist/JupyterBioacoustic-windows-x86_64.zip \
    --title "v0.9.3" --notes "$(cat <<'EOF'
Adds a **desktop installer** — download, double-click, and get the annotator in your browser with no terminal, pip, or pixi. The pip package is unchanged from 0.9.2 (version bump only); everything new lives in the downloadable app.

* new features
    - Desktop app for macOS (Apple Silicon + Intel) and Windows: a menu-bar / system-tray launcher that starts JupyterLab and opens it in your browser. Grab a `.zip` from the assets below.
    - Tray menu: Open in Browser, Check for Updates…, Change Start Folder…, Shut Down When Idle (Never / 1h / 8h / 1d / 3d / 1 week / Custom), Reuse Running App, and Uninstall…
    - First run shows an install splash; afterward the app keeps itself current through PyPI within its version constraint (no reinstall needed for ordinary plugin updates).
* notes
    - Downloads are **unsigned** for now — macOS: right-click → Open; Windows: SmartScreen → More info → Run anyway. Signed `.pkg` / `.exe` will follow via CI.
    - The Windows `.zip` is an early test build (not yet validated end-to-end on Windows).
    - Uninstalling (tray → Uninstall… or the terminal steps in the docs) removes only the app and its downloaded environment; your notebooks and data are left intact.

Install options (pip / pixi / desktop): see [Getting Started](https://github.com/SchmidtDSE/jupyter_bioacoustic/wiki/Getting-Started).
EOF
)"

# 7. Publish to PyPI
pixi run -e dev python -m twine upload dist/*.whl
```

> **Important:** Build the wheel only via `pixi run -e dev build-wheel` (step 2), never as a separate `pixi run -e dev python -m build`. The prod labextension build and the wheel build **must** share one pixi invocation — a second activation triggers a pip editable reinstall that clobbers a stale labextension into the wheel. The 2b check exists to catch exactly that; never tag/upload a wheel that fails it.

> **Checklist:**
> - Bump version in both `pyproject.toml` and `jupyter_bioacoustic/package.json`
> - Build + wheel in one shot: `pixi run -e dev build-wheel`
> - Run the **2b** wheel-integrity check; do not tag/upload on failure
> - Verify `jupyter_bioacoustic/labextension/package.json` exists after build
> - Update the wheel filename in downstream `pyproject.toml` files if the version changed
> - If `installer/` changed since the last release: rebuild the desktop zips (step 5b) and attach them to the release (the wheel-only path is fine for plain plugin releases)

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
# everything CI runs (see below)
pixi run -e test lint                            # ruff: PEP 8 (100 cols), docstrings, type hints
pixi run typecheck                               # tsc --noEmit
pixi run tests                                   # jest, then pytest

# or one stack at a time
cd jupyter_bioacoustic && jlpm test && cd ..     # TypeScript (jest + ts-jest)
pixi run -e test pytest tests/ -v                # Python (pytest)
```

### Continuous Integration

`.github/workflows/tests.yml` runs on pushes to `main` and on pull requests: install JS deps → `pixi run -e test lint` → `pixi run typecheck` → jest → pytest. Actions are pinned by commit SHA (checked by the `zizmor` workflow), so update the SHA and its version comment together when bumping one.

### Test Environments

| Stack | Runner | Config | Location |
|---|---|---|---|
| TypeScript | jest + ts-jest | `jupyter_bioacoustic/jest.config.js` | `jupyter_bioacoustic/src/__tests__/` |
| Python | pytest | defaults (no `[tool.pytest]` table) | `tests/` |
| Lint | ruff | `pyproject.toml [tool.ruff]` | whole repo |

TypeScript tests run in Node by default. Tests that need a DOM opt in with a `/** @jest-environment jsdom */` docblock (jest-environment-jsdom is a dev dependency).

Python tests use the `test` pixi feature (`pixi run -e test`), which adds `pytest` and `ruff` to the base environment.

### Adding Tests

- **TypeScript**: Add `*.test.ts` files under `jupyter_bioacoustic/src/__tests__/`.
- **Python**: Add `test_*.py` files under `tests/`. Use `pytest` fixtures like `tmp_path` for file I/O tests. Import directly from `jupyter_bioacoustic.*` submodules.
- Focus on **pure logic** — functions that don't need a Jupyter kernel or network access. The codebase separates kernel-dependent code (e.g. `setup()`, `open()`) from testable logic (e.g. parsing, validation, serialization).
- New features need tests.

### Current Coverage

| Test File | What's Covered |
|---|---|
| `tests/test_api.py` | `BioacousticAnnotator` construction, precedence (args > project > config > defaults), project-over-config merge, index columns, output/sync settings, properties, misspelled-kwarg warning |
| `tests/test_config.py` | `_config.py`: loading config files, index columns kept inside `data`/`output` |
| `tests/test_data_sources.py` | `_data_sources.py`: data type detection, file/URL/SQL/API loading, secrets |
| `tests/test_audio_sources.py` | `_audio_sources.py`: audio type detection, audio dict normalization, SQL/API audio lookup |
| `tests/test_audio.py` | `audio/`: handler dispatch, cache paths, FLAC/WAV headers and partial (byte-range) reads, fallback to full download |
| `tests/test_kernel_helpers.py` | `_kernel_helpers.py`: mono/dB/WAV helpers, output row CRUD, concurrent-writer locking, select item loading, PNG save |
| `tests/test_visualizations.py` | `utils/visualizations.py`: STFT, spectrogram, mel, `render_png`, `normalize_db` |
| `tests/test_validation.py` | `_validation.py`: `validate_config`; `session_args` filtering |
| `tests/test_templates.py` | `config_builder/templates.py` and `ConfigBuilder` template methods |
| `tests/test_config_builder.py` | `config_builder/core.py`: paths, YAML prep, get/merge, sections, file ops |
| `tests/test_config_builder_files.py` | `config_builder/files.py` |
| `tests/test_notebook.py` | `config_builder/notebook.py` |
| `tests/test_summary.py` | `config_builder/summary.py` |
| `tests/test_cli.py` | `jba` CLI commands |
| `tests/test_logging.py` | debug logging setup |
| `tests/test_develop.py` | `develop.py` labextension linking |
| `tests/test_installer_launcher.py` | desktop launcher (`installer/launcher/jba_launcher.py`) |
| `src/__tests__/*.test.ts` | 30 files: Python code generators (`python.ts`, `config_builder/python.ts`), kernel bridge, form panel build/submit/defaults, clip table, player geometry and annotation tools, config builder state/sections/serialization/save flow, utilities |

---

## Project Structure

```
jupyter_bioacoustic/
├── pyproject.toml                       # build config, ruff config, pixi tasks/envs
├── develop.py                           # links the built labextension into Jupyter data dirs
├── myst.yml, myst/                      # MyST documentation site
├── demo/                                # demo notebooks, data, and configs
├── assets/                              # images for documentation
├── tests/                               # pytest suite
├── installer/                           # desktop app (macOS .app / Windows zip) — see installer/README.md
├── .github/workflows/                   # tests.yml (CI), deploy.yml (docs), zizmor.yml
└── jupyter_bioacoustic/                 # Python package + TypeScript source
    ├── api.py                           # BioacousticAnnotator
    ├── _config.py                       # config/project file loading + merge, CONFIG_PARAMS
    ├── _data_sources.py                 # data loading: file, URL, SQL, API, secrets
    ├── _audio_sources.py                # audio source detection + SQL/API lookup
    ├── _templates.py                    # [[...]] template resolution
    ├── _validation.py                   # validate_config (shared by validate(), CLI, builder)
    ├── _kernel_helpers.py               # functions the widget calls in the kernel (output I/O, rendering)
    ├── cli.py                           # jba command
    ├── audio/                           # audio I/O: io.py dispatch + io_local/aws/gcs/https
    │   ├── _partial.py                  #   FLAC/WAV byte-range readers
    │   └── _shared.py                   #   cache, read_segment_remote (cache → partial → full download)
    ├── config_builder/                  # builder backend: core, files, summary, templates, notebook
    ├── utils/visualizations.py          # built-in visualizations, render_png, plot
    ├── labextension/                    # built extension (tracked; rebuilt for releases)
    └── src/                             # TypeScript source
        ├── plugin.ts, index.ts          # JupyterLab plugins
        ├── BioacousticWidget.ts         # annotator widget orchestrator
        ├── kernel.ts, python.ts         # kernel bridge + generated Python
        ├── dialogs/, modal.ts           # launcher/project picker dialogs, modal helper
        ├── sections/                    # annotator UI: clip table, player*, form panel, info card, description
        │   └── form/                    #   form panel pieces: inputs, select items, multibox cards, progress
        └── config_builder/              # builder UI: ConfigPanel + builderKernel, builderState,
            │                            #   builderSections, saveFlow, panelChrome, statusLine, ...
            └── sections/                # builder sections: setup, data, audio, output, app, form, description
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
| Wheel | `pixi run -e dev build-wheel` | Production labextension + wheel in one invocation (see [Publishing a Release](#publishing-a-release)) |
| Relink | `pixi run relink` | Re-link the built labextension (`develop.py`; also runs on pixi activation) |
| Tests | `pixi run tests` | jest, then pytest |
| Typecheck | `pixi run typecheck` | `tsc --noEmit` |
| Lint | `pixi run -e test lint` | `ruff check` |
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
3. Instantiates the section components (plus `DescriptionPanel` when a `description` is set):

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

For remote audio (`s3://`, `https://`, `gs://`), `audio.read_segment` reads only the clip's bytes from FLAC and WAV files (`audio/_partial.py`), and falls back to downloading the whole file into the cache when the format can't be range-read or the range read fails. Set `partial_download=False` to always download.

### Form System

`FormPanel.ts` builds forms dynamically from the config:

1. Writes the index column first, then iterates top-level keys in declaration order (preserving output column order)
2. For each element, calls the appropriate builder (select, textbox, checkbox, number, annotation, pass_value, fixed_value, title, etc.)
3. Wires change handlers that update internal state and call validation
4. Handles conditional sections (`dynamic_forms`) via `form:` references on select items and `checked_form`/`unchecked_form` on checkboxes
5. On submit, collects all values and writes to the output file via kernel execution
6. Manages duplicate entry state (matching output rows to input rows, delete functionality)

### Annotation System

`Player.ts` handles annotation tools via canvas mouse events:

- **Coordinate mapping**: Time ↔ X (linear), Frequency ↔ Y (depends on `freq_scale`: linear, mel, or log)
- **Tools**: `fixed_duration`, `time_select`, `start_end_time_select`, `bounding_box`, `multibox`
- **Rendering**: `_renderFrame()` composites the spectrogram image, buffer overlays, playhead, and annotation overlays on each animation frame
- **Multibox**: maintains an array of boxes, each with optional per-box form values

---

## Dependencies

### Python (core)

- `jupyterlab >= 4.0`
- `python >= 3.11`
- `numpy`, `matplotlib`, `pandas`
- `soundfile`, `pyyaml`, `click`
- `boto3` — S3 access
- `requests` — URL/API data loading and `https://` audio (not listed directly; always installed with JupyterLab)

### Python (optional)

- `google-cloud-storage` — `gs://` access (`pip install "jupyter-bioacoustic[gcs]"`)
- `duckdb` — SQL queries for data loading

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
| `test` | Tests and lint (adds pytest, ruff) |
| `dev` | Release tooling (adds build, twine) |
| `demo-oss` | `demo` plus the OSS (OpenSoundscape) feature |
