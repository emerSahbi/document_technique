# Technical Installation Guide: `image-ubuntu-noble-man`

## Overview

The `image-ubuntu-noble-man` repository contains Packer files for building a base image from Ubuntu Noble (a future LTS release) for QEMU/OpenStack environments. This image is built using GitHub Actions and is intended to be pre-configured for use as a "man node" within the CyberRangeᶜᶻ Platform ecosystem, though specific preinstalled software is not explicitly detailed in the provided provisioning scripts.

## Key Features

*   **Operating System**: Ubuntu Noble (Future LTS) base image.
*   **Build Tool**: Images are built using [Packer](https://www.packer.io/), with `packer.pkr.hcl` serving as the main template.
*   **Deployment Integration**: Includes configuration for [Terraform](https://www.terraform.io/) (`terraform.tf`, `terraform.tfvars`) for potential deployment and management of the built images.
*   **CI/CD**: Image building is orchestrated via GitHub Actions.

## User Accounts

The built Ubuntu Noble images come with pre-configured user accounts:

*   **`ubuntu` user**:
    *   **Username**: `ubuntu`
    *   **Authentication**: Enabled for SSH via [cloud-init](https://cloudinit.readthedocs.io/en/latest/). Access is typically managed by injecting SSH keys through cloud-init metadata upon instance creation.

## Preinstalled Software

The project name `image-ubuntu-noble-man` and the `README.md`'s description as "man preinstalled image" suggest that it includes software necessary for a "man node" role (e.g., `chrony`, `guacd`). However, the provided Ansible playbook (`provisioning/playbook.yml`) is a basic "Hello world" script and does not explicitly detail the installation of such software. It is likely that the "preinstalled" aspect refers to a base configuration or an external provisioning step not fully captured in the current repository's visible automation.

## Building the Image

This image is built using Packer. The primary Packer template file is `packer.pkr.hcl`.

## Usage

This Ubuntu Noble image is intended as a base for environments where a "man node" role is required within QEMU/OpenStack deployments in the CyberRangeᶜᶻ Platform. It provides a standardized Ubuntu installation ready for further provisioning and integration into virtual network topologies.

## License

This project is licensed under the [MIT License](LICENSE).
