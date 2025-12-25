# Technical Installation Guide: `frontend-training-agenda`

## Overview

The `frontend-training-agenda` repository provides a comprehensive Angular library offering components and services to design, organize, and manage training programs. It acts as the frontend counterpart to the `backend-training` service. This library supports a wide range of functionalities, including training definitions, levels, instances, running and previewing training sessions, and various visualizations.

The code from this repository has been integrated into the [frontend-platform monorepo](https://github.com/cyberrangecz/frontend-platform), where its development and maintenance continue. This repository now primarily serves as the source for the `@crczp/training-agenda` npm package and includes an example application to demonstrate its features and setup.

## Key Features

*   Components and services for designing training definitions and levels.
*   Tools for organizing training instances and managing training runs.
*   Visualizations of training runs.
*   Configurable default routing, error handling, notifications, and navigation services.
*   Implementation of `CanDeactivate` interface on main components and resolvers for data fetching.

## Usage in Projects (As a Library)

To incorporate the `training-agenda` library into your Angular application:

### 1. Installation

Install the `@crczp/training-agenda` npm package:
```bash
npm install @crczp/training-agenda
```
Ensure all necessary peer dependencies are also installed.

### 2. Configuration

Create a configuration class that extends `TrainingAgendaConfig` from the library. This configuration will define various operational parameters:

```typescript
import { TrainingAgendaConfig } from '@crczp/training-agenda';

export class MyTrainingAgendaConfig extends TrainingAgendaConfig {
    pollingPeriod: number = 5000; // e.g., 5 seconds for data updates
    defaultPaginationSize: number = 10;
    visualizationConfig: any = { /* ... */ }; // Configuration for various visualizations
    topologyConfig: any = { /* ... */ };      // Configuration specific to topology graphs
}
```

### 3. Module Import and Setup

Import specific modules containing the components you wish to use (e.g., `TrainingDefinitionOverviewComponentsModule`) and provide your configuration using the `.forRoot()` method.

```typescript
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { TrainingApiModule } from '@crczp/training-api'; // Assuming you have this
import { TrainingDefinitionOverviewComponentsModule, TrainingErrorHandler, TrainingNotificationService } from '@crczp/training-agenda';
import { MyTrainingAgendaConfig } from './my-training-agenda-config'; // Your custom config

// Implement your own error and notification services
class ClientErrorHandlerService extends TrainingErrorHandler { handleError(error: any): void { console.error('Client Error:', error); } }
class ClientNotificationService extends TrainingNotificationService { show(message: string): void { console.log('Client Notification:', message); } }

@NgModule({
  imports: [
    CommonModule,
    // ... other necessary modules
    TrainingDefinitionOverviewComponentsModule.forRoot(new MyTrainingAgendaConfig()),
    TrainingApiModule.forRoot({ /* api config */ }), // Provide API service configuration
  ],
  providers: [
    { provide: TrainingErrorHandler, useClass: ClientErrorHandlerService },
    { provide: TrainingNotificationService, useClass: ClientNotificationService },
  ],
  // ...
})
export class MyFeatureModule {}
```

### 4. Service Provision

*   **API Service**: If you do not override the default API services, you will need to provide an API service. Refer to the [Training API library](https://github.com/cyberrangecz/frontend-training-api) for more details.
*   **Error and Notification Handling**: You must provide implementations for the abstract services `ClientErrorHandlerService` and `ClientNotificationService` for consistent error handling and notification display across your application.
*   **Custom Navigation**: Optionally, you can override the `TrainingNavigator` service to implement custom navigation logic if the default routing is not suitable for your needs.

### 5. Asset and Style Integration

Assets from `@crczp/theme/assets` and styles from `@crczp/theme/theming/apply-all.scss` are typically integrated into the consuming application's `angular.json` as demonstrated in other `crczp` frontend projects.

## Running the Demo Application Locally

To set up and run the example application that demonstrates the `training-agenda` library's features:

### Prerequisites

*   **Node.js and npm**: Ensure you have Node.js (which includes npm) installed.
*   **Backend Services**: The demo application requires multiple backend services to be running. You can set them up individually or use a full deployment:
    *   [Training service](https://github.com/cyberrangecz/backend-training)
    *   [Adaptive training service](https://github.com/cyberrangecz/backend-adaptive-training)
    *   [Sandbox service](https://github.com/cyberrangecz/backend-sandbox-service)
    *   [Training feedback service](https://github.com/cyberrangecz/backend-training-feedback)
    *   [Mitre techniques service](https://github.com/cyberrangecz/backend-mitre-technique-service)
    *   [User and group service](https://github.com/cyberrangecz/backend-user-and-group)
    *   Alternatively, refer to the comprehensive [devops-helm deployment](https://github.com/cyberrangecz/devops-helm) for a complete setup.

### Installation Steps

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/cyberrangecz/frontend-training-agenda.git
    cd frontend-training-agenda
    ```

2.  **Configure Environment**:
    Edit the `projects/training-agenda-example-app/src/environments/environment.ts` file to point to your running backend services.

3.  **Install Dependencies**:
    Install the project's dependencies:
    ```bash
    npm install
    ```

4.  **Run the Application**:
    Start the Angular development server:
    ```bash
    npm run start
    ```
    The application will typically run with a self-signed certificate.

5.  **Access the Application**:
    Once the server starts, navigate to `https://localhost:4200/` in your web browser. You will need to accept any security exceptions in your browser to proceed.

## Important Note

As mentioned, active development and ongoing maintenance for this project are now conducted within the `frontend-platform` monorepo. This repository serves primarily as the distribution source for the `@crczp/training-agenda` npm package and a standalone demonstration of the training agenda capabilities.
