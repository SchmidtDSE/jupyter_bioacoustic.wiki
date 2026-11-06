# Config Builder

The **Config Builder** is a graphical, no-code editor for the YAML files that drive the annotator. It writes the same project / config / form files documented in [Configuration](Configuration), [Configurable Forms](Configurable-Forms), and [Projects and Launcher](Projects-and-Launcher) — so anything you build here can also be hand-written, and vice-versa.

---

## Opening the Config Builder

Three ways in, all no-code:

- **Launcher tile** — click the **Bioacoustic Annotator** tile in the JupyterLab launcher (under "Other"), then pick **Config Builder** in the chooser dialog (the chooser also offers *Notebook* and *Annotator*).
- **Command palette** — run **"Bioacoustic Config Builder"** (`bioacoustic:open-config-builder`).
- **From Python** — embed it in a notebook output cell:

  ```python
  from jupyter_bioacoustic import ConfigBuilder
  ConfigBuilder().open()
  ```

The builder opens with a working-directory label in its header — all file paths you enter are resolved relative to it. Use the folder button next to the label to change it.

---

## Layout

| Area | What it does |
|---|---|
| **Left pane** | The editing sections (Setup, Configuration Files, Data, Audio, Output, App, Form, Description) as collapsible cards. |
| **Right pane** | Live preview — toggles between **Docs** (field help) and **YAML** (the three generated files in tabs). The YAML is editable: edit + **Apply** writes your changes back into the builder. |
| **Bottom bar** | **Validate**, **Save Configuration Files**, **Open Annotator** (or **Save & Open Annotator** when there are unsaved changes), **Dismiss**. |

Editing any field updates the YAML preview and the config summary immediately.

---

## Setup

The **Setup** section is how you start. It has three tabs:

- **Create New** — name your project; the builder fills in default file paths
  (`annotator_config/projects/<slug>.yaml`, `…/config/<slug>.yaml`, `…/forms/<slug>.yaml`).
