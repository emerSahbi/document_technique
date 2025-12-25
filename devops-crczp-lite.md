# Technical Installation Guide: devops-crczp-lite

This document provides a technical guide on how to deploy and configure the "lite" version of the CyberRangeCZ Platform using the `devops-crczp-lite` project. This setup is intended for evaluation, development, and content creation, offering a simplified deployment on a single host.

## Overview

The `devops-crczp-lite` project automates the deployment of a nested virtualization environment. It provisions a single KVM virtual machine, installs an OpenStack instance within that VM, and then deploys the core CyberRangeCZ Platform components inside the OpenStack environment. This is a convenient, all-in-one solution for quickly getting a functional CyberRangeCZ instance.

## Prerequisites

### Host System Requirements

*   **Operating System**: Ubuntu 24.04 (recommended).
*   **Hardware Resources**:
    *   **Recommended**: 8 VCPU, 48 GB RAM, 250 GB HDD.
    *   **Minimum for Basic Functionality**: 4 VCPU, 28 GB RAM.
*   **Virtualization Support**: Your host CPU must support virtualization (Intel VT-x/AMD-V) and nested virtualization must be enabled in your BIOS/UEFI. If running on a VM, the hypervisor must support nested virtualization.
*   **Software Packages**: Install the following on your host system:
    ```bash
    sudo apt install -y qemu-kvm libvirt-daemon libvirt-clients bridge-utils virt-manager docker.io
    ```

### Google Cloud Platform (GCP) Host Option

If you intend to deploy the host VM on GCP, you can use the provided Terraform configuration.
*   **Terraform**: Version 1.0 or higher.
*   **GCP Account**: An active GCP account with appropriate permissions.

## Deployment Steps

The deployment uses Vagrant managed within a Docker container to simplify dependency management on the host.

### 1. Clone the Repository

First, clone the `devops-crczp-lite` repository:

```bash
git clone https://github.com/cyberrangecz/devops-crczp-lite.git
cd devops-crczp-lite
```

### 2. (Optional) Provision Host VM on GCP

If you are deploying the host VM on Google Cloud Platform, navigate to the `tf-gcp-vm` directory and use Terraform:

```bash
cd tf-gcp-vm
terraform init
terraform apply
```
This will provision a suitable VM instance on GCP. Once done, you would SSH into that GCP VM and continue with the local deployment steps (Step 3).

### 3. Deploy the CyberRangeCZ Platform Lite

Execute the following `docker run` command from the root of the `devops-crczp-lite` directory. This command runs Vagrant inside a Docker container, which then provisions the KVM VM and deploys the platform.

```bash
docker run -it --rm \
  -e LIBVIRT_DEFAULT_URI \
  -v /var/run/libvirt/:/var/run/libvirt/ \
  -v ~/.vagrant.d:/.vagrant.d \
  -v $(realpath "${PWD}"):${PWD} \
  -w "${PWD}" \
  --network host \
  vagrantlibvirt/vagrant-libvirt:latest \
  vagrant up
```

**For minimum resource configurations (4 CPU, 28 GB RAM):**
```bash
docker run -it --rm \
  -e LIBVIRT_DEFAULT_URI \
  -e CPU=4 \
  -e RAM=28672 \
  -v /var/run/libvirt/:/var/run/libvirt/ \
  -v ~/.vagrant.d:/.vagrant.d \
  -v $(realpath "${PWD}"):${PWD} \
  -w "${PWD}" \
  --network host \
  vagrantlibvirt/vagrant-libvirt:latest \
  vagrant up
```

The `vagrant up` process will execute a series of shell scripts (`scripts/01-system-setup.sh`, `02-openstack-deploy.sh`, `03-infrastructure-deploy.sh`, `04-final-setup.sh`) to set up the environment.

## Accessing the Platform

After successful deployment, the CyberRangeCZ Platform portal URL will be displayed in the terminal output.

### OpenStack Access

*   **GUI (Horizon)**: Access the Horizon portal by navigating to `http://10.1.2.9` in your browser.
    *   **Login**: `admin`
    *   **Password**: Retrieve the password from inside the provisioned KVM VM by executing:
        ```bash
        vagrant ssh -- -t 'grep "OS_PASSWORD" /etc/kolla/admin-openrc.sh'
        ```
*   **CLI**: Access the OpenStack CLI from within the provisioned KVM VM:
    ```bash
    vagrant ssh -- -t 'sudo su'
    ```
    The OpenStack RC file with credentials (`admin-openrc.sh`) will already be sourced.

### KVM Environment Details

*   The provisioned KVM VM will have the IP address `10.1.2.10`.
*   A bridged network `10.1.2.0/24` will be created, accessible from the host running the KVM instance.

## What the Project Does: 

The `devops-crczp-lite` project orchestrates the following:
*   **KVM VM Provisioning**: Sets up an Ubuntu 24.04 KVM virtual machine using Vagrant and Libvirt.
*   **OpenStack Deployment**: Installs a full OpenStack instance within the KVM VM, likely using Kolla-Ansible (managed by `scripts/02-openstack-deploy.sh`).
*   **CyberRangeCZ Platform Deployment**: Deploys Kubernetes and other CyberRangeCZ Platform components within the OpenStack instance (managed by `scripts/03-infrastructure-deploy.sh`).
*   **Network Configuration**: Configures internal networking for OpenStack and the CyberRangeCZ components.
*   **User Information**: Provides easy access to OpenStack credentials and connection details.
*   **GCP Integration**: Optionally allows provisioning the host VM itself on Google Cloud Platform using Terraform.
