# Technical Installation Guide: frontend-overview-visualization

This document provides a technical guide on how to build and use the `frontend-overview-visualization` Angular library.

## Overview

`frontend-overview-visualization` is an Angular library that provides a set of visualization components for a high-level overview of training runs within the CyberRangeCZ Platform. It offers insights into trainee progress, performance, and behavior through interactive elements like overview tables, clustering visualizations, and timelines.

**Note**: The `README.md` indicates that this repository's code has been integrated into the `frontend-platform` monorepo, where active development and maintenance continue. This documentation describes the usage of this standalone repository.

## Prerequisites

To build and use this library, you need the following:

*   **Node.js**: Version 18 or higher (as indicated by `package.json` dependencies compatible with Angular 18).
*   **npm** (Node Package Manager) or **Yarn**: For managing JavaScript dependencies.
*   **Angular CLI**: (Optional, but recommended for development and running the example app). Install globally via `npm install -g @angular/cli`.
*   **Backend Services**: The demo application relies on `backend-training` and `backend-user-and-group` services for data.

## Installation

This library is meant to be consumed by other Angular applications.

### 1. Clone the Repository

First, clone the `frontend-overview-visualization` repository:

```bash
git clone https://github.com/cyberrangecz/frontend-overview-visualization.git
cd frontend-overview-visualization
```

### 2. Install Dependencies

Install the Node.js dependencies for the project:

```bash
npm install
# or
yarn install
```

### 3. Build the Library

Build the Angular library for production:

```bash
npm run build-library
# This typically runs: ng build trainings-visualization-overview --configuration production
```
The built artifacts will be located in the `dist/overview-visualization` directory.

### 4. Package the Library (Optional, for local npm package)

To create a `.tgz` package that can be installed locally or in other projects:

```bash
npm run create-package
# This typically runs: cd dist/overview-visualization && npm pack
```

### 5. Integrate into Another Angular Application

To use this library in another Angular application:

1.  **Install the package**:
    ```bash
    # If using a local .tgz file:
    npm install /path/to/dist/overview-visualization/overview-visualization-X.Y.Z.tgz
    # Or if published to a registry (e.g., npm, private registry):
    npm install @crczp/overview-visualization
    ```
2.  **Import the module**: Import `OverviewVisualizationModule` (or specific components/services) into your application's Angular modules.

    ```typescript
    import { OverviewVisualizationModule } from '@crczp/overview-visualization';

    @NgModule({
      imports: [
        // ... other modules
        OverviewVisualizationModule,
      ],
      // ...
    })
    export class AppModule { }
    ```
3.  **Use Components**: You can then use the provided components (e.g., `<crczp-visualization-overview-table>`, `<crczp-visualization-overview-clustering>`, `<crczp-visualization-overview-timeline>`) in your application's templates, providing the required inputs.

## Running the Demo Application Locally

The repository includes an example application that demonstrates how to use the library.

1.  **Ensure `backend-training` and `backend-user-and-group` are running**: These services provide the necessary data.
2.  **Install dependencies**: `npm install`.
3.  **Configure environment**: Edit `src/environments/environment.local.ts` to point to your running services.
4.  **Start the app**: `npm run start` (This will typically serve the example app on `https://localhost:4200`).

## What the Library Provides:

The `frontend-overview-visualization` library offers:

*   **Training Run Overview**: Components to display a high-level summary of training run data, including trainee performance and progress.
*   **Interactive Visualizations**: Includes components like `Overview Table`, `Clustering` visualization, and `Timeline` visualization, all designed to offer insights into trainee behavior.
*   **Configurable Inputs**: Allows extensive customization through input parameters such as `trainingDefinitionId`, `trainingInstanceId`, `feedbackLearnerId` (for highlighting specific trainees), `colorScheme`, and `size`.
*   **Development Utilities**: Supports `useLocalMock` for using local JSON data during development, enabling independent testing without a live backend.
*   **Reusability**: Designed as a modular Angular library, making its features easily integratable into the main CyberRangeCZ frontend or other applications.
