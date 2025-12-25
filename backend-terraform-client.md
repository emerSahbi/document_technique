# Technical Installation Guide: backend-terraform-client

This document provides a technical guide on how to install and use the `backend-terraform-client` Python library.

## Overview

`backend-terraform-client` is a Python library designed to act as a client for Terraform (or OpenTofu, a Terraform fork). It provides an abstraction layer for interacting with infrastructure-as-code tools, specifically by leveraging existing cloud provider-specific libraries like `crczp-openstack-lib` and `crczp-aws-lib` within the CyberRangeCZ Platform. This allows other services (e.g., `backend-sandbox-service`) to programmatically manage infrastructure deployments.

## Prerequisites

To install and use this library, you need:

*   **Python**: Version 3.9 or higher.
*   **pip**: The Python package installer.
*   **Terraform/OpenTofu**: While this library acts as a client, it expects a Terraform or OpenTofu executable to be available in the system's PATH where it is being used to actually apply infrastructure changes.

## Installation

The library is typically installed using `pip` as a wheel package.

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/cyberrangecz/backend-terraform-client.git
    cd backend-terraform-client
    ```

2.  **Install using pip**:
    ```bash
    pip install .
    ```

    This command will install the library and its required dependencies, which include:
    *   `crczp-python-commons~=1.0.1` (A common utility library for CRCZP Python projects)
    *   `crczp-openstack-lib~=1.0.0` (OpenStack cloud driver)
    *   `crczp-aws-lib~=1.0.1` (AWS cloud driver)
    *   `Jinja2>=3.1.6` (For templating configurations)

## Usage

Once installed, this library is meant to be imported and used by other Python applications within the CyberRangeCZ platform that need to programmatically interact with Terraform/OpenTofu. It is not designed to be executed directly from the command line.

You would typically import components from `crczp.terraform` into your application code. The library would then abstract the execution of Terraform commands (like `init`, `plan`, `apply`, `destroy`) and handle the generation of Terraform configuration files (e.g., `.tf` files) using Jinja2 templates, based on the specific cloud provider driver being used.

```python
from crczp.terraform.client import TerraformClient
from crczp.terraform.config import TerraformConfig
from crczp.terraform.enums import TerraformBackendType

# Example (conceptual) usage in a service like backend-sandbox-service
terraform_config = TerraformConfig(
    backend_type=TerraformBackendType.KUBERNETES,
    # ... other backend specific configs
)

client = TerraformClient(
    config=terraform_config,
    cloud_client=openstack_client_instance, # crczp-openstack-lib or crczp-aws-lib client instance
    template_path="/path/to/terraform/templates"
)

# Example operations
# client.init()
# client.plan()
# client.apply()
# client.destroy()
```

## What the Library Provides:

The `backend-terraform-client` library offers:

*   **Abstraction over Terraform/OpenTofu**: Provides a Pythonic interface to execute Terraform/OpenTofu commands.
*   **Multi-Cloud Support**: By integrating with `crczp-openstack-lib` and `crczp-aws-lib`, it can manage infrastructure across different cloud providers.
*   **Dynamic Configuration Generation**: Uses Jinja2 for generating `.tf` files on the fly based on dynamic parameters.
*   **Backend Support**: Configures Terraform backends (e.g., `local`, `pg`, `kubernetes`) for state management.
*   **Integration Point**: Serves as a key integration point for services like `backend-sandbox-service` to provision and manage cloud infrastructure.
