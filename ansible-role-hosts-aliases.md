# Technical Installation Guide: ansible-role-hosts-aliases

This document provides a technical guide on how to install and use the `ansible-role-hosts-aliases` Ansible role.

## Overview

This Ansible role adds records of hosts and their corresponding IP addresses to the `/etc/hosts` file on Linux-based systems. This is useful for providing name resolution for internal services or for creating a custom DNS-like setup without a full DNS server.

## Prerequisites

Before you can use this role, you need the following:

*   **Ansible**: Ansible must be installed on the machine that will be used to run the playbook.
*   **Root Access**: The role requires root access to the target machine. You can achieve this by using the `become: yes` directive in your playbook.
*   **Facts Gathering**: It's recommended to have `gather_facts: yes` (the default) in your playbook if you plan to use dynamic inventory or complex host variable manipulation, though this specific role doesn't strictly depend on all facts.

## Installation and Usage

The installation and usage process involves the following steps:

1.  **Create a Playbook**: Create a new playbook file (e.g., `add-host-aliases.yml`) and add the following content:

    ```yaml
    ---
    - name: Add host aliases to /etc/hosts
      hosts: your_target_server
      become: yes
      vars:
        hosts_aliases_nodes_ip:
          node_1: 10.10.10.1
          node_2: 10.10.20.1
          # Add more hosts as needed
      roles:
        - role: ansible-role-hosts-aliases
    ```

    Replace `your_target_server` with the hostname or IP address of the server where you want to add the host aliases.

2.  **Define `hosts_aliases_nodes_ip`**: This is a mandatory variable. It should be a dictionary where the keys are the hostnames (aliases) you want to add, and the values are their corresponding IP addresses. You can define this variable in your playbook, in an inventory file, or through other Ansible variable management mechanisms.

3.  **Run the Playbook**: Execute the playbook using the `ansible-playbook` command:

    ```bash
    ansible-playbook -i your_inventory_file add-host-aliases.yml
    ```

    Replace `your_inventory_file` with the path to your Ansible inventory file.

## Example (KYPO-CRP specific)

The `README.md` provides an example suitable for the KYPO-CRP platform, demonstrating how to dynamically construct the `hosts_aliases_nodes_ip` variable from inventory hostvars:

```yaml
- name: Set up hosts file for Linux nodes
  hosts: user_accessible_nodes:&ssh_nodes
  gather_facts: no

  pre_tasks:
      - set_fact:
            user_accessible_nodes_without_hidden: "{{ groups.user_accessible_nodes | difference(groups.hidden_hosts) }}"
      - set_fact:
            user_accessible_hostvars: "{{ hostvars | dict2items | selectattr('key', 'in', user_accessible_nodes_without_hidden) | map(attribute='value') }}"

  roles:
      - role: ansible-role-hosts-aliases
        become: yes
        vars:
            hosts_aliases_nodes_ip: "{{ user_accessible_hostvars | items2dict(key_name='inventory_hostname', value_name='user_network_ip') }}"
```
This example shows a more advanced usage where host IP addresses are dynamically extracted from Ansible's `hostvars` based on inventory groups.
