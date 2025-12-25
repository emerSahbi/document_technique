# Technical Installation Guide: `image-kali`

## Overview

The `image-kali` repository contains Packer files for building a Kali Linux amd64 base image, primarily for QEMU/OpenStack environments. The image creation process is integrated with GitHub Actions for continuous delivery. This image is designed to provide a pre-configured Kali Linux environment, suitable for security-related tasks and penetration testing within the CyberRangeᶜᶻ Platform.

## Key Features

*   **Operating System**: Kali Linux amd64.
*   **Build Tool**: Images are built using [Packer](https://www.packer.io/), with `kali.json` serving as the main template.
*   **Deployment Integration**: Includes configuration for [Terraform](https://www.terraform.io/) (`terraform.tf`, `terraform.tfvars`) for potential deployment and management of the built images.
*   **Vagrant Support**: Provides `Vagrantfile` for local development and testing within a Vagrant environment.
*   **CI/CD**: Image building is orchestrated via GitHub Actions.

## User Accounts

The built Kali Linux images come with pre-configured user accounts:

*   **`kali` user**:
    *   **Username**: `kali`
    *   **Password**: `kali`
    *   **SSH Status**: SSH access for this user is disabled by default.
*   **`debian` user**:
    *   **Username**: `debian`
    *   **Authentication**: Enabled for SSH via [cloud-init](https://cloudinit.readthedocs.io/en/latest/). Access is typically managed by injecting SSH keys through cloud-init metadata upon instance creation.

## Building the Image

This image is built using Packer. The primary Packer template file is `kali.json`. For detailed instructions on how to build this image locally, please refer to the project's wiki:

*   [How to build an image locally](https://github.com/cyberrangecz/images-wiki)

*(Note: Direct access to the GitHub wiki may require appropriate permissions.)*

## Usage

This Kali Linux image is intended as a base for environments where a security-focused operating system is required, particularly within QEMU/OpenStack deployments. It can be further provisioned and integrated into larger infrastructures using tools like Terraform. The `Vagrantfile` provides a quick way to test the image locally.

## License

This project is licensed under the [MIT License](LICENSE).

## Acknowledgements

This project acknowledges funding from the European Union’s Horizon 2020 research and innovation programme and support from the Technology Agency of the Czech Republic (TA ČR).
