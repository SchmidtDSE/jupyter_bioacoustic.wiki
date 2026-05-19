# Configuration Migration Guide: v0.5.x to v0.6.x

This guide covers the breaking changes introduced in v0.6.0 and how to migrate your configuration files from v0.5.x to v0.6.x+.

---

## Overview of Breaking Changes

### Major Changes in v0.6.0
1. **Projects introduced** - New project file system for organizing configurations
2. **Form structure changed** - `form_config.form` changed from single element to array
3. **Dynamic forms restructured** - `dynamic_forms` changed from dict to array format
4. **Config Builder added** - GUI-based configuration management system
5. **Directory structure** - New `/annotator_config/` organization with subdirectories

### Additional Changes in v0.6.1-v0.6.8
1. **Description section added** (v0.6.1)
2. **Dynamic forms as dicts** restored as option (v0.6.2)
3. **Capture height parameter** (v0.6.4)
4. **Form config as list** option added (post-v0.6.0)

---

## 1. Form Structure Changes

### Old Format (v0.5.x)
In v0.5.x, `form_config.form` could be a single element:

```yaml
form_config:
  form:
    select:
      label: Is Valid
      column: is_valid
      items:
        - label: 'yes'
          value: 'yes'
        - label: 'no'
          value: 'no'
          form: correction_form
```

### New Format (v0.6.x)
In v0.6.x, `form_config.form` must be an array (even for single elements):

```yaml
form_config:
  form:
  - select:  # Note the dash - this is now an array item
      label: Is Valid
      column: is_valid
      items:
      - label: 'yes'
        value: 'yes'
      - label: 'no'
        value: 'no'
        form: correction_form
```

**Migration Pattern**: Add a dash (`-`) before your form element to make it an array item.

---

## 2. Dynamic Forms Structure Changes

### Old Format (v0.5.x)
Dynamic forms were defined as a dict with form names as keys:

```yaml
form_config:
  dynamic_forms:
    correction_form:  # Form name as dict key
    - select:
        label: verified name
        column: verified_common_name
        items:
          path: data/categories.csv
          value: common_name
    not_sure_form:   # Another form name as dict key
    - textbox:
        label: uncertainty notes
        column: uncertainty_notes
```

### New Format (v0.6.x)
Dynamic forms changed to an array structure (though dict format was restored as an option in v0.6.2):

```yaml
form_config:
  dynamic_forms:
  - name: correction_form  # Form name as a property
    elements:
    - select:
        label: verified name
        column: verified_common_name
        items:
          path: data/categories.csv
          value: common_name
  - name: not_sure_form
    elements:
    - textbox:
        label: uncertainty notes
        column: uncertainty_notes
```

**Note**: As of v0.6.2, both dict and array formats are supported for `dynamic_forms`.

---

## 3. Projects System (New in v0.6.0)

### Old Format (v0.5.x)
All parameters passed directly to `BioacousticAnnotator`:

```python
ba = BioacousticAnnotator(
    data='data/annotations.csv',
    audio='audio/',
    config='config/review.yaml',
    output='outputs/reviewed.csv'
)
```

### New Format (v0.6.x)
Project files allow cleaner organization:

**Project file** (`projects/my_project.yaml`):
```yaml
project_name: Bird Review Project
config: config/review.yaml
data:
  path: data/annotations.csv
audio:
  path: audio/
output:
  path: outputs/reviewed.csv
```

**Python code**:
```python
ba = BioacousticAnnotator(
    project='projects/my_project.yaml'
)
```

---

## 4. Directory Structure Changes

### Old Structure (v0.5.x)
```
demo/
├── config/
│   └── review.yaml
├── forms/
│   └── review_form.yaml
└── data/
    └── annotations.csv
```

### New Structure (v0.6.x)
```
demo/
├── annotator_config/
│   ├── projects/       # Project definitions
│   │   └── review.yaml
│   ├── config/         # Main configurations
│   │   └── review.yaml
│   └── forms/          # Form configurations
│       └── review_form.yaml
├── config/             # Standalone configs (non-project)
└── data/
```

---

## 5. Complete Migration Example

### Old v0.5.x Configuration

```yaml
# config/review_v5.yaml
data:
  columns:
  - common_name
  - confidence
  - audio_path
audio:
  column: audio_path
ident_column: common_name
form_config:
  form:
    select:
      label: Is Valid
      column: is_valid
      required: true
      items:
      - label: 'yes'
        value: 'yes'
      - label: 'no'
        value: 'no'
        form: correction_form
  dynamic_forms:
    correction_form:
    - select:
        label: verified name
        column: verified_common_name
        items:
          path: data/categories.csv
          value: common_name
    - textbox:
        label: notes
        column: not_valid_notes
```

### Migrated v0.6.x Configuration

```yaml
# config/review_v6.yaml
data:
  columns:
  - common_name
  - confidence
  - audio_path
audio:
  column: audio_path
ident_column: common_name
form_config:
  form:
  - select:  # Changed: Now an array item
      label: Is Valid
      column: is_valid
      required: true
      items:
      - label: 'yes'
        value: 'yes'
      - label: 'no'
        value: 'no'
        form: correction_form
  dynamic_forms:  # Note: Dict format still works in v0.6.2+
    correction_form:
    - select:
        label: verified name
        column: verified_common_name
        items:
          path: data/categories.csv
          value: common_name
    - textbox:
        label: notes
        column: not_valid_notes
```

---

## 6. New Features to Consider

### Description Section (v0.6.1+)
```yaml
description:
  title: Review Pipeline
  text: Review model predictions and correct errors
  open: false  # Collapsed by default
```

### Capture Height (v0.6.4+)
```yaml
capture: Export PNG
capture_height: 400  # New: Control export image height
```

### Form Config as List (v0.6.x+)
Form config can now be a simple list instead of nested under `form`:

```yaml
form_config:
- select:  # Direct list, no 'form:' wrapper needed
    label: species
    column: species
- textbox:
    label: notes
    column: notes
```

---

## Migration Checklist

- [ ] Add dash (`-`) to make `form_config.form` an array
- [ ] Check `dynamic_forms` structure (dict format still works in v0.6.2+)
- [ ] Consider using project files for better organization
- [ ] Update directory structure if using Config Builder
- [ ] Test conditional forms still work with `form:` references
- [ ] Add `capture_height` if using capture functionality
- [ ] Consider adding `description` section for better UX

---

## Backwards Compatibility Notes

1. **Dynamic forms**: As of v0.6.2, the old dict format for `dynamic_forms` is supported again
2. **Direct parameters**: You can still pass parameters directly instead of using project files
3. **Config builder**: Optional - you can continue maintaining YAML files manually

---

## Common Migration Issues

### Issue 1: Form not appearing
**Cause**: `form_config.form` not converted to array
**Fix**: Add dash before first form element

### Issue 2: Dynamic forms not showing
**Cause**: Using old dict keys without array structure
**Fix**: Either use array format with `name:` property or ensure you're on v0.6.2+ for dict support

### Issue 3: Config file not found
**Cause**: Path changes with new directory structure
**Fix**: Update paths to match new `/annotator_config/` structure or use absolute paths

---

## Resources

- [Configuration Reference](Configuration)
- [Configurable Forms](Configurable-Forms)
- [Projects and Launcher](Projects-and-Launcher)
- [Release Notes v0.6.0](https://github.com/SchmidtDSE/jupyter_bioacoustic/releases/tag/v0.6.0)