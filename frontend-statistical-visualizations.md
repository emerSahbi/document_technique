# Technical Installation Guide: `frontend-statistical-visualizations`

## Overview

The `frontend-statistical-visualizations` repository provides a collection of graphs and visualizations designed for displaying and exploring collected data from multiple training instances within a single training definition. This project is structured as an Angular library with an accompanying example application to demonstrate its capabilities.

The code from this repository has been integrated into the [frontend-platform monorepo](https://github.com/cyberrangecz/frontend-platform), where its development and maintenance continue. This repository now primarily serves as a standalone demonstration and a source for its npm package.

## Getting Started (Demo Application)

To run the example application locally, follow these steps:

### Prerequisites

*   **Node.js and npm**: Ensure you have Node.js (which includes npm) installed. This project uses Angular CLI, which requires Node.js.
*   **Backend Services**: The demo application requires the following backend services to be running. You can either configure and run each service individually or use the `devops-helm` deployment for a complete setup.
    *   [Training service](https://github.com/cyberrangecz/backend-training)
    *   [User and group service](https://github.com/cyberrangecz/backend-user-and-group)
    *   Alternatively, refer to the [devops-helm deployment](https://github.com/cyberrangecz/devops-helm) for a comprehensive setup.

### Installation Steps

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/cyberrangecz/frontend-statistical-visualizations.git
    cd frontend-statistical-visualizations
    ```

2.  **Install Dependencies**:
    Navigate into the cloned directory and install the project's dependencies using npm:
    ```bash
    npm install
    ```

3.  **Configure Environment**:
    The demo application uses `environment.local.ts` for local development configurations. You need to configure this file to point to your running backend services.
    Edit the file: `projects/statistical-visualizations-example-app/src/environments/environment.local.ts`
    Adjust the service endpoints as necessary to match your backend setup.

4.  **Run the Application**:
    Start the Angular development server. The `start` script uses the `local` configuration and enables SSL.
    ```bash
    npm run start
    ```

5.  **Access the Application**:
    Once the server starts, navigate to `https://localhost:4200/` in your web browser.
    *Note: The application will be running with a self-signed certificate, so you will need to accept the security exception in your browser to proceed.*

## Development Information

This repository is an Angular workspace containing both a library and an example application.

*   **Library**: Located in `projects/statistical-visualizations`
*   **Example Application**: Located in `projects/statistical-visualizations-example-app`

### Available `npm` Scripts

Here are some useful scripts defined in `package.json`:

*   `npm run start`: Runs the example application in development mode with local environment configuration and SSL.
*   `npm run api`: Starts a `json-server` instance using local mock data (useful for isolated frontend development).
*   `npm run build`: Builds the entire Angular workspace (both library and example app) for production.
*   `npm run lint`: Runs linting checks on the codebase.
*   `npm run build-library`: Builds only the `statistical-visualizations` library for production.
*   `npm run build-example-app`: Builds only the `statistical-visualizations-example-app` for production.
*   `npm run prettier-check`: Checks code formatting using Prettier.
*   `npm run prettier-fix`: Automatically fixes code formatting issues using Prettier.

## Important Note

As mentioned, active development and ongoing maintenance for this project are now conducted within the `frontend-platform` monorepo. This repository serves primarily as a historical reference and a standalone demonstration of the `statistical-visualizations` library.
