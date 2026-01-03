# Jupyter Lab Learning Environment

A portable, reproducible Jupyter Lab environment for data analysis and scientific computing using `uv` for dependency management.

## Overview

This repository demonstrates best practices for creating portable Jupyter notebook environments that can be easily reproduced on any machine. It uses [uv](https://github.com/astral-sh/uv), a fast Python package manager, to ensure consistent dependency resolution.

## Quick Start

### Prerequisites

- Python 3.10 or higher
- [uv](https://github.com/astral-sh/uv) package manager

### Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd jupyter-lab-learning
```

2. Install uv (if not already installed):
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

3. Sync dependencies and create the virtual environment:
```bash
uv sync
```

This command reads `pyproject.toml` and creates a `.venv` directory with all dependencies installed.

### Running Jupyter Lab

Start Jupyter Lab using uv:
```bash
uv run jupyter lab
```

This automatically activates the virtual environment and launches Jupyter Lab in your browser.

## Project Structure

```
jupyter-lab-learning/
├── notebooks/              # Jupyter notebooks
│   └── mandelbrot_demo.ipynb  # Demo: Mandelbrot set visualization
├── pyproject.toml         # Project dependencies and metadata
├── .venv/                 # Virtual environment (created by uv sync)
├── .python-version        # Python version specification
└── README.md             # This file
```

## Adding New Dependencies

To add a new Python package:

```bash
uv add <package-name>
```

Examples:
```bash
uv add pandas          # Add pandas for data analysis
uv add scikit-learn    # Add scikit-learn for machine learning
uv add seaborn         # Add seaborn for statistical visualization
```

This automatically:
- Installs the package in your virtual environment
- Updates `pyproject.toml` with the new dependency
- Ensures reproducibility for others cloning the repo

## Development Dependencies

To add development-only dependencies (testing, linting, etc.):

```bash
uv add --dev pytest black ruff
```

## Why uv?

`uv` offers several advantages over traditional Python dependency management:

1. **Fast**: Written in Rust, 10-100x faster than pip
2. **Reproducible**: Lock files ensure exact dependency versions
3. **Simple**: Single tool for virtual environments and packages
4. **Modern**: Follows Python packaging standards (PEP 621)

## Reproducibility

Anyone can reproduce this exact environment:

```bash
git clone <your-repo>
cd jupyter-lab-learning
uv sync
uv run jupyter lab
```

The `uv sync` command creates an identical environment using the locked dependencies.

## Sample Notebooks

### Mandelbrot Set Visualization

Located in `notebooks/mandelbrot_demo.ipynb`, this notebook demonstrates:
- NumPy array operations
- Complex number computation
- Matplotlib visualization
- Iterative algorithms

## Contributing

When adding new notebooks:
1. Place them in the `notebooks/` directory
2. Add markdown cells explaining the learning objectives
3. Document any new dependencies added via `uv add`

## Resources

- [uv documentation](https://github.com/astral-sh/uv)
- [Jupyter Lab documentation](https://jupyterlab.readthedocs.io/)
- [NumPy documentation](https://numpy.org/doc/)
- [Matplotlib documentation](https://matplotlib.org/)
