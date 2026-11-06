# Configurable Forms

The annotation form is fully driven by a **form config** — a YAML file, JSON file, or Python dict passed via the `form_config` parameter. The same form system can be used for collecting new data (annotation) or for reviewing and validating existing data such as model outputs. When no form config is provided, the widget operates as a player/visualizer with no form section. See [here](#element-reference) for a complete element reference.

---

## Loading a Form Config

```python
# From a YAML file
BioacousticAnnotator(data='detections.csv', audio='test.flac', data_index_column='id',
             form_config='form.yaml').open()

# From a Python dict
BioacousticAnnotator(data='detections.csv', audio='test.flac', data_index_column='id',
             form_config={
                 'select': {'label': 'species', 'column': 'common_name',
                            'items': ['sparrow', 'owl', 'warbler']},
                 'submission_buttons': {'submit': True},
             }).open()

# Embedded in the main config.yaml under a form_config key
BioacousticAnnotator(config='config.yaml').open()
```

Any form needs `data_index_column` — the input column that uniquely identifies each row — or the constructor raises `ValueError`.

If `submission_buttons` is omitted, a default Submit button is added automatically.

---

## Form Structure

A form config is a YAML/JSON object whose top-level keys are **elements** rendered directly in the form (or a `form:` list of them). **Named sections** — arrays of elements shown/hidden based on user selections — go under `dynamic_forms`.

```yaml
title:                             # display element — styled section header
  value: REVIEW CLIP               # text shown in the header
  progress_tracker: true           # show submitted/total count inline

pass_value:                        # data element — copies a value from input to output
  source_column: id                # column to read from the input row
  column: detection_id             # column name written to the output file

select:                            # input element — dropdown menu
  label: Is Valid                  # display label (also used as column name if column omitted)
  column: is_valid                 # output column name
  required: true                   # submit disabled until a value is selected
  items:                           # dropdown options
    - label: 'yes'                 # display text for this option
      value: 'yes'                 # value written to output
    - label: 'no'
      value: 'no'
      form: correction_form        # show the correction_form section when selected

textbox:                           # input element — single-line text input
  label: notes                     # display label and output column name
  column: notes                    # output column name (explicit)

dynamic_forms:                     # named sections — shown/hidden by select item form: keys
  correction_form:
    - select:                      # creates a dropdown (sourced from a file)
        label: verified name
        column: verified_common_name
        items:                     # load options from a file
          path: categories.csv     # file to read
          value: common_name       # column in the file to use as option values
    - select:                      # creates a dropdown (sourced from a list)
        label: verif. confidence
        column: verification_confidence
        items: [low, medium, high] # inline list shorthand

submission_buttons:                # not required: added to give control over which buttons appear at the bottom
  line: true                       # horizontal divider above the buttons
  next:                            # next/skip button (advances without writing)
    label: Skip                    # custom button text
  submit:                          # submit button (writes form values and advances)
    label: Verify                  # custom button text
```

<img src='assets/form-review-yes.png' height='135px' width='590px'>

<img src='assets/form-review-no.png' height='135px' width='590px'>


### Conditional Sections via `form:`

Any select item can include a `form:` key that references a **named section** — a key under `dynamic_forms` whose value is an array of form elements. When that item is selected, the referenced section is shown; sections referenced by other items in the same select are hidden.

```yaml
select:
  label: color
  column: color
  items:
    - label: blue
      form: blue_questions
    - label: green
      form: green_questions
    - label: red
      value: very-red

dynamic_forms:
  blue_questions:
    - textbox:
        label: shade
        column: blue_shade
  green_questions:
    - number:
        label: brightness
        column: green_brightness
        min: 0
        max: 100
```

> Named sections written as top-level keys (outside `dynamic_forms`) still render in the widget, but `validate()` and `jba validate` report them as undefined, so use `dynamic_forms`.

Selecting "blue" shows `blue_questions` and hides `green_questions`. Selecting "red" hides both (it has no `form:` reference). Multiple selects can each reference their own independent sets of sections.

### Annotation Example

The [Annotation Tools](annotation-tools) section gives a detailed example of the different ways to annotate data. Here we give a simple example of a form that collects a species label and annotation markers.

![Start/End time annotation](assets/tools-annotate-start_end.png)

```yaml
title: ANNOTATE CLIP

select:
  label: common_name
  column: common_name
  required: true
  items:
    path: categories.csv
    value: common_name

textbox:
  label: notes
  column: notes

annotation:
  start_time:
    label: start
    column: start_time
    source_value: start_time
  end_time:
    label: end
    column: end_time
    source_value: end_time
  tools: start_end_time_select
```

---

## Element Reference

### Display

Static elements that show information but do not collect input.

| Element | Description |
|---|---|
| `title` | Styled section header. String or `{value, progress_tracker}`. Can appear anywhere. |
| `text` | Displays static or dynamic text. Supports `[[column_name]]` templates. |
| `line` | Inserts a horizontal divider. |
| `break` | Inserts a line break (vertical spacing). |
| `progress_tracker` | Shows session and total progress counts. Reads existing output file on load. |

### User Input

Interactive elements that collect user input and write to output columns.

| Element | Description |
|---|---|
| `annotation` | Interactive spectrogram tools. See [Annotation Tools](Annotation-Tools). |
| `select` | Dropdown menu. Items from an inline list, file, or integer range. Supports `form:` for conditional sections, `filter_box` for search, `custom_value` for user-entered values, and `not_available` for a fallback option. See [Select Items](#select-items). |
| `multiselect` | Several labels ("tags") for one clip or box, e.g. *owl, cat and generator*. Same `items` as `select`; saved as a list, a one-hot vector, or one column per item. See [Multiple Labels (`multiselect`)](#multiple-labels-multiselect). |
| `textbox` | Single-line or multiline text input. Set `multiline: true` for a `<textarea>`. |
| `checkbox` | Single checkbox. Custom `checked_value`/`unchecked_value` (aliases `yes_value`/`no_value`), and `checked_form`/`unchecked_form` to show a named section. |
| `number` | Numeric input with optional `min`, `max`, `step`, `placeholder`. |

### Data

Elements that write values to the output without user interaction.

| Element | Description |
|---|---|
| `pass_value` | Passes a column from the input row to the output. `pass_value: col` (same name) or `{source_column, column}` (rename). |
| `fixed_value` | Writes a constant value to every output row. `{column, value}`. |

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

### Element Examples

#### textbox

```yaml
textbox:
  label: notes
  column: notes

# Multiline textarea
textbox:
  label: description
  column: description
  multiline: true
  default: ''
```

#### checkbox

```yaml
checkbox:
  label: confirmed
  column: is_confirmed

# Custom true/false values (yes_value / no_value also work)
checkbox:
  label: verified
  column: verified
  checked_value: 'verified'
  unchecked_value: 'unverified'
  default: false

# Show a dynamic_forms section when checked
checkbox:
  label: needs follow-up
  column: follow_up
  checked_form: follow_up_form
```

#### number

```yaml
number:
  label: confidence
  column: confidence_override
  min: 0
  max: 1
  step: 0.01
  placeholder: '0.0 - 1.0'
```

#### break / line / text

```yaml
break: true           # line break (vertical spacing)
line: true            # horizontal divider
text: 'Select the species observed in this clip:'
```

These display elements produce no output columns — they are purely visual.

#### Templates with `[[column_name]]`

`text` values and input `label` values support `[[column_name]]` placeholders that resolve to the selected row's column value. This allows dynamic context based on the current clip:

```yaml
text: 'Review detection: [[common_name]] (confidence: [[confidence]])'

textbox:
  label: 'Notes for [[common_name]]'
  column: notes
```

When a row with `common_name='Robin'` and `confidence=0.95` is selected, the text becomes `"Review detection: Robin (confidence: 0.95)"`. Placeholders for missing columns are left as-is. Templates update automatically when navigating between rows.

Use `[[key || default]]` to provide a fallback when a column is missing or empty:

```yaml
text: '[[common_name || Unknown species]] (confidence: [[confidence || n/a]])'
```

#### pass_value

```yaml
# Same column name in input and output
pass_value: id

# Rename: source column → output column
pass_value:
  source_column: id
  column: detection_id
```

#### fixed_value

```yaml
fixed_value:
  column: review_version
  value: '2.0'
```

---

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

### Inline with Form References

```yaml
items:
  - label: 'yes'
    value: 'yes'
    form: yes_section
  - label: 'no'
    value: 'no'
    form: no_section
  - label: 'skip'
    value: 'skip'
```

When an item has `form:`, the value defaults to the label (and vice versa) if only one is provided.

### Default Selection

Prefix a value with `selected::` to mark it as the initially selected option:

```yaml
items:
  - low
  - selected::medium
  - high
```

This also works with the `label`/`value`/`form` format:

```yaml
items:
  - label: 'yes'
    value: 'selected::yes'
    form: yes_section
  - label: 'no'
    value: 'no'
```

The `selected::` prefix is stripped from the displayed value — it only controls which option starts selected.

### `dynamic_forms` Format

Named form sections inside `dynamic_forms` can be an array of elements or a single element dict:

```yaml
# Array format
dynamic_forms:
  my_form:
    - select:
        label: species
        column: common_name
        items: [sparrow, owl]
    - textbox:
        label: notes
        column: notes

# Dict format (single element — auto-wrapped to array)
dynamic_forms:
  my_form:
    select:
      label: species
      column: common_name
      items: [sparrow, owl]
```

### From a Structured File

```yaml
items:
  path: categories.csv
  value: common_name        # column to use as option value
  label: display_name       # column to use as display label (optional, defaults to value)
```

Supported file formats: `.csv`, `.parquet`, `.jsonl`, `.ndjson`, `.yaml`, `.yml`.

### Filter Box, Custom Values, and Not Available

When loading items from a file, three additional options are available:

```yaml
items:
  path: data/categories.csv
  value: common_name
  filter_box: true       # adds a text input to filter options (case-insensitive contains)
  custom_value: true     # shows an "+ Add" button when no exact match, allowing user-entered values
  not_available: true    # prepends a "not-available" fallback option
```

**`filter_box`** adds a text input next to the dropdown. As you type, options that don't contain the filter string (case-insensitive) are hidden. Useful for selects with hundreds of items.

**`custom_value`** (requires `filter_box`) shows an **+ Add** button when the typed filter has no exact match. Clicking it adds the typed text as a new option and selects it.

**`not_available`** prepends a fallback option to the list. Accepts several formats:

```yaml
not_available: true                      # label and value = "not-available"
not_available: 'Unknown Species'         # label and value = "Unknown Species"
not_available:
  label: 'Unknown Species'
  value: unknown                         # label = "Unknown Species", value = "unknown"
```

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

---

## Multiple Labels (`multiselect`)

A `multiselect` tags one clip (or one box) with several labels: *an owl, a cat and a generator*. Pick a label from the dropdown and it becomes a tag below it; click a tag's **×** to remove it.

<img src="assets/multiselect-tags.png" alt="A multiselect with two tags" height="175">

```yaml
form:
  - multiselect:
      label: sources
      column: sources
      required: true
      items:
        path: data/species_counts.N-dse.csv
        value: common_name
        filter_box: true
        custom_value: true
        not_available: {label: Nothing identifiable, value: none}
```

### Options

| Key | Description |
|---|---|
| `label`, `column` | As for every input. `column` is the output column for the `list` and `vector` formats. |
| `items` | The labels to pick from: the same sources as a `select` (inline list, file, range, `filter_box`, `custom_value`, `not_available`). See [Select Items](#select-items). |
| `items.id` | Items from a file only: save this column of the file instead of `value`, e.g. a class index. The tags still show `label` (else `value`). Integer ids are saved as numbers. |
| `required` | At least one tag before Submit is enabled. |
| `min`, `max` | Fewest / most tags. At `max` the dropdown is disabled. |
| `default` | Tags to start with: a value or a list. Items marked `selected::` also start tagged. |
| `source_value` | Start each clip with the tags in this input column (a list, JSON text such as `["Owl", "Cat"]`, delimited text, or a vector for the `vector` format). Useful to pre-fill a model's predictions for review. |
| `output` | How the tags are saved. See below. |

The `not_available` item is exclusive: tagging it removes every other tag, and tagging anything else removes it.

### Output formats

`output.format` chooses how the tags are written. For items *owl, cat, generator* with *owl* and *generator* tagged:

| `format` | Saved as | Options |
|---|---|---|
| `list` (default) | `sources = ["owl", "generator"]` | `delimiter`: save text joined by it instead, e.g. `"owl;generator"` |
| `vector` | `sources = [1, 0, 1]`: one entry per item, in item order | `true_value` / `false_value` (default `1` / `0`), `delimiter` |
| `columns` | `owl = 1, cat = 0, generator = 1`: one column per item | `column_prefix` (default none; `has_` gives `has_owl`), `true_value` / `false_value` (default `1` / `0`) |

```yaml
      output:
        format: columns
        column_prefix: has_
        true_value: 1
        false_value: 0
```

- **Lists** are saved in item order, with custom tags last, so the same set of tags always looks the same. In a CSV a list is JSON text; parquet and JSON Lines outputs store a real list.
- **`vector` and `columns`** have one entry per item, so they need a closed item list: `custom_value` isn't allowed (`validate()` reports it). A `not_available` item is an item too: it is the first entry / column. A `vector` only means something together with its item list, so keep the items file unchanged once annotation starts.
- **Thousands of classes** (e.g. BirdNET's): use `list`, with `items.id` if you want class indices rather than names.

### Dynamic forms on items

As with `select`, an item can name a dynamic form with `form:`. The form shows while that item is tagged, so several tagged items can show several forms. Required fields in a shown form must be filled before Submit is enabled, and the form's values are saved with the row.

```yaml
form:
  - multiselect:
      label: sources
      items:
        - Owl
        - Cat
        - {label: Generator, value: generator, form: noise_form}
dynamic_forms:
  noise_form:
    - select: {label: how loud, column: noise_level, required: true,
               items: [faint, moderate, masks the call]}
    - checkbox: {label: continuous, column: noise_continuous}
```

<img src="assets/multiselect-item-form.png" alt="Tagging Generator shows its form" height="175">

### Tags per box

A `multiselect` also works in a [multibox](Annotation-Tools#multibox) per-box form: each box gets its own tags and is saved as its own row. (Item dynamic forms don't open inside per-box forms, as for `select`.)

### Reading the tags back

```python
import json
out = ba.output(force=True)
out['sources'] = out['sources'].map(json.loads)          # CSV: JSON text -> list
out['sources'].explode().value_counts()                  # one row per tag
out['sources'].str.join('|').str.get_dummies()           # one-hot columns
```

The demo notebook `demo/multilabel-example.ipynb` shows tags saved as names, ids and one-hot columns, tags per box, and tags with every annotation tool. In the [Config Builder](Config-Builder#multiselect), the multiselect card sets all of these options.

---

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

| Button | Action | Default label |
|---|---|---|
| `previous` | Go back to the previous row without writing | `◄` (arrow icon) |
| `next` | Advance to the next row without writing | `►` (arrow icon) |
| `submit` | Write form values and advance | `Submit ✓` |

Each button accepts `true` (all defaults), or a dict with `label` and `icon` keys. Omit any button you don't want. If `submission_buttons` is omitted entirely, a default Submit button is added. Static elements (`line`, `break`, `text`, `title`, `progress_tracker`) may also appear in this section.

---

## Title and Progress Tracker

<img src="assets/tracker.png" height="30px">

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
- `total N/M` — total submitted (from output file + current session) out of input rows
- `session N/M` — appears after first submit in current session
- `accuracy X%` — when accuracy tracking is configured (see below)

### Accuracy Tracking

The progress tracker can optionally display an accuracy percentage computed from the output data. Configure it by passing an object to `progress_tracker`:

```yaml
# Explicit value match — counts rows where is_valid == 'yes'
title:
  value: REVIEW CLIP
  progress_tracker:
    accuracy:
      column: is_valid
      value: 'yes'

# Truthy matching — counts rows where is_valid is truthy
title:
  value: REVIEW CLIP
  progress_tracker:
    accuracy: is_valid

# Shorthand — same as above (column name as string)
title:
  value: REVIEW CLIP
  progress_tracker: is_valid
```

**Truthy values:** `true`, `1`, `"1.0"`, `"yes"`, `"valid"`, `"true"`, and prefixed variants like `"is_valid"`, `"is-true"`, `"is yes"`.

Accuracy is recomputed after each submit/delete by reading the full output file.

---

## Output Column Order

The index column (`output_index_column`, defaulting to the `data_index_column` name) is always written first. After it, the order of elements in the form config determines the column order in the output file. `pass_value` and `fixed_value` elements are included at their position in the config. `**kwargs` from `BioacousticAnnotator()` are appended after all form config elements.
