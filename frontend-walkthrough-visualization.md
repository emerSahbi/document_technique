# Technical Installation Guide: `frontend-walkthrough-visualization`

## Overview

The `frontend-walkthrough-visualization` repository provides an Angular library that implements a Sankey diagram visualization. This visualization maps traces from process graphs into paths of a Sankey diagram, incorporating difficulty levels.

The code from this repository has been integrated into the [frontend-platform monorepo](https://github.com/cyberrangecz/frontend-platform), where its development and maintenance continue. This repository now primarily serves as the source for the `@crczp/walkthrough-visualization` npm package and includes a demo application to showcase its features.

## Getting Started (Demo Application)

To set up and run the example application that demonstrates the `walkthrough-visualization` library's features, you have two main options: using a mock API with `json-server` or connecting to live backend services.

### Option 1: Running with Mock Data (using `json-server`)

This option allows you to run the frontend independently for development and testing without requiring all backend services to be operational.

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/cyberrangecz/frontend-walkthrough-visualization.git
    cd frontend-walkthrough-visualization
    ```
2.  **Install Dependencies**:
    Install all project dependencies using npm:
    ```bash
    npm install
    ```
3.  **Start the Mock API Server**:
    In a new terminal window, start the `json-server` with the provided mock data:
    ```bash
    npm run api
    ```
4.  **Run the Application**:
    In another terminal window, start the Angular development server:
    ```bash
    npm run start
    ```
5.  **Access the Application**:
    Once both servers are running, navigate to `https://localhost:4200/` in your web browser.
    *Note: The application will be running with a self-signed certificate, so you will need to accept the security exception in your browser to proceed.*

### Option 2: Running with Live Backend Services

This option requires specific backend services to be running and configured to provide real-time data to the visualization.

1.  **Prerequisites**:
    *   **Node.js and npm**: Ensure you have Node.js (which includes npm) installed.
    *   **Backend Services**: The demo application requires the following backend services to be running for full functionality.
        *   [Training service](https://github.com/cyberrangecz/backend-training)
        *   [User and group service](https://github.com/cyberrangecz/backend-user-and-group)
        *   Alternatively, refer to the [devops-helm deployment](https://github.com/cyberrangecz/devops-helm) for a comprehensive setup.

2.  **Clone the repository**:
    ```bash
    git clone https://github.com/cyberrangecz/frontend-walkthrough-visualization.git
    cd frontend-walkthrough-visualization
    ```

3.  **Configure Environment**:
    Edit the `projects/walkthrough-visualization-example-app/src/environments/environment.local.ts` file. You will need to configure this file to point to your running backend services (Training service, User and Group service).

4.  **Install Dependencies**:
    Install all project dependencies using npm:
    ```bash
    npm install
    ```

5.  **Run the Application**:
    Start the Angular development server:
    ```bash
    npm run start
    ```

6.  **Access the Application**:
    Once the server starts, navigate to `https://localhost:4200/` in your web browser.
    *Note: The application will be running with a self-signed certificate, so you will need to accept the security exception in your browser to proceed.*

## Development Information

This repository is an Angular workspace containing both a library and an example application.

*   **Library**: Located in `projects/walkthrough-visualization`
*   **Example Application**: Located in `projects/walkthrough-visualization-example-app`

### Available `npm` Scripts

Here are some useful scripts defined in `package.json`:

*   `npm run start`: Runs the example application in development mode with local environment configuration and SSL.
*   `npm run api`: Starts a `json-server` instance using local mock data (useful for isolated frontend development).
*   `npm run build`: Builds the entire Angular workspace (both library and example app) for production.
*   `npm run lint`: Runs linting checks on the codebase.
*   `npm run prettier-check`: Checks code formatting using Prettier.
*   `npm run prettier-fix`: Automatically fixes code formatting issues using Prettier.
*   `npm run build-library`: Builds only the `walkthrough-visualization` library for production.
*   `npm run build-example-app`: Builds only the `walkthrough-visualization-example-app` for production.

## Important Note

As mentioned, active development and ongoing maintenance for this project are now conducted within the `frontend-platform` monorepo. This repository serves primarily as the distribution source for the `@crczp/walkthrough-visualization` npm package and a standalone demonstration of its capabilities.