- **Create from Template** — start from a curated, partially-filled config (see [below](#create-from-template)).
- **Load Existing** — open an existing project / config / form file; the builder auto-detects the file type, follows any `config:` / `form_config:` references, and populates every section.

---

## Configuration Files

The **Configuration Files** section manages the three files a project is built from:

| File | Holds |
|---|---|
| **Project** | The complete, self-contained spec (the file the launcher opens). |
| **Config** | Reusable base settings that multiple projects can share. |
| **Form** | The annotation form definition. |

For each file you can:

- **Enable / disable** it with the checkbox (a disabled file isn't written).
- **Linked** — keep the three filenames in sync with the project name.
- **Duplicate / Rename** — unlock the paths to save under new filenames. Saving then **creates copies** of the existing files, leaving the originals untouched — your chance to start a new config from an existing one.
- **Lock** 🔒 — see [File locking](#file-locking).

### File locking

Each file has a **lock** button (left of its checkbox). When a file is locked:

1. It is **skipped when you save** — its on-disk contents are left untouched.
2. Every field that would **write to that file is disabled**, with a small padlock marking why.

This lets you edit one file while guaranteeing another is left exactly as it is — useful when several projects share a locked base `config` or `form` file. While any file is locked, the per-section **target** dropdowns are frozen (changing a target could move fields into or out of a locked file).

---

## The config sections

Each section edits one slice of the configuration:

| Section | Edits |
|---|---|
| **Data** | The clip source — `source_type` + `value`, index column, start/end-time columns, duration, secrets. |
| **Audio** | Per-clip audio — `source_type` + `value`, prefix/suffix/fallback, secrets. |
| **Output** | Where annotations are written — path, index column, sync uri + button, recursive, secrets. |
| **App** | Widget/layout — display columns, info card, buffer, capture, panel heights. |
| **Form** | The annotation form (elements, tools, select items, multiselects, dynamic forms). See [Configurable Forms](Configurable-Forms). |
| **Description** | An optional markdown description panel. |

### Target routing

Each section header has a **target** dropdown that decides which file its settings land in:

- **Project** — write everything to the project file.
- **Config** — write everything to the config file.
- **Split** — distribute keys across both: the *source* keys (`value`/`source_type`/paths/secrets, and output `path`/sync) go to the **project** file, while the *interpretation* keys (index column, time columns, `prefix`/`suffix`, etc.) go to the **config** file.
- **Form** — (Form/Description) write to the form file.

Defaults: Data / Audio / Output → **Split**, App → **Config**, Form → **Form**. This is what lets the same UI emit one combined project file or up to three reusable files.

---

### Multiselect

**+ multiselect** in the Form section adds a [multiselect](Configurable-Forms#multiple-labels-multiselect) card. Below the label, **Output** sets how the tags are saved, and only that format's fields are shown:

- **list**: the output **column** (required; it follows the label until you edit it) and an optional **delimiter**. Blank saves a list `["a", "b"]`; a delimiter such as `;` saves the text `"a;b"`.

  <img src="assets/builder-multiselect-list.png" alt="Multiselect card, list format" height="175">

- **vector**: the same, plus **true_value** / **false_value** (default `1` / `0`): a one-hot list such as `[1, 0, 1]`.

  <img src="assets/builder-multiselect-vector.png" alt="Multiselect card, vector format" height="175">

- **columns**: no output column (there is one column per item), an optional **column_prefix** (default none) and **true_value** / **false_value**.

  <img src="assets/builder-multiselect-columns.png" alt="Multiselect card, columns format" height="175">

Then come **required**, **min tags** / **max tags**, and the same items source as a select. Items read *from file* also offer an **id column**: save that column (e.g. a class index) while the tags show the names. An item added with a **form** shows that dynamic form while it is tagged.

## Data & Audio sources

Both Data and Audio use the **`source_type` + `value`** model (see [Configuration › Data Sources](Configuration#data-sources)).

### Auto-detected source type

Type or paste into the **value** field and the **source type** follows automatically: a value with a remote scheme (`https://`, `s3://`, `gs://`, …) selects **url** (or **url/uri** for audio); anything else selects **path**. A deliberate `sql` / `api` (data) or `column` (audio) choice is left untouched.

### Remote Load (Data)

When the data source is a URL/URI (including `s3://` / `gs://`), the builder **auto-loads the file's columns** so the index/time-column dropdowns populate — no Browse needed. A green ✓ / red ✗ next to the value shows whether the load succeeded; it retries automatically when you add secrets. `sql` / `api` sources use an explicit **Load** button (so a query isn't run on every keystroke).

### Validate (Audio)

For a URL/URI audio source, a **Validate** button confirms the remote file is reachable and reports its sample rate (and, for FLAC, duration — read from the file header without needing ffmpeg). A ✓ / ✗ shows the result.

---

## Create from Template

The **Create from Template** tab starts you from a curated config and asks only for the deployment-specific bits (file paths and the column names that depend on them).

Shipped templates: **annotate**, **review_detections**, **quick_validate** (derived from the [demo](Demo) projects).

1. Pick a template — its description renders, along with a **scope** selector, a **name** box, and an input form.
2. The **scope** (project / config / form) chooses which files the template fills and saves.
3. Fill the inputs. Required fields are marked in the builder's teal/green; widgets are inferred from each field's role — a file path gets a **Browse** button, a column name gets a **dropdown** populated from the file you chose.
4. **Save** — the builder validates, prompts on overwrite, writes the files, and collapses Setup. Reopen Setup to see the saved (greyed-out) form with an **Edit** button.

---

## Validate, Save, Open

- **Validate** — runs the same checks as [`ba.validate()`](API-Reference#validate) and `jba validate`, so all three report identical errors and warnings.
- **Save Configuration Files** — validates, prompts before overwriting, and writes every enabled (and unlocked) file.
- **Open Annotator** — launches the annotator on the saved project in the same kernel. When there are unsaved changes the button reads **Save & Open Annotator** and saves first.

---

## See also

- [Configuration](Configuration) — the full config-file schema the builder writes.
- [Configurable Forms](Configurable-Forms) — the form definition the **Form** section builds.
- [Projects and Launcher](Projects-and-Launcher) — opening saved projects with no code.
- [CLI](CLI) — `jba validate` / `jba list` / `jba describe` for the same files from the terminal.
