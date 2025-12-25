# Technical Installation Guide: docs

This document provides a technical guide on how to set up, build, and serve the `docs` project, which hosts the official CyberRangeCZ Platform documentation.

## Overview

The `docs` repository is an [MkDocs](https://www.mkdocs.org/) project that generates a static documentation website. It uses the popular [MkDocs Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) theme and integrates several plugins to provide a comprehensive and interactive documentation experience, including API references for various backend services.

## Prerequisites

To build and serve the documentation locally, you need the following:

*   **Python**: Version 3.10 or higher.
*   **pip** (or `pipenv`/`uv` for dependency management): The Python package installer.

## Installation

The installation process involves cloning the repository, installing Python dependencies, and then using MkDocs commands.

### 1. Clone the Repository

First, clone the `docs` repository:

```bash
git clone https://github.com/cyberrangecz/docs.git
cd docs
```

### 2. Install Python Dependencies

The project's dependencies are listed in `pyproject.toml`. You can install them using `pip`, `pipenv`, or `uv`.

**Using `pip`:**

```bash
pip install -r requirements.txt
# Or, if directly from pyproject.toml (requires pip >= 21.3)
pip install .
```
*(Note: A `requirements.txt` might be generated from `pyproject.toml` or used directly. Assuming `requirements.txt` is present, or pip can install from `pyproject.toml`.)*

**Using `pipenv` (as suggested in `README.md`):**

```bash
pipenv sync
```

### 3. Usage

#### Serve Documentation Locally (for Development)

To view the documentation locally for development or review, use the `mkdocs serve` command:

```bash
pipenv run mkdocs serve # If using pipenv
# Or
mkdocs serve # If installed globally or in activated virtual environment
```
This command starts a local web server, typically accessible at `http://localhost:8000`. The documentation will automatically reload in your browser as you make changes to the Markdown files or `mkdocs.yml`.

#### Build Static Documentation (for Deployment)

To generate the static HTML files for deployment (e.g., to GitHub Pages), use the `mkdocs build` command:

```bash
pipenv run mkdocs build # If using pipenv
# Or
mkdocs build # If installed globally or in activated virtual environment
```
This command compiles all Markdown files and assets into a `site/` directory in the project root. The contents of this `site/` directory can then be hosted on any static web server.

## What the Project Provides:

The `docs` project generates a feature-rich documentation website with:

*   **Structured Navigation**: Organizes documentation into logical sections like Basic Concepts, User Guides (Basic/Advanced), Installation Guide, FAQ, and Reference.
*   **Material Design Theme**: Provides a modern, responsive, and aesthetically pleasing user interface.
*   **API Reference Integration**: Includes interactive Swagger/OpenAPI documentation for various CyberRangeCZ backend services (e.g., `sandbox-service`, `training-service`) through the `mkdocs-swagger-ui-tag` plugin.
*   **Enhanced Markdown Features**: Utilizes numerous Markdown extensions (admonitions, task lists, code highlighting, emojis, etc.) for clearer and more expressive content.
*   **Content**: Contains detailed guides on platform usage, installation, architecture, and supplementary information like logging and documentation writing practices.
