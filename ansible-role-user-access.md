# Technical Installation Guide: ansible-role-user-access

This document provides a technical guide on how to install and use the `ansible-role-user-access` Ansible role.

## Overview

This Ansible role is designed to manage user access on Linux systems, primarily focusing on setting up SSH authorized keys and optionally managing user passwords. It can either create a new user with specified access configurations or remove an existing user. This role is particularly useful in sandbox environments where dynamic user provisioning and access control are required.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine for user management, modifying SSH configurations, and potentially `/etc/sudoers`. You can achieve this by using the `become: yes` directive in your playbook.
*   **SSH Public Key File**: If you are setting an SSH public key, the file must exist on the Ansible control node at the path specified by `user_access_ssh_public_key`.

## Installation and Usage

The installation and usage process involves the following steps:

1.  **Create a Playbook**: Create a new playbook file (e.g., `manage-user-access.yml`) and add the following content:

    ```yaml
    ---
    - name: Manage User Access
      hosts: your_target_server # Replace with your target host group or name
      become: yes
      vars:
        user_access_username: "sandbox_user" # Default is "user-access"
        user_access_password: "MySecurePassword123" # Optional: set a password
        user_access_ssh_public_key: "/path/to/your/ssh/id_rsa.pub" # Optional: path on Ansible controller
        user_access_ssh_public_key_options: "no-port-forwarding,no-X11-forwarding" # Optional: SSH options
        user_access_sudo: True # Optional: grant passwordless sudo
        user_access_present: True # Set to False to remove the user
      roles:
        - role: ansible-role-user-access
    ```

    Replace `your_target_server` with the hostname or IP address of the server where you want to manage user access.

2.  **Define Variables**:

    *   **`user_access_username` (Optional, default: `user-access`)**: The name of the user to be managed.
    *   **`user_access_password` (Optional)**: If defined, a password will be set for the user. It will be hashed using `sha512`. Enabling this will also configure SSH to allow password authentication.
    *   **`user_access_ssh_public_key` (Optional)**: The absolute path on the Ansible control node to the SSH public key file that will be added to the user's `authorized_keys`. It defaults to `global_ssh_public_user_key` if defined, or a deprecated hostvar.
    *   **`user_access_ssh_public_key_options` (Optional, default: `""`)**: Options to be added to the `authorized_keys` entry (e.g., `no-port-forwarding`).
    *   **`user_access_present` (Optional, default: `True`)**: A boolean. Set to `True` to ensure the user exists and is configured. Set to `False` to ensure the user is removed.
    *   **`user_access_sudo` (Optional, default: `False`)**: A boolean. If `True`, the user will be granted passwordless sudo access.
    *   **`user_access_shell` (Optional, default: `/bin/bash` or `/bin/zsh` for Kali)**: The shell assigned to the user.

3.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file manage-user-access.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## What the Role Does:

The role performs actions based on the `user_access_present` variable:

### When `user_access_present` is `True` (Default behavior - creating/configuring user):

1.  **Ensures User Existence**: Creates the user (`user_access_username`) if they do not exist, assigning the specified shell.
2.  **Configures Home Directory**: Sets appropriate ownership and permissions for the user's home directory and the `.ssh` subdirectory.
3.  **Adds SSH Public Key**: Adds the content of the `user_access_ssh_public_key` file to the user's `~/.ssh/authorized_keys` file, including any specified `user_access_ssh_public_key_options`. This enables passwordless SSH login.
4.  **Sets Password (if provided)**: If `user_access_password` is defined, it sets the user's password and configures the SSH daemon (`sshd`) to allow password authentication and challenge-response authentication. It intelligently handles `sshd_config` entries to prevent duplication.
5.  **Grants Sudo Access (if enabled)**: If `user_access_sudo` is `True`, it adds an entry to `/etc/sudoers` to grant the user passwordless sudo privileges.
6.  **Reloads SSH Service**: If SSH daemon configuration changes are made, the SSH service is reloaded to apply them.

### When `user_access_present` is `False` (Removing user):

1.  **Removes User**: Deletes the user specified by `user_access_username` and removes their home directory.
