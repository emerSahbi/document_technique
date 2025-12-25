# Technical Installation Guide: ansible-role-iptables

This document provides a technical guide on how to install and use the `ansible-role-iptables` Ansible role.

## Overview

This Ansible role configures `iptables` rules on Debian-based systems and ensures their persistence across reboots. It leverages the `iptables-persistent` package and the `ansible.builtin.iptables` module to manage firewall rules effectively.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine. You can achieve this by using the `become: yes` directive in your playbook.
*   **Facts Gathering**: The role uses Ansible facts, so ensure `gather_facts: yes` (the default) in your playbook.

## Installation and Usage

The installation and usage process involves the following steps:

1.  **Create a Playbook**: Create a new playbook file (e.g., `configure-firewall.yml`) and add the following content:

    ```yaml
    ---
    - name: Configure iptables rules
      hosts: your_target_server
      become: yes
      vars:
        iptables_rules:
          - table: nat
            chain: POSTROUTING
            out_interface: eth0
            jump: MASQUERADE
          - chain: INPUT
            protocol: tcp
            destination_port: 22
            jump: ACCEPT
          - chain: INPUT
            jump: DROP
      roles:
        - role: ansible-role-iptables
    ```

    Replace `your_target_server` with the hostname or IP address of the server where you want to configure `iptables`.

2.  **Define `iptables_rules`**: This is an optional variable that defines the `iptables` rules to be applied. It should be a list of dictionaries, where each dictionary represents an `iptables` rule and its parameters. The parameters correspond directly to the arguments of the `ansible.builtin.iptables` module (e.g., `table`, `chain`, `protocol`, `destination_port`, `jump`).

    If `iptables_rules` is not defined or is an empty list, the role will only install `iptables-persistent` and enable the service without adding any specific rules.

3.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file configure-firewall.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## Configuration Details

The role will perform the following actions:
*   Configure `debconf` settings for `iptables-persistent` to prevent automatic saving of all rules, ensuring only rules explicitly defined by Ansible are persistent.
*   Install the `iptables-persistent` package.
*   Apply the `iptables` rules specified in `iptables_rules`.
*   Enable and start the `netfilter-persistent` service to ensure the configured rules are loaded at boot time.
