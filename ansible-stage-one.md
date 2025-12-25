# Technical Installation Guide: ansible-stage-one

This document provides a technical guide on how to install and use the `ansible-stage-one` project, which is a collection of Ansible playbooks and configurations for provisioning a complex sandbox environment.

## Overview

`ansible-stage-one` is an orchestration project that leverages a suite of Ansible roles to set up a comprehensive sandbox. It covers aspects such as network configuration, user access management, logging, and monitoring components (Prometheus, Node/Windows Exporter, Blackbox Exporter). It's designed to be a "stage one" provisioning step for these environments.

## Prerequisites

Before you can use this project, you need the following:

*   **Ansible**: Ansible must be installed on your control node (the machine from which you will run the playbooks).
*   **Ansible Collections**: Ensure you have the `kubernetes.core` and `community.docker` Ansible collections installed if roles like `prometheus`, `blackbox-exporter`, or Docker-related tasks are used:
    ```bash
    ansible-galaxy collection install kubernetes.core community.docker
    ```
*   **Root Access**: Playbooks often require `become: yes` to perform system-level changes on target machines.
*   **Network Connectivity**: All target machines must be reachable from the Ansible control node via SSH (for Linux) or WinRM (for Windows).
*   **Comprehensive Ansible Inventory**: This project relies heavily on a well-defined Ansible inventory that specifies host groups and variables for all target machines.

## Installation and Usage

To set up your environment using `ansible-stage-one`, follow these steps:

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/cyberrangecz/ansible-stage-one.git
    cd ansible-stage-one/provisioning
    ```

2.  **Install Dependent Ansible Roles**: The `playbook.yml` orchestrates numerous custom Ansible roles. You must install these roles using `ansible-galaxy` with the provided `requirements.yml` file:
    ```bash
    ansible-galaxy install -r requirements.yml
    ```
    This command will download and install all the roles specified in `requirements.yml` into your Ansible roles path.

3.  **Prepare your Ansible Inventory**:
    Create or update your Ansible inventory file (e.g., `inventory.ini` or `hosts.ini`) with the host groups and variables expected by the `playbook.yml`. This is critical for the playbook's dynamic behavior.
    Key host groups used by the playbook include:
    *   `management`, `routers`, `ssh_nodes`, `windows_hosts`
    *   `man` (management node), `uan` (user access node), `proxy-jump`
    *   `docker_hosts`
    *   `monitor-os`, `monitor-icmp`, `monitored_hosts` (for Prometheus targets)

    You will need to define variables such as:
    *   `ansible_host` (IP address/hostname of target)
    *   `ansible_user`, `ansible_password` (for SSH/WinRM)
    *   `global_sandbox_name`, `global_ssh_public_user_key`, `global_head_ip`, `global_syslog_destination_port`
    *   `user_network_ip` (for specific network configurations)
    *   `targets` (for `monitored_hosts` for TCP probes)

    Example snippet for a Linux host:
    ```ini
    [management]
    man_node ansible_host=192.168.1.10 ansible_user=ubuntu ansible_ssh_private_key_file=/path/to/key

    [monitor-os]
    server1 ansible_host=192.168.1.11 global_sandbox_name=my_sandbox
    ```
    Example snippet for a Windows host:
    ```ini
    [windows_hosts]
    win_server ansible_host=192.168.1.20 ansible_user=Administrator ansible_password=YourAdminPass ansible_connection=winrm ansible_port=5986 ansible_winrm_server_cert_validation=ignore
    ```

4.  **Run the Playbook**:
    Execute the main playbook from the `provisioning/` directory:
    ```bash
    ansible-playbook -i your_inventory_file playbook.yml
    ```
    Replace `your_inventory_file` with the path to your inventory.

## What the Project Does:

The `playbook.yml` performs a series of plays to set up the sandbox environment:

*   **Connectivity Check**: Pings all hosts to verify SSH/WinRM connectivity.
*   **Network Configuration**:
    *   Configures network interfaces on `management` and `routers` nodes using `ansible-role-interface` and Jinja2 templating based on inventory variables.
    *   Sets up IP forwarding.
    *   Configures Netplan on `ssh_nodes` (excluding `routers` and `windows_hosts`) for dynamic IP assignment.
*   **System Services Installation**: Installs `chrony` and `guacd` (Guacamole proxy daemon) on the `man` node.
*   **Network Address Translation (NAT) and Logging**:
    *   Sets up NAT on the `man` node using `ansible-role-iptables`.
    *   Configures log forwarding to a central log host using `ansible-role-man-logging-forward`.
*   **Firewall Rules**: Implements DROP rules on the `man` node to restrict private IP range access.
*   **User Access Management**:
    *   Configures user access on `man` and `uan` nodes using `ansible-role-user-access` to distribute SSH keys.
    *   Manages user access on `proxy-jump` nodes for sandbox and management users, including creation and removal based on variables.
    *   Configures user access for `user_accessible_nodes` (Linux and Windows) with specific usernames, passwords, and sudo/admin privileges.
*   **Hostname Normalization**: Removes sandbox stack name prefixes from hostnames on both Linux and Windows nodes.
*   **Docker Environment Setup**: On `docker_hosts`, it installs Docker, `docker-compose`, adds users to the Docker group, copies user keys and container definitions, and builds Docker containers.
*   **Monitoring Deployment**:
    *   Deploys Prometheus and Blackbox Exporter on the `man` node.
    *   Deploys Node Exporter on Linux `monitor-os` hosts.
    *   Deploys Windows Exporter on Windows `monitor-os` hosts.
    *   Includes logic to deploy exporters on all hosts if `monitor-os` group is empty.
