# Technical Installation Guide: backend-elasticsearch-service

This document provides a technical guide on how to build, install, and run the `backend-elasticsearch-service` microservice.

## Overview

`backend-elasticsearch-service` is a Spring Boot Java microservice designed to provide a RESTful API for retrieving and interacting with documents stored in Elasticsearch within the CyberRangeCZ Platform. It acts as an abstraction layer over Elasticsearch, offering structured access to event logs and other data.

## Prerequisites

To build and run this service, you need the following:

*   **Java Development Kit (JDK)**: Version 17 or higher (if building from source).
*   **Maven**: Version 3.8.5 or higher (if building from source).
*   **Docker**: For building the Docker image and running the container.
*   **Elasticsearch Instance**: A running and accessible Elasticsearch instance that the service can connect to.
*   **OpenID Connect (OIDC) Provider**: As mentioned in the `README.md`, an OIDC provider needs to be set up, and credentials must be configured for the service.
*   **User and Group Service**: The `backend-user-and-group` service should be running and accessible.

## Installation

The primary method for deploying and running this service is via Docker.

### 1. Clone the Repository

First, clone the `backend-elasticsearch-service` repository:

```bash
git clone https://github.com/cyberrangecz/backend-elasticsearch-service.git
cd backend-elasticsearch-service
```

### 2. Prepare Configuration Files

You need to configure the `elasticsearch-service.properties` file with details for your Elasticsearch instance and OpenID Connect provider. A template is typically found in the `etc/` directory.

Example (`etc/elasticsearch-service.properties`):
```properties
# Elasticsearch Connection
elasticsearch.hosts=your_elasticsearch_host:9200
elasticsearch.username=your_es_username
elasticsearch.password=your_es_password

# OIDC Configuration
spring.security.oauth2.resourceserver.jwt.jwk-set-uri=your_oidc_jwk_set_uri
# ... other OIDC related properties
```

### 3. Build the Docker Image

The repository includes a `Dockerfile` that facilitates building the application into a Docker image.

```bash
docker build -t elasticsearch-service:latest .
```
This command builds the Docker image named `elasticsearch-service` with the tag `latest`. You may need to provide `PROPRIETARY_REPO_URL` build-arg if you are using proprietary Maven repositories.

```bash
docker build \
  --build-arg PROPRIETARY_REPO_URL=https://gitlab.ics.muni.cz/api/v4/projects/2358/packages/maven \
  -t elasticsearch-service:latest \
  .
```

### 4. Run the Docker Container

You can run the Docker image as a container. The service listens on port `8085`.

```bash
docker run -p 8085:8085 \
  -v /path/to/your/custom-config/elasticsearch-service.properties:/app/etc/elasticsearch-service.properties \
  -e SERVICE_PRECONDITION="your_elasticsearch_host:9200" \
  --name elasticsearch-service \
  elasticsearch-service:latest
```

**Explanation of parameters:**

*   `-p 8085:8085`: Maps port `8085` from the container to port `8085` on your host machine.
*   `-v /path/to/your/custom-config/elasticsearch-service.properties:/app/etc/elasticsearch-service.properties`: Mounts your local configuration file into the container. This is essential for providing your Elasticsearch and OIDC details.
*   `-e SERVICE_PRECONDITION="your_elasticsearch_host:9200"`: This environment variable is used by the `entrypoint.sh` script to wait for external services (e.g., Elasticsearch) to become available before starting the Spring Boot application. Replace `your_elasticsearch_host:9200` with the actual host and port of your Elasticsearch instance.
*   `--name elasticsearch-service`: Assigns a name to your running container.
*   `elasticsearch-service:latest`: Specifies the Docker image to run.

### Building from Source (Alternative)

If you need to build the JAR file directly without Docker, you can do so using Maven:

```bash
mvn clean install -DskipTests -DskipChecks=true
```
This command will compile the project, run tests, and package the application into a JAR file located in the `target/` directory. You can then run this JAR directly:

```bash
java -jar target/elasticsearch-service-1.2.0.jar --spring.config.location=file:/path/to/your/config/elasticsearch-service.properties
```

## What the Service Does:

This microservice provides:
*   **RESTful API**: For querying and retrieving data from Elasticsearch.
*   **Data Layer**: Utilizes the Elasticsearch Rest High Level Client for interacting with Elasticsearch.
*   **Service Layer**: Implements business logic for combining and processing Elasticsearch query results.
*   **API Layer (`api` package)**: Defines DTOs (Data Transfer Objects) and includes localization for bean validations and Swagger documentation annotations.
*   **Security Integration**: Integrates with an OIDC provider for authentication and authorization.
