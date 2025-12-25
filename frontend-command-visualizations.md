# Technical Installation Guide: frontend-command-visualizations

This document provides a technical guide on how to build and use the `frontend-command-visualizations` Angular library.

## Overview

`frontend-command-visualizations` is an Angular library designed to visualize command data from training sessions within the CyberRangeCZ Platform. It offers various graphical representations, including different graph types, a timeline, and mistake analysis, to help understand trainee actions and command usage patterns.

**Note**: The `README.md` indicates that this repository's code has been integrated into the `frontend-platform` monorepo, where active development and maintenance continue. This documentation describes the usage of this standalone repository.

## Prerequisites

To build and use this library, you need the following:

*   **Node.js**: Version 18 or higher (as indicated by `package.json` dependencies compatible with Angular 18).
*   **npm** (Node Package Manager) or **Yarn**: For managing JavaScript dependencies.
*   **Angular CLI**: (Optional, but recommended for development and running the example app). Install globally via `npm install -g @angular/cli`.
*   **Backend Services**: The demo application relies on `backend-training`, `backend-adaptive-training`, and `backend-user-and-group` services for data.

## Installation

This library is meant to be consumed by other Angular applications.

### 1. Clone the Repository

First, clone the `frontend-command-visualizations` repository:

```bash
git clone https://github.com/cyberrangecz/frontend-command-visualizations.git
cd frontend-command-visualizations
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
# This typically runs: ng build command-visualizations --configuration production
```
The built artifacts will be located in the `dist/command-visualizations` directory.

### 4. Package the Library (Optional, for local npm package)

To create a `.tgz` package that can be installed locally or in other projects:

```bash
npm run create-package
# This typically runs: cd dist/command-visualizations && npm pack
```

### 5. Integrate into Another Angular Application

To use this library in another Angular application:

1.  **Install the package**:
    ```bash
    # If using a local .tgz file:
    npm install /path/to/dist/command-visualizations/command-visualizations-X.Y.Z.tgz
    # Or if published to a registry (e.g., npm, private registry):
    npm install @crczp/command-visualizations
    ```
2.  **Import the module**: Import `CommandVisualizationsModule` (and potentially its constituent modules like `ReferenceGraphModule`, `SummaryGraphModule`, etc.) into your application's Angular modules. The exact import paths will depend on how the library bundles its components.

    ```typescript
    import { CommandVisualizationsModule } from '@crczp/command-visualizations';

    @NgModule({
      imports: [
        // ... other modules
        CommandVisualizationsModule,
      ],
      // ...
    })
    export class AppModule { }
    ```
3.  **Use Components/Services**: You can then use the provided components (e.g., `<crczp-reference-graph>`) in your application's templates and code.

## Running the Demo Application Locally

The repository includes an example application (`command-visualizations-example-app`) that demonstrates how to use the library.

1.  **Ensure `backend-training`, `backend-adaptive-training`, and `backend-user-and-group` are running**: These services provide the necessary data.
2.  **Configure environment**: Edit `projects/command-visualizations-example-app/src/environments/environment.local.ts` to point to your running services.
3.  **Install dependencies**: `npm install`.
4.  **Start the app**: `npm run start` (This will typically serve the example app on `https://localhost:4200`).

## What the Library Provides:

The `frontend-command-visualizations` library offers various tools for analyzing command usage in training, including:

*   **Reference Graph Visualization**: Likely a graphical representation of ideal or expected command sequences.
*   **Summary Graph Visualization**: A high-level overview of command usage.
*   **Trainee Graph Visualization**: Detailed visualization of commands executed by individual trainees.
*   **Timeline Visualization**: A chronological view of command execution.
*   **Mistake Analysis**: Components to highlight and analyze incorrect or anomalous command usage, including detailed views of specific command mistakes.
*   **Reusability**: Designed as a modular Angular library, making its features easily integratable into the main CyberRangeCZ frontend or other applications.
