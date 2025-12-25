# Technical Installation Guide: ansible-role-blackbox-exporter

This document provides a technical guide on how to install and use the `ansible-role-blackbox-exporter` Ansible role.

## Overview

This Ansible role installs and configures the [Prometheus Blackbox Exporter](https://github.com/prometheus/blackbox_exporter) on a Kubernetes cluster. It uses Helm to deploy the exporter from the `prometheus-community` chart repository.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Kubernetes Cluster**: A running Kubernetes cluster. This role is specifically designed to work with a `k3s` cluster, and it expects the `kubeconfig` file to be located at `/etc/rancher/k3s/k3s.yaml`.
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
      - name: blackbox-exporter
        src: file:///path/to/your/local/ansible-role-blackbox-exporter
    ```

    Replace `/path/to/your/local/ansible-role-blackbox-exporter` with the actual path to the `ansible-role-blackbox-exporter` directory.

2.  **Create a Playbook**: Create a new playbook file (e.g., `deploy-blackbox-exporter.yml`) and add the following content:

    ```yaml
    ---
    - name: Deploy Prometheus Blackbox Exporter
      hosts: your_kubernetes_master_node
      become: yes
      roles:
        - role: blackbox-exporter
    ```

    Replace `your_kubernetes_master_node` with the hostname or IP address of your Kubernetes master node.

3.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file deploy-blackbox-exporter.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## Configuration

The role deploys the Blackbox Exporter with a default configuration. You can customize the installation by modifying the `tasks/main.yml` file in the role directory. For example, you can change the service type, add or remove probing modules, or change the namespace where the exporter is deployed.

The default configuration includes the following:

*   **Service Type**: `LoadBalancer`
*   **Probing Modules**:
    *   `http_2xx`: For checking HTTP/S endpoints.
    *   `tcp`: For generic TCP port checks.
    *   `icmp`: For ping/ICMP checks.
