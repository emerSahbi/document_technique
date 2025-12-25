# Technical Installation Guide: backend-mitre-technique-service

This document provides a technical guide on how to build, install, and run the `backend-mitre-technique-service` microservice.

## Overview

`backend-mitre-technique-service` is a Django Python microservice designed to simplify the manipulation and integration of the MITRE ATT&CK framework within the CyberRangeCZ Platform. It likely provides an API for querying, visualizing, or managing MITRE techniques, potentially for use in training scenarios or analysis tools. It is packaged as a Docker image for deployment.

## Prerequisites

To build and run this service, you need the following:

*   **Python**: Version 3.10 or higher (if building from source/developing).
*   **uv**: A fast Python package installer and resolver (if building from source/developing).
*   **Docker**: For building the Docker image and running the container.
*   **Redis**: The service lists `redis` as a dependency, implying it may use Redis for caching or other data storage.
*   **Database**: Django applications typically require a relational database (e.g., PostgreSQL). While not explicitly mentioned in `pyproject.toml`, a database would likely be configured via Django settings.

## Installation

The primary method for deploying and running this service is via Docker.

### 1. Clone the Repository

First, clone the `backend-mitre-technique-service` repository:

```bash
git clone https://github.com/cyberrangecz/backend-mitre-technique-service.git
cd backend-mitre-technique-service
```

### 2. Build the Docker Image

The repository includes a `Dockerfile` that facilitates building the application into a Docker image.

```bash
docker build -t mitre-technique-service:latest .
```
This command builds the Docker image named `mitre-technique-service` with the tag `latest`.

### 3. Run the Docker Container

You can run the Docker image as a container. The service listens on port `8001` by default.

```bash
docker run -p 8001:8001 \
  -e LISTEN_IP="0.0.0.0" \
  -e LISTEN_PORT="8001" \
  -e GUNICORN_WORKER_TIMEOUT="60" \
  --name mitre-technique-service-instance \
  mitre-technique-service:latest
```

**Explanation of parameters:**

*   `-p 8001:8001`: Maps port `8001` from the container to port `8001` on your host machine.
*   `-e LISTEN_IP`, `-e LISTEN_PORT`, `-e GUNICORN_WORKER_TIMEOUT`: Environment variables that can be used to configure Gunicorn's binding IP, listening port, and worker timeout, respectively.
*   `--name mitre-technique-service-instance`: Assigns a name to your running container.
*   `mitre-technique-service:latest`: Specifies the Docker image to run.

### Running with Custom Configuration

Configuration for Django applications is typically handled through Django's `settings.py` module, which can be influenced by environment variables. The `config.yml` file in the root directory might also contain application-specific settings that are loaded at runtime. You may need to modify the `Dockerfile` or mount custom configuration files if extensive changes are required.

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
4.  **Run Migrations (if applicable)**:
    ```bash
    python manage.py migrate
    ```
5.  **Start the Development Server**:
    ```bash
    python manage.py runserver 8001
    ```

## What the Service Does:

This microservice provides:
*   **MITRE ATT&CK Framework Integration**: Facilitates the management and interaction with data from the MITRE ATT&CK knowledge base.
*   **RESTful API**: Exposes an API (documented by `drf-spectacular`) for other services or frontends to consume MITRE technique data.
*   **Data Processing**: May involve processing STIX2 objects (as `stix2` dependency is present) which are a standardized language for cyber threat intelligence.
*   **Web Server**: Uses `gunicorn` to serve the Django application, providing a robust and scalable HTTP server.
