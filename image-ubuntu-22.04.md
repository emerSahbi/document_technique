# Technical Installation Guide: `image-ubuntu-22.04`

## Overview

The `image-ubuntu-22.04` repository contains Packer files for building a Ubuntu 22.04 LTS (Jammy Jellyfish) amd64 base image. These images are specifically designed for use in virtualized environments such as QEMU/OpenStack and VirtualBox/Vagrant, and are built using GitLab CI/CD. This project aims to provide a consistent and pre-configured base operating system for various development and deployment scenarios within the CyberRangeᶜᶻ Platform ecosystem.

## Key Features

*   **Operating System**: Ubuntu 22.04 LTS Jammy Jellyfish amd64.
*   **Build Tool**: Images are built using [Packer](https://www.packer.io/), with `ubuntu.json` serving as the main template.
*   **Deployment Integration**: Includes configuration for [Terraform](https://www.terraform.io/) (`terraform.tf`) for potential deployment and management of the built images.
*   **Vagrant Support**: Provides `Vagrantfile` for local development and testing within a Vagrant environment.
*   **CI/CD**: Image building is orchestrated via GitLab CI/CD.

## User Accounts

The built images come with pre-configured user accounts for ease of access:

### For QEMU/OpenStack Images

*   **Source**: Built from [Ubuntu live server ISO](https://www.releases.ubuntu.com/jammy/) using Packer's QEMU builder.
*   **Username**: `ubuntu`
*   **Authentication**: Enabled for SSH via [cloud-init](https://cloudinit.readthedocs.io/en/latest/). Access is typically managed by injecting SSH keys through cloud-init metadata upon instance creation.

### For VirtualBox/Vagrant Images

*   **Source**: Built from [official Vagrant box](https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64-vagrant.box) provided by Ubuntu using Packer's Vagrant builder.
*   **Username**: `vagrant`
*   **Password**: `vagrant`
*   **Authentication**: Enabled for SSH using the default `vagrant` insecure key (which should be replaced in production environments).

## Building the Image

This image is built using Packer. The primary Packer template file is `ubuntu.json`. For detailed instructions on how to build this image locally, please refer to the project's wiki:

*   [How to build an image locally](https://gitlab.ics.muni.cz/muni-kypo-images/muni-kypo-images-wiki/-/wikis/How-to-build-an-image-locally)

*(Note: Direct access to the GitLab wiki may require appropriate permissions.)*

## Usage

These images are intended to serve as base operating system images for creating virtual machines in QEMU/OpenStack or VirtualBox/Vagrant environments. They provide a standardized Ubuntu 22.04 LTS installation ready for further provisioning and application deployment.

## License

This project is licensed under the [MIT License](LICENSE).
