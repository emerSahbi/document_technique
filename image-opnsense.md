# Technical Installation Guide: `image-opnsense`

## Overview

The `image-opnsense` repository contains Packer files for building an OPNsense amd64 base image. These images are primarily designed for use in QEMU/OpenStack environments and are built using GitLab CI/CD. This project aims to provide a pre-configured OPNsense firewall/router image suitable for network infrastructure within the CyberRangeᶜᶻ Platform.

## Key Features

*   **Operating System**: OPNsense (FreeBSD-based) amd64.
*   **Build Tool**: Images are built using [Packer](https://www.packer.io/), with `opnsense.json` serving as the main template.
*   **Deployment Integration**: Includes configuration for [Terraform](https://www.terraform.io/) (`terraform.tf`) for potential deployment and management of the built images.
*   **CI/CD**: Image building is orchestrated via GitLab CI/CD.

## User Accounts

The built OPNsense images for QEMU/OpenStack come with a pre-configured user account:

*   **`freebsd` user**:
    *   **Username**: `freebsd`
    *   **Authentication**: Enabled for SSH via [cloud-init](https://cloudinit.readthedocs.io/en/latest/). Access is typically managed by injecting SSH keys through cloud-init metadata upon instance creation.

## Image Availability

*   **QEMU/OpenStack Images**: Available and built for deployment.
*   **VirtualBox/Vagrant Images**: Not yet created or available from this repository.

## Building the Image

This image is built using Packer. The primary Packer template file is `opnsense.json`. For detailed instructions on how to build this image locally, please refer to the project's wiki:

*   [How to build an image locally](https://gitlab.ics.muni.cz/muni-kypo-images/muni-kypo-images-wiki/-/wikis/How-to-build-an-image-locally)

*(Note: Direct access to the GitLab wiki may require appropriate permissions.)*

## Usage

This OPNsense image is intended as a base for deploying firewall and network routing functionalities within QEMU/OpenStack environments in the CyberRangeᶜᶻ Platform. It provides a standardized OPNsense installation ready for integration into virtual network topologies.

## License

This project is licensed under the [MIT License](LICENSE).

## Acknowledgements

This project acknowledges funding from the European Union’s Horizon 2020 research and innovation programme and support from the Technology Agency of the Czech Republic (TA ČR).
