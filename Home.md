# JupyterBioacoustic

_A JupyterLab plugin for reviewing and annotating bioacoustic audio clips._

![JupyterBioacoustic Plugin](assets/app-review.png)

A quick walk through of the application can be found here: https://schmidtdse.github.io/jupyter_bioacoustic/

---

## Features

- **Player / Visualizer** — browse audio clips with interactive spectrograms and other visualizations (linear, mel, log-frequency, or custom)
- **Configurable Forms** — YAML-driven annotation and review forms with selects, textboxes, checkboxes, buttons and toggles, conditional sections, and row / column / grid layouts
- **Keyboard-driven review** — j / k between clips, Tab / arrows through the form, and per-element hot keys
- **Collapsible layout** — collapse the playlist, spectrogram or form to just the row you need
- **Annotation Tools** — time markers, start/end lines, bounding boxes, and multibox (multiple labeled regions per clip)
- **Built-In & Custom Visualizations** — built-in linear and mel spectrograms, log-frequency, bandpass and waveform visualizations. Easily integrate third-party libraries (OpenSoundscape, librosa, SciPy, ...) or write your own
- **Zoom and Capture** — keyboard/mouse zoom, drag-to-pan, zoom-to-selection box, and PNG export
- **Flexible data sources** — CSV, Parquet, SQL (DuckDB), API endpoints. local and remote (`https://`, `s3://`, and `gs://`) support
- **Syncing** — sync local annotation files to remote storage such as S3 and GCS

---

## Documentation

- [Getting Started](Getting-Started) — Installation and first usage
- [Configuration](Configuration) — All parameters and config file options
- [Configurable Forms](Configurable-Forms) — YAML form layout reference
- [Annotation Tools](Annotation-Tools) — Spectrogram interaction tools
- [Audio IO](Audio-IO) — `jupyter_bioacoustic.audio` module reference
- [Data Schema](Data-Schema) — Input and output formats
- [API Reference](API-Reference) — `BioacousticAnnotator` class, properties, and methods
- [Demo](Demo) — Running the demo notebooks
- [Development](Development) — Project structure, build tasks, architecture
