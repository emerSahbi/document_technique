# Technical Installation Guide: backend-user-and-group

This document provides a technical guide on how to build, install, and run the `backend-user-and-group` microservice.

## Overview

`backend-user-and-group` is a Spring Boot Java microservice pivotal for managing users, groups, and roles within the CyberRangeCZ Platform. It centralizes security and authorization, providing a robust API for user and access management. The service is packaged as a Docker image for deployment.

## Prerequisites

To build and run this service, you need the following:

*   **Java Development Kit (JDK)**: Version 17 or higher (if building from source).
*   **Maven**: Version 3.8.5 or higher (if building from source).
*   **Docker**: For building the Docker image and running the container.
*   **PostgreSQL Database**: An accessible PostgreSQL database for persistence.
*   **OpenID Connect (OIDC) Provider**: A running and configured OIDC provider (e.g., Keycloak) is essential for user authentication and authorization, as the service integrates with it.

## Installation

The primary method for deploying and running this service is via Docker.

### 1. Clone the Repository

First, clone the `backend-user-and-group` repository:

```bash
git clone https://github.com/cyberrangecz/backend-user-and-group.git
cd backend-user-and-group
```

### 2. Prepare Configuration Files

This service requires several configuration files, typically located in the `etc/` directory.

*   **`user-and-group.properties`**: This file contains the main Spring Boot and application-specific settings, including database connection details and OIDC credentials.
*   **`initial-users.yml`**: This YAML file defines initial users and their roles to be set up when the service starts. This is crucial for pre-populating administrators or key personnel.
*   **`exported-local-oidc-users.yml`**: This YAML file is used for managing local OIDC users, likely for development or specific scenarios.

**Steps to prepare:**
1.  Copy `user-and-group-example.properties` to `user-and-group.properties` in the `etc/` directory and configure it.
2.  Review and configure `etc/initial-users.yml` and `etc/exported-local-oidc-users.yml` as needed.

### 3. Build the Docker Image

The repository includes a `Dockerfile` that facilitates building the application into a Docker image.

```bash
docker build -t user-and-group-service:latest .
```
This command builds the Docker image named `user-and-group-service` with the tag `latest`. You may need to provide `PROPRIETARY_REPO_URL` build-arg if you are using proprietary Maven repositories.

### 4. Run the Docker Container

You can run the Docker image as a container. The service listens on port `8084`.

```bash
docker run -p 8084:8084 \
  -v /path/to/your/custom-config/user-and-group.properties:/app/etc/user-and-group.properties \
  -v /path/to/your/custom-config/initial-users.yml:/app/etc/initial-users.yml \
  -v /path/to/your/custom-config/exported-local-oidc-users.yml:/app/etc/exported-local-oidc-users.yml \
  -e SERVICE_PRECONDITION="your_db_host:5432" \ # Wait for the database
  --name user-and-group-service-instance \
  user-and-group-service:latest
```

**Explanation of parameters:**

*   `-p 8084:8084`: Maps port `8084` from the container to port `8084` on your host machine.
*   `-v ...:/app/etc/...`: Mounts your local configuration files into the container. These mounts are essential for providing custom settings and initial user data.
*   `-e SERVICE_PRECONDITION="your_db_host:5432"`: This environment variable is used by the `entrypoint.sh` script to wait for external services (e.g., PostgreSQL) to become available before starting the Spring Boot application. Replace `your_db_host:5432` with the actual host and port of your database.
*   `--name user-and-group-service-instance`: Assigns a name to your running container.
*   `user-and-group-service:latest`: Specifies the Docker image to run.

### Building from Source (Alternative)

If you need to build the JAR file directly without Docker, you can do so using Maven:

```bash
mvn clean install -DskipTests -DskipChecks=true
```
This command will compile the project, run tests, and package the application into a JAR file located in the `target/` directory. You can then run this JAR directly:

```bash
java -jar target/user-and-group-1.2.0.jar \
  -Dspring.config.location=file:/path/to/your/config/user-and-group.properties \
  -Dpath.to.initial.users=/path/to/your/config/initial-users.yml \
  -Dpath.to.initial.oidc.users=/path/to/your/config/exported-local-oidc-users.yml
```

## What the Service Does:

This microservice provides:
*   **User Management**: API for creating, retrieving, updating, and deleting user accounts.
*   **Group Management**: API for managing user groups and their memberships.
*   **Role-Based Access Control (RBAC)**: Handles the assignment and enforcement of roles for users and microservices.
*   **Authentication and Authorization**: Integrates with an OIDC provider to authenticate users and manage their access rights.
*   **Microservice Registration**: Allows microservices to register themselves and their roles with this central service.
*   **Persistence**: Uses a PostgreSQL database (via Spring Data JPA and QueryDSL) to store user, group, and role information.
*   **API Documentation**: Exposes an OpenAPI/Swagger UI at `/swagger-ui.html` for exploring and testing API endpoints.
