# Technical Installation Guide: `image-rocky-8`

## Overview

The `image-rocky-8` repository contains Packer files for building a Rocky Linux 8 amd64 base image. These images are specifically designed for use in virtualized environments such as QEMU/OpenStack and VirtualBox/Vagrant, and are built using GitLab CI/CD. This project aims to provide a consistent and pre-configured base operating system for various development and deployment scenarios within the CyberRangeᶜᶻ Platform ecosystem.

## Key Features

*   **Operating System**: Rocky Linux 8 amd64.
*   **Build Tool**: Images are built using [Packer](https://www.packer.io/), with `rocky.json` serving as the main template.
*   **Deployment Integration**: Includes configuration for [Terraform](https://www.terraform.io/) (`terraform.tf`) for potential deployment and management of the built images.
*   **CI/CD**: Image building is orchestrated via GitLab CI/CD.

## User Accounts

The built images come with pre-configured user accounts for ease of access:

### For QEMU/OpenStack Images

*   **Username**: `centos`
*   **Authentication**: Enabled for SSH via [cloud-init](https://cloudinit.readthedocs.io/en/latest/). Access is typically managed by injecting SSH keys through cloud-init metadata upon instance creation.
*   **Note**: The DRM module is disabled due to graphical problems with OpenStack's Spice console.

### For VirtualBox/Vagrant Images

*   **Username**: `vagrant`
*   **Password**: `vagrant`
*   **Authentication**: Enabled for SSH using the default `vagrant` insecure key (which should be replaced in production environments).

## Building the Image

This image is built using Packer. The primary Packer template file is `rocky.json`. For detailed instructions on how to build this image locally, please refer to the project's wiki:

*   [How to build an image locally](https://gitlab.ics.muni.cz/muni-kypo-images/muni-kypo-images-wiki/-/wikis/How-to-build-an-image-locally)

*(Note: Direct access to the GitLab wiki may require appropriate permissions.)*

## Usage

These images are intended to serve as base operating system images for creating virtual machines in QEMU/OpenStack or VirtualBox/Vagrant environments. They provide a standardized Rocky Linux 8 installation ready for further provisioning and application deployment.

## License

This project is licensed under the [MIT License](LICENSE).

## Acknowledgements

This project acknowledges funding from the European Union’s Horizon 2020 research and innovation programme and support from the Technology Agency of the Czech Republic (TA ČR).
