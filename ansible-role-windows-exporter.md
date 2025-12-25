# Technical Installation Guide: ansible-role-windows-exporter

This document provides a technical guide on how to install and use the `ansible-role-windows-exporter` Ansible role.

## Overview

This Ansible role automates the installation of the [Prometheus Windows Exporter](https://github.com/prometheus-community/windows_exporter) on Windows systems. The Windows Exporter collects various hardware and operating system metrics from Windows machines, making them available for a Prometheus server to scrape and monitor.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible Control Node**: A Linux machine with Ansible installed.
*   **Windows Target Host**: A Windows machine configured to allow WinRM connections. Refer to Ansible's documentation on [Windows Remote Management](https://docs.ansible.com/ansible/latest/user_guide/windows_winrm.html) for setup details.
*   **Administrator Access**: The Ansible connection user on the Windows target must have administrative privileges to install software.
*   **Internet Connectivity**: The Windows target machine needs internet access to download the Windows Exporter MSI package.

## Installation and Usage

The installation and usage process involves the following steps:

1.  **Configure Ansible Inventory for Windows**: Ensure your Ansible inventory file (`hosts.ini` or similar) is configured to connect to your Windows hosts using WinRM.

    ```ini
    [windows]
    win_server ansible_host=your_windows_ip ansible_user=Administrator ansible_password=YourAdminPassword ansible_connection=winrm ansible_port=5986 ansible_winrm_server_cert_validation=ignore
    ```

    (Note: `ansible_winrm_server_cert_validation=ignore` is for testing; for production, set up proper SSL certificate validation).

2.  **Create a Playbook**: Create a new playbook file (e.g., `install-windows-exporter.yml`) and add the following content:

    ```yaml
    ---
    - name: Install Prometheus Windows Exporter
      hosts: windows # Target your Windows host group
      gather_facts: false
      roles:
        - role: ansible-role-windows-exporter
    ```

    Replace `windows` with the name of your Windows host group in the inventory.

3.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file install-windows-exporter.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## What the Role Does:

The role performs the following actions on the Windows target host:

1.  **Installs Windows Exporter**: Uses the `ansible.windows.win_package` module to download and install the `windows_exporter` MSI package.
    *   It specifically downloads version `v0.22.0` from `https://github.com/prometheus-community/windows_exporter/releases/download/v0.22.0/windows_exporter-0.22.0-amd64.msi`.
    *   During installation, it sets the `LISTEN_PORT` to `9100`, which is the standard port for Node Exporter metrics.
