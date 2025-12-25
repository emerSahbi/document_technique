# Technical Installation Guide: backend-openstack-lib

This document provides a technical guide on how to install and use the `backend-openstack-lib` Python library.

## Overview

`backend-openstack-lib` is a Python library that serves as the OpenStack cloud driver for the CyberRangeCZ Platform. Its primary purpose is to simplify the manipulation of OpenStack cloud resources, particularly Heat stacks, to facilitate the provisioning and management of sandbox environments. It is designed as an installable component to be used by other CyberRangeCZ services, not as a standalone application.

## Prerequisites

To install and use this library, you need:

*   **Python**: Version 3.9 or higher.
*   **pip**: The Python package installer.

## Installation

The library is typically installed using `pip` as a wheel package.

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/cyberrangecz/backend-openstack-lib.git
    cd backend-openstack-lib
    ```

2.  **Install using pip**:
    ```bash
    pip install .
    ```

    This command will install the library and its required dependencies, which include a comprehensive set of OpenStack client libraries and other utilities:
    *   `PyYAML>=6.0.2`
    *   `crczp-python-commons~=1.0.1`
    *   `jinja2>=3.1.3`
    *   `keystoneauth1>=5.11.0`
    *   `netaddr>=1.3.0`
    *   `structlog>=25.3.0`
    *   `deepdiff>=8.4.2`
    *   `yamlize>=0.7.0`
    *   `python-glanceclient>=4.8.0`
    *   `python-keystoneclient>=5.6.0`
    *   `python-neutronclient>=11.5.0`
    *   `python-novaclient>=18.9.0`

## Usage

Once installed, this library is meant to be imported and used by other Python applications within the CyberRangeCZ platform, particularly those responsible for cloud resource management and sandbox provisioning. It is not designed to be executed directly from the command line.

You would typically import components from `crczp.openstack_driver` into your application code. For example:

```python
from crczp.openstack_driver import OpenstackCloudClient

# Example of how it might be instantiated and used in a calling application
# (actual usage depends on the specific interface it implements and the calling service)
# client = OpenstackCloudClient(auth_url="...", username="...", password="...", project_name="...")
# client.create_stack(...)
```

## What the Library Provides:

The `backend-openstack-lib` provides an abstraction layer for interacting with OpenStack services, tailored for the CyberRangeCZ platform. Its key functionalities include:

*   **Heat Stack Manipulation**: Provides a client to interact with OpenStack Heat for creating, updating, and deleting infrastructure stacks.
*   **OpenStack Client Integration**: Integrates with various OpenStack client libraries (`python-glanceclient`, `python-keystoneclient`, `python-neutronclient`, `python-novaclient`) to manage images, authentication, networking, and compute resources.
*   **Utility Functions**: Includes common helper functions and custom exceptions for robust OpenStack interactions.
*   **Templating**: Utilizes Jinja2 for flexible template-based configurations.
