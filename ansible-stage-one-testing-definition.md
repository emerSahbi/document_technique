# Technical Usage Guide: ansible-stage-one-testing-definition

This document provides a technical guide on how to use the `ansible-stage-one-testing-definition` project. This project is not a standalone Ansible role or application to be "installed" in the traditional sense. Instead, it is a *definition* of a test environment topology and a corresponding Ansible playbook to verify its basic functionality.

## Overview

The `ansible-stage-one-testing-definition` project defines a complex virtualized network topology (`topology.yml`) consisting of various Linux and Windows virtual machines, routers, and networks. It also includes an Ansible playbook (`provisioning/playbook.yml`) designed to perform basic connectivity and service checks against the machines deployed according to this topology. This project is likely used as a testing suite or a blueprint for specific sandbox configurations within the CyberRangeCZ platform.

## Prerequisites

To effectively use this definition, you need the following:

*   **Ansible**: Ansible must be installed on your control node.
*   **Topology Deployment Tool**: An external tool (e.g., Terraform, OpenStack Heat, or a custom CyberRangeCZ provisioning tool) capable of reading `topology.yml` and provisioning the defined virtual machines and networks. This tool must make the provisioned hosts accessible via SSH (for Linux) or WinRM (for Windows) to Ansible.
*   **Ansible Inventory**: An Ansible inventory file that accurately reflects the hosts provisioned by your topology deployment tool, including their IP addresses, connection types (SSH/WinRM), and credentials. The hosts should be grouped into `ssh_nodes` and `winrm_nodes` as targeted by the playbook.
*   **Root/Administrator Access**: Ansible will need `become: yes` for tasks on Linux nodes and appropriate administrative credentials for Windows nodes.

## Usage

Using this project involves two main conceptual steps: deploying the defined topology and then running the verification playbook.

### Step 1: Deploy the Defined Topology (External to this Project)

The `topology.yml` file serves as a blueprint for your virtual environment. You would feed this `topology.yml` file to your chosen topology deployment tool. This step will provision virtual machines with:

*   **Linux Hosts**: Kali, Debian, Ubuntu, Xubuntu (with `man_user: debian` or `ubuntu`).
*   **Windows Hosts**: Windows Server 2019, Windows 10, Windows 7 (with `man_user: windows`, `mng_protocol: winrm`).
*   **Routers**: OPNsense, Debian, Ubuntu.
*   **Networks**: Defined CIDR blocks (`172.18.x.0/24`).
*   **Network Mappings**: Specific IP addresses for hosts within defined networks.

*This step is entirely dependent on your platform's tooling and is outside the scope of this Ansible project itself.*

### Step 2: Run the Verification Playbook

Once the virtual environment defined in `topology.yml` is successfully provisioned and accessible, you can execute the Ansible playbook to verify basic connectivity and service availability.

1.  **Navigate to the Provisioning Directory**:
    ```bash
    cd ansible-stage-one-testing-definition/provisioning
    ```

2.  **Prepare your Ansible Inventory**:
    Create an Ansible inventory file (e.g., `inventory.ini`) that lists the hosts provisioned by your topology tool. Ensure to correctly group them as `ssh_nodes` and `winrm_nodes` (or whatever groups match the `playbook.yml` targets). For Windows hosts, configure WinRM access.

    Example `inventory.ini`:
    ```ini
    [ssh_nodes]
    kali_vm ansible_host=192.168.1.10 ansible_user=kali ansible_ssh_private_key_file=/path/to/key.pem
    debian_vm ansible_host=192.168.1.11 ansible_user=debian ansible_ssh_private_key_file=/path/to/key.pem

    [winrm_nodes]
    win_server ansible_host=192.168.1.20 ansible_user=Administrator ansible_password=YourPassword ansible_connection=winrm ansible_port=5986 ansible_winrm_server_cert_validation=ignore
    ```

3.  **Run the Playbook**:
    Execute the `playbook.yml` against your inventory:
    ```bash
    ansible-playbook -i ../inventory.ini playbook.yml
    ```
    (Adjust `../inventory.ini` to the actual path of your inventory file).

## What the Verification Playbook Does:

The `provisioning/playbook.yml` performs the following checks:

*   **For `ssh_nodes` (Linux VMs)**:
    *   Pings `8.8.8.8` (Google DNS) to check external internet connectivity.
    *   Pings `seznam.cz` (Czech search engine) to check DNS resolution and HTTP connectivity.
    *   Attempts to `curl` `https://www.powershellgallery.com/api/v2` (used for a specific test).
    *   Performs a system reboot and waits for the system to become reachable again.
    *   Repeats the ping and curl checks after reboot.

*   **For `winrm_nodes` (Windows VMs)**:
    *   Performs a `win_ping` to verify basic WinRM connectivity.
    *   Executes `ping -n 4 8.8.8.8` and `ping -n 4 seznam.cz` via `win_shell` to check internet connectivity and DNS resolution.
    *   Uses `iwr` (Invoke-WebRequest) to `curl` `https://www.powershellgallery.com/api/v2`.
    *   Performs a system reboot and waits for it to become reachable.
    *   Repeats the `win_ping`, `ping`, and `iwr` checks after reboot.

This playbook is essentially a functional test suite for the deployed sandbox topology.
