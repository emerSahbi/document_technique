# Technical Installation Guide: frontend-sandbox-agenda

This document provides a technical guide on how to build and use the `frontend-sandbox-agenda` Angular library.

## Overview

`frontend-sandbox-agenda` is an Angular library that provides components and services for managing sandbox definitions, pools, and sandbox instances within the CyberRangeCZ Platform. It acts as the frontend interface for the `backend-sandbox-service`, enabling users to define, organize, and allocate sandbox environments.

**Note**: The `README.md` indicates that this repository's code has been integrated into the `frontend-platform` monorepo, where active development and maintenance continue. This documentation describes the usage of this standalone repository.

## Prerequisites

To build and use this library, you need the following:

*   **Node.js**: Version 18 or higher (as indicated by `package.json` dependencies compatible with Angular 18).
*   **npm** (Node Package Manager) or **Yarn**: For managing JavaScript dependencies.
*   **Angular CLI**: (Optional, but recommended for development and running the example app). Install globally via `npm install -g @angular/cli`.
*   **Backend Services**: The demo application relies on `backend-sandbox-service`, `backend-training`, `backend-adaptive-training`, `backend-user-and-group`, and `backend-mitre-technique-service` for data.

## Installation

This library is meant to be consumed by other Angular applications.

### 1. Clone the Repository

First, clone the `frontend-sandbox-agenda` repository:

```bash
git clone https://github.com/cyberrangecz/frontend-sandbox-agenda.git
cd frontend-sandbox-agenda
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
# This typically runs: ng build sandbox-agenda --configuration production
```
The built artifacts will be located in the `dist/sandbox-agenda` directory.

### 4. Package the Library (Optional, for local npm package)

To create a `.tgz` package that can be installed locally or in other projects:

```bash
npm run create-package
# This typically runs: cd dist/sandbox-agenda && npm pack
```

### 5. Integrate into Another Angular Application

To use this library in another Angular application:

1.  **Install the package**:
    ```bash
    # If using a local .tgz file:
    npm install /path/to/dist/sandbox-agenda/sandbox-agenda-X.Y.Z.tgz
    # Or if published to a registry (e.g., npm, private registry):
    npm install @crczp/sandbox-agenda
    ```
2.  **Install Peer Dependencies**: Ensure all peer dependencies listed in `package.json` are also installed in your host application.
3.  **Import the module**: Import `SandboxAgendaModule` (and potentially its constituent modules like `SandboxDefinitionOverviewComponentsModule`) into your application's Angular modules. Provide the configuration via `.forRoot()`.

    ```typescript
    import { SandboxAgendaModule, SandboxAgendaConfig, SANDBOX_AGENDA_REST_BASE_URL } from '@crczp/sandbox-agenda';
    import { SandboxApiModule } from '@crczp/sandbox-api'; // Assumed dependency

    const mySandboxAgendaConfig: SandboxAgendaConfig = {
      pollingPeriod: 5000,
      defaultPaginationSize: 10,
      topologyConfig: { /* ... your topology config ... */ }
    };

    @NgModule({
      imports: [
        // ... other modules
        SandboxAgendaModule.forRoot(mySandboxAgendaConfig),
        SandboxApiModule.forRoot({ restBaseUrl: 'http://localhost:8080/sandbox-service/api/v1' }), // Example API config
      ],
      providers: [
        // Provide custom error, notification, and navigator services if needed
      ],
    })
    export class AppModule { }
    ```
4.  **Use Components**: You can then use the provided components (e.g., `<crczp-sandbox-definition-overview>`) in your application's templates.

## Running the Demo Application Locally

The repository includes an example application (`sandbox-agenda-example-app`) that demonstrates how to use the library.

1.  **Ensure Backend Services are Running**: All necessary `backend-sandbox-service`, `backend-training`, `backend-adaptive-training`, `backend-user-and-group`, and `backend-mitre-technique-service` instances should be up.
2.  **Install dependencies**: `npm install`.
3.  **Configure environment**: Edit `projects/sandbox-agenda-example-app/src/environments/environment.local.ts` to point to your running services.
4.  **Start the app**: `npm run start` (This will typically serve the example app on `https://localhost:4200`).

## What the Library Provides:

The `frontend-sandbox-agenda` library offers:

*   **Comprehensive Sandbox Management UI**: Components for defining, listing, and managing sandbox definitions, pools, and individual sandbox instances.
*   **Allocation Lifecycle Management**: Tools to manage the allocation and various stages of sandbox instances.
*   **Modular and Extensible Architecture**: Adheres to a smart-dumb component pattern, allowing for flexible integration and customization of navigation, error handling, and notifications.
*   **Dependencies**: Relies on `@crczp/sandbox-api` for backend communication, `@crczp/sandbox-model` for data structures, and `@crczp/topology-graph` for visualizing sandbox topologies.
