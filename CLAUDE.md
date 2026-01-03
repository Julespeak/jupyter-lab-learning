# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a learning repository for Jupyter Lab and notebook-based Python development, demonstrating portable environment management with uv.

## Dependency Management with uv

This project uses [uv](https://github.com/astral-sh/uv) for fast, reproducible dependency management.

### Initial Setup
```bash
uv sync
```
This creates the virtual environment in `.venv/` and installs all dependencies from `pyproject.toml`.

### Starting Jupyter Lab
```bash
uv run jupyter lab
```
This automatically uses the project's virtual environment.

### Adding Dependencies
```bash
uv add <package-name>           # Add runtime dependency
uv add --dev <package-name>     # Add development dependency
```

Examples:
```bash
uv add pandas scikit-learn      # Add data science packages
uv add --dev pytest ruff        # Add dev tools
```

### Running Commands in the Environment
```bash
uv run <command>                # Run any command with venv activated
uv run python script.py         # Run Python scripts
uv run jupyter nbconvert --to notebook --execute notebook.ipynb
```

## Project Structure

```
notebooks/              # Jupyter notebooks go here
├── mandelbrot_demo.ipynb   # Sample: Mandelbrot set visualization
pyproject.toml         # Dependencies and project metadata
.venv/                 # Virtual environment (auto-created, gitignored)
```

## Notebook Best Practices

- Place all notebooks in the `notebooks/` directory
- Each notebook should be self-contained with clear markdown explanations
- Include imports at the top of notebooks
- Use markdown cells to document learning objectives and key takeaways
- When adding new Python packages, use `uv add` to keep dependencies tracked

## Portability

This setup ensures anyone can reproduce the environment:
```bash
git clone <repo>
cd jupyter-lab-learning
uv sync
uv run jupyter lab
```
