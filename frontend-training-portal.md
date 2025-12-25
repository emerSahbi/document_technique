# Technical Installation Guide: `frontend-training-portal`

## Overview

The `frontend-training-portal` repository represents the main Angular application (portal) of the CyberRangeᶜᶻ Platform. Its primary purpose is to integrate various `crczp` frontend libraries and provide a comprehensive user interface for training functionalities, including management of training definitions, instances, visualizations, and user interactions. This project acts as the central hub, bringing together components from almost all other frontend libraries within the `kypo` ecosystem.

This application is an internal component of the `kypo` platform.

## Getting Started (Local Development)

To set up and run the `frontend-training-portal` application locally for development:

### Prerequisites

*   **Node.js and npm**: Ensure you have Node.js (which includes npm) installed. This project uses the Angular CLI.
*   **Angular CLI**: Install globally using `npm install -g @angular/cli`.
*   **Backend Services**: As a comprehensive portal, this application relies on *many* backend services to be fully functional. You will need to set up and run the necessary backend services (e.g., Training service, User and Group service, Sandbox service, etc.). Refer to the documentation for individual backend services (e.g., `backend-training`, `backend-user-and-group`, `backend-sandbox-service`) or consider using the overall [devops-helm deployment](https://github.com/cyberrangecz/devops-helm) for a complete backend environment.

### Installation Steps

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/cyberrangecz/frontend-training-portal.git
    cd frontend-training-portal
    ```

2.  **Install Dependencies**:
    Install all project dependencies using npm:
    ```bash
    npm install
    ```

3.  **Configure Environment**:
    The application uses environment-specific configuration. For local development, you will typically configure backend service URLs and other settings in `src/environments/config.local.json`. This file is used when running with the `local` configuration.

    The file replacement is configured in `angular.json`:
    ```json
    "local": {
        "fileReplacements": [
            {
                "replace": "src/assets/config.json",
                "with": "src/environments/config.local.json"
            }
        ]
    }
    ```
    You will need to create and populate `src/environments/config.local.json` with the appropriate endpoints for your running backend services.

4.  **Run the Application**:
    Start the Angular development server. The `start` script is configured to use SSL and the `development` environment configuration.
    ```bash
    npm start
    ```

5.  **Access the Application**:
    Once the server starts, navigate to `https://localhost:4200/` in your web browser.
    *Note: The application will be running with a self-signed certificate, so you will need to accept the security exception in your browser to proceed.*

## Development Information

This repository hosts a full-fledged Angular application.

### Available `npm` Scripts

*   `npm start`: Runs the application in development mode with SSL enabled, typically accessible at `https://localhost:4200/`.
*   `npm run build`: Builds the application for production (default configuration).
*   `npm run ci-build`: Builds the application specifically for CI/CD environments with production configuration.
*   `npm test`: Runs unit tests.
*   `npm run e2e`: Runs end-to-end tests using Cypress.
*   `npm run lint`: Performs linting checks to enforce code style and catch potential errors.
*   `npm run prettier-check`: Checks code formatting using Prettier.
*   `npm run prettier-fix`: Automatically fixes code formatting issues using Prettier.
*   `npm run bundle-report`: Generates a Webpack bundle analysis report, useful for optimizing application size.
*   `npm run compodoc`: Generates documentation for the application.

### Key Dependencies

This project is notable for integrating almost all other `@crczp` frontend libraries, including:
*   `@crczp/adaptive-instance-simulator`
*   `@crczp/assessments-results-visualization`
*   `@crczp/command-visualizations`
*   `@crczp/clustering-visualization`
*   `@crczp/d3-service`
*   `@crczp/hurdling-visualization`
*   `@crczp/overview-visualization`
*   `@crczp/sandbox-agenda`
*   `@crczp/sandbox-api`
*   `@crczp/sandbox-model`
*   `@crczp/statistical-visualizations`
*   `@crczp/topology-graph`
*   `@crczp/topology-graph-model`
*   `@crczp/training-agenda`
*   `@crczp/training-api`
*   `@crczp/training-model`
*   `@crczp/user-and-group-agenda`
*   `@crczp/user-and-group-api`
*   `@crczp/user-and-group-model`
*   `@crczp/visualization-dashboard`
*   `@crczp/walkthrough-visualization`
*   `@crczp/theme`

It also relies on various `@sentinel` packages for authentication, common functionalities, layout, and components, as well as external libraries like `angular-oauth2-oidc`, `ngx-markdown`, `d3`, and `prismjs`.
