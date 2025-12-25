# Technical Installation Guide: ansible-role-guacamole

This document provides a technical guide on how to install and use the `ansible-role-guacamole` Ansible role.

## Overview

This Ansible role deploys Guacd (the Guacamole proxy daemon) to a Kubernetes cluster. It facilitates the setup of Guacamole, which provides clientless remote desktop access through a web browser.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine. You can achieve this by using the `become: yes` directive in your playbook.
*   **Kubernetes Cluster**: A running Kubernetes cluster. This role implicitly depends on a Kubernetes setup, likely a `k3s` cluster, as indicated by its dependency on `ansible-role-k3s`. The `kubeconfig` file is expected at `/etc/rancher/k3s/k3s.yaml`.
*   **Helm**: Helm must be installed on the control node.

## Installation

The installation process involves the following steps:

1.  **Install Ansible Dependencies**: This role depends on the `k3s` role. You can install it and its dependencies using the following command:

    ```bash
    ansible-galaxy install -r requirements.yml
    ```

    You will need to create a `requirements.yml` file with the following content:

    ```yaml
    ---
    roles:
      - name: k3s
        src: https://github.com/cyberrangecz/ansible-role-k3s.git
        scm: git
        version: v1.0.0
      - name: guacamole
        src: file:///path/to/your/local/ansible-role-guacamole
    ```

    Replace `/path/to/your/local/ansible-role-guacamole` with the actual path to the `ansible-role-guacamole` directory.

2.  **Create a Playbook**: Create a new playbook file (e.g., `deploy-guacamole.yml`) and add the following content:

    ```yaml
    ---
    - name: Deploy Guacamole Guacd
      hosts: your_kubernetes_master_node
      become: yes
      roles:
        - role: k3s # Ensure k3s is set up
        - role: guacamole
    ```

    Replace `your_kubernetes_master_node` with the hostname or IP address of your Kubernetes master node.

3.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file deploy-guacamole.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## Configuration

This role does not have any configurable variables. It deploys Guacd using a predefined Helm chart included in the role's `files` directory. If customization is required, you would need to modify the Helm chart directly within the `files/guacd` directory of the role.
