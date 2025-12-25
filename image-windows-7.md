# Technical Installation Guide: `image-windows-7`

## Overview

The `image-windows-7` repository contains Packer files for building a Windows 7 amd64 base image, primarily for QEMU/OpenStack environments. The image creation process is integrated with GitLab CI/CD. This image is designed to provide a pre-configured Windows 7 environment with SSH and WinRM enabled for remote management, suitable for various scenarios within the CyberRangeᶜᶻ Platform.

## Key Features

*   **Operating System**: Windows 7 amd64.
*   **Build Tool**: Images are built using [Packer](https://www.packer.io/), with `windows-7.json` serving as the main template.
*   **Automated Installation**: Utilizes `Autounattend.xml` for unattended Windows installation.
*   **Cloud Provisioning**: Integrates `Cloudbase-Init` (`CloudbaseInitSetup_1_1_2_x64.msi`) for cloud-specific provisioning tasks.
*   **Remote Management**: SSH and WinRM are enabled. SSH login using a password is disabled; authentication relies on keys or `cloudbase-init` mechanisms.
*   **Deployment Integration**: Includes configuration for [Terraform](https://www.terraform.io/) (`terraform.tf`) for potential deployment and management of the built images.
*   **CI/CD**: Image building is orchestrated via GitLab CI/CD.

## User Accounts

The built Windows 7 images come with a pre-configured administrator user account:

*   **`windows` user**:
    *   **Username**: `windows`
    *   **Password**: The password is set to a random value upon startup by [cloudbase-init](https://cloudbase-init.readthedocs.io/en/latest/intro.html).

## Building the Image

This image is built using Packer. The primary Packer template file is `windows-7.json`. For building this image locally for QEMU, an additional ISO image with Windows drivers for QEMU (virtio-win drivers) is required.

1.  **Download virtio-win drivers**:
    ```bash
    wget -nv -nc https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso -O virtio-win.iso
    ```
2.  **Follow local build instructions**:
    For detailed instructions on how to build this image locally, please refer to the project's wiki:
    *   [How to build an image locally](https://gitlab.ics.muni.cz/muni-kypo-images/muni-kypo-images-wiki/-/wikis/How-to-build-an-image-locally)

*(Note: Direct access to the GitLab wiki may require appropriate permissions.)*

## Usage

This Windows 7 image is intended as a base for creating virtual machines in QEMU/OpenStack environments. It provides a standardized Windows 7 installation ready for further provisioning, software installations, and integration into virtual environments.

## License

This project is licensed under the [MIT License](LICENSE).
