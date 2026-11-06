# Data Schema

---

## Input Data

Pass either a pandas DataFrame or a file path string to the `data` parameter.

### Required Columns

| Column | Type | Description |
|---|---|---|
| `start_time` | float | Clip start time (seconds from audio file start) |
| `end_time` | float | Clip end time (seconds) |

These column names can be overridden with `data_start_time` and `data_end_time`. Alternatively, use `data_duration` (column name or fixed number) to compute `end_time` from `start_time + duration`. See [Configuration — Time Columns](Configuration#time-columns).

### Index Column (required with a form)

| Column | Type | Description |
|---|---|---|
| *(e.g.)* `id` | int/str | Unique clip / detection ID. Name it with `data_index_column` (or `data.index_column`). **Required whenever a form is configured**; a player-only view without a form doesn't need one. It links each output row back to its input row and drives duplicate-entry matching. |

All other columns are optional and can be referenced by `display_columns`, `info_card_title`/`info_card_text` templates, `audio` (column mode), or `source_value` in form elements.

### Supported Input Formats

When `data` is a file path string, the format is inferred from the extension:

| Extension | Format |
|---|---|
| `.csv` | Comma-separated values |
| `.parquet` | Apache Parquet |
| `.jsonl`, `.ndjson` | Line-delimited JSON |
| `.json` | A JSON document (records), or line-delimited JSON |

```python
BioacousticAnnotator(data='detections.csv', ...).open()
BioacousticAnnotator(data='detections.parquet', ...).open()
BioacousticAnnotator(data='detections.jsonl', ...).open()
```

---

## Output Data

### Output Formats

Format is inferred from the `output` file extension. Parent directories are created automatically.

| Extension | Format | Notes |
|---|---|---|
| `.csv` | Comma-separated values | Header written on first row |
| `.parquet` | Apache Parquet | Read-concat-write on each append |
| `.jsonl`, `.ndjson`, *(other)* | Line-delimited JSON | One JSON object per line (default) |

```python
BioacousticAnnotator(..., output='reviews.csv').open()
BioacousticAnnotator(..., output='reviews.parquet').open()
BioacousticAnnotator(..., output='reviews.jsonl').open()
BioacousticAnnotator(..., output='results/reviews.csv').open()  # creates results/ dir
```

### Output Columns

The first output column is always the index column: the input row's `data_index_column` value, written under the name `output_index_column` (which defaults to the `data_index_column` name). The rest are determined by the form config. Each submit writes one column per form element, using the element's `column` (or `label`) as the column name.

Additional columns come from:
- **`pass_value`** — values from the input row (e.g. passing `id` as `detection_id`)
- **`fixed_value`** — constant values defined in the form config
- **`**kwargs`** — extra keyword arguments passed to `BioacousticAnnotator()`
- **`annotation`** — time and frequency values from annotation tools
- **`multiselect`** — one column holding a list of tags or a one-hot vector, or one column per item with `format: columns`. In a CSV a list is JSON text (`["owl", "cat"]`). See [Multiple Labels](Configurable-Forms#multiple-labels-multiselect).

After the index column, column order matches the order elements appear in the form config. `**kwargs` are appended after all config elements.

### Example Output

For a review form with `data_index_column='id'`, `output_index_column='detection_id'`, `is_valid_select`, `textbox` (notes), `select` (verified_common_name), `select` (verification_confidence), and `**kwargs` (reviewer_name, review_date):

| detection_id | is_valid | notes | verified_common_name | verification_confidence | reviewer_name | review_date |
|---|---|---|---|---|---|---|
| 42 | yes | Clear call | | | brookie | 20260413 |
| 43 | no | Faint signal | Northern saw-whet owl | high | brookie | 20260413 |

---

## Accessing Data Programmatically

The `BioacousticAnnotator` instance provides direct access to both input and output data:

```python
ja = BioacousticAnnotator(data=df, audio='test.flac', data_index_column='id',
                          output='reviews.csv', form_config='form.yaml')
ja.open()

ja.source              # the input DataFrame passed as data=
ja.output()            # the output file as a DataFrame (cached)
ja.output(force=True)  # force re-read from disk
```

### Output caching

`ja.output()` lazy-loads the output file and caches the result. The cache is automatically invalidated each time the widget's submit button is pressed, so the next call to `ja.output()` re-reads the file from disk. Pass `force=True` to bypass the cache and re-read at any time.
