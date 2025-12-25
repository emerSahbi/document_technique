# Technical Installation Guide: ansible-role-docker

This document provides a technical guide on how to install and use the `ansible-role-docker` Ansible role.

## Overview

This Ansible role installs Docker on Debian-based systems. It installs the `docker.io` package and sets a default MTU for the Docker daemon.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine. You can achieve this by using the `become: yes` directive in your playbook.

## Installation

The installation process involves the following steps:

1.  **Create a Playbook**: Create a new playbook file (e.g., `install-docker.yml`) and add the following content:

    ```yaml
    ---
    - name: Install Docker
      hosts: your_target_server
      become: yes
      roles:
        - role: ansible-role-docker
    ```

    Replace `your_target_server` with the hostname or IP address of your target server.

2.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file install-docker.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## Configuration

This role does not have any configurable variables. The installation process is fixed and will perform the following actions:

1.  Create the `/etc/docker` directory if it does not exist.
2.  Create the `/etc/docker/daemon.json` file with the following content, which sets the MTU for the Docker daemon to 1442:

    ```json
    {"mtu": 1442}
    ```

3.  Install the `docker.io` package.
