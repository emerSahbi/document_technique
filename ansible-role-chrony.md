# Technical Installation Guide: ansible-role-chrony

This document provides a technical guide on how to install and use the `ansible-role-chrony` Ansible role.

## Overview

This Ansible role installs and configures the `chrony` service on Debian-based systems. It sets the system's timezone and configures it to synchronize with a Network Time Protocol (NTP) server.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine. You can achieve this by using the `become: yes` directive in your playbook.

## Installation

The installation process involves the following steps:

1.  **Create a Playbook**: Create a new playbook file (e.g., `setup-chrony.yml`) and add the following content:

    ```yaml
    ---
    - name: Setup Chrony
      hosts: your_target_server
      become: yes
      roles:
        - role: ansible-role-chrony
          chrony_timezone: "Europe/Prague"
          chrony_ntp_server: "pool.ntp.org"
    ```

    Replace `your_target_server` with the hostname or IP address of your target server.

2.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file setup-chrony.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## Configuration

You can customize the role's behavior by setting the following variables in your playbook:

*   `chrony_timezone`: The timezone to be set on the target machine. A list of valid timezones can be found on [Wikipedia](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). The default value is `Etc/UTC`.

*   `chrony_ntp_server`: The NTP server or pool to use for time synchronization. The default value is `1.debian.pool.ntp.org`.

If you do not provide these variables in your playbook, the role will use the default values.
