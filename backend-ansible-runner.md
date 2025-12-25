# Technical Installation Guide: backend-ansible-runner

This document provides a technical guide on how to build, install, and run the `backend-ansible-runner` application.

## Overview

`backend-ansible-runner` is a Dockerized Python application designed to dynamically generate configurations ("answers") for sandbox environments and then provision these sandboxes using Ansible. It integrates with an "answers storage" microservice to persist and retrieve these configurations. This service acts as a crucial component for dynamic and customizable sandbox deployments.

## Prerequisites

To build and run this service, you need the following:

*   **Docker**: For building the Docker image and running the container.
*   **Git**: Required for cloning the repository and managing Ansible playbooks within the container.

## Installation

The primary method for deploying and running this service is via Docker.

### 1. Clone the Repository

First, clone the `backend-ansible-runner` repository:

```bash
git clone https://https://github.com/cyberrangecz/backend-ansible-runner.git
cd backend-ansible-runner
```

### 2. Build the Docker Image

The repository includes a `Dockerfile` that facilitates building the application into a Docker image.

```bash
docker build -t crczp-ansible-runner:latest .
```
This command builds the Docker image named `crczp-ansible-runner` with the tag `latest`.

### 3. Run the Docker Container

The `entrypoint.sh` script within the Docker container expects several parameters, including an Ansible inventory file, a Git repository URL for the Ansible playbooks, and optionally an answers storage API endpoint.

```bash
docker run \
  -v /path/to/your/ssh_conf:/root/.ssh:ro \ # Mount SSH configuration if needed
  -v /path/to/your/inventory.ini:/app/inventory.ini:ro \ # Mount the Ansible inventory file
  -e ANSWERS_STORAGE_API="http://answers-storage:8080/api/v1/" \ # Optional: URL to the answers storage microservice
  crczp-ansible-runner:latest \
  -u https://github.com/your-org/your-ansible-repo.git \ # URL to the Git repository containing Ansible playbooks
  -i /app/inventory.ini \ # Path to the inventory file inside the container
  -r "main" # Optional: Git revision/branch to checkout
```

**Explanation of parameters:**

*   `-v /path/to/your/ssh_conf:/root/.ssh:ro`: Mounts a local directory containing SSH keys (e.g., `id_rsa`, `id_rsa.pub`) into the container's `/root/.ssh` directory. This is crucial for Ansible to connect to target hosts. Ensure proper permissions (e.g., `chmod 700 /path/to/your/ssh_conf`, `chmod 600 /path/to/your/ssh_conf/id_rsa`).
*   `-v /path/to/your/inventory.ini:/app/inventory.ini:ro`: Mounts your Ansible inventory file into the container. This file should define the target hosts for Ansible to provision.
*   `-e ANSWERS_STORAGE_API="..."`: An environment variable to specify the URL of the answers storage microservice.
*   `crczp-ansible-runner:latest`: The Docker image to run.
*   `-u https://github.com/your-org/your-ansible-repo.git`: The URL of the Git repository that contains your Ansible playbooks and roles.
*   `-i /app/inventory.ini`: The path to the inventory file *inside* the container.
*   `-r "main"`: (Optional) The Git revision (e.g., branch name, tag, commit hash) to checkout in the Ansible repository.

### Example for Cleanup

To run the container for cleanup purposes (e.g., deleting answers from the storage service):

```bash
docker run \
  -v /path/to/your/inventory.ini:/app/inventory.ini:ro \
  -e ANSWERS_STORAGE_API="http://answers-storage:8080/api/v1/" \
  crczp-ansible-runner:latest \
  -i /app/inventory.ini \
  -c # The cleanup flag
```

## What the Service Does:

The `backend-ansible-runner` service performs the following key functions:

1.  **Dynamic Answer Generation**: It utilizes `manage_answers.py` to generate sandbox-specific configurations ("answers") based on a `variables.yml` file (expected in the mounted Ansible repository) and unique sandbox identification parameters from the inventory.
2.  **Answers Storage Interaction**: It pushes these generated answers to, or deletes them from, a configured `answers-storage` microservice.
3.  **Ansible Provisioning**: It clones an Ansible playbook repository, installs any dependent Ansible Galaxy roles, and then executes the main provisioning playbooks (`pre-playbook.yml` if exists, and `playbook.yml`) against the target hosts defined in the provided inventory. The dynamically generated answers are passed as extra variables to the Ansible playbooks.
4.  **SSH Tunneling**: It uses `autossh` to establish a tunnel, likely to facilitate proxying or remote access to the sandbox hosts.
