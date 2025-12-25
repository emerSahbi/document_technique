# Technical Installation Guide: `image-xubuntu-noble`

## Overview

The `image-xubuntu-noble` repository contains Packer files for building an Xubuntu desktop image based on Ubuntu Noble (a future LTS release) for QEMU/OpenStack environments. This image is built using GitHub Actions and is intended to provide a pre-configured Xubuntu desktop environment, though specific preinstalled desktop software is not explicitly detailed in the provided provisioning scripts.

## Key Features

*   **Operating System**: Xubuntu desktop based on Ubuntu Noble (Future LTS).
*   **Build Tool**: Images are built using [Packer](https://www.packer.io/), with `packer.pkr.hcl` serving as the main template.
*   **Deployment Integration**: Includes configuration for [Terraform](https://www.terraform.io/) (`terraform.tf`, `terraform.tfvars`) for potential deployment and management of the built images.
*   **CI/CD**: Image building is orchestrated via GitHub Actions.

## User Accounts

The built Xubuntu Noble images come with a pre-configured user account:

*   **`ubuntu` user**:
    *   **Username**: `ubuntu`
    *   **Authentication**: Enabled for SSH via [cloud-init](https://cloudinit.readthedocs.io/en/latest/). Access is typically managed by injecting SSH keys through cloud-init metadata upon instance creation.

## Preinstalled Software

The project name `image-xubuntu-noble` and the `README.md` describe it as an Xubuntu desktop image. However, the provided Ansible playbook (`provisioning/playbook.yml`) is a basic "Hello world" script and does not explicitly detail the installation of desktop-specific software beyond the base OS. It is likely that additional desktop components are part of the base Xubuntu Noble image used or are intended for further provisioning steps not fully captured here.

## Building the Image

This image is built using Packer. The primary Packer template file is `packer.pkr.hcl`.

## Usage

This Xubuntu Noble image is intended as a base for creating virtual machines in QEMU/OpenStack environments where a desktop-oriented operating system is required. It provides a standardized Xubuntu installation ready for further provisioning and integration into virtual environments.

## License

This project is licensed under the [MIT License](LICENSE).
