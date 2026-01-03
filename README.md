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
- Updates `uv.lock` with the exact versions
- Ensures reproducibility for others cloning the repo

### Complete Workflow Example: Adding ipympl

Here's a real-world example of adding the `ipympl` library to enable interactive matplotlib widgets:

**1. Add the library using uv:**
```bash
uv add ipympl
```

Output shows what was installed:
```
Resolved 113 packages in 746ms
Installed 4 packages in 6ms
 + ipympl==0.9.8
 + ipywidgets==8.1.8
 + jupyterlab-widgets==3.0.16
 + widgetsnbextension==4.0.15
```

**2. Verify it was added to pyproject.toml:**
```bash
cat pyproject.toml
```

You'll see `ipympl` added to the dependencies list:
```toml
[project]
dependencies = [
    "ipympl>=0.9.8",
    "jupyterlab>=4.5.1",
    "matplotlib>=3.10.8",
    "numpy>=2.2.6",
]
```

**3. Use it in your notebooks:**
```python
# Enable interactive matplotlib widgets
%matplotlib widget

import matplotlib.pyplot as plt
import numpy as np

# Now your plots are interactive!
plt.figure()
plt.plot(np.sin(np.linspace(0, 2*np.pi, 100)))
plt.show()
```

**4. Commit the changes:**
```bash
git add pyproject.toml uv.lock
git commit -m "Add ipympl for interactive matplotlib widgets"
```

**Important**: Always commit both `pyproject.toml` AND `uv.lock`. The lock file ensures everyone gets the exact same dependency versions.

**5. Others can sync the new dependencies:**

When someone else pulls your changes:
```bash
git pull
uv sync  # Installs ipympl and dependencies
uv run jupyter lab
```

The `uv sync` command reads both files and recreates the exact environment.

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
- Matplotlib visualization with interactive widgets (ipympl)
- Iterative algorithms

The notebook uses `%matplotlib widget` to enable interactive plots, allowing you to pan, zoom, and explore the Mandelbrot set dynamically.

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
