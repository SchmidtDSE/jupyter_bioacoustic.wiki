# JupyterBioacoustic

_A JupyterLab plugin for reviewing and annotating bioacoustic audio clips._

![JupyterBioacoustic Plugin](assets/screenshot.png)

Browse a table of audio clips, play each one with a spectrogram, and optionally record verification decisions or annotations — all without leaving the notebook. The form layout is fully configurable via YAML; without a form config the widget is a pure visualizer/player.

## Key Features

- **Clip table** with sorting, filtering, pagination, and configurable columns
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
- [Development](Development) — Project structure, build tasks, architecture

---

# TODO

## SCREENSHOT INSERTS

- Quick-Start.md

    - [ ] Widget opened in split-right panel mode with a spectrogram loaded and form visible
    - [ ] Widget embedded inline below a notebook cell
    - [ ] Notebook cell showing `JupyterAudio(...).open()` with the widget appearing below

- Configuration.md

    - [ ] Example YAML config file open in an editor alongside the running widget
    - [ ] Widget showing per-row audio files with different filenames in the audio_path column
    - [ ] Capture button in the player controls bar
    - [ ] Save dialog prompt with auto-generated filename
    - [ ] View mode dropdown (pending/reviewed/all) with refresh button in filter bar

- Configurable-Forms.md

    - [ ] Review form with is_valid_select, notes, and annotation tool visible
    - [ ] Review form showing no_form section expanded after selecting "no"
    - [ ] Annotation form with species dropdown and annotation tools
    - [ ] Progress tracker showing session and total counts inline with title
    - [ ] Form with multiple element types visible (select, textbox, checkbox, number)

- Annotation-Tools.md

    - [ ] time_select tool: single vertical line on spectrogram with handle at top
    - [ ] start_end_time_select tool: two colored vertical lines (green start, pink end) with shaded region between
    - [ ] bounding_box tool: rectangle drawn on spectrogram with corner handles
    - [ ] Tool selector dropdown in the form when multiple tools are configured

- Data-Schema.md

    - [ ] Example input CSV open in a table view
    - [ ] Example output CSV showing review results

- API-Reference.md

    - [ ] Notebook cell showing `ja.source` and `ja.output()` with DataFrames displayed
    - [ ] View mode dropdown showing pending/reviewed/all with refresh button
    - [ ] Reviewed row in the table showing faded/green styling
    - [ ] Read-only review result view with "Delete this review" button
