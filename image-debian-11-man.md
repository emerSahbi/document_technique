# Technical Installation Guide: `image-debian-11-man`

## Overview

The `image-debian-11-man` repository contains the necessary Packer files for building a Debian 11 amd64 base image. These images are specifically designed for use in virtualized environments such as QEMU/OpenStack and VirtualBox/Vagrant. A key distinction of this image is its pre-configuration to serve as a "man node" within the CyberRangeᶜᶻ Platform ecosystem, coming preinstalled with `chrony` and `guacd`.

## Key Features

*   **Operating System**: Debian 11 amd64.
*   **Build Tool**: Images are built using [Packer](https://www.packer.io/).
*   **Interface Naming**: Both QEMU/OpenStack and VirtualBox/Vagrant images use the `enp0s3` interface naming convention.
*   **Man Node Specific**: Pre-configured with `chrony` (for time synchronization) and `guacd` (Guacamole proxy daemon) as required for man nodes.

## User Accounts

The built images come with pre-configured user accounts for ease of access:

### For QEMU/OpenStack Images

*   **Username**: `debian`
*   **Authentication**: Enabled for SSH via [cloud-init](https://cloudinit.readthedocs.io/en/latest/). Access is typically managed by injecting SSH keys through cloud-init metadata upon instance creation.

### For VirtualBox/Vagrant Images

*   **Username**: `vagrant`
*   **Password**: `vagrant`
*   **Authentication**: Enabled for SSH using the default `vagrant` insecure key (which should be replaced in production environments).

## Preinstalled Software

This image includes the following key software components for its role as a man node:

*   **`chrony`**: A network time protocol (NTP) client and server, essential for time synchronization.
*   **`guacd`**: The Guacamole proxy daemon, enabling clientless remote desktop access.

## Building the Image

This image is built using Packer. For detailed instructions on how to build this image locally, please refer to the project's wiki:

*   [How to build an image locally](https://gitlab.ics.muni.cz/muni-kypo-images/muni-kypo-images-wiki/-/wikis/How-to-build-an-image-locally)

*(Note: Direct access to the GitLab wiki may require appropriate permissions.)*

## Usage

This image is intended to serve as a base operating system image, specifically for "man nodes" within the CyberRangeᶜᶻ Platform, in QEMU/OpenStack or VirtualBox/Vagrant environments. It provides a standardized Debian 11 installation with critical services pre-configured for its designated role.

## License

This project is licensed under the [MIT License](LICENSE).

## Acknowledgements

This project acknowledges funding from the European Union’s Horizon 2020 research and innovation programme and support from the Technology Agency of the Czech Republic (TA ČR).
