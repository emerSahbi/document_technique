# Technical Installation Guide: ansible-role-sandbox-logging-forward

This document provides a technical guide on how to install and use the `ansible-role-sandbox-logging-forward` Ansible role.

## Overview

This Ansible role configures a Linux device (typically a sandbox host) to forward its local logs to a specified remote log management host using `rsyslog`. It is adaptable for different sandbox environments (local vs. cloud) and supports encrypted communication using TLS.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine for installing `rsyslog`, configuring firewall rules, and modifying system-level logging configurations. You can achieve this by using the `become: yes` directive in your playbook.
*   **Internet/Network Connectivity**: The target machine needs network access to the remote log host (`slf_destination`).
*   **`rsyslog`**: The `rsyslog` package will be installed by this role, but a functional `rsyslog` daemon is required for log forwarding.
*   **TLS Certificates (for TLS forwarding)**: If `slf_destination_protocol` is set to `tls`, appropriate TLS certificates (CA, client cert, client key) must be provided and accessible on the target host.

## Installation and Usage

The installation and usage process involves the following steps:

1.  **Create a Playbook**: Create a new playbook file (e.g., `configure-log-forwarding.yml`) and add the following content:

    ```yaml
    ---
    - name: Configure Sandbox Log Forwarding
      hosts: your_sandbox_host # Replace with your target host group or name
      become: yes
      vars:
        # --- MANDATORY VARIABLES ---
        slf_destination: "your_remote_log_host_ip_or_hostname" # E.g., "192.168.1.10" or "logserver.example.com"

        # --- CONDITIONAL MANDATORY VARIABLES (based on slf_local_env) ---
        # If slf_local_env is TRUE (local sandbox):
        # slf_user_id: "your_user_id"
        # slf_access_token: "your_access_token"
        #
        # If slf_local_env is FALSE (cloud environment - default):
        # slf_sandbox_id: "your_sandbox_id"
        # slf_pool_id: "your_pool_id"

        # --- OPTIONAL VARIABLES ---
        # slf_local_env: false # Set to true for local sandbox configuration
        # slf_sandbox_name: "my-sandbox-name"
        # slf_destination_port: "514"
        # slf_destination_protocol: "tcp" # Options: "tcp", "tls", "udp"
        # slf_forward_log_severity: "*" # E.g., "auth.info", "*.err", "*" (all)
        # slf_syslogtag_regexes: ['bash.command', 'msf.command'] # Filters for specific log tags

        # --- TLS CONFIGURATION (if slf_destination_protocol is "tls") ---
        # slf_rsyslog_ca_cert_file: "/path/to/ca.pem"
        # slf_rsyslog_cert_file: "/path/to/client.pem"
        # slf_rsyslog_key_file: "/path/to/client-key.pem"
      roles:
        - role: ansible-role-sandbox-logging-forward
    ```

    Replace `your_sandbox_host` with the hostname or group that points to your sandbox machine.

2.  **Define Variables**: Carefully define the mandatory variables based on your environment (`slf_local_env`).

    *   **`slf_destination` (Mandatory)**: The target IP address or hostname of the remote log aggregation server.
    *   **`slf_local_env` (Optional, default: `false`)**: Set to `true` if the sandbox is in a local environment. This changes which other variables become mandatory.
    *   **Conditional Mandatory Variables**:
        *   If `slf_local_env` is `true`: `slf_user_id` and `slf_access_token` are required.
        *   If `slf_local_env` is `false`: `slf_sandbox_id` and `slf_pool_id` are required.
    *   **Optional Parameters**: `slf_sandbox_name`, `slf_destination_port`, `slf_destination_protocol`, `slf_forward_log_severity`, `slf_syslogtag_regexes`.
    *   **TLS Parameters (if `slf_destination_protocol: tls`)**: `slf_rsyslog_ca_cert_file`, `slf_rsyslog_cert_file`, `slf_rsyslog_key_file`.

3.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file configure-log-forwarding.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## What the Role Does:

The role performs the following actions on the target host:

1.  **Variable Validation**: Asserts that all necessary mandatory variables are defined according to the `slf_local_env` setting.
2.  **Installs `rsyslog`**: Ensures the `rsyslog` package is installed.
3.  **Configures TLS (if `slf_destination_protocol` is `tls`)**: Manages the placement and permissions of CA, client certificate, and private key files for secure communication.
4.  **Generates `rsyslog` Configuration**: Creates a configuration file (`/etc/rsyslog.d/60-forward-to-man.conf`) that instructs `rsyslog` to forward logs:
    *   To the `slf_destination` host and `slf_destination_port`.
    *   Using the specified `slf_destination_protocol`.
    *   Filtering logs based on `slf_forward_log_severity` and `slf_syslogtag_regexes`.
    *   Adding sandbox and user/access token information (depending on the environment) to the forwarded logs.
5.  **Restarts `rsyslog`**: Ensures the `rsyslog` service is restarted to apply the new configuration.
