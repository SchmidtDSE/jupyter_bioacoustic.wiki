# Configurable Forms

The review/annotation form is fully driven by a **form config** — a YAML file, JSON file, or Python dict passed via the `form_config` parameter. When no form config is provided, the widget operates as a visualizer/player with no form section.

## Loading a Form Config

```python
# From a YAML file
JupyterAudio(data='detections.csv', audio='test.flac',
             form_config='form-review.yaml').open()

# From a Python dict
JupyterAudio(data='detections.csv', audio='test.flac',
             form_config={
                 'is_valid_form': [{'is_valid_select': True}],
                 'submission_buttons': {'submit': True},
             }).open()

# Embedded in the main config.yaml under a form_config key
JupyterAudio(config='config.yaml').open()
```

## Form Types

There are two form types, determined by which top-level key is present:

| Form type | Key | Widget title |
|---|---|---|
| **Review** | `is_valid_form` | Bioacoustic Reviewer |
| **Annotate** | `annotate_form` | Bioacoustic Annotator |

## Review Form Structure

A review form may contain up to four sections:

```yaml
title:
  value: REVIEW CLIP
  progress_tracker: true

pass_value:
  source_column: id
  column: detection_id

is_valid_form:                   # always visible; must contain one is_valid_select
  - is_valid_select: true
  - textbox:
      label: notes
      column: notes
  - annotation:
      start_time:
        label: signal start
        column: signal_start_time
        source_value: start_time
      tools: time_select

yes_form:                        # shown only when is_valid = yes (optional)
  - ...

no_form:                         # shown only when is_valid = no (optional)
  - select:
      label: verified name
      column: verified_common_name
      items:
        path: categories.csv
        value: common_name
  - select:
      label: verif. confidence
      column: verification_confidence
      items: [low, medium, high]

submission_buttons:
  line: true
  next:
    label: Skip
  submit:
    label: Verify
```

![Review form with is_valid_select, notes, and annotation tool](assets/form-review-yes.png)

![Review form with no_form section expanded after selecting "no"](assets/form-review-no.png)

## Annotation Form Structure

![Time Annotation tools](assets/tools-annotate.png)

```yaml
title: ANNOTATE CLIP

annotate_form:                   # always visible
  - select:
      label: common_name
      column: common_name
      items:
        path: categories.csv
        value: common_name
  - select:
      label: confidence
      column: confidence
      items: [low, medium, high]
  - textbox:
      label: notes
      column: notes
  - annotation:
      start_time:
        label: start
        column: start_time
        source_value: start_time
      end_time:
        label: end
        column: end_time
        source_value: end_time
      tools: start_end_time_select

submission_buttons:
  line: true
  next:
    label: Skip
  submit:
    label: Submit
```

![Time Annotation tools: Start/End Time](assets/tools-annotate-start_end.png)
![Time Annotation tools: Bounding Box](assets/tools-annotate-bb.png)


## Element Reference

### Input Elements

| Element | Description |
|---|---|
| `textbox` | Single-line or multiline text input. Set `multiline: true` for a `<textarea>`. |
| `select` | Dropdown menu. Items from an inline list, file, or integer range. See [Select Items](#select-items). |
| `checkbox` | Single checkbox. Custom `yes_value`/`no_value` supported. |
| `number` | Numeric input with optional `min`, `max`, `step`, `placeholder`. |
| `is_valid_select` | Special yes/no dropdown for review mode. Required by default. Controls `yes_form`/`no_form` visibility. |
| `annotation` | Interactive spectrogram tools. See [Annotation Tools](Annotation-Tools). |

### Data Elements

| Element | Description |
|---|---|
| `pass_value` | Passes a column from the input row to the output. `pass_value: col` (same name) or `{source_column, column}` (rename). |
| `fixed_value` | Writes a constant value to every output row. `{column, value}`. |

### Display Elements

| Element | Description |
|---|---|
| `title` | Styled section header. String or `{value, progress_tracker}`. Can appear anywhere. |
| `progress_tracker` | Shows session and total progress counts. For review forms, includes accuracy percentage. Reads existing output file on load. |
| `break` | Inserts a line break. |
| `line` | Inserts a horizontal divider. |
| `text` | Displays static text. |

### Common Fields

All input elements share these optional fields:

```yaml
label: 'Label Text'         # display label; used as column name if column is omitted
column: 'output_col_name'   # column written to output file (defaults to label)
default: null               # initial value (overridden by source_value if provided)
required: false             # if true, submit button is disabled until value is set
source_value: 'col_name'    # pre-populate from this column of the selected input row
width: null                 # optional CSS width (int = px, string = CSS value)
```

> **Note:** When `column` is omitted, the `label` string is used as the output column name. Specify `column` explicitly if your label contains spaces or special characters.

## Select Items

The `items` field on a `select` element supports several formats:

### Inline List

```yaml
items: [low, medium, high]
```

### Inline with Custom Labels

```yaml
items:
  - low: Low confidence
  - medium: Medium confidence
  - high: High confidence
```

### From a Structured File

```yaml
items:
  path: categories.csv
  value: common_name        # column to use as option value
  label: display_name       # column to use as display label (optional, defaults to value)
```

Supported file formats: `.csv`, `.parquet`, `.jsonl`, `.ndjson`, `.yaml`, `.yml`.

### From a Plain Text File

One value per line, or `value, label` per line (comma-separated):

```yaml
items: species.txt
```

### Integer Range

```yaml
items:
  min: 1      # default 0
  max: 5      # required
  step: 1     # default 1
```

## is_valid_select

The `is_valid_select` element is a special dropdown tied to the review workflow. It must appear exactly once inside `is_valid_form`. When the user selects yes/no, the corresponding `yes_form`/`no_form` section is shown or hidden.

**Simplest form** (defaults to yes/no labels and `is_valid` output column):

```yaml
- is_valid_select: true
```

**Custom yes/no strings:**

```yaml
- is_valid_select:
    yes: confirmed
    no: rejected
```

**Custom labels, values, and column:**

```yaml
- is_valid_select:
    column: valid_flag
    yes:
      label: 'Yes, correct'
      value: 1
    no:
      label: 'No, wrong'
      value: 0
```

## Submission Buttons

`submission_buttons` is a mapping with three button types:

```yaml
submission_buttons:
  previous: true             # go back without writing
  next:
    label: Skip              # go forward without writing
    icon: true               # show arrow icon (default true)
  submit:
    label: Verify            # write form values and advance
    icon: true               # show checkmark icon (default true)
```

Shorthand `true` uses all defaults. Omit any button you don't want. Static elements (`line`, `break`, `text`, `title`, `progress_tracker`) may also appear in this section.

## Title and Progress Tracker

![Progress tracker showing session and total counts inline with title](assets/tracker.png)

The `title` element can be a simple string or include an inline progress tracker:

```yaml
# Simple string
title: REVIEW CLIP

# With progress tracker
title:
  value: REVIEW CLIP
  progress_tracker: true

# Standalone progress tracker (no title text)
progress_tracker: true
```

The progress tracker shows:
- `total N/M` — total reviewed (from output file + current session) out of input rows
- `session N/M` — appears after first submit in current session
- `accuracy N%` — appears only for review forms (has `is_valid_select`)

## Output Column Order

The order of elements in the form config determines the column order in the output file. `pass_value` and `fixed_value` elements are included at their position in the config. `**kwargs` from `JupyterAudio()` are appended after all form config elements.

## Complete Examples

See `CONFIG_FORMS.md` in the repository for the full specification with all options and additional examples.
