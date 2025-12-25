# Technical Installation Guide: backend-topology-definition

This document provides a technical guide on how to install and use the `backend-topology-definition` Python library.

## Overview

`backend-topology-definition` is a Python library designed to define and manage the data structures for CyberRangeCZ Platform topologies. It provides a standardized way to represent and validate network, virtual machine, and other infrastructural elements of a sandbox environment. This library is used by other CyberRangeCZ projects (e.g., `backend-python-commons`, `backend-terraform-client`, `backend-sandbox-service`) to ensure consistency when defining and manipulating sandbox topologies.

## Prerequisites

To install and use this library, you need:

*   **Python**: Version 3.9 or higher.
*   **pip**: The Python package installer.

## Installation

The library is typically installed using `pip` as a wheel package.

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/cyberrangecz/backend-topology-definition.git
    cd backend-topology-definition
    ```

2.  **Install using pip**:
    ```bash
    pip install .
    ```

    This command will install the library and its required dependencies, which include:
    *   `yamlize>=0.6`: For YAML serialization/deserialization.
    *   `structlog>=19.2`: For structured logging.
    *   `netaddr>=0.7`: For network address manipulation and validation.

## Usage

Once installed, this library is meant to be imported and used by other Python applications within the CyberRangeCZ platform. It is not designed to be executed directly from the command line.

You would typically import classes and functions from `crczp.topology` into your application code to define, load, or validate topology configurations. For example, it might provide classes for `Node`, `Network`, `Router`, `Flavor`, and their interconnections.

```python
from crczp.topology.definition import Topology

# Example of loading a topology definition (conceptual)
# with open("my_sandbox_topology.yaml", "r") as f:
#     topology_data = yaml.safe_load(f)
#     topology = Topology.from_dict(topology_data)
#
# print(f"Loaded topology with {len(topology.nodes)} nodes and {len(topology.networks)} networks.")
```

## What the Library Provides:

The `backend-topology-definition` library offers:

*   **Standardized Data Models**: Defines Python classes that map directly to the YAML structure of CyberRangeCZ sandbox topologies, ensuring a consistent and well-defined representation.
*   **Validation**: Leverages `yamlize` and `netaddr` for parsing and validating topology definitions, ensuring that network addresses and other parameters are correctly formatted.
*   **Reusability**: Provides a common dependency for other services that need to understand or generate topology configurations, reducing duplication and improving maintainability across the platform.
