# Technical Installation Guide: ansible-role-sandbox-logging-bash

This document provides a technical guide on how to install and use the `ansible-role-sandbox-logging-bash` Ansible role.

## Overview

This Ansible role configures Linux systems to log terminal commands executed in Bash and Zsh shells. It ensures that commands are captured for auditing and analysis, which is crucial in sandbox environments for tracking user activity.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine to modify system-wide configuration files (e.g., `/etc/bashrc.d/`, `/etc/zshrc`). You can achieve this by using the `become: yes` directive in your playbook.
*   **Bash/Zsh**: The target machine must have Bash and/or Zsh installed if you intend to log commands from those shells.
*   **`logger` command**: The `logger` command, which writes entries to the system log, must be available on the target system.

## Installation and Usage

The installation and usage process involves the following steps:

1.  **Create a Playbook**: Create a new playbook file (e.g., `enable-bash-logging.yml`) and add the following content:

    ```yaml
    ---
    - name: Enable Bash and Zsh command logging
      hosts: your_sandbox_hosts # Replace with your target host group or name
      become: yes
      roles:
        - role: ansible-role-sandbox-logging-bash
    ```

    Replace `your_sandbox_hosts` with the hostname or group that points to your sandbox machines.

2.  **Define Variables (Optional)**:
    *   `slb_new_user_zshrc`: Path to the default `.zshrc` for new users. Default is `/etc/skel/.zshrc`. This variable is primarily used internally.

3.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file enable-bash-logging.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## What the Role Does:

The role performs the following actions:

### For Bash Shell Logging:

1.  **Ensures `/etc/bashrc.d/` exists**: Creates the directory `/etc/bashrc.d/` if it doesn't already exist.
2.  **Modifies `.bashrc`**: Adds a block to the main `.bashrc` file (e.g., `/etc/bash.bashrc`) to source all `.sh` scripts found in `/etc/bashrc.d/`.
3.  **Installs `log_commands.sh`**: Copies a script named `log_commands.sh` into `/etc/bashrc.d/`. This script contains the logic for capturing and logging executed Bash commands using the `logger` utility.
4.  **Installs `profile-history.sh`**: Copies a script named `profile-history.sh` into `/etc/bashrc.d/`. This script likely configures Bash history settings to enhance logging capabilities.

### For Zsh Shell Logging:

1.  **Detects Zsh Users**: Identifies users configured to use Zsh as their login shell.
2.  **Modifies User `.zshrc` and Global `/etc/zshrc`**:
    *   It attempts to prefix any existing `precmd` functions in user-specific `.zshrc` files and the global `/etc/zshrc` with `default-` to prevent conflicts.
    *   It injects a `preexec` function into the global `zshrc` file. This `preexec` function is designed to call `log-zsh-command` (defined in `log_commands.sh`, which is sourced) before a command is executed, ensuring Zsh commands are logged.
