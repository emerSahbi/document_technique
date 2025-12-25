# Technical Installation Guide: docker-psql-db-init

This document provides a technical guide on how to build and use the `docker-psql-db-init` Docker image.

## Overview

`docker-psql-db-init` is a specialized Docker image built on the official `postgres:14` image. Its primary purpose is to automate the initialization of a PostgreSQL database instance by creating a specified database and a dedicated user with ownership over that database. This image is ideal for use in CI/CD pipelines, automated testing, or deployment scripts where initial database setup is required before other services connect.

## Prerequisites

To build and use this Docker image, you need the following:

*   **Docker**: Docker Engine installed and running on your system.
*   **Running PostgreSQL Instance**: This image does *not* run a PostgreSQL server itself. It connects to an *already running* PostgreSQL database instance to perform initialization tasks.

## Installation

The installation process involves building the Docker image from the provided `Dockerfile`.

### 1. Clone the Repository

First, clone the `docker-psql-db-init` repository:

```bash
git clone https://github.com/cyberrangecz/docker-psql-db-init.git
cd docker-psql-db-init
```

### 2. Build the Docker Image

Navigate to the directory containing the `Dockerfile` and build the image:

```bash
docker build -t cyberrangecz/psql-db-init:latest .
```
This command builds the Docker image named `cyberrangecz/psql-db-init` with the tag `latest`. You can choose any suitable image name and tag.

## Usage

Once the Docker image is built, you can run a container from it to perform the database initialization. You **must** provide several environment variables for the script to function correctly.

```bash
docker run --rm \
  -e HOST="your_postgres_host" \
  -e PORT="5432" \
  -e ADMIN_USER="postgres" \
  -e ADMIN_PASSWORD="your_postgres_admin_password" \
  -e USER="new_app_user" \
  -e PASSWORD="new_app_password" \
  -e DBNAME="new_database_name" \
  cyberrangecz/psql-db-init:latest
```

**Explanation of Environment Variables:**

*   `-e HOST`: The hostname or IP address of the running PostgreSQL database instance to connect to.
*   `-e PORT`: The port of the PostgreSQL database.
*   `-e ADMIN_USER`: A PostgreSQL user with administrative privileges (e.g., `postgres`) who can create databases and users.
*   `-e ADMIN_PASSWORD`: The password for the `ADMIN_USER`.
*   `-e USER`: The name of the new PostgreSQL user that will be created (or verified).
*   `-e PASSWORD`: The password for the `USER`.
*   `-e DBNAME`: The name of the new database that will be created (or verified).

### What the `docker-entrypoint.sh` Script Does:

The `docker-entrypoint.sh` script, which is executed when the container starts, performs the following actions:

1.  **Validates Environment Variables**: Ensures all mandatory environment variables (`DBNAME`, `HOST`, `PORT`, `ADMIN_USER`, `ADMIN_PASSWORD`, `USER`, `PASSWORD`) are set.
2.  **Waits for Database Readiness**: Continuously checks if the target PostgreSQL database (specified by `HOST` and `PORT`) is available and ready to accept connections using `pg_isready`. It will retry for up to 30 seconds.
3.  **Creates PostgreSQL User**: Connects to the PostgreSQL database as `ADMIN_USER` and creates a new login role (`USER`) with the specified `PASSWORD` if it does not already exist.
4.  **Creates Database**: Connects again as `ADMIN_USER` and creates a new database (`DBNAME`) if it does not already exist.
5.  **Grants Ownership**: Changes the owner of the `DBNAME` database to the newly created `USER`.

This sequence ensures that your application has a dedicated database and user account set up correctly, ready for use.
