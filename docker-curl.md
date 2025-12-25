# Technical Installation Guide: docker-curl

This document provides a technical guide on how to build and use the `docker-curl` Docker image.

## Overview

`docker-curl` is a Docker image that extends the `rancher/curl:latest` image by adding the `jq` utility. This image provides a convenient environment for performing network requests with `curl` and then easily processing JSON responses with `jq`, making it ideal for scripting API interactions within containerized workflows.

## Prerequisites

To build and use this Docker image, you need the following:

*   **Docker**: Docker Engine installed and running on your system.

## Installation

The installation process involves building the Docker image from the provided `Dockerfile`.

### 1. Clone the Repository

First, clone the `docker-curl` repository:

```bash
git clone https://github.com/cyberrangecz/docker-curl.git
cd docker-curl
```

### 2. Build the Docker Image

Navigate to the directory containing the `Dockerfile` and build the image:

```bash
docker build -t cyberrangecz/curl-jq:latest .
```
This command builds the Docker image named `cyberrangecz/curl-jq` with the tag `latest`. You can choose any suitable image name and tag.

## Usage

Once the Docker image is built, you can run containers from it to execute `curl` and `jq` commands.

### Running Ad-hoc Commands

You can execute `curl` or `jq` commands directly:

```bash
docker run --rm cyberrangecz/curl-jq:latest curl -s https://api.github.com/users/octocat | jq .name
# Expected output: "The Octocat"
```

### Interactive Shell

For interactive use, you can shell into the container:

```bash
docker run -it --rm cyberrangecz/curl-jq:latest sh
/ # curl -s https://jsonplaceholder.typicode.com/todos/1 | jq .title
"delectus aut autem"
/ # exit
```

## What the Docker Image Provides:

The `docker-curl` image offers:

*   **`curl`**: A powerful command-line tool for transferring data with URLs, supporting various protocols.
*   **`jq`**: A lightweight and flexible command-line JSON processor. It's invaluable for parsing, filtering, and manipulating JSON data.
*   **Minimal Base**: Built on `rancher/curl:latest`, which itself is based on Alpine Linux, resulting in a small and efficient image size.
