# Getting Started

---

## Install

```bash
pip install jupyter-bioacoustic
```

or with pixi

```toml
# pyproject.toml
...
[tool.pixi.pypi-dependencies]
jupyter-bioacoustic = "*"
```

---

## Quick Start

**LAUNCH JUPYTER LAB**

> Spectrograms are sent as base64 images over the kernel's IOPub channel, which can exceed Jupyter's default 1 MB/s rate limit. Use `jba lab` which sets the rate limit automatically, or launch manually with `jupyter lab --ServerApp.iopub_data_rate_limit=1e10` (or set `c.ServerApp.iopub_data_rate_limit = 1e10` in `jupyter_lab_config.py`).

```bash
jba lab
```

**LAUNCH APP**
```python
from jupyter_bioacoustic import BioacousticAnnotator

ba = BioacousticAnnotator(data='detections.csv', audio='recording.flac')

ba.open()       # open the application
ba.source       # the input data as a DataFrame
ba.output()     # the output file as a DataFrame (cached, reloads after each submit)
```

---

# Running Demo Notebooks

This repo comes with a number of notebooks containing example use cases and configurations. To run the demos launch from the `demo/` directory using the `demo` pixi environment:

```bash
cd demo
pixi run -e demo jba lab
```

Or with pip:

```bash
pip install -e ".[demo]"
cd demo
jba lab
```

---

## Download Audio

JupyterBioacoustic works with both local and remote audio files. To test local files with the demo notebooks you will need to include a file (`demo/audio/test-default.flac`).

To download an example file run one of the commands below.

> **This is a large file. It will likely take multiple minutes to download.** 

**With AWS CLI (faster)**

```bash
mkdir -p audio
aws s3 cp s3://dse-soundhub/public/audio/dev/20230522_200000.flac audio/test-default.flac --no-sign-request
wait
```

**With curl**

```bash
mkdir -p audio
curl -o audio/test-default.flac https://dse-soundhub.s3.us-west-2.amazonaws.com/public/audio/dev/20230522_200000.flac
```

---

## Next Steps

- [Configuration](Configuration) — Full parameter reference and config file format
- [Projects and Launcher](Projects-and-Launcher) — Project files, save/load, and the no-code launcher tile
- [Configurable Forms](Configurable-Forms) — Build custom review and annotation forms
- [Annotation Tools](Annotation-Tools) — Interactive spectrogram marking tools
