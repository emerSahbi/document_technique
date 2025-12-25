# Technical Installation Guide: frontend-adaptive-instance-simulator

This document provides a technical guide on how to build and use the `frontend-adaptive-instance-simulator` Angular library.

## Overview

`frontend-adaptive-instance-simulator` is an Angular library that provides a simulator for adaptive training runs within the CyberRangeCZ Platform. Its core functionality involves predicting the behavior of adaptive training sessions based on relevant factors and offering interactive visualizations of training runs and task difficulties. This library is designed to be integrated into other Angular applications.

**Note**: The `README.md` indicates that this repository's code has been integrated into the `frontend-platform` monorepo, where active development and maintenance continue. This documentation describes the usage of this standalone repository.

## Prerequisites

To build and use this library, you need the following:

*   **Node.js**: Version 18 or higher (as indicated by `package.json` dependencies compatible with Angular 18).
*   **npm** (Node Package Manager) or **Yarn**: For managing JavaScript dependencies.
*   **Angular CLI**: (Optional, but recommended for development and running the example app). Install globally via `npm install -g @angular/cli`.

## Installation

This library is meant to be consumed by other Angular applications.

### 1. Clone the Repository

First, clone the `frontend-adaptive-instance-simulator` repository:

```bash
git clone https://github.com/cyberrangecz/frontend-adaptive-instance-simulator.git
cd frontend-adaptive-instance-simulator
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
# This typically runs: ng build adaptive-instance-simulator --configuration production
```
The built artifacts will be located in the `dist/adaptive-instance-simulator` directory.

### 4. Package the Library (Optional, for local npm package)

To create a `.tgz` package that can be installed locally or in other projects:

```bash
npm run create-package
# This typically runs: cd dist/adaptive-instance-simulator && npm pack
```

### 5. Integrate into Another Angular Application

To use this library in another Angular application:

1.  **Install the package**:
    ```bash
    # If using a local .tgz file:
    npm install /path/to/dist/adaptive-instance-simulator/adaptive-instance-simulator-X.Y.Z.tgz
    # Or if published to a registry (e.g., npm, private registry):
    npm install @crczp/adaptive-instance-simulator
    ```
2.  **Import the module**: Import `AdaptiveInstanceSimulatorModule` (or specific components/services) into your application's Angular modules.

    ```typescript
    import { AdaptiveInstanceSimulatorModule } from '@crczp/adaptive-instance-simulator';

    @NgModule({
      imports: [
        // ... other modules
        AdaptiveInstanceSimulatorModule,
      ],
      // ...
    })
    export class AppModule { }
    ```
3.  **Use Components/Services**: You can then use the provided components (e.g., `<crczp-adaptive-instance-simulator>`) and services in your application's templates and code.

## Running the Demo Application Locally

The repository includes an example application (`adaptive-instance-simulator-example-app`) that demonstrates how to use the library.

1.  **Ensure `backend-adaptive-training` is running**: This library consumes data from the `backend-adaptive-training` service.
2.  **Install dependencies**: `npm install`.
3.  **Configure environment**: Edit `projects/adaptive-instance-simulator-example-app/src/environments/environment.local.ts` to point to your `backend-adaptive-training` service.
4.  **Start the app**: `npm run start` (This will typically serve the example app on `https://localhost:4200`).

## What the Library Provides:

The `frontend-adaptive-instance-simulator` library offers:

*   **Adaptive Training Simulation**: Tools to simulate how adaptive training runs might progress.
*   **Visualizations**: Components for displaying graphical representations of training runs and the difficulty levels of tasks.
*   **Reusability**: Designed as a modular Angular library, making its features easily integratable into the main CyberRangeCZ frontend or other applications.
*   **Dependencies**: Leverages `d3-service` for data visualization, `training-api` for backend communication, and `training-model` for data structures.
