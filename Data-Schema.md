# Data Schema

## Input Data

Pass either a pandas DataFrame or a file path string to the `data` parameter.

### Required Columns

| Column | Type | Description |
|---|---|---|
| `id` | int | Unique clip / detection ID |
| `start_time` | float | Clip start time (seconds from audio file start) |
| `end_time` | float | Clip end time (seconds) |

All other columns are optional and can be referenced by `prediction_column`, `display_columns`, `data_columns`, `audio_column`, or `source_value` in form elements.

### Supported Input Formats

When `data` is a file path string, the format is inferred from the extension:

| Extension | Format |
|---|---|
| `.csv` | Comma-separated values |
| `.parquet` | Apache Parquet |
| `.jsonl`, `.ndjson` | Line-delimited JSON |

```python
JupyterAudio(data='detections.csv', ...).open()
JupyterAudio(data='detections.parquet', ...).open()
JupyterAudio(data='detections.jsonl', ...).open()
```

![TODO INSERT SCREENSHOT: Example input CSV in a table view](assets/data-input.png)

## Output Data

### Output Formats

Format is inferred from the `output` file extension. Parent directories are created automatically.

| Extension | Format | Notes |
|---|---|---|
| `.csv` | Comma-separated values | Header written on first row |
| `.parquet` | Apache Parquet | Read-concat-write on each append |
| `.jsonl`, `.ndjson`, *(other)* | Line-delimited JSON | One JSON object per line (default) |

```python
JupyterAudio(..., output='reviews.csv').open()
JupyterAudio(..., output='reviews.parquet').open()
JupyterAudio(..., output='reviews.jsonl').open()
JupyterAudio(..., output='results/reviews.csv').open()  # creates results/ dir
```

### Output Columns

Output columns are determined entirely by the form config. Each submit writes one column per form element, using the element's `column` (or `label`) as the column name.

Additional columns come from:
- **`pass_value`** — values from the input row (e.g. passing `id` as `detection_id`)
- **`fixed_value`** — constant values defined in the form config
- **`**kwargs`** — extra keyword arguments passed to `JupyterAudio()`
- **`annotation`** — time and frequency values from annotation tools

Column order in the output matches the order elements appear in the form config. `**kwargs` are appended after all config elements.

### Example Output

For a review form with `pass_value` (id → detection_id), `is_valid_select`, `textbox` (notes), `select` (verified_common_name), `select` (verification_confidence), and `**kwargs` (reviewer_name, review_date):

| detection_id | is_valid | notes | verified_common_name | verification_confidence | reviewer_name | review_date |
|---|---|---|---|---|---|---|
| 42 | yes | Clear call | | | brookie | 20260413 |
| 43 | no | Faint signal | Northern saw-whet owl | high | brookie | 20260413 |

![TODO INSERT SCREENSHOT: Example output CSV showing review results](assets/data-output.png)

## Accessing Data Programmatically

The `JupyterAudio` instance provides direct access to both input and output data:

```python
ja = JupyterAudio(data=df, audio_path='test.flac', output='reviews.csv', form_config='form.yaml')
ja.open()

ja.source       # the input DataFrame passed as data=
ja.output()     # the output file as a DataFrame
```

### Output caching

`ja.output()` lazy-loads the output file and caches the result. The cache is automatically invalidated each time the widget's submit button is pressed, so the next call to `ja.output()` re-reads the file from disk.
