# Technical Installation Guide: ansible-role-node-exporter

This document provides a technical guide on how to install and use the `ansible-role-node-exporter` Ansible role.

## Overview

This Ansible role automates the installation and configuration of the [Prometheus Node Exporter](https://prometheus.io/docs/instrumenting/exporters/node/) on various Linux and FreeBSD operating systems. The Node Exporter exposes a wide variety of hardware- and OS-level metrics, which can be collected by a Prometheus server for monitoring purposes.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine for installing packages and managing system services. You can achieve this by using the `become: yes` directive in your playbook.
*   **Internet Connectivity**: The target machine needs internet access to download the Node Exporter binary (for Debian/RedHat) or packages (for FreeBSD).

## Installation

The installation process involves the following steps:

1.  **Create a Playbook**: Create a new playbook file (e.g., `install-node-exporter.yml`) and add the following content:

    ```yaml
    ---
    - name: Install Prometheus Node Exporter
      hosts: your_target_server
      become: yes
      vars:
        service_parameters: "--collector.textfile.directory=/var/lib/node_exporter/textfile_collector" # Optional
      roles:
        - role: ansible-role-node-exporter
    ```

    Replace `your_target_server` with the hostname or IP address of your target server.

2.  **Define Variables (Optional)**:
    *   `service_parameters`: Additional command-line parameters to pass to the `node_exporter` service. The default is an empty string. Refer to the Node Exporter documentation for available parameters.

3.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file install-node-exporter.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## What the Role Does:

The role adapts its installation method based on the target operating system:

### For Debian and RedHat-based Systems:

1.  **Downloads and Extracts**: Downloads the Node Exporter binary (version `v1.3.1`) from the official GitHub releases and extracts it to a temporary directory.
2.  **Copies Binary**: Copies the `node_exporter` executable to `/usr/local/bin/`.
3.  **Configures Systemd Service**: Creates a `systemd` service file (`/etc/systemd/system/node_exporter.service`) to manage the Node Exporter service, ensuring it starts automatically on boot. The `service_parameters` variable is used here.
4.  **Starts Service**: Starts and enables the `node_exporter` service.

### For FreeBSD Systems:

1.  **Installs Package**: Installs the `node_exporter` package using the `pkgng` package manager.
2.  **Enables Service**: Configures the system to enable the `node_exporter` service to start automatically on boot using `sysrc`.
3.  **Starts Service**: Ensures the `node_exporter` service is started.
