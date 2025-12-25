# Technical Installation Guide: frontend-platform

This document provides a technical guide on how to set up, build, and run the `frontend-platform` project, which serves as the consolidated frontend for the CyberRangeCZ Platform.

## Overview

`frontend-platform` is an [Nx monorepo](https://nx.dev/) that houses the entire frontend of the CyberRangeCZ Platform. It integrates multiple Angular applications and libraries, many of which were previously standalone repositories (e.g., `frontend-training-portal`, `frontend-sandbox-agenda`, `frontend-training-agenda`). This monorepo structure streamlines development, sharing of code, and build processes for the platform's user interface.

## Prerequisites

To work with this project, you need the following:

*   **Node.js**: Version 20.19.0 or higher.
*   **npm** (Node Package Manager) or **Yarn**: For managing JavaScript dependencies.
*   **Gitlab Access Token**: A Gitlab access token with `read_registry` scope for a user with access to the Sentinel package repository. This is required to pull `@sentinel` dependencies.
*   **Backend Services**: To run the application locally against a live backend, a running CyberRangeCZ Platform backend (e.g., deployed via `devops-helm`) is required.

## Installation

The installation process involves cloning the repository, configuring npm access to private packages, and installing dependencies.

### 1. Clone the Repository

First, clone the `frontend-platform` repository:

```bash
git clone https://github.com/cyberrangecz/frontend-platform.git
cd frontend-platform
```

### 2. Configure npm for Sentinel Packages

You need to configure npm to access the private Sentinel package repository. Add the following lines to your `.npmrc` file (create it in the project root if it doesn't exist):

```
@sentinel:registry=https://gitlab.ics.muni.cz/api/v4/projects/2396/packages/npm/
//gitlab.ics.muni.cz/api/v4/projects/2396/packages/npm/:_authToken=<YOUR_AUTH_TOKEN>
```
Replace `<YOUR_AUTH_TOKEN>` with your actual Gitlab access token.

### 3. Install Dependencies

Install the Node.js dependencies for the entire monorepo:

```bash
npm install
# or
yarn install
```

## Usage

### Serve the Main Application Locally (for Development)

To run the main CyberRangeCZ Platform application in development mode:

1.  **Ensure Backend is Running**: Make sure the CyberRangeCZ Platform backend is configured and running (e.g., using the `devops-helm` project with `development: true` for Keycloak).
2.  **Start the Application**:
    ```bash
    nx serve cyberrangecz-platform --ssl
    ```
3.  Open your browser to `https://localhost:4200`. You may need to accept a self-signed certificate. Changes to the source files will trigger an automatic reload.

### Build Production Artifacts

To build the main application or any of the libraries for production:

```bash
# Build the main application
nx build cyberrangecz-platform --configuration=production

# Build a specific library (e.g., training-agenda)
nx build training-agenda --configuration=production
```
The build artifacts will be located in the `dist/` directory (e.g., `dist/apps/cyberrangecz-platform` for the main app).

### Deploying the Docker Image

The `frontend-platform` project is typically deployed as a Docker image.

1.  **Build Docker Image**:
    ```bash
    docker build -t your-registry/cyberrangecz-platform:latest .
    ```
2.  **Push to Registry**:
    ```bash
    docker push your-registry/cyberrangecz-platform:latest
    ```
3.  **Deploy using `push.sh` (for existing Helm deployments)**:
    The `push.sh` script is designed to streamline deployment to an existing Kubernetes cluster managed by Helm (as set up by `devops-helm`).

    ```bash
    ./push.sh -u <SSH user> -h <host address> -k <path to SSH identity file> Dockerfile
    ```
    This script builds the Docker image, uploads it to the specified host, and modifies the Kubernetes deployment to update the application's image.

## Project Structure Overview

The monorepo is organized as follows:

*   **`apps/`**: Contains deployable Angular applications.
    *   `cyberrangecz-platform`: The main user-facing application.
    *   `cyberrangecz-platform-e2e`: End-to-end tests for the main application.
*   **`libs/`**: Contains reusable Angular libraries shared across applications.
    *   **`agenda/`**: Libraries providing specific views and functionalities (e.g., `sandbox-agenda`, `training-agenda`, `user-and-group-agenda`).
    *   **`api/`**: Libraries for abstracting REST API calls (e.g., `sandbox-api`, `training-api`).
    *   **`model/`**: Libraries defining key data types and interfaces (e.g., `sandbox-model`, `training-model`).
    *   **`utils/`**: Small utility functions, UI components, and routing helpers.
    *   **`components/`**: Collection of self-contained reusable components.

## What the Project Provides:

The `frontend-platform` project provides:

*   **Consolidated Frontend**: A unified frontend application for the entire CyberRangeCZ Platform.
*   **Modular Architecture**: Enables efficient development and code reuse through its Nx monorepo structure.
*   **Comprehensive Functionality**: Integrates user interface components for sandbox management, training orchestration, user/group management, and various visualizations.
*   **CI/CD Ready**: Designed for automated builds, tests, and deployments via Docker and integration with Kubernetes/Helm.
