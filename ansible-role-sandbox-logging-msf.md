# Technical Installation Guide: ansible-role-sandbox-logging-msf

This document provides a technical guide on how to install and use the `ansible-role-sandbox-logging-msf` Ansible role.

## Overview

This Ansible role configures local logging for Metasploit console commands. It modifies the Metasploit framework's `msfconsole` to ensure both correct and incorrect commands are recorded in the history file, and then sets up `rsyslog` to capture and forward these logs. This is particularly useful for auditing and analysis in cybersecurity training and sandbox environments.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine to install `rsyslog`, modify system files, and patch Metasploit framework files. You can achieve this by using the `become: yes` directive in your playbook.
*   **Metasploit**: The Metasploit framework must be installed on the target machine prior to running this role.
*   **`rsyslog`**: The `rsyslog` package will be installed by this role, but a functional `rsyslog` daemon is required.

## Installation and Usage

The installation and usage process involves the following steps:

1.  **Create a Playbook**: Create a new playbook file (e.g., `enable-msf-logging.yml`) and add the following content:

    ```yaml
    ---
    - name: Enable Metasploit command logging
      hosts: your_kali_host # Replace with your target host group or name (e.g., Kali Linux)
      become: yes
      roles:
        - role: ansible-role-sandbox-logging-msf
    ```

    Replace `your_kali_host` with the hostname or group that points to your Metasploit-enabled machine.

2.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file enable-msf-logging.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## What the Role Does:

The role performs the following actions on the target host:

1.  **Updates APT Cache**: Ensures the `apt` package cache is updated.
2.  **`rsyslog` Configuration (`tasks/rsyslog.yml`)**:
    *   Ensures `rsyslog` is installed.
    *   Identifies existing users and their `.msf4/history` file paths.
    *   Ensures the necessary `.msf4` directories and history files exist with correct ownership.
    *   Creates `/etc/rsyslog.d/150-msf.conf` from a template, configuring `rsyslog` to capture and process Metasploit logs.
    *   Ensures `/var/log/syslog` has `root:root` ownership.
    *   Restarts the `rsyslog` service to apply changes.
3.  **Metasploit Patching (`tasks/metasploit-patch.yml`)**:
    *   Locates the `shell.rb` file within the Metasploit framework installation (e.g., `/opt/metasploit-framework/embedded/framework/lib/rex/ui/text/shell.rb`).
    *   Patches a specific line in `shell.rb` to modify the behavior of command logging. Specifically, it changes `ret = run_single(line)` to `ret = run_single(line); ret = 0`. This modification ensures that `msfconsole` records all commands, including those that might be syntactically incorrect or result in errors, into its history.
    *   Creates a backup of the original `shell.rb` file (`shell.rb.YYYY-MM-DD@HH:MM:SS~ansible`).
