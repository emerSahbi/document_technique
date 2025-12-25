# Technical Installation Guide: ansible-role-common

This document provides a technical guide on how to use the `ansible-role-common` Ansible role.

## Overview

The `ansible-role-common` is not a typical Ansible role that you execute directly. Instead, it serves as a library of reusable Jinja2 macros that can be imported into your own playbooks and templates. These macros provide helper functions for working with network interfaces.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Facts Gathering**: The role relies on Ansible facts to get information about the network interfaces. Therefore, you must not disable fact gathering in your playbook (`gather_facts: no`).

## Installation and Usage

To use the macros provided by this role, follow these steps:

1.  **Make the Role Available**: Ensure that the `ansible-role-common` directory is located in your Ansible roles path. You can add the directory containing the role to your `ansible.cfg` file, or you can place the role in a standard directory like `/etc/ansible/roles`.

2.  **Import the Macros**: In your playbook or Jinja2 template, use the `import` statement to import the `network.j2` template and its macros.

    ```jinja2
    {% import "roles/common/templates/network.j2" as network with context %}
    ```

3.  **Use the Macros**: Once imported, you can use the macros as needed.

    *   `mac_to_interface(mac)`: Returns the name of the interface (e.g., `eth0`) corresponding to the given MAC address.
    *   `ip_to_interface(ip)`: Returns the name of the interface corresponding to the given IP address.
    *   `get_inactive_interfaces()`: Returns a list of inactive network interfaces.

### Example

The following example shows how to use the `ip_to_interface` macro in a playbook to find the name of the interface with the IP address `192.168.0.2`.

```yaml
---
- name: Find interface name
  hosts: your_target_server
  tasks:
    - name: Set interface_name fact
      set_fact:
        interface_name: >-
          {% import "roles/common/templates/network.j2" as network with context %}
          {{ network.ip_to_interface("192.168.0.2") }}

    - name: Print interface name
      debug:
        var: interface_name
```
