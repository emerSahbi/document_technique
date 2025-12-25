# Technical Usage Guide: docker-nova-libvirt

This document provides a technical guide on how to use the `docker-nova-libvirt` repository. This repository does not contain a directly buildable Docker image or application. Instead, it provides a Jinja2 template (`template-overrides.j2`) designed to customize or extend the Dockerfile for OpenStack Nova's Libvirt compute service.

## Overview

The `docker-nova-libvirt` repository is part of a larger ecosystem (likely involving tools like Kolla-Ansible or similar OpenStack deployment mechanisms that use Jinja2 templating) that dynamically generates Dockerfiles for OpenStack services. Its purpose is to allow for specific modifications or additions to the Nova Libvirt compute container's build process without directly altering the core Dockerfile template.

## Key Component

*   **`template-overrides.j2`**: This is a Jinja2 template file. It uses the `{% extends parent_template %}` directive, indicating that it's designed to inherit from and then modify a base Dockerfile template.

## How it Works

When an OpenStack service (like Nova Libvirt compute) Docker image is being built by a templating system (e.g., Kolla-Ansible):

1.  A base Dockerfile template (referred to as `parent_template` in `template-overrides.j2`) is processed.
2.  The `template-overrides.j2` file is applied as an extension or override to this base template.
3.  Any variables or blocks defined in `template-overrides.j2` will modify the final Dockerfile used for the build.

In this specific case, `template-overrides.j2` adds `qemu-system-modules-spice` to the `nova_libvirt_packages_append` list. This means the resulting Nova Libvirt compute Docker image will include the QEMU Spice modules, which are often used for enhanced remote desktop capabilities in virtual machines.

## Installation

This project is not "installed" in the traditional sense. Its `template-overrides.j2` file is *consumed* by an OpenStack deployment tool's templating engine during the build process of its Docker images.

To utilize this override, you would typically:

1.  Ensure this `docker-nova-libvirt` repository (or at least its `template-overrides.j2` file) is accessible by your OpenStack deployment tool.
2.  Configure your OpenStack deployment tool (e.g., by specifying a custom template path or a list of override files) to include `template-overrides.j2` when building the Nova Libvirt compute Docker image.

## Example of Customization

The `template-overrides.j2` snippet:

```jinja2
{% extends parent_template %}

# Nova Libvirt
{% set nova_libvirt_packages_append = ['qemu-system-modules-spice'] %}
```

This snippet demonstrates how to extend a variable (`nova_libvirt_packages_append`) defined in the `parent_template`. This pattern allows for flexible and declarative customization of Docker images for various OpenStack services.
