# Technical Installation Guide: frontend-sandbox-api

This document provides a technical guide on how to build and use the `frontend-sandbox-api` Angular library.

## Overview

`frontend-sandbox-api` is an Angular library that provides a set of services for communicating with the `backend-sandbox-service` microservice within the CyberRangeCZ Platform. It acts as an abstraction layer over the REST API calls, simplifying interactions with sandbox-related resources such as definitions, pools, and instances.

**Note**: The `README.md` indicates that this repository's code has been integrated into the `frontend-platform` monorepo, where active development and maintenance continue. This documentation describes the usage of this standalone repository.

## Prerequisites

To build and use this library, you need the following:

*   **Node.js**: Version 18 or higher (as indicated by `package.json` dependencies compatible with Angular 18).
*   **npm** (Node Package Manager) or **Yarn**: For managing JavaScript dependencies.
*   **Angular CLI**: (Optional, but recommended for development and running the example app). Install globally via `npm install -g @angular/cli`.

## Installation

This library is meant to be consumed by other Angular applications.

### 1. Clone the Repository

First, clone the `frontend-sandbox-api` repository:

```bash
git clone https://github.com/cyberrangecz/frontend-sandbox-api.git
cd frontend-sandbox-api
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
# This typically runs: ng build sandbox-api --configuration production
```
The built artifacts will be located in the `dist/sandbox-api` directory.

### 4. Package the Library (Optional, for local npm package)

To create a `.tgz` package that can be installed locally or in other projects:

```bash
npm run create-package
# This typically runs: cd dist/sandbox-api && npm pack
```

### 5. Integrate into Another Angular Application

To use this library in another Angular application:

1.  **Install the package**:
    ```bash
    # If using a local .tgz file:
    npm install /path/to/dist/sandbox-api/sandbox-api-X.Y.Z.tgz
    # Or if published to a registry (e.g., npm, private registry):
    npm install @crczp/sandbox-api
    ```
2.  **Install Peer Dependencies**: Ensure all peer dependencies listed in `package.json` are also installed in your host application.
3.  **Import the module**: Import `SandboxApiModule` into your application's Angular modules and provide the configuration via `.forRoot()`.

    ```typescript
    import { SandboxApiModule, SandboxApiConfig } from '@crczp/sandbox-api';

    const mySandboxApiConfig: SandboxApiConfig = {
      restBaseUrl: 'http://localhost:8080/sandbox-service/api/v1', // Configure your backend sandbox service base URL
    };

    @NgModule({
      imports: [
        // ... other modules
        SandboxApiModule.forRoot(mySandboxApiConfig),
      ],
      // ...
    })
    export class AppModule { }
    ```
4.  **Use Services**: You can then inject and use the provided API services (e.g., `SandboxDefinitionApi`, `SandboxPoolApi`, `SandboxInstanceApi`) in your application's components and services.

## What the Library Provides:

The `frontend-sandbox-api` library offers:

*   **REST API Abstraction**: Provides a set of Angular services that encapsulate the logic for making HTTP requests to the `backend-sandbox-service`.
*   **Data Mapping**: Handles the mapping of Data Transfer Objects (DTOs) received from the backend to the frontend's internal data model, provided by the `@crczp/sandbox-model` library.
*   **Extensibility**: Allows consuming applications to override default API service implementations, providing flexibility for custom logic or mocking.
*   **Type Safety**: Ensures type safety for API communications through TypeScript classes and interfaces.
*   **Comprehensive API Coverage**: Includes services for managing sandbox definitions, pools, and instances, as well as features related to allocation and infrastructure.
