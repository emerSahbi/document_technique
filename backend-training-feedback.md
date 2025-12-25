# Technical Installation Guide: backend-training-feedback

This document provides a technical guide on how to build, install, and run the `backend-training-feedback` microservice.

## Overview

`backend-training-feedback` is a Spring Boot Java microservice dedicated to providing automated feedback to participants of cybersecurity training within the CyberRangeCZ Platform. It processes training-related data to generate insights that power various visualizations and help in assessing trainee performance. It is packaged as a Docker image for streamlined deployment.

## Prerequisites

To build and run this service, you need the following:

*   **Java Development Kit (JDK)**: Version 17 or higher (if building from source).
*   **Maven**: Version 3.8.5 or higher (if building from source).
*   **Docker**: For building the Docker image and running the container.
*   **PostgreSQL Database**: An accessible PostgreSQL database for persistence.
*   **External Services**: This service often depends on other services (e.g., `backend-training` itself, or Elasticsearch for data it visualizes), which should be running and accessible. The `SERVICE_PRECONDITION` environment variable helps ensure this.

## Installation

The primary method for deploying and running this service is via Docker.

### 1. Clone the Repository

First, clone the `backend-training-feedback` repository:

```bash
git clone https://github.com/cyberrangecz/backend-training-feedback.git
cd backend-training-feedback
```

### 2. Prepare Configuration Files

You need to prepare the `training-feedback.properties` file with details for your PostgreSQL database and any other specific configurations. A template is typically found in the `etc/` directory.

Example (`etc/training-feedback.properties`):
```properties
spring.datasource.url=jdbc:postgresql://your_db_host:5432/feedback_db
spring.datasource.username=your_db_user
spring.datasource.password=your_db_password

# ... other configurations relevant to data processing or visualization
```

### 3. Build the Docker Image

The repository includes a `Dockerfile` that facilitates building the application into a Docker image.

```bash
docker build -t training-feedback:latest .
```
This command builds the Docker image named `training-feedback` with the tag `latest`. You may need to provide `PROPRIETARY_REPO_URL` build-arg if you are using proprietary Maven repositories.

### 4. Run the Docker Container

You can run the Docker image as a container. The service listens on port `8082`.

```bash
docker run -p 8082:8082 \
  -v /path/to/your/custom-config/training-feedback.properties:/app/etc/training-feedback.properties \
  -e SERVICE_PRECONDITION="your_db_host:5432" \ # Example: Wait for the database
  --name training-feedback-service \
  training-feedback:latest
```

**Explanation of parameters:**

*   `-p 8082:8082`: Maps port `8082` from the container to port `8082` on your host machine.
*   `-v /path/to/your/custom-config/training-feedback.properties:/app/etc/training-feedback.properties`: Mounts your local configuration file into the container.
*   `-e SERVICE_PRECONDITION="..."`: This environment variable is used by the `entrypoint.sh` script to wait for external services (e.g., PostgreSQL) to become available before starting the Spring Boot application. Replace with actual hosts and ports.
*   `--name training-feedback-service`: Assigns a name to your running container.
*   `training-feedback:latest`: Specifies the Docker image to run.

### Building from Source (Alternative)

If you need to build the JAR file directly without Docker, you can do so using Maven:

```bash
mvn clean install -DskipTests -DskipChecks=true
```
This command will compile the project, run tests, and package the application into a JAR file located in the `target/` directory. You can then run this JAR directly:

```bash
java -jar target/training-feedback-1.2.0.jar --spring.config.location=file:/path/to/your/config/training-feedback.properties
```

## What the Service Does:

This microservice primarily provides:
*   **Automated Feedback**: Processes training data to generate insights and feedback for participants.
*   **Data for Visualizations**: Supplies processed data that can be consumed by frontend visualization components (e.g., `frontend-visualization-dashboard`) to display trainee performance, progress, and other metrics.
*   **Persistence**: Stores feedback-related data in a PostgreSQL database (via Spring Data JPA).
*   **API**: Exposes a RESTful API for consuming and managing feedback data.
*   **Dependencies**: Leverages various Spring Boot starters, Swagger for API documentation, MapStruct for data mapping, and QueryDSL for flexible data querying.
