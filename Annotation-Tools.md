# Annotation Tools

The `annotation` element adds interactive spectrogram tools for marking time positions and frequency-time regions. Without an `annotation` element in the form config, the spectrogram has no click/drag interaction.

## Available Tools

| Tool | Interaction | Fields Used |
|---|---|---|
| `time_select` | Single draggable vertical line | `start_time` |
| `start_end_time_select` | Two draggable vertical lines (constrained — can't cross) | `start_time`, `end_time` |
| `bounding_box` | Click+drag rectangle with individually draggable edges | `start_time`, `end_time`, `min_frequency`, `max_frequency` |

## Configuration

```yaml
- annotation:
    start_time:                    # required for all tools
      label: Start
      column: start_time
      source_value: start_time     # init from selected row column
    end_time:                      # required for start_end_time_select, bounding_box
      label: End
      column: end_time
      source_value: end_time
    min_frequency:                 # required for bounding_box
      label: Min freq
      column: min_freq
    max_frequency:                 # required for bounding_box
      label: Max freq
      column: max_freq
    tools:                         # string for one tool, list for dropdown selector
      - start_end_time_select
      - bounding_box
```

### Fields

| Field | Required For | Description |
|---|---|---|
| `start_time` | All tools | Time position in seconds. `source_value` initializes from the selected input row. |
| `end_time` | `start_end_time_select`, `bounding_box` | End time in seconds. |
| `min_frequency` | `bounding_box` | Lower frequency bound in Hz. |
| `max_frequency` | `bounding_box` | Upper frequency bound in Hz. |

Each field accepts:
- `label` — display label next to the numeric input
- `column` — output column name (defaults to label)
- `source_value` — column from the input row to initialize the value

### Tool Selection

When `tools` is a **string**, that tool is used directly with no dropdown:

```yaml
tools: time_select
```

When `tools` is a **list**, a dropdown appears in the form to switch between tools:

```yaml
tools:
  - time_select
  - start_end_time_select
  - bounding_box
```

![TODO INSERT SCREENSHOT: Tool selector dropdown in the form](assets/annotation-tool-selector.png)

## Tool Details

### time_select

A single vertical line spanning the full height of the spectrogram. Click anywhere to move it, or drag the handle at the top.

- Visual: blue vertical line with triangular handle
- Writes: `start_time` value to the configured column
- Cursor: changes to `ew-resize` when hovering near the line

![TODO INSERT SCREENSHOT: time_select tool showing a single vertical line on the spectrogram](assets/annotation-time-select.png)

### start_end_time_select

Two vertical lines — green for start, pink for end. The lines are constrained so they cannot cross each other. A lightly shaded region appears between them.

- Visual: green line (start) + pink line (end) + shaded region
- Click near a line to grab and drag it
- Click elsewhere to move the nearest line
- Writes: `start_time` and `end_time` values

![TODO INSERT SCREENSHOT: start_end_time_select showing two colored lines with shaded region](assets/annotation-start-end.png)

### bounding_box

A rectangle defined by time (x-axis) and frequency (y-axis) boundaries. Click and drag to draw a new box. Existing edges can be individually dragged to resize.

- Visual: semi-transparent blue rectangle with corner handles
- Click+drag on empty space to draw a new box (replaces the old one)
- Click+drag near an edge to resize
- Cursor: `ew-resize` near left/right edges, `ns-resize` near top/bottom edges
- Writes: `start_time`, `end_time`, `min_frequency`, `max_frequency`

Frequency values are correctly mapped for both plain STFT (linear) and mel spectrograms (mel scale).

![TODO INSERT SCREENSHOT: bounding_box showing a rectangle with corner handles](assets/annotation-bounding-box.png)

## Display

All annotation tools show their current values in:
1. **Numeric inputs** in the form — editable, updated in real-time during drag
2. **Signal time display** in the playback bar — shows formatted time and frequency values

Values for all configured fields are always written to the output regardless of which tool is currently active.
