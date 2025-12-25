# Technical Installation Guide: ansible-role-man-logging-forward

This document provides a technical guide on how to install and use the `ansible-role-man-logging-forward` Ansible role.

## Overview

This Ansible role configures a Linux device to function as a syslog-ng server. Its primary purpose is to listen for syslog messages from other devices (e.g., those configured with `sandbox-logging-forward`), and then forward these collected logs to a central log management server ("head") using TCP (following the RFC5424 standard).

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine for installing packages, configuring firewall rules, and managing services. You can achieve this by using the `become: yes` directive in your playbook.
*   **Network Connectivity**: The target machine must be able to receive incoming connections on the configured syslog port (default TCP 514) and connect to the `kmlf_destination` log host.

## Installation and Usage

The installation and usage process involves the following steps:

1.  **Create a Playbook**: Create a new playbook file (e.g., `setup-log-forwarder.yml`) and add the following content:

    ```yaml
    ---
    - name: Configure MAN Logging Forwarder
      hosts: your_man_node # Replace with your target host group or name
      become: yes
      vars:
        kmlf_destination: "your_head_server_ip_or_hostname" # MANDATORY
        # Optional variables:
        # kmlf_source_ip: "0.0.0.0"
        # kmlf_source_port: "514"
        # kmlf_source_protocol: "tcp"
        # kmlf_destination_port: "515"
      roles:
        - role: ansible-role-man-logging-forward
    ```

    Replace `your_man_node` with the hostname or IP address of the server that will act as the log forwarder.

2.  **Define Variables**:

    *   **`kmlf_destination` (Mandatory)**: A resolvable hostname or IP address of the central log host where logs will be forwarded.
    *   **`kmlf_source_ip` (Optional)**: The IP address on which `syslog-ng` will listen for incoming messages. Default is `0.0.0.0` (all interfaces).
    *   **`kmlf_source_port` (Optional)**: The TCP/UDP port on which `syslog-ng` will listen for incoming messages. Default is `514`.
    *   **`kmlf_source_protocol` (Optional)**: The protocol (`tcp` or `udp`) `syslog-ng` uses to receive messages. Default is `tcp`.
    *   **`kmlf_source_max_connections` (Optional)**: Maximum number of simultaneous incoming connections.
    *   **`kmlf_destination_port` (Optional)**: The port of the `kmlf_destination` log host to which logs will be forwarded. Default is `515`.
    *   **`kmlf_destination_protocol` (Optional)**: The transport protocol (`tcp` or `udp`) used for forwarding logs to the destination. Default is `tcp`.

3.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file setup-log-forwarder.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## What the Role Does:

When executed, the role performs the following actions:

1.  **Validates Variables**: Checks if the mandatory `kmlf_destination` variable is defined.
2.  **Installs `syslog-ng`**: Installs the `syslog-ng` package on the target system.
3.  **Configures Firewall**: Adds an `iptables` rule to allow incoming TCP connections on port 514 (or `kmlf_source_port` if overridden) and saves the `iptables` rules.
4.  **Generates `syslog-ng` Configuration**: Creates `syslog-ng` configuration files (`/etc/syslog-ng/syslog-ng.conf` and `/etc/syslog-ng/conf.d/forward-rfc5424-messages.conf`) based on the provided variables, setting up the listening source and the forwarding destination.
5.  **Restarts `syslog-ng`**: Restarts the `syslog-ng` service to apply the new configuration.
