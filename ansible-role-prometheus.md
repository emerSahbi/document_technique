# Technical Installation Guide: ansible-role-prometheus

This document provides a technical guide on how to install and use the `ansible-role-prometheus` Ansible role.

## Overview

This Ansible role automates the deployment and configuration of Prometheus on a Kubernetes cluster, specifically designed to work with `k3s`. It dynamically configures Prometheus to scrape metrics from various targets, including operating system metrics (via Node Exporter), ICMP (ping checks), and TCP service availability (via Blackbox Exporter probes).

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the Kubernetes master node for deploying Helm charts. You can achieve this by using the `become: yes` directive in your playbook.
*   **Kubernetes Cluster**: A running Kubernetes cluster, preferably `k3s`, as the role explicitly depends on `ansible-role-k3s`. The `kubeconfig` file is expected at `/etc/rancher/k3s/k3s.yaml`.
*   **Helm**: Helm must be installed on the control node.
*   **Ansible Collections**: The `kubernetes.core` collection is required for Helm and Kubernetes resource management.
    ```bash
    ansible-galaxy collection install kubernetes.core
    ```
*   **Monitoring Targets**: For full functionality, ensure `ansible-role-node-exporter` and `ansible-role-blackbox-exporter` are deployed on your target nodes if you wish to monitor them.

## Installation and Usage

The installation and usage process involves the following steps:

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
      - name: prometheus
        src: file:///path/to/your/local/ansible-role-prometheus
    ```

    Replace `/path/to/your/local/ansible-role-prometheus` with the actual path to the `ansible-role-prometheus` directory.

2.  **Prepare Ansible Inventory**:
    This role heavily relies on a structured Ansible inventory to define monitoring targets. You should define groups for different types of monitoring:
    *   `monitor-os`: Hosts in this group will be scraped for OS metrics, typically by a Node Exporter running on them.
    *   `monitor-icmp`: Hosts in this group will be pinged (ICMP) by the Blackbox Exporter.
    *   `monitored_hosts`: Hosts in this group can have `targets` defined (e.g., specific interfaces and ports) for TCP Blackbox Exporter probes.

    Example inventory structure (`inventory.ini`):

    ```ini
    [kubernetes_master]
    master_node ansible_host=192.168.1.10

    [monitor-os]
    server1 ansible_host=192.168.1.11 global_sandbox_name=mysandbox
    server2 ansible_host=192.168.1.12 global_sandbox_name=mysandbox

    [monitor-icmp]
    server1 ansible_host=192.168.1.11 global_sandbox_name=mysandbox
    server2 ansible_host=192.168.1.12 global_sandbox_name=mysandbox

    [monitored_hosts]
    server3 ansible_host=192.168.1.13 global_sandbox_name=mysandbox user_network_ip=10.0.0.1
    [server3:vars]
    targets=[{"interface": "eth0", "port": "80"}, {"interface": "eth0", "port": "443"}]
    ```

    Ensure that relevant host variables like `ansible_host`, `global_sandbox_name`, `inventory_hostname`, and `user_network_ip` (if used for TCP probes) are set for your targets.

3.  **Create a Playbook**: Create a new playbook file (e.g., `deploy-prometheus.yml`) and add the following content:

    ```yaml
    ---
    - name: Deploy Prometheus Monitoring Stack
      hosts: kubernetes_master # Target your Kubernetes master node
      become: yes
      vars:
        global_sandbox_allocation_unit_id: "my-sandbox-id" # MANDATORY for Prometheus job names
        # Optional variables for advanced customization:
        # custom_os_metric_relabel_configs:
        #   - source_labels: [__name__]
        #     regex: "(node_cpu_seconds_total)"
        #     action: keep
        # custom_os_relabel_configs: []
        # customScrapeConfigs: [] # Raw Prometheus scrape config entries
      roles:
        - role: k3s # Ensure k3s is installed
        - role: prometheus
    ```

    Replace `kubernetes_master` with the hostname or group that points to your Kubernetes master node.

4.  **Define Variables**:
    *   `global_sandbox_allocation_unit_id` (Mandatory): Used to construct unique job names for Prometheus.
    *   `custom_os_metric_relabel_configs` (Optional): A list of Prometheus metric relabel configurations to apply to OS metrics.
    *   `custom_os_relabel_configs` (Optional): A list of Prometheus relabel configurations to apply to OS metrics.
    *   `customScrapeConfigs` (Optional): A list of raw Prometheus `scrape_config` objects to be merged with the role's generated configurations.

5.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file deploy-prometheus.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## What the Role Does:

The role performs the following actions:

1.  **Adds Helm Repository**: Adds the `prometheus-community` Helm repository.
2.  **Gathers Targets**: Dynamically collects monitoring targets for OS metrics, ICMP probes, and TCP probes based on your Ansible inventory and host variables.
3.  **Generates `scrapeConfigs`**: Creates Prometheus `scrape_config` entries, including:
    *   A job for `monitor-os` hosts to scrape Node Exporter metrics (expected on port 9100).
    *   A Blackbox Exporter job for `monitor-icmp` hosts to perform ICMP pings.
    *   A Blackbox Exporter job for `monitored_hosts` to perform TCP checks on specified interfaces and ports.
4.  **Deploys Prometheus**: Installs the `kube-prometheus-stack` Helm chart into the `prometheus` namespace.
    *   `alertmanager` and `grafana` components within the stack are disabled.
    *   The Prometheus service is configured as a `LoadBalancer`.
    *   The dynamically generated `scrapeConfigs` (including any `customScrapeConfigs`) are injected into the Prometheus configuration.
