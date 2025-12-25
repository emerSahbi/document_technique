# Technical Installation Guide: backend-guacamole

This document provides a technical guide on how to build, install, and run the `backend-guacamole` microservice.

## Overview

`backend-guacamole` is a Spring Boot Java microservice designed to provide authenticated and secure connections to the Guacd proxy daemon in sandbox environments. It acts as an intermediary, enabling web-based remote desktop access (via Apache Guacamole) with additional Quality of Life features for the CyberRangeCZ Platform. It is packaged as a Docker image for deployment.

## Prerequisites

To build and run this service, you need the following:

*   **Java Development Kit (JDK)**: Version 21 or higher (if building from source).
*   **Maven**: Version 3.9.4 or higher (if building from source).
*   **Docker**: For building the Docker image and running the container.
*   **Guacd**: A running and accessible Guacd (Guacamole daemon) instance that this service can connect to.
*   **PostgreSQL Database**: An accessible PostgreSQL database for persistence.
*   **OIDC Provider and `crczp-security-commons`**: The service integrates with `crczp-security-commons` for authentication, implying an OpenID Connect (OIDC) provider must be configured and accessible.

## Installation

The primary method for deploying and running this service is via Docker.

### 1. Clone the Repository

First, clone the `backend-guacamole` repository:

```bash
git clone https://github.com/cyberrangecz/backend-guacamole.git
cd backend-guacamole
```

### 2. Prepare Configuration Files

You need to prepare the `guacamole-service.properties` file with details for your PostgreSQL database, Guacd connection, and OIDC provider. A template is typically found in the `etc/` directory.

Example (`etc/guacamole-service.properties`):
```properties
spring.datasource.url=jdbc:postgresql://your_db_host:5432/guacamole_db
spring.datasource.username=your_db_user
spring.datasource.password=your_db_password

guacamole.guacd-hostname=your_guacd_host
guacamole.guacd-port=4822

# OIDC and Security Commons properties
# ...
```

### 3. Build the Docker Image

The repository includes a `Dockerfile` that facilitates building the application into a Docker image.

```bash
docker build -t guacamole-service:latest .
```
This command builds the Docker image named `guacamole-service` with the tag `latest`.

### 4. Run the Docker Container

You can run the Docker image as a container. The service listens on port `8087`.

```bash
docker run -p 8087:8087 \
  -v /path/to/your/custom-config/guacamole-service.properties:/app/etc/guacamole-service.properties \
  -e SERVICE_PRECONDITION="your_db_host:5432 your_guacd_host:4822" \ # Wait for DB and Guacd
  --name guacamole-service \
  guacamole-service:latest
```

**Explanation of parameters:**

*   `-p 8087:8087`: Maps port `8087` from the container to port `8087` on your host machine.
*   `-v /path/to/your/custom-config/guacamole-service.properties:/app/etc/guacamole-service.properties`: Mounts your local configuration file into the container. This is crucial for providing custom database, Guacd, and OIDC settings.
*   `-e SERVICE_PRECONDITION="your_db_host:5432 your_guacd_host:4822"`: This environment variable is used by the `entrypoint.sh` script to wait for external services (e.g., PostgreSQL and Guacd) to become available before starting the Spring Boot application. Replace with actual hosts and ports.
*   `--name guacamole-service`: Assigns a name to your running container.
*   `guacamole-service:latest`: Specifies the Docker image to run.

### Building from Source (Alternative)

If you need to build the JAR file directly without Docker, you can do so using Maven:

```bash
mvn clean install -DskipTests -DskipChecks=true
```
This command will compile the project, run tests, and package the application into a JAR file located in the `target/` directory. You can then run this JAR directly:

```bash
java -jar target/guacamole-service-1.0.1.jar --spring.config.location=file:/path/to/your/config/guacamole-service.properties
```

## What the Service Does:

This microservice provides:
*   **Authenticated Guacd Connections**: Handles the creation and management of authenticated WebSocket connections to Guacd instances within sandboxes.
*   **Quality of Life Features**: Implements additional features on top of basic Guacamole functionality.
*   **Security Integration**: Leverages `crczp-security-commons` for robust authentication and authorization, integrating with the platform's OIDC provider.
*   **API Documentation**: Exposes an OpenAPI/Swagger interface for its REST endpoints, facilitating integration with other services.
