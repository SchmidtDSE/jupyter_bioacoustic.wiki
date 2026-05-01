# JupyterBioacoustic

_A JupyterLab plugin for reviewing and annotating bioacoustic audio clips._

![JupyterBioacoustic Plugin](assets/app-review.png)

A quick walk through of the application can be found here:  https://ju-b586675d6b2c4e24be4c2592af941afe.ecs.us-west-2.on.aws

## Key Features

- **Clip table** with sorting, GUI for data filtering, pagination, and configurable columns
- **Spectrogram player** with linear/mel STFT, buffer overlays, playback, frequency/time zoom (keyboard shortcuts, drag-to-pan), configurable resolution, and spectrogram capture
- **Annotation tools** for marking time positions and frequency-time bounding boxes directly on the spectrogram
- **Configurable forms** driven entirely by YAML — collect data or validate existing results with selects (conditional sections, filter box, custom values), textboxes, checkboxes, and more
- **Per-row audio** support for datasets with multiple audio files
- **Progress tracking** with session and total counts
- **Duplicate prevention** with visual indicators for already-submitted rows and the ability to delete and redo submissions
- **Output** to CSV, Parquet, or line-delimited JSON with **sync** to S3/GCS (button or programmatic)
- **Audio IO** module for reading, writing, and listing files across local, S3, GCS, and HTTPS backends

## Documentation

- [Getting Started](Getting-Started) — Installation and first usage
- [Configuration](Configuration) — All parameters and config file options
- [Configurable Forms](Configurable-Forms) — YAML form layout reference
- [Annotation Tools](Annotation-Tools) — Spectrogram interaction tools
- [Data Schema](Data-Schema) — Input and output formats
- [API Reference](API-Reference) — `BioacousticAnnotator` class, properties, and methods
- [Audio IO](Audio-IO) — `jupyter_bioacoustic.audio` module reference
- [Demo](Demo) — Running the demo notebooks
- [Development](Development) — Project structure, build tasks, architecture
