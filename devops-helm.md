# Technical Installation Guide: devops-helm

This document provides a technical guide on how to deploy the CyberRangeCZ Platform using the `devops-helm` project. This project orchestrates the deployment of a complete CyberRangeCZ development environment within a Kubernetes cluster, which is itself provisioned inside a Vagrant-managed virtual machine.

## Overview

`devops-helm` sets up a local development environment for the CyberRangeCZ Platform. It leverages Vagrant to provision a VM, installs K3s (a lightweight Kubernetes distribution) on that VM, and then uses Helm to deploy all the necessary CyberRangeCZ microservices and supporting infrastructure (like PostgreSQL, Cert-Manager, and Keycloak) into the K3s cluster.

## Prerequisites

### Host System Requirements

*   **Operating System**: Linux (tested, likely Ubuntu-based).
*   **Virtualization Software**:
    *   [VirtualBox](https://www.virtualbox.org/wiki/Downloads) (version 5.2.34+) or
    *   [Libvirt](https://libvirt.org/) (for KVM/QEMU).
*   **Vagrant**: [Vagrant](https://www.vagrantup.com/downloads.html) (version 2.0.2+).
*   **Vagrant Plugins**:
    *   `vagrant-disksize`: Install with `vagrant plugin install vagrant-disksize`.
    *   `vagrant-libvirt` (if using Libvirt): Install with `vagrant plugin install vagrant-libvirt`.

### Cloud Integration (for `vagrant-values.yaml`)

*   **OpenStack Application Credentials**: You will need to obtain OpenStack Application Credentials (OS_AUTH_URL, OS_APPLICATION_CREDENTIAL_ID, OS_APPLICATION_CREDENTIAL_SECRET) to allow the platform to interact with an OpenStack cloud.
*   **Proxy Jump Host Access**: Access details (hostname, username, passwordless SSH key) for a VM in your OpenStack cloud that acts as a proxy jump to your sandbox networks.

## Deployment Steps

### 1. Clone the Repository

First, clone the `devops-helm` repository:

```bash
git clone https://github.com/cyberrangecz/devops-helm.git
cd devops-helm
```

### 2. Configure Vagrant Values

Create a `vagrant-values.yaml` file from the template and fill in your OpenStack and proxy details:

```bash
cp vagrant-values.yaml-template vagrant-values.yaml
```

Edit `vagrant-values.yaml` and provide values for:
*   `osAuthUrl`, `osApplicationCredentialId`, `osApplicationCredentialSecret` (from your OpenStack Application Credentials).
*   `proxyHost`, `proxyUser`, `proxyKey` (details for your Proxy Jump host). The `proxyKey` should be a Base64 encoded, single-line, passwordless SSH private key.
*   `dnsNameServers` (optional list of DNS server IPs accessible from the Proxy Jump).

### 3. Deploy the Vagrant VM and Kubernetes Cluster

Update Vagrant boxes and start the VM:

```bash
vagrant box update
vagrant up
```
This process will take a significant amount of time as it:
*   Provisions a VM (Ubuntu Jammy 64) with 4 CPUs and 10GB RAM.
*   Installs K3s, Helm, and Kubectl on the VM.
*   Adds necessary Helm repositories.
*   Deploys various core Kubernetes services (CloudNativePG, Reloader, Cert-Manager).
*   Deploys CyberRangeCZ-specific Helm charts (`crczp-postgres`, `crczp-certs`, `crczp-gen-users`, `crczp-head`).
*   Deploys Keycloak using its Kubernetes operator.

### 4. Access the CyberRangeCZ Platform

After successful deployment, the CyberRangeCZ Platform portal will be available at:
`https://172.19.0.22/`

**Default User Credentials:**
*   **Admin users**: `crczp-admin`
*   **Regular users**: `crczp-user`, `john.doe`, `jane.doe`
*   **Password for all**: `password`

You can then add demo Sandbox Definitions and upload demo Training Definitions (from `training-definitions/`) as described in the `README.md`.

## What the Project Does:

The `devops-helm` project orchestrates the deployment of:
*   **Vagrant VM**: A single Ubuntu VM serving as the Kubernetes host.
*   **K3s Cluster**: A lightweight Kubernetes cluster installed on the VM.
*   **Core Kubernetes Infrastructure**: PostgreSQL operator (CloudNativePG), certificate manager (Cert-Manager), and configuration reloader (Reloader).
*   **Keycloak**: A comprehensive identity and access management system.
*   **CyberRangeCZ Microservices**: The `crczp-head` Helm chart deploys the main CyberRangeCZ Platform microservices. Other `crczp-*` charts handle PostgreSQL database provisioning, certificate issuance, and initial user generation.
*   **Automated Configuration**: Uses Helm values (from `values.yaml` and `vagrant-values.yaml`) to configure deployed services dynamically.
