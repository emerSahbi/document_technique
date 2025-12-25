# Technical Installation Guide: devops-mkdocs-swagger-ui-plugin

This document provides a technical guide on how to install and use the `devops-mkdocs-swagger-ui-plugin` Python package.

## Overview

`devops-mkdocs-swagger-ui-plugin` is a plugin for [MkDocs](https://www.mkdocs.org/) that enables the rendering of [Swagger UI](https://swagger.io/tools/swagger-ui/) consoles directly within your MkDocs generated documentation. It takes Swagger/OpenAPI specification files (typically in YAML format) and embeds an interactive API documentation interface.

**Note**: The `README.md` indicates that this repository is no longer active and that the official Swagger plugin is now used. This documentation describes how to install and use this specific legacy plugin.

## Prerequisites

To install and use this plugin, you need:

*   **Python**: Version 3 or higher.
*   **pipenv** or **pip**: For managing Python dependencies.
*   **MkDocs**: Version 1.0.4 or higher, as this is a plugin for MkDocs.

## Installation

The installation process involves installing the Python package and then configuring your MkDocs project to use the plugin.

### 1. Install the Plugin

You can install the plugin directly from its repository.

**Using `pipenv` (recommended for local development context):**

```bash
# Navigate to your MkDocs project directory
cd /path/to/your/mkdocs-project

# Install the plugin from its local repository path
pipenv install /path/to/devops-mkdocs-swagger-ui-plugin
pipenv sync
```

**Using `pip` (if you have the package built or locally available):**

```bash
# Navigate to the plugin's repository directory
cd devops-mkdocs-swagger-ui-plugin

# Build and install the package locally
python3 setup.py install --user # or use --prefix=$HOME/.local
# Then, activate your Python environment and ensure mkdocs and pyyaml are installed if not already:
# pip install mkdocs PyYAML
```

### 2. Configure MkDocs

After installing the plugin, you need to enable it in your MkDocs project's `mkdocs.yaml` configuration file.

1.  **Edit `mkdocs.yaml`**: Add `mkdocs-swagger-ui` to the `plugins` section.

    ```yaml
    # mkdocs.yaml
    plugins:
        - mkdocs-swagger-ui
        # ... other plugins you might have
    ```

2.  **Place Swagger/OpenAPI YAML Files**: Store your Swagger/OpenAPI specification YAML files in a designated directory within your MkDocs `docs/` folder. The plugin expects them to be in `/docs/reference/` by default.

    Example structure:
    ```
    mkdocs-project/
    ├── docs/
    │   ├── index.md
    │   └── reference/
    │       ├── api_v1.yaml
    │       └── api_v2.yaml
    └── mkdocs.yaml
    ```

3.  **Refer to the Swagger UI in Markdown**: In your Markdown files, you can link to the generated Swagger UI. The plugin will automatically convert the YAML file into an interactive Swagger UI. The exact method of referencing in Markdown would depend on the plugin's implementation, but typically it would be a special directive or a link to the `reference/api_v1.yaml` file that the plugin transforms.

## What the Plugin Does:

The `mkdocs-swagger-ui-plugin` provides:

*   **Interactive API Documentation**: Transforms static Swagger/OpenAPI YAML definition files into dynamic, interactive Swagger UI consoles directly embeddable in your MkDocs site.
*   **Centralized Documentation**: Allows you to maintain your API specifications alongside your regular documentation, ensuring they are always in sync.
*   **Ease of Use**: Integrates seamlessly with the MkDocs build process, requiring minimal configuration once installed.
