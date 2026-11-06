# Annotation Tools

The `annotation` element adds interactive spectrogram tools for marking time positions and frequency-time regions. Without an `annotation` element in the form config, the spectrogram has no click/drag interaction.

![Interactive Spectrogram Tools](assets/tools-annotate.png)

---

## Available Tools

| Tool | Interaction | Fields Used |
|---|---|---|
| `time_select` | Single draggable vertical line | `start_time` |
| `start_end_time_select` | Two draggable vertical lines (constrained — can't cross) | `start_time`, `end_time` |
| `bounding_box` | Click+drag rectangle with individually draggable edges | `start_time`, `end_time`, `min_frequency`, `max_frequency` |
| `multibox` | Draw multiple bounding boxes, each with optional per-box form. Submits one row per box. | `start_time`, `end_time`, `min_frequency`, `max_frequency` + per-box form values |
| `fixed_duration` | Click to place a fixed-length time region. Duration is set in config. | `start_time`, `end_time` |

---

## Configuration

```yaml
- annotation:
    start_time:                    # auto-created if omitted (see defaults below)
      label: start_time
      column: start_time
      source_value: start_time     # init from selected row column
    end_time:                      # auto-created if omitted for tools that need it
      label: end_time
      column: end_time
      source_value: end_time
    min_frequency:                 # auto-created if omitted for bounding_box/multibox
      label: min_frequency
      column: min_frequency
    max_frequency:                 # auto-created if omitted for bounding_box/multibox
      label: max_frequency
      column: max_frequency
    tools:                         # string for one tool, list for dropdown selector
      - start_end_time_select
      - bounding_box
```

### Fields

| Field | Used By | Default Column | Default Label | Description |
|---|---|---|---|---|
| `start_time` | All tools | `start_time` | `start_time` | Time position in seconds. `source_value` defaults to `start_time`. |
| `end_time` | `start_end_time_select`, `bounding_box`, `multibox`, `fixed_duration` | `end_time` | `end_time` | End time in seconds. `source_value` defaults to `end_time`. |
| `min_frequency` | `bounding_box`, `multibox` | `min_frequency` | `min_frequency` | Lower frequency bound in Hz. |
| `max_frequency` | `bounding_box`, `multibox` | `max_frequency` | `max_frequency` | Upper frequency bound in Hz. |

All fields are **auto-created with defaults** when omitted — you only need to specify them if you want custom column names, labels, or source values. A minimal annotation config only needs `tools`:

```yaml
- annotation:
    tools:
      - time_select
      - bounding_box
```

Each field accepts:
- `label` — display label next to the numeric input (defaults to the field name, e.g. `start_time`)
- `column` — output column name (defaults to the field name)
- `source_value` — column from the input row to initialize the value (defaults to `start_time`/`end_time` for time fields, none for frequency fields)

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

Dict-form entries (like `fixed_duration`) can be mixed with string entries:

```yaml
tools:
  - start_end_time_select
  - fixed_duration:
      window: 3
```

---

## Tool Details

### time_select

![Time Select Tool](assets/tools-annotate-time.png)

A single vertical line spanning the full height of the spectrogram. Click anywhere to move it, or drag the handle at the top.

- Visual: blue vertical line with triangular handle
- Writes: `start_time` value to the configured column
- Cursor: changes to `ew-resize` when hovering near the line

### start_end_time_select

![Start/End Time Select Tool](assets/tools-annotate-start_end.png)

Two vertical lines — green for start, pink for end. The lines are constrained so they cannot cross each other. A lightly shaded region appears between them.

- Visual: green line (start) + pink line (end) + shaded region
- Click near a line to grab and drag it
- Click elsewhere to move the nearest line
- Writes: `start_time` and `end_time` values

### fixed_duration

A fixed-length time region centered on the click position. The duration is configured in YAML and optionally editable by the user at runtime.

- Visual: yellow shaded region with green start and pink end lines
- Click on empty space to place a centered region
- Click inside the region and drag to reposition
- Click outside the region to move it to the new position
- Arrow keys nudge the region by 0.05 seconds
- `Delete` / `Backspace` removes the region
- Writes: `start_time` and `end_time` values

#### Configuration

`fixed_duration` is specified as a dict entry in the tools list:

```yaml
# Fixed window — user cannot change the duration
tools:
  - fixed_duration:
      window: 3            # 3-second region, not editable

# Editable window — user can adjust within bounds
tools:
  - fixed_duration:
      initial_window: 3    # starts at 3 seconds, user can edit
      min: 1               # minimum duration (optional)
      max: 15              # maximum duration (optional)
      step: 0.5            # increment step (optional)
```

| Key | Description |
|---|---|
| `window` | Fixed duration in seconds. The user cannot change it. |
| `initial_window` | Starting duration in seconds. The user can adjust it via a numeric input. Mutually exclusive with `window`. |
| `min` | Minimum allowed duration (only used with `initial_window`). |
| `max` | Maximum allowed duration (only used with `initial_window`). |
| `step` | Increment step for the duration input (only used with `initial_window`). |

> **Note:** Specify either `window` or `initial_window`, not both.

### bounding_box

![Tight Annotation Select Tool](assets/tools-annotate-bb.png)

A rectangle defined by time (x-axis) and frequency (y-axis) boundaries. Click and drag to draw a new box. Existing edges can be individually dragged to resize.

- Visual: semi-transparent blue rectangle with corner handles
- Click+drag on empty space to draw a new box (replaces the old one)
- Click+drag near an edge to resize
- Cursor: `ew-resize` near left/right edges, `ns-resize` near top/bottom edges
- Writes: `start_time`, `end_time`, `min_frequency`, `max_frequency`

Frequency values are correctly mapped for both linear STFT and mel spectrograms (mel scale).

---

## Display

All annotation tools show their current values in:
1. **Numeric inputs** in the form — editable, updated in real-time during drag
2. **Signal time display** in the playback bar — shows formatted time and frequency values

Values for all configured fields are always written to the output regardless of which tool is currently active.

---

## Multibox

The `multibox` tool allows drawing multiple bounding boxes on a single spectrogram. Each box is color-coded and can optionally have its own form (e.g. a species select per box). On submit, one output row is written per box.

### Configuration

```yaml
annotation:
  start_time:
    label: start
    column: start_time
    source_value: start_time
  end_time:
    label: end
    column: end_time
    source_value: end_time
  min_frequency:
    label: min freq
    column: min_freq
  max_frequency:
    label: max freq
    column: max_freq
  tools:
    - bounding_box
    - multibox
  form: box_form

dynamic_forms:
  box_form:
    - select:
        label: species
        column: common_name
        required: true
        items:
          path: data/categories.csv
          value: common_name
```

### Interaction

- **Draw** on empty space to create a new box
- **Click** an existing box to select it (highlighted with solid border and corner handles)
- **Drag edges** of the active box to resize
- **Delete** or **Backspace** key removes the active box
- **× button** on each box card in the form also removes it

### Per-tool forms via `annotation.form`

The `annotation.form` key references a section in `dynamic_forms`. Its behavior depends on the active tool:

- **For `multibox`:** each box gets its own instance of the form. Form values are merged with each box's bounds on submit.
- **For all other tools** (`time_select`, `start_end_time_select`, `bounding_box`): a single instance of the form is shown alongside the annotation inputs. Values are included in the output row.

If `form` is omitted, no additional form is shown — only the annotation time/frequency inputs.

Per-box forms support `select` (with `filter_box`, `custom_value`, and `not_available`), `multiselect` (several tags per box, see [Multiple Labels](Configurable-Forms#multiple-labels-multiselect)), `textbox`, `checkbox`, `number`, and display elements (`text`, `break`, `line`).

### Submit behavior

On submit, N rows are written (one per box). Each row contains:
- All main form values (pass_values, fixed_values, selects, textboxes, etc.)
- That box's time/frequency bounds
- That box's per-box form values

Submit is disabled when no boxes have been drawn.
