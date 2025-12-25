# Technical Installation Guide: `frontend-sandbox-model`

## Overview

The `frontend-sandbox-model` repository contains the frontend model library for the [Sandbox service](https://github.com/cyberrangecz/backend-sandbox-service). This library provides the data structures and interfaces for interacting with the backend sandbox functionalities within frontend applications.

The code from this repository has been integrated into the [frontend-platform monorepo](https://github.com/cyberrangecz/frontend-platform), where its development and maintenance continue. This repository now primarily serves as the source for the `@crczp/sandbox-model` npm package.

## Usage

To incorporate the `sandbox-model` library into your Angular project:

1.  **Install the package**:
    ```bash
    npm install @crczp/sandbox-model
    ```

2.  **Import and use classes**:
    You can then import and use the provided classes and interfaces in your TypeScript files as needed. For example:
    ```typescript
    import { SandboxDefinition } from '@crczp/sandbox-model';
    // ... use SandboxDefinition in your code
    ```

## Development Information

This repository is structured as an Angular library. If you are developing within this library (e.g., as part of the `frontend-platform` monorepo), here are some relevant commands:

### Prerequisites

*   **Node.js and npm**: Ensure you have Node.js (which includes npm) installed.
*   **Angular CLI**: The project uses the Angular CLI for development tasks.

### Available `npm` Scripts

*   `npm run build-library`: Builds the `sandbox-model` library for production, outputting to the `dist/sandbox-model` directory. This is the primary command for compiling the library.
*   `npm run lint`: Runs linting checks (ESLint) on the codebase to ensure code quality and style.
*   `npm run prettier-check`: Checks code formatting using Prettier.
*   `npm run prettier-fix`: Automatically fixes code formatting issues using Prettier.
*   `npm run build-and-pack`: Installs dependencies, builds the library, copies static files (README, LICENSE), and creates a tarball package (`.tgz`). This is typically used in CI/CD pipelines.

## Important Note

Active development and ongoing maintenance for this project are now conducted within the `frontend-platform` monorepo. This repository serves primarily as the distribution source for the `@crczp/sandbox-model` npm package and a historical reference.
