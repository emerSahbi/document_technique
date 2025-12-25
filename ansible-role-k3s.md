# Technical Installation Guide: ansible-role-k3s

This document provides a technical guide on how to install and use the `ansible-role-k3s` Ansible role.

## Overview

This Ansible role automates the installation of [k3s](https://k3s.io/), a lightweight Kubernetes distribution, along with `helm` (the Kubernetes package manager) and the `python3-yaml` package on Debian-based Linux systems.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine for installing packages and system-level configuration. You can achieve this by using the `become: yes` directive in your playbook.
*   **Internet Connectivity**: The target machine needs internet access to download k3s and Helm installation scripts and apt packages.

## Installation

The installation process involves the following steps:

1.  **Create a Playbook**: Create a new playbook file (e.g., `install-k3s.yml`) and add the following content:

    ```yaml
    ---
    - name: Install k3s, Helm, and python3-yaml
      hosts: your_target_server
      become: yes
      vars:
        k3s_version: "v1.31.4+k3s1" # Specify the desired k3s version
      roles:
        - role: ansible-role-k3s
    ```

    Replace `your_target_server` with the hostname or IP address of your target server.

2.  **Define Variables (Optional)**:
    *   `k3s_version`: You can specify the desired version of k3s to install. The default value is `v1.31.4+k3s1`.

3.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file install-k3s.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## What the Role Does:

When executed, the role performs the following actions:

1.  **Checks for existing k3s installation**: It verifies if k3s is already installed by checking for the presence of `/etc/rancher/k3s/k3s.yaml`. If k3s is found, the role will skip further installation steps for k3s, helm, and python3-yaml.
2.  **Installs k3s**: If not already present, it downloads and runs the official k3s installation script from `https://get.k3s.io/`, installing the specified `k3s_version`.
3.  **Installs `python3-yaml`**: It installs the `python3-yaml` package using `apt`, which is often required for Kubernetes-related Python tools.
4.  **Installs Helm**: It downloads and runs the official Helm installation script from `https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3`, installing Helm 3.
