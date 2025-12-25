# Technical Installation Guide: backend-python-commons

This document provides a technical guide on how to install and use the `backend-python-commons` Python library.

## Overview

`backend-python-commons` is a Python library designed to centralize common classes and utilities for various Python-based projects within the CyberRangeCZ Platform. Its primary goal is to foster code reuse and maintain consistency across different components, especially those related to cloud client interactions and the `backend-terraform-client`.

## Prerequisites

To install and use this library, you need:

*   **Python**: Version 3.9 or higher.
*   **pip**: The Python package installer.

## Installation

The library is typically installed using `pip` as a wheel package.

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/cyberrangecz/backend-python-commons.git
    cd backend-python-commons
    ```

2.  **Install using pip**:
    ```bash
    pip install .
    ```

    This command will install the library and its required dependencies, which include:
    *   `crczp-topology-definition>=1.0.0`

## Usage

Once installed, this library is meant to be imported and used by other Python applications and libraries within the CyberRangeCZ platform. It is not designed to be executed directly from the command line.

You would typically import components from `crczp.cloud_commons` or other modules provided by this library into your application code. For example:

```python
from crczp.cloud_commons.base_cloud_client import CloudClientBase

# Your cloud client implementation might inherit from CloudClientBase
class MyCloudClient(CloudClientBase):
    # ...
```

## What the Library Provides:

The `backend-python-commons` library offers:

*   **Shared Base Classes**: Centralized base classes and interfaces (e.g., `cloud_commons`) that other cloud client implementations (like `backend-aws-lib` or `backend-openstack-lib`) can extend or utilize, ensuring a consistent API and behavior across different cloud providers.
*   **Common Utilities**: Potentially other utility functions or modules that are frequently used across multiple backend Python services.
*   **Dependency Management**: Simplifies dependency management for common components across the CyberRangeCZ Python ecosystem.
