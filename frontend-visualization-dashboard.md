# Technical Installation Guide: `frontend-visualization-dashboard`

## Overview

The `frontend-visualization-dashboard` repository provides an Angular library that implements a visualization dashboard. This dashboard integrates various visualizations and facilitates interactions between them, allowing instructors to filter training events and their formats.

The code from this repository has been integrated into the [frontend-platform monorepo](https://github.com/cyberrangecz/frontend-platform), where its development and maintenance continue. This repository now primarily serves as the source for the `@crczp/visualization-dashboard` npm package and includes a demo application to showcase its features.

## Usage in Projects (As a Library)

To incorporate the `visualization-dashboard` library into your Angular project:

### 1. Installation

Install the `@crczp/visualization-dashboard` npm package:
```bash
npm install @crczp/visualization-dashboard
```

### 2. Component Usage

The primary way to use this library is by integrating the `<crczp-dashboard>` component into your application's HTML templates. It accepts several input parameters:

```html
<crczp-dashboard
    [trainingInstanceId]="yourTrainingInstanceIdVariable"
    [trainingDefinitionId]="yourTrainingDefinitionIdVariable"
    [hasReferenceSolution]="yourHasReferenceSolutionBoolean">
</crczp-dashboard>
```

**Input Parameters:**

*   `trainingInstanceId: number`: The ID of the specific training instance to display data for.
*   `trainingDefinitionId: number`: The ID of the training definition associated with the instance.
*   `hasReferenceSolution: boolean`: A flag to determine if a reference graph (solution) is available for display within the dashboard.

## Running the Demo Application Locally

To set up and run the example application that demonstrates the `visualization-dashboard` library's features:

### Prerequisites

*   **Node.js and npm**: Ensure you have Node.js (which includes npm) installed.
*   **Backend Services**: The demo application requires the following backend services to be running for full functionality.
    *   [Training service](https://github.com/cyberrangecz/backend-training)
    *   [User and group service](https://github.com/cyberrangecz/backend-user-and-group)
    *   Alternatively, refer to the [devops-helm deployment](https://github.com/cyberrangecz/devops-helm) for a comprehensive setup.

### Installation Steps

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/cyberrangecz/frontend-visualization-dashboard.git
    cd frontend-visualization-dashboard
    ```

2.  **Configure Environment**:
    Edit the `projects/visualization-dashboard-example-app/src/environments/environment.local.ts` file. You will need to configure this file to point to your running backend services (Training service, User and Group service).

3.  **Install Dependencies**:
    Install the project's dependencies:
    ```bash
    npm install
    ```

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

*   **Library**: Located in `projects/visualization-dashboard`
*   **Example Application**: Located in `projects/visualization-dashboard-example-app`

### Available `npm` Scripts

Here are some useful scripts defined in `package.json`:

*   `npm run start`: Runs the example application in development mode with local environment configuration and SSL.
*   `npm run api`: Starts a `json-server` instance using local mock data (useful for isolated frontend development).
*   `npm run build`: Builds the entire Angular workspace (both library and example app) for production.
*   `npm run lint`: Runs linting checks on the codebase.
*   `npm run build-library`: Builds only the `visualization-dashboard` library for production.
*   `npm run build-example-app`: Builds only the `visualization-dashboard-example-app` for production.
*   `npm run prettier-check`: Checks code formatting using Prettier.
*   `npm run prettier-fix`: Automatically fixes code formatting issues using Prettier.

## Important Note

As mentioned, active development and ongoing maintenance for this project are now conducted within the `frontend-platform` monorepo. This repository serves primarily as the distribution source for the `@crczp/visualization-dashboard` npm package and a standalone demonstration of its capabilities.
