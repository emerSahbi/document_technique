# Technical Installation Guide: ansible-role-sandbox-logging

This document provides a technical guide on how to install and use the `ansible-role-sandbox-logging` Ansible role.

## Overview

This Ansible role acts as a master orchestrator for configuring comprehensive logging on sandbox hosts. It facilitates the setup of local command logging (for Bash/Zsh), Metasploit command logging (on Kali Linux), and forwarding of these collected logs to a remote host, adapting its behavior for both local and cloud-based sandbox environments.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target sandbox hosts for installing packages, modifying system configurations, and setting up logging mechanisms. You can achieve this by using the `become: yes` directive in your playbook.
*   **Facts Gathering**: The role uses Ansible facts (e.g., `ansible_distribution`) and relies on variables passed from the inventory or playbooks. Therefore, you must not disable fact gathering in your playbook (`gather_facts: no`).
*   **Metasploit (for Kali hosts)**: If the role is applied to a Kali Linux host, Metasploit needs to be installed for its logging functionality to work correctly.

## Installation

The installation process involves the following steps:

1.  **Install Ansible Dependencies**: This role depends on three other Ansible roles, which should be available in your Ansible environment. You can install them using `ansible-galaxy`:

    ```bash
    ansible-galaxy install -r requirements.yml
    ```

    You will need to create a `requirements.yml` file with the following content:

    ```yaml
    ---
    roles:
      - name: sandbox-logging-bash
        src: https://github.com/cyberrangecz/ansible-role-sandbox-logging-bash.git
        scm: git
        version: v1.0.0
      - name: sandbox-logging-msf
        src: https://github.com/cyberrangecz/ansible-role-sandbox-logging-msf.git
        scm: git
        version: v1.0.0
      - name: sandbox-logging-forward
        src: https://github.com/cyberrangecz/ansible-role-sandbox-logging-forward.git
        scm: git
        version: v1.0.0
      - name: sandbox-logging
        src: file:///path/to/your/local/ansible-role-sandbox-logging
    ```

    Replace `/path/to/your/local/ansible-role-sandbox-logging` with the actual path to the `ansible-role-sandbox-logging` directory.

2.  **Create a Playbook**: Create a new playbook file (e.g., `configure-sandbox-logging.yml`) and add the following content:

    ```yaml
    ---
    - name: Configure Sandbox Logging
      hosts: your_sandbox_hosts # Replace with your target host group or name
      become: yes
      vars:
        # --- Mandatory variables for log forwarding ---
        # For local environment, you need to define slf_user_id and slf_access_token:
        # slf_user_id: "your_user_id"
        # slf_access_token: "your_access_token"
        #
        # For cloud environment, slf_destination is typically derived.
        # Otherwise, manually set the destination for forwarded logs:
        # slf_destination: "your_log_server_ip_or_hostname"

        # --- Optional variables (examples) ---
        # slf_destination_port: 515 # Port for logs. Conditional example from README:
        # slf_destination_port: "{% if hostvars['man'] is defined %} 514 {% else %} 515 {% endif %}"
        # global_sandbox_id: "some_sandbox_id" # If not in inventory
        # global_pool_id: "some_pool_id"       # If not in inventory
        # global_sandbox_name: "some_sandbox_name" # If not in inventory
        # ansible_python_interpreter: /usr/bin/python3 # If python-apt issues arise
      roles:
        - role: ansible-role-sandbox-logging
    ```

    Replace `your_sandbox_hosts` with the hostname or group that points to your sandbox machines.

3.  **Define Variables**: This role relies on several variables, many of which are passed down to its sub-roles.

    *   **Log Forwarding Destination**:
        *   `slf_destination`: The remote host to which logs will be forwarded. This is a crucial setting, often an IP or hostname. If not explicitly defined, it tries to use `hostvars['man'].ansible_host`.
    *   **Local vs. Cloud Environment Detection**:
        *   `slf_user_id` and `slf_access_token`: If both of these are defined, the role will set `slf_local_env` to `true`, indicating a local sandbox environment. This affects how `sandbox-logging-forward` behaves.
    *   **Sandbox Identification (usually from inventory)**:
        *   `global_sandbox_id`, `global_pool_id`, `global_sandbox_name`: These variables (or their `slf_` prefixed counterparts) are used to identify the sandbox and its components in the logs. They are often defined in your Ansible inventory.

4.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file configure-sandbox-logging.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## What the Role Does:

When executed, this master role performs the following actions:

1.  **Resolves Sandbox Variables**: Ensures `slf_sandbox_id`, `slf_pool_id`, and `slf_sandbox_name` are set, falling back to `global_` prefixed variables if `slf_` ones are undefined.
2.  **Includes `sandbox-logging-bash`**: Configures logging for terminal commands (Bash/Zsh).
3.  **Includes `sandbox-logging-msf`**: If the target host is Kali Linux, it configures logging for Metasploit commands.
4.  **Includes `sandbox-logging-forward`**: Configures forwarding of local logs to the `slf_destination` remote host, adapting its behavior based on the `slf_local_env` variable.
