# Getting Started

## Setup 

**Download the extension wheel**

_Note: Future versions of JupyterBioacoustic will be made available via pip and conda. The repo is currently private and requires downloading the wheel directly from github._

The JupyterBioacoustic extension is distributed as a pre-built wheel from the [extension repo releases](https://github.com/SchmidtDSE/dev-jupyter-audio/releases). Download it with `gh` (requires repo access):

> In all the commands below, replace `X.Y.Z` with the most recent [release](https://github.com/SchmidtDSE/dev-jupyter-audio/releases)

```bash
mkdir -p dist # create directory
rm dist/*   # delete any existing wheels

# download wheel from https://github.com/SchmidtDSE/jupyte_bioacoustic -- or -- 
# get latest release from gh-cli (update to latest version number):
gh release download vX.Y.Z --repo SchmidtDSE/dev-jupyter-audio -p "*.whl" -D dist/
```

**Pixi Install**

```toml
# pyproject.toml
...
[tool.pixi.pypi-dependencies]
# Pre-built wheel (committed to this repo):
jupyter-bioacoustic = { path = "dist/jupyter_bioacoustic-X.Y.Z-py3-none-any.whl" }
```

**Pip Install**

```bash
pip install dist/jupyter_bioacoustic-X.Y.Z-py3-none-any.whl
```


**Updates**

For updates, simply repeat these steps using the desired release (`vX.Y.Z`). 


## Quick Start

**LAUNCH JUPYTER LAB**
```bash
pixi run lab     # launches JupyterLab
```

**LAUNCH APP**
```python
from jupyter_bioacoustic import BioacousticAnnotator

ja = BioacousticAnnotator(data='detections.csv', audio='recording.flac')

ja.open()       # open the application
ja.source       # the input data as a DataFrame
ja.output()     # the output file as a DataFrame (cached, reloads after each submit)
```

---

# Running Demo Notebooks

This repo comes with a number of notebooks containing example use cases and configurations. To run the demos launch jupyter lab using the `demo` or `demo-oss` pixi-environment:

```bash
# includes addititional requirements required by opensoundscapes
pixi run -e demo-oss lab

# if not running opensoundscapes
pixi run -e demo lab
```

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

## Next Steps

- [Configuration](Configuration) — Full parameter reference and config file format
- [Configurable Forms](Configurable-Forms) — Build custom review and annotation forms
- [Annotation Tools](Annotation-Tools) — Interactive spectrogram marking tools
