# Technical Installation Guide: ansible-role-disable-qxl

This document provides a technical guide on how to install and use the `ansible-role-disable-qxl` Ansible role.

## Overview

This Ansible role disables the `qxl` kernel module on Debian-based systems. The QXL driver is for the QEMU QXL video accelerator, and disabling it can be necessary in some virtualized environments to resolve display issues. The role works by modifying the GRUB bootloader configuration to prevent the module from being loaded at boot time.

**Warning:** This role will reboot the target machine.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine. You can achieve this by using the `become: yes` directive in your playbook.
*   **Facts Gathering**: The role relies on Ansible facts. Therefore, you must not disable fact gathering in your playbook (`gather_facts: no`).

## Installation

The installation process involves the following steps:

1.  **Create a Playbook**: Create a new playbook file (e.g., `disable-qxl.yml`) and add the following content:

    ```yaml
    ---
    - name: Disable QXL kernel module
      hosts: your_target_server
      become: yes
      roles:
        - role: ansible-role-disable-qxl
    ```

    Replace `your_target_server` with the hostname or IP address of your target server.

2.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file disable-qxl.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

The playbook will perform the following actions:

1.  Check if the `qxl` kernel module is currently loaded.
2.  If the module is loaded, it will:
    a.  Modify the `/etc/default/grub` file to add the `qxl.modeset=0` kernel parameter to the `GRUB_CMDLINE_LINUX_DEFAULT` line.
    b.  Run `update-grub` to apply the changes.
    c.  Reboot the target machine.

If the `qxl` module is not loaded, the role will not make any changes.
