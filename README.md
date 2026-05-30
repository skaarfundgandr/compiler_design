# compiler-design

[![Python](https://img.shields.io/badge/python-%3E%3D3.14-blue)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)](notebooks/)

Interactive Jupyter notebooks for a **compiler design** course — covering bottom-up parsing, LR(0) item construction, and SLR(1) parsing tables.

## Contents

| Notebook | Description |
|---|---|
| [`notebooks/lr_0.ipynb`](notebooks/lr_0.ipynb) | LR(0) parser: LR(0) items, CLOSURE, GOTO, canonical collection, ACTION/GOTO tables, shift-reduce parsing, and SLR(1) extension |

## Quick Start

```bash
# Create virtual environment
uv venv

# Activate it
source .venv/bin/activate   # Linux/macOS
.venv\Scripts\activate      # Windows

# Install dependencies
uv sync

# Launch Jupyter
jupyter notebook notebooks/lr_0.ipynb
```

## Prerequisites

- Python >= 3.14
- [uv](https://docs.astral.sh/uv/) (recommended) or pip

## License

MIT — see [LICENSE](LICENSE).
