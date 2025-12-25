# Technical Installation Guide: ansible-role-user-access-windows

This document provides a technical guide on how to install and use the `ansible-role-user-access-windows` Ansible role.

## Overview

This Ansible role is designed to manage user access on Windows systems. Its primary functionalities include:
*   Creating or ensuring the existence of a user.
*   Setting up SSH authorized keys for the user.
*   Optionally setting a password for the user.
*   Optionally granting the user administrator privileges.
*   Optionally enabling Remote Desktop Protocol (RDP) access.

This role is particularly useful for automating initial user setup and access configuration in Windows-based sandbox or lab environments.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible Control Node**: A Linux machine with Ansible installed.
*   **Windows Target Host**: A Windows machine configured to allow WinRM connections. Refer to Ansible's documentation on [Windows Remote Management](https://docs.ansible.com/ansible/latest/user_guide/windows_winrm.html) for setup details.
*   **Root/Administrator Access**: The Ansible connection user on the Windows target must have administrative privileges to perform user management and system configuration changes.
*   **SSH Public Key File**: If `user_access_ssh_public_key` is provided, the specified public key file must exist on the Ansible control node.

## Installation and Usage

The installation and usage process involves the following steps:

1.  **Configure Ansible Inventory for Windows**: Ensure your Ansible inventory file (`hosts.ini` or similar) is configured to connect to your Windows hosts using WinRM.

    ```ini
    [windows]
    win_server ansible_host=your_windows_ip ansible_user=Administrator ansible_password=YourAdminPassword ansible_connection=winrm ansible_port=5986 ansible_winrm_server_cert_validation=ignore
    ```

    (Note: `ansible_winrm_server_cert_validation=ignore` is for testing; for production, set up proper SSL certificate validation).

2.  **Create a Playbook**: Create a new playbook file (e.g., `manage-windows-user.yml`) and add the following content:

    ```yaml
    ---
    - name: Manage User Access on Windows
      hosts: windows # Target your Windows host group
      gather_facts: false # Optional, as win_user_profile gathers some facts
      vars:
        user_access_username: "sandbox_user" # Default is "user-access"
        user_access_password: "MyComplexPassword123!" # Optional: set a password
        user_access_ssh_public_key: "/home/ansible_user/.ssh/id_rsa.pub" # Optional: path on Ansible control node
        user_access_admin: True # Optional: grant admin privileges (Default: False)
        user_access_rdp: True # Optional: enable RDP access (Default: True)
      roles:
        - role: ansible-role-user-access-windows
    ```

    Replace `your_windows_ip` with the actual IP or hostname, and `ansible_user`/`ansible_password` with appropriate credentials. Adjust variable values as needed.

3.  **Define Variables**:

    *   **`user_access_username` (Optional, default: `user-access`)**: The name of the user to be managed on the Windows system.
    *   **`user_access_password` (Optional)**: If defined, this password will be set for the user.
    *   **`user_access_ssh_public_key` (Optional)**: The absolute path on the Ansible **control node** to the SSH public key file (e.g., `id_rsa.pub`). The content of this file will be added to the user's `C:\Users\<username>\.ssh\authorized_keys`.
    *   **`user_access_admin` (Optional, default: `False`)**: A boolean value. If `True`, the user will be added to the local "Administrators" group.
    *   **`user_access_rdp` (Optional, default: `True`)**: A boolean value. If `True`, Remote Desktop Protocol will be enabled on the Windows host (registry change and firewall rule).

4.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file manage-windows-user.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## What the Role Does:

The role performs the following actions on the Windows target host:

1.  **Ensures User Existence**: Uses `win_user` to create the user (`user_access_username`) if they do not exist.
2.  **Ensures User Profile**: Uses `win_user_profile` to ensure the user's profile directory (`C:\Users\<username>`) exists.
3.  **Sets up SSH Access**:
    *   Creates the `C:\Users\<username>\.ssh` directory.
    *   Copies the content of `user_access_ssh_public_key` from the Ansible control node to `C:\Users\<username>\.ssh\authorized_keys`, enabling SSH login for the user.
4.  **Sets Password (if provided)**: If `user_access_password` is defined, it sets the user's password using `win_user`.
5.  **Grants Administrator Privileges (if `user_access_admin: True`)**: Adds the user to the local "Administrators" group using `win_user`.
6.  **Enables RDP (if `user_access_rdp: True`)**:
    *   Modifies the Windows Registry (`HKLM:\System\CurrentControlSet\Control\Terminal Server\fDenyTSConnections`) to enable RDP.
    *   Adds a Windows Firewall rule (`win_firewall_rule`) to allow incoming TCP traffic on port 3389 (default RDP port).
