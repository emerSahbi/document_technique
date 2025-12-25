# Technical Installation Guide: `image-debian-10`

## Overview

The `image-debian-10` repository contains the necessary Packer files for building a Debian 10.10 amd64 base image. These images are specifically designed for use in virtualized environments such as QEMU/OpenStack and VirtualBox/Vagrant. This project focuses on providing a consistent and pre-configured base operating system for various development and deployment scenarios within the CyberRangeᶜᶻ Platform ecosystem.

## Key Features

*   **Operating System**: Debian 10.10 amd64.
*   **Build Tool**: Images are built using [Packer](https://www.packer.io/).
*   **Interface Naming**: Both QEMU/OpenStack and VirtualBox/Vagrant images use the `enp0s3` interface naming convention.

## User Accounts

The built images come with pre-configured user accounts for ease of access:

### For QEMU/OpenStack Images

*   **Username**: `debian`
*   **Authentication**: Enabled for SSH via [cloud-init](https://cloudinit.readthedocs.io/en/latest/). Access is typically managed by injecting SSH keys through cloud-init metadata upon instance creation.

### For VirtualBox/Vagrant Images

*   **Username**: `vagrant`
*   **Password**: `vagrant`
*   **Authentication**: Enabled for SSH using the default `vagrant` insecure key (which should be replaced in production environments).

## Building the Image

This image is built using Packer. For detailed instructions on how to build this image locally, please refer to the project's wiki:

*   [How to build an image locally](https://gitlab.ics.muni.cz/muni-kypo-images/muni-kypo-images-wiki/-/wikis/How-to-build-an-image-locally)

*(Note: Direct access to the GitLab wiki may require appropriate permissions.)*

## Usage

These images are intended to serve as base operating system images for creating virtual machines in QEMU/OpenStack or VirtualBox/Vagrant environments. They provide a standardized Debian 10 installation ready for further provisioning and application deployment.

## License

This project is licensed under the [MIT License](LICENSE).

## Acknowledgements

This project acknowledges funding from the European Union’s Horizon 2020 research and innovation programme and support from the Technology Agency of the Czech Republic (TA ČR).
