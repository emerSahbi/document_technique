# Technical Installation Guide: backend-training

This document provides a technical guide on how to build, install, and run the `backend-training` microservice.

## Overview

`backend-training` is a multi-module Spring Boot Java microservice designed to manage linear trainings within the CyberRangeCZ Platform. It features a modular architecture, separating concerns into REST API, business logic, persistence (JPA with PostgreSQL), and Elasticsearch integration for auditing. It is packaged as a Docker image for deployment.

## Prerequisites

To build and run this service, you need the following:

*   **Java Development Kit (JDK)**: Version 17 or higher (if building from source).
*   **Maven**: Version 3.8.5 or higher (if building from source).
*   **Docker**: For building the Docker image and running the container.
*   **PostgreSQL Database**: An accessible PostgreSQL database for persistence.
*   **Elasticsearch Instance**: An accessible Elasticsearch instance for auditing and data retrieval.
*   **OIDC Provider and `crczp-security-commons`**: The service integrates with `crczp-security-commons` for authentication, implying an OpenID Connect (OIDC) provider must be configured and accessible.
*   **User and Group Service**: This service often depends on the `backend-user-and-group` service for user and role management.

## Installation

The primary method for deploying and running this service is via Docker.

### 1. Clone the Repository

First, clone the `backend-training` repository:

```bash
git clone https://github.com/cyberrangecz/backend-training.git
cd backend-training
```

### 2. Prepare Configuration Files

You need to prepare the `training.properties` file with details for your PostgreSQL database, Elasticsearch instance, and OIDC provider. A template is typically found in the `etc/` directory.

Example (`etc/training.properties`):
```properties
spring.datasource.url=jdbc:postgresql://your_db_host:5432/training_db
spring.datasource.username=your_db_user
spring.datasource.password=your_db_password

# Elasticsearch Connection
elasticsearch.hosts=your_elasticsearch_host:9200
# ... other Elasticsearch and OIDC related properties
```

### 3. Build the Docker Image

The repository includes a `Dockerfile` that facilitates building the application into a Docker image.

```bash
docker build -t training-service:latest .
```
This command builds the Docker image named `training-service` with the tag `latest`. You may need to provide `PROPRIETARY_REPO_URL` build-arg if you are using proprietary Maven repositories.

### 4. Run the Docker Container

You can run the Docker image as a container. The service listens on port `8083`.

```bash
docker run -p 8083:8083 \
  -v /path/to/your/custom-config/training.properties:/app/etc/training.properties \
  -e SERVICE_PRECONDITION="your_db_host:5432 your_elasticsearch_host:9200" \ # Wait for DB and ES
  --name training-service-instance \
  training-service:latest
```

**Explanation of parameters:**

*   `-p 8083:8083`: Maps port `8083` from the container to port `8083` on your host machine.
*   `-v /path/to/your/custom-config/training.properties:/app/etc/training.properties`: Mounts your local configuration file into the container.
*   `-e SERVICE_PRECONDITION="..."`: This environment variable is used by the `entrypoint.sh` script to wait for external services (e.g., PostgreSQL and Elasticsearch) to become available. Replace with actual hosts and ports.
*   `--name training-service-instance`: Assigns a name to your running container.
*   `training-service:latest`: Specifies the Docker image to run.

### Building from Source (Alternative)

If you need to build the JAR file directly without Docker, you can do so using Maven from the project root:

```bash
mvn clean install -DskipTests -DskipChecks=true
```
This command will compile all modules, run tests, and package the `training-rest` module into a JAR file located in `training-rest/target/`. You can then run this JAR directly:

```bash
java -jar training-rest/target/training-rest-1.2.0.jar --spring.config.location=file:/path/to/your/config/training.properties
```

## What the Service Does:

This multi-module microservice provides:
*   **REST API (`training-rest`)**: Exposes API endpoints for managing training definitions, instances, and runs.
*   **API Definitions (`training-api`)**: Contains Data Transfer Objects (DTOs), mappers, and validation rules for API communication.
*   **Business Logic (`training-service`)**: Implements the core business rules and orchestrates interactions between persistence, Elasticsearch, and other microservices.
*   **Data Persistence (`training-persistence`)**: Manages the persistence of training-related data in a PostgreSQL database using Spring Data JPA and QueryDSL.
*   **Elasticsearch Integration (`training-elasticsearch`)**: Handles auditing of training events and retrieval of data from Elasticsearch.
*   **Authentication and Authorization**: Integrates with `crczp-security-commons` for robust security.
*   **API Documentation**: Exposes an OpenAPI/Swagger UI at `/swagger-ui.html` for exploring and testing API endpoints.
