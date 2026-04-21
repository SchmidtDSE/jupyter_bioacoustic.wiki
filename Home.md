# JupyterBioacoustic

_A JupyterLab plugin for reviewing and annotating bioacoustic audio clips._

![JupyterBioacoustic Plugin](assets/app-review.png)

Browse a table of audio clips, play each one with a spectrogram, and optionally record verification decisions or annotations — all without leaving the notebook. The form layout is fully configurable via YAML; without a form config the widget is a pure visualizer/player.

## Key Features

- **Clip table** with sorting, GUI filter builder (column/operator/value dropdowns + filter chips), pagination, and configurable columns
- **Spectrogram player** with mel/plain STFT, buffer overlays, playback, and spectrogram capture
- **Annotation tools** for marking time positions and frequency-time bounding boxes directly on the spectrogram
- **Configurable forms** driven entirely by YAML — build review or annotation workflows with any combination of inputs
- **Per-row audio** support for datasets with multiple audio files
- **Progress tracking** with session and total counts, including review accuracy
- **Duplicate prevention** with visual indicators for already-reviewed rows and the ability to delete and redo reviews
- **Output** to CSV, Parquet, or line-delimited JSON

## Documentation

- [Quick Start](Quick-Start) — Installation and first usage
- [Configuration](Configuration) — All parameters and config file options
- [Configurable Forms](Configurable-Forms) — YAML form layout reference
- [Annotation Tools](Annotation-Tools) — Spectrogram interaction tools
- [Data Schema](Data-Schema) — Input and output formats
- [API Reference](API-Reference) — `JupyterAudio` class, properties, and methods
- [Demo](Demo) — Running the demo notebooks
- [Development](Development) — Project structure, build tasks, architecture
