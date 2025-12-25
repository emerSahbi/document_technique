# Technical Installation Guide: docker-image-builder

This document provides a technical guide on how to build and use the `docker-image-builder` Docker image.

## Overview

`docker-image-builder` is a specialized Docker image that bundles a comprehensive set of tools essential for building virtual machine images and managing infrastructure as code. It provides a consistent and isolated environment, eliminating the need to install and configure these tools individually on the host system.

## Key Tools Included:

This Docker image comes pre-installed with the following tools:

*   **QEMU**: A versatile open-source machine emulator and virtualizer, capable of running operating systems and programs for any machine.
*   **Packer**: A tool for creating identical machine images for multiple platforms (e.g., KVM, AWS, OpenStack) from a single source configuration.
*   **OpenStack CLI (`python3-openstackclient`)**: The command-line interface for interacting with OpenStack clouds.
*   **Ansible**: A powerful automation engine for IT orchestration, configuration management, and application deployment.
*   **OpenTofu**: An open-source, community-driven fork of Terraform, used for declarative infrastructure provisioning.
*   **Python Utilities**: `pip` for Python package management, `pywinrm` for Ansible's Windows support.
*   **System Utilities**: `git`, `curl`, `jq`, `unzip`, `wget`, `rsync`, `s3cmd`, `zip`, `openssh-client`, `gnupg2` and others for general-purpose scripting and file manipulation.

## Prerequisites

To build and use this Docker image, you need the following:

*   **Docker**: Docker Engine installed and running on your system.

## Installation

The installation process involves building the Docker image from the provided `Dockerfile`.

### 1. Clone the Repository

First, clone the `docker-image-builder` repository:

```bash
git clone https://github.com/cyberrangecz/docker-image-builder.git
cd docker-image-builder
```

### 2. Build the Docker Image

Navigate to the directory containing the `Dockerfile` and build the image:

```bash
docker build -t cyberrangecz/image-builder:latest .
```
This command builds the Docker image named `cyberrangecz/image-builder` with the tag `latest`. You can choose any suitable image name and tag.

## Usage

Once the Docker image is built, you can run containers from it to execute the included tools. Due to the nature of some tools (like QEMU/KVM and Packer), the container often needs elevated privileges and volume mounts.

### Example: Running Packer

To use Packer (or OpenTofu, Ansible) within the container, you typically need to run it in a privileged mode and mount your project directory.

```bash
docker run --rm -it \
  --privileged \
  --network=host \ # Often needed for networking within VMs
  -v "$(pwd)":/opt/project \ # Mount your current working directory to /opt/project inside the container
  -w /opt/project \ # Set the working directory inside the container
  cyberrangecz/image-builder:latest \
  bash
```

Once inside the container, you can execute commands like:

```bash
# Inside the container
packer validate your_template.pkr.hcl
packer build your_template.pkr.hcl
tofu plan
ansible-playbook your_playbook.yml
```

### Important Considerations:

*   **`--privileged`**: Using this flag grants the container access to all devices on the host, and it allows the container to run system calls as if it were on the host. This is often necessary for virtualization tools like QEMU and Libvirt.
*   **Volume Mounts (`-v`)**: You will likely need to mount your local project directories into the container so that Packer, OpenTofu, and Ansible can access your configuration files and scripts.
*   **Network Access**: Depending on your workflow, you might need to use `--network=host` or other network configurations to ensure the container can communicate with external services or network devices.

## What the Image Provides:

The `docker-image-builder` image provides a ready-to-use toolkit for:
*   **Automated VM Image Creation**: Streamlining the process of building custom virtual machine images.
*   **Infrastructure Provisioning**: Managing and deploying infrastructure using Infrastructure as Code (IaC) principles.
*   **CI/CD Integration**: Serving as a base image for CI/CD pipelines that involve image building or infrastructure deployment.
*   **Consistent Environment**: Ensuring that all team members use the same tool versions and configurations for building and deployment tasks.
