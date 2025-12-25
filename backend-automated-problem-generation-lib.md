# Technical Installation Guide: backend-automated-problem-generation-lib

This document provides a technical guide on how to install and use the `backend-automated-problem-generation-lib` Python library.

## Overview

`backend-automated-problem-generation-lib` is a Python library designed for the automated generation of random data within specified restrictions. It can generate various types of data, such as usernames, passwords, network ports, text, and IP addresses, making it particularly useful for creating dynamic and individualized content in scenarios like cybersecurity training, games, or Capture The Flag (CTF) challenges.

## Prerequisites

To install and use this library, you need:

*   **Python**: Version 3.6 or higher.
*   **pip**: The Python package installer.

## Installation

The library is typically installed using `pip`. Assuming you have access to the package as a wheel file (`.whl`) or from a source distribution:

1.  **Navigate to the directory containing the package** (if installing from a local file):
    ```bash
    cd /path/to/backend-automated-problem-generation-lib
    ```

2.  **Install using pip**:
    ```bash
    pip install .
    # Or, if you have a wheel file:
    # pip install crczp_automated_problem_generation_lib-1.0.2-py3-none-any.whl
    ```

    This will install the library and its required dependencies (`PyYAML`, `better-profanity`).

## Usage

Once installed, you can use the library in your Python projects. The core functionality involves parsing a YAML file that defines the variables to be generated and then using the generator to create the random values.

### Example

Below is a basic example of how to use the library to parse a YAML definition file (`input.yml`) and generate random values:

**`input.yml` example:**
```yaml
generated_text:
    type: text
generated_password:
    type: password
generated_username:
    type: username
generated_port:
    type: port
```

**Python script (`generate_data.py`):**
```python
from generator.var_generator import generate
from generator.var_parser import parser_var_file
import yaml

# Assume input.yml is in the same directory or provide full path
with open("input.yml", "r") as file:
    seed = 1234  # A deterministic seed for repeatable generation
    variable_list = parser_var_file(file)

# Generate the data
generated_data = generate(variable_list, seed)

# Print the generated data
print(generated_data)

# Example output:
# {'generated_text': 'I always did something i was not ready to do. I think that’s how you grow. When there’s that moment of ', 'generated_password': '6SBI1LEz', 'generated_username': 'persona', 'generated_port': '35608'}
```

### Key Components:

*   **`generator.var_parser`**: Contains the `parser_var_file(var_file)` function, which reads variable definitions from a file-like object and returns a list of `Variable` objects.
*   **`generator.var_generator`**: Contains the `generate(list_of_Variable, seed)` function, which takes a list of `Variable` objects and a seed, then generates and assigns random values to each variable.
*   **`generator.var_object`**: Defines the `Variable` class, representing a single configurable variable with attributes like `name`, `type`, `min`, `max`, `prohibited` values, `length`, and `challenge_id`.

## Variable Types and Attributes

The library supports several variable types, each with specific attributes:

| Keyword / Type   | username | password | text | port | IP    |
| :--------------- | :------: | :------: | :--: | :--: | :---: |
| **`type`**       | ✓        | ✓        | ✓    | ✓    | ✓     |
| `min`            | -        | -        | -    | ✓    | ✓     |
| `max`            | -        | -        | -    | ✓    | ✓     |
| `prohibited`     | ✓        | ✓        | -    | ✓    | -     |
| `challenge_id`   | ✓        | ✓        | ✓    | ✓    | ✓     |
| `length`         | ✓        | ✓        | -    | -    | -     |

**Bold** indicates a mandatory attribute.

## Extending the Library

The modular structure allows for extension. Developers can contribute by adding new variable types or enhancing existing generation logic within `var_generator.py`.
