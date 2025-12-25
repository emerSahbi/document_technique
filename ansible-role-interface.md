# Technical Installation Guide: ansible-role-interface

This document provides a technical guide on how to install and use the `ansible-role-interface` Ansible role.

## Overview

This Ansible role configures network interfaces on Debian-based systems. It supports both modern Netplan configurations (for Ubuntu and recent Debian versions) and older `/etc/network/interfaces.d/` configurations. The role allows for setting MAC addresses, MTU, default gateways, and static routes for specified interfaces.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine. You can achieve this by using the `become: yes` directive in your playbook.
*   **Facts Gathering**: The role relies on Ansible facts (`ansible_facts.os_family`, `ansible_distribution`, `ansible_distribution_version`) to determine the operating system and version. Therefore, you must not disable fact gathering in your playbook (`gather_facts: no`).
*   **`ansible-role-common`**: This role depends on the `ansible-role-common` role for its internal logic, specifically for identifying interfaces.

## Installation

The installation process involves the following steps:

1.  **Install Ansible Dependencies**: This role depends on the `ansible-role-common` role. You can install it and its dependencies using the following command:

    ```bash
    ansible-galaxy install -r requirements.yml
    ```

    You will need to create a `requirements.yml` file with the following content:

    ```yaml
    ---
    roles:
      - name: common
        src: https://github.com/cyberrangecz/ansible-role-common.git
        scm: git
        version: v1.0.0
      - name: interface
        src: file:///path/to/your/local/ansible-role-interface
    ```

    Replace `/path/to/your/local/ansible-role-interface` with the actual path to the `ansible-role-interface` directory.

2.  **Create a Playbook**: Create a new playbook file (e.g., `configure-network.yml`) and add the following content:

    ```yaml
    ---
    - name: Configure Network Interfaces
      hosts: your_target_server
      become: yes
      vars:
        interface_interfaces:
          - interface_mac: "00:11:22:33:44:55"
            # Optional:
            # interface_default_gateway: "192.168.1.1"
            # interface_routes:
            #   - network: "10.0.0.0"
            #     mask: "24"
            #     gateway: "192.168.1.254"
          - interface_mac: "AA:BB:CC:DD:EE:FF"
            # ... other interface configurations
        # Optional global settings:
        # interface_clean: True
        # interface_mtu: 1500
        # interface_file_name: "custom-config"
      roles:
        - role: common # Ensure common role is available for macros
        - role: interface
    ```

    Replace `your_target_server` with the hostname or IP address of your target server.

3.  **Define Variables**: The `interface_interfaces` variable is mandatory. It is a list of dictionaries, where each dictionary describes a network interface to be configured.
    *   `interface_mac` (mandatory): The MAC address of the interface to configure.
    *   `interface_default_gateway` (optional): The IPv4 address of the default gateway for this interface.
    *   `interface_routes` (optional): A list of dictionaries, each defining a static route with `network`, `mask`, and `gateway`.

    You can also set optional global variables like `interface_clean`, `interface_mtu`, and `interface_file_name` to control the role's behavior.

4.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file configure-network.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## Configuration Details

The role will:
*   Dynamically determine whether to use Netplan or the legacy `ifupdown` configuration based on the target OS.
*   Clean existing interface configurations if `interface_clean` is set to `True`.
*   Generate appropriate configuration files based on the `interface_interfaces` variable.
*   Apply the new network configuration.
