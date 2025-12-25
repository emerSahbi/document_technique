# Technical Installation Guide: frontend-clustering-visualization

This document provides a technical guide on how to build and use the `frontend-clustering-visualization` Angular library.

## Overview

`frontend-clustering-visualization` is an Angular library that provides a specialized visualization component for displaying clustering results derived from training data within the CyberRangeCZ Platform. It offers multiple perspectives to analyze trainee behavior, helping to identify outliers and understand different strategies employed during gameplay.

**Note**: The `README.md` indicates that this repository's code has been integrated into the `frontend-platform` monorepo, where active development and maintenance continue. This documentation describes the usage of this standalone repository.

## Prerequisites

To build and use this library, you need the following:

*   **Node.js**: Version 18 or higher (as indicated by `package.json` dependencies compatible with Angular 18).
*   **npm** (Node Package Manager) or **Yarn**: For managing JavaScript dependencies.
*   **Angular CLI**: (Optional, but recommended for development and running the example app). Install globally via `npm install -g @angular/cli`.

## Installation

This library is meant to be consumed by other Angular applications.

### 1. Clone the Repository

First, clone the `frontend-clustering-visualization` repository:

```bash
git clone https://github.com/cyberrangecz/frontend-clustering-visualization.git
cd frontend-clustering-visualization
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
# This typically runs: ng build clustering-visualization --configuration production
```
The built artifacts will be located in the `dist/clustering-visualization` directory.

### 4. Package the Library (Optional, for local npm package)

To create a `.tgz` package that can be installed locally or in other projects:

```bash
npm run create-package
# This typically runs: cd dist/clustering-visualization && npm pack
```

### 5. Integrate into Another Angular Application

To use this library in another Angular application:

1.  **Install the package**:
    ```bash
    # If using a local .tgz file:
    npm install /path/to/dist/clustering-visualization/clustering-visualization-X.Y.Z.tgz
    # Or if published to a registry (e.g., npm, private registry):
    npm install @crczp/clustering-visualization
    ```
2.  **Import the module**: Import `ClusteringVisualizationModule` into your application's Angular modules.

    ```typescript
    import { ClusteringVisualizationModule } from '@crczp/clustering-visualization';

    @NgModule({
      imports: [
        // ... other modules
        ClusteringVisualizationModule,
      ],
      // ...
    })
    export class AppModule { }
    ```
3.  **Use Components/Services**: You can then use the provided components (e.g., `<crczp-clustering-visualization>`) and services in your application's templates and code.

## Running the Demo Application Locally

The repository includes an example application that demonstrates how to use the library.

1.  **Ensure `backend-training` and `backend-user-and-group` are running**: These services provide the necessary data.
2.  **Install dependencies**: `npm install`.
3.  **Configure environment**: Edit `src/environments/environment.local.ts` to point to your running services.
4.  **Start the app**: `npm run start` (This will typically serve the example app on `https://localhost:4200`).

## What the Library Provides:

The `frontend-clustering-visualization` library offers:

*   **Trainee Behavior Analysis**: Provides multiple views of processed data to understand trainee actions and strategies during training exercises.
*   **Outlier Detection**: Helps in identifying unusual trainee behaviors or outliers within the dataset.
*   **Interactive Visualizations**: Leverages D3 for rich and interactive graphical representations of clustering results.
*   **Reusability**: Designed as a modular Angular library, making its features easily integratable into the main CyberRangeCZ frontend or other applications.
