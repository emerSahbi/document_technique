# Technical Installation Guide: ansible-role-docker-compose

This document provides a technical guide on how to install and use the `ansible-role-docker-compose` Ansible role.

## Overview

This Ansible role installs Docker Compose as a plugin on Debian-based systems. It ensures that Docker Compose is available for managing multi-container Docker applications.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine. You can achieve this by using the `become: yes` directive in your playbook.
*   **Docker Installed**: This role depends on the `ansible-role-docker` role, which installs Docker. Ensure Docker is installed on your target system before running this role.

## Installation

The installation process involves the following steps:

1.  **Install Ansible Dependencies**: This role depends on the `docker` role. You can install it and its dependencies using the following command:

    ```bash
    ansible-galaxy install -r requirements.yml
    ```

    You will need to create a `requirements.yml` file with the following content:

    ```yaml
    ---
    roles:
      - src: git+https://github.com/cyberrangecz/ansible-role-docker
        version: v1.0.0
        name: docker
      - name: docker-compose
        src: file:///path/to/your/local/ansible-role-docker-compose
    ```

    Replace `/path/to/your/local/ansible-role-docker-compose` with the actual path to the `ansible-role-docker-compose` directory.

2.  **Create a Playbook**: Create a new playbook file (e.g., `install-docker-compose.yml`) and add the following content:

    ```yaml
    ---
    - name: Install Docker Compose
      hosts: your_target_server
      become: yes
      roles:
        - role: docker
        - role: docker-compose
    ```

    Replace `your_target_server` with the hostname or IP address of your target server.

3.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file install-docker-compose.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## Configuration

This role does not have any configurable variables. It performs a direct installation of the `docker-compose-plugin` package.
