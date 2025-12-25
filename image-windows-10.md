# Technical Installation Guide: `image-windows-10`

## Overview

The `image-windows-10` repository contains Packer files for building a Windows 10 amd64 base image, primarily for QEMU/OpenStack environments. The image creation process is integrated with GitHub Actions. This image is designed to provide a pre-configured Windows 10 environment with SSH and WinRM enabled for remote management, suitable for various scenarios within the CyberRangeᶜᶻ Platform.

## Key Features

*   **Operating System**: Windows 10 amd64.
*   **Build Tool**: Images are built using [Packer](https://www.packer.io/), with `packer.pkr.hcl` serving as the main template.
*   **Automated Installation**: Utilizes `Autounattend.xml` for unattended Windows installation.
*   **Remote Management**: SSH and WinRM are enabled. SSH login using a password is disabled; authentication relies on keys or `cloudbase-init` mechanisms.
*   **Deployment Integration**: Includes configuration for [Terraform](https://www.terraform.io/) (`terraform.tf`, `terraform.tfvars`) for potential deployment and management of the built images.
*   **CI/CD**: Image building is orchestrated via GitHub Actions.

## User Accounts

The built Windows 10 images come with a pre-configured administrator user account:

*   **`windows` user**:
    *   **Username**: `windows`
    *   **Password**: The password is set to a random value upon startup by [cloudbase-init](https://cloudbase-init.readthedocs.io/en/latest/), unless a specific password is provided via OpenStack metadata using the `admin_pass` key.

## Building the Image

This image is built using Packer. The primary Packer template file is `packer.pkr.hcl`. For building this image locally for QEMU, an additional ISO image with Windows drivers for QEMU (virtio-win drivers) is required.

1.  **Download virtio-win drivers**:
    ```bash
    wget -nv -nc https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso -O virtio-win.iso
    ```
2.  **Follow local build instructions**:
    For detailed instructions on how to build this image locally, please refer to the project's wiki:
    *   [How to build an image locally](https://github.com/cyberrangecz/images-wiki)

*(Note: Direct access to the GitHub wiki may require appropriate permissions.)*

## Usage

This Windows 10 image is intended as a base for creating virtual machines in QEMU/OpenStack environments. It provides a standardized Windows 10 installation ready for further provisioning, software installations, and integration into virtual environments.

## License

This project is licensed under the [MIT License](LICENSE).

## Acknowledgements

This project acknowledges funding from the European Union’s Horizon 2020 research and innovation programme and support from the Technology Agency of the Czech Republic (TA ČR).
