# Technical Installation Guide: backend-aws-lib

This document provides a technical guide on how to install and use the `backend-aws-lib` Python library.

## Overview

`backend-aws-lib` is a Python library developed as an AWS driver for the CyberRangeCZ platform's `sandbox-service` (a Django microservice). It provides an interface for seamless integration with AWS services by implementing the `CyberrangeczCloudClientBase` interface. The library leverages `Boto3`, the AWS SDK for Python, to communicate with various AWS APIs.

## Prerequisites

To install and use this library, you need:

*   **Python**: Version 3.9 or higher.
*   **pip**: The Python package installer.

## Installation

The library is typically installed using `pip` as a wheel package.

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/cyberrangecz/backend-aws-lib.git
    cd backend-aws-lib
    ```

2.  **Install using pip**:
    ```bash
    pip install .
    ```

    This command will install the library and its required dependencies, which include:
    *   `PyYAML>=6.0.2`
    *   `crczp-python-commons~=1.0.1`
    *   `jinja2>=3.1.3`
    *   `boto3>=1.38.40`

## Usage

Once installed, this library is meant to be imported and used by other Python applications within the CyberRangeCZ platform, particularly the `sandbox-service`. It is not designed as a standalone executable.

You would typically import components from `crczp.aws_driver` into your application code. For example:

```python
from crczp.aws_driver import AwsCloudClient

# Example of how it might be instantiated and used in a calling application
# (actual usage depends on the CyberrangeczCloudClientBase interface and sandbox-service)
aws_client = AwsCloudClient(aws_access_key_id="YOUR_KEY", aws_secret_access_key="YOUR_SECRET", region_name="YOUR_REGION")

# Further methods would be called on aws_client to interact with AWS,
# e.g., create instances, manage security groups, etc.
```

## What the Library Provides:

The `backend-aws-lib` provides an abstraction layer for interacting with AWS services, tailored for the CyberRangeCZ platform. Its `crczp/aws_driver` component contains the core implementation of this driver, allowing for programmatic control over AWS resources as required by the `sandbox-service`. This allows the platform to manage virtualized environments on AWS.
