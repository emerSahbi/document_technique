# Technical Installation Guide: frontend-d3-service

This document provides a technical guide on how to build and use the `frontend-d3-service` Angular library.

## Overview

`frontend-d3-service` is an Angular library designed to provide a convenient wrapper for the D3.js data visualization library and its associated TypeScript types. Its primary purpose is to enhance the developer experience for integrating D3.js visualizations into Angular applications by simplifying D3 imports and enabling better type safety within the Angular ecosystem.

**Note**: The `README.md` indicates that this repository's code has been integrated into the `frontend-platform` monorepo, where active development and maintenance continue. This documentation describes the usage of this standalone repository.

## Prerequisites

To build and use this library, you need the following:

*   **Node.js**: Version 18 or higher (as indicated by `package.json` dependencies compatible with Angular 18).
*   **npm** (Node Package Manager) or **Yarn**: For managing JavaScript dependencies.

## Installation

This library is meant to be consumed by other Angular applications that utilize D3.js for data visualization.

### 1. Clone the Repository

First, clone the `frontend-d3-service` repository:

```bash
git clone https://github.com/cyberrangecz/frontend-d3-service.git
cd frontend-d3-service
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
# This typically runs: ng build d3-service --configuration production
```
The built artifacts will be located in the `dist/d3-service` directory.

### 4. Package the Library (Optional, for local npm package)

To create a `.tgz` package that can be installed locally or in other projects:

```bash
npm run create-package
# This typically runs: cd dist/d3-service && npm pack
```

### 5. Integrate into Another Angular Application

To use this library in another Angular application:

1.  **Install the package**:
    ```bash
    # If using a local .tgz file:
    npm install /path/to/dist/d3-service/d3-service-X.Y.Z.tgz
    # Or if published to a registry (e.g., npm, private registry):
    npm install @crczp/d3-service
    ```
2.  **Import the service and D3 types**:

    ```typescript
    // In your Angular component or service
    import { D3, D3Service, ScaleBand, ScaleLinear } from '@crczp/d3-service';

    // ...

    export class MyVisualizationComponent {
      private readonly d3: D3;

      constructor(d3Service: D3Service) {
        this.d3 = d3Service.getD3();
      }

      // Now you can use this.d3 for D3.js operations
      // For example: this.d3.select("body").append("svg")...
    }
    ```

## What the Library Provides:

The `frontend-d3-service` library offers:

*   **D3.js Encapsulation**: Provides a `D3Service` that encapsulates the D3.js library, making it easily available via Angular's dependency injection system.
*   **Type Definitions**: Exports necessary D3.js TypeScript type definitions, improving code quality and developer productivity by enabling type checking and autocompletion for D3 constructs.
*   **Simplified Integration**: Streamlines the process of integrating complex D3.js visualizations into modular Angular applications.
*   **Consistency**: Ensures a consistent approach to D3.js usage across different visualization components within the CyberRangeCZ Platform.
