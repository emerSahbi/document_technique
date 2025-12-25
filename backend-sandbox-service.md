# Technical Installation Guide: backend-sandbox-service

This document provides a technical guide on how to build, install, and run the `backend-sandbox-service` microservice.

## Overview

`backend-sandbox-service` is a Django Python microservice that simplifies the manipulation of cloud platforms (OpenStack and AWS) for CyberRangeCZ Platform purposes. It offers a REST API for managing sandbox definitions, pools, individual sandboxes, and applying Ansible playbooks on sandbox machines. It is packaged as a Docker image and includes integration with Terraform/OpenTofu for infrastructure provisioning.

## Prerequisites

To build and run this service, you need the following:

*   **Python**: Version 3.10 or higher (if building from source/developing).
*   **uv**: A fast Python package installer and resolver (if building from source/developing).
*   **Docker**: For building the Docker image and running the container.
*   **PostgreSQL Database**: An accessible PostgreSQL database for Django's persistence.
*   **Redis**: An accessible Redis instance for `django-rq` queues (asynchronous task processing).
*   **Cloud Provider Credentials**: Access keys/credentials for your chosen cloud platform (OpenStack or AWS) must be configured.
*   **OpenID Connect (OIDC) Provider**: For user authentication, an OIDC provider needs to be set up and configured.

## Installation

The primary method for deploying and running this service is via Docker.

### 1. Clone the Repository

First, clone the `backend-sandbox-service` repository:

```bash
git clone https://github.com/cyberrangecz/backend-sandbox-service.git
cd backend-sandbox-service
```

### 2. Prepare Configuration Files

The service relies on a `config.yml` file for its settings. A template is provided as `config.yml-template`. You need to create your `config.yml` based on this template, filling in details specific to your environment:

*   **Cloud Provider Details**: OpenStack or AWS credentials and endpoint URLs.
*   **OIDC Settings**: Details for your OpenID Connect provider.
*   **Database Connection**: PostgreSQL connection string.
*   **Redis Connection**: Redis host and port.
*   **Git Providers**: Configuration for accessing private Git repositories.
*   **Ansible Runner Settings**: Configuration for how Ansible playbooks are executed (e.g., Docker image, volumes).
*   **Terraform Backend**: Configuration for Terraform/OpenTofu state backend.

Create `config.yml`:

```bash
cp config.yml-template config.yml
# Edit config.yml with your specific values
```

### 3. Build the Docker Image

The repository includes a `Dockerfile` that facilitates building the application into a Docker image.

```bash
docker build -t sandbox-service:latest .
```
This command builds the Docker image named `sandbox-service` with the tag `latest`.

### 4. Run the Docker Container

You can run the Docker image as a container. The service listens on port `8000` by default.

```bash
docker run -p 8000:8000 \
  -v /path/to/your/custom-config/config.yml:/app/config.yml:ro \
  -e LISTEN_IP="0.0.0.0" \
  -e LISTEN_PORT="8000" \
  -e DJANGO_ADMIN_USER="admin" \
  -e DJANGO_ADMIN_EMAIL="admin@example.com" \
  -e DJANGO_ADMIN_PASSWORD="YourSecurePassword123" \
  --name sandbox-service-instance \
  sandbox-service:latest
```

**Explanation of parameters:**

*   `-p 8000:8000`: Maps port `8000` from the container to port `8000` on your host machine.
*   `-v /path/to/your/custom-config/config.yml:/app/config.yml:ro`: Mounts your local `config.yml` file into the container. This is crucial for applying your specific configurations.
*   `-e LISTEN_IP`, `-e LISTEN_PORT`: Environment variables for Gunicorn binding (default to `0.0.0.0:8000`).
*   `-e DJANGO_ADMIN_USER`, `-e DJANGO_ADMIN_EMAIL`, `-e DJANGO_ADMIN_PASSWORD`: These environment variables are used to create the initial Django superuser on first run. **Ensure you set a strong password in a production environment.**
*   `--name sandbox-service-instance`: Assigns a name to your running container.
*   `sandbox-service:latest`: Specifies the Docker image to run.

### Local Development (Alternative)

If you need to run the service locally for development or testing outside of Docker:

1.  **Install `uv`**:
    ```bash
    pip install uv
    ```
2.  **Create and Activate Virtual Environment**:
    ```bash
    uv venv
    source .venv/bin/activate
    ```
3.  **Install Dependencies**:
    ```bash
    uv sync
    ```
4.  **Prepare `config.yml`**: Create `config.yml` from `config.yml-template`.
5.  **Apply Migrations**:
    ```bash
    python manage.py migrate
    ```
6.  **Create Superuser**:
    ```bash
    python manage.py createsuperuser
    ```
7.  **Run Development Server**:
    ```bash
    python manage.py runserver 8000
    ```

## What the Service Does:

This microservice provides:
*   **Cloud Orchestration**: Manages the lifecycle of sandbox environments on OpenStack and AWS, including creation, update, and deletion.
*   **REST API**: Exposes a RESTful API for external services and frontends to interact with sandbox resources.
*   **Ansible Integration**: Executes Ansible playbooks to provision and configure machines within the sandboxes.
*   **Terraform/OpenTofu Integration**: Utilizes Terraform/OpenTofu for declarative infrastructure provisioning.
*   **Asynchronous Task Processing**: Uses RQ and Redis for handling background tasks and long-running operations.
*   **User Authentication**: Integrates with OIDC providers for secure user authentication.
*   **Dynamic Configuration**: Generates dynamic configurations for sandboxes using the `crczp-automated-problem-generation-lib`.
