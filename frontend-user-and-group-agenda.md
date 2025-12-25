# Technical Installation Guide: `frontend-user-and-group-agenda`

## Overview

The `frontend-user-and-group-agenda` repository provides an Angular library with components and services for managing users, groups, microservices, and roles within the CyberRangeᶜᶻ Platform. It serves as the frontend counterpart to the [User and Group service](https://github.com/cyberrangecz/backend-user-and-group).

The code from this repository has been integrated into the [frontend-platform monorepo](https://github.com/cyberrangecz/frontend-platform), where its development and maintenance continue. This repository now primarily serves as the source for the `@crczp/user-and-group-agenda` npm package and includes an example application to demonstrate its features.

## Key Features

*   Overview, creation, and editing components and services for users and groups.
*   Components and services for managing microservices and roles.
*   Default routing (with override capabilities), error handling, notification, and navigation services.
*   Implementation of `CanDeactivate` interface on main components and resolvers for data fetching.

## Usage in Projects (As a Library)

To incorporate the `user-and-group-agenda` library into your Angular application:

### 1. Installation

Install the `@crczp/user-and-group-agenda` npm package:
```bash
npm install @crczp/user-and-group-agenda
```
Ensure all necessary peer dependencies are also installed.

### 2. Configuration

Create a configuration class that extends `UserAndGroupAgendaConfig` from the library. This configuration typically includes `defaultPaginationSize`.

```typescript
import { UserAndGroupAgendaConfig } from '@crczp/user-and-group-agenda';

export class MyUserAndGroupAgendaConfig extends UserAndGroupAgendaConfig {
    defaultPaginationSize: number = 10;
}
```

### 3. Module Import and Setup

Import specific modules containing the components you wish to use (e.g., `UserComponentsModule`) and provide your configuration using the `.forRoot()` method.

```typescript
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { UserAndGroupApiModule } from '@crczp/user-and-group-api'; // Assuming you have this
import { UserComponentsModule, UserAndGroupErrorHandler, UserAndGroupNotificationService } from '@crczp/user-and-group-agenda';
import { MyUserAndGroupAgendaConfig } from './my-user-and-group-agenda-config'; // Your custom config

// Implement your own error and notification services
class ClientErrorHandlerService extends UserAndGroupErrorHandler { handleError(error: any): void { console.error('Client Error:', error); } }
class ClientNotificationService extends UserAndGroupNotificationService { show(message: string): void { console.log('Client Notification:', message); } }

@NgModule({
  imports: [
    CommonModule,
    // ... other necessary modules
    UserComponentsModule.forRoot(new MyUserAndGroupAgendaConfig()),
    UserAndGroupApiModule.forRoot({ /* api config */ }), // Provide API service configuration
  ],
  providers: [
    { provide: UserAndGroupErrorHandler, useClass: ClientErrorHandlerService },
    { provide: UserAndGroupNotificationService, useClass: ClientNotificationService },
  ],
  // ...
})
export class MyFeatureModule {}
```

### 4. Service Provision

*   **API Service**: If you do not override the default API services, you will need to provide an API service. Refer to the [User and Group API library](https://github.com/cyberrangecz/frontend-user-and-group-api) for more details.
*   **Error and Notification Handling**: You must provide implementations for the abstract services `ClientErrorHandlerService` and `ClientNotificationService` for consistent error handling and notification display across your application.
*   **Custom Navigation**: Optionally, you can override the `UserAndGroupNavigator` service to implement custom navigation logic if the default routing is not suitable for your needs.

### 5. Asset and Style Integration

Assets from `@crczp/theme/assets` and styles from `@crczp/theme/theming/apply-all.scss` are typically integrated into the consuming application's `angular.json` as demonstrated in other `crczp` frontend projects.

## Running the Demo Application Locally

To set up and run the example application that demonstrates the `user-and-group-agenda` library's features:

### Prerequisites

*   **Node.js and npm**: Ensure you have Node.js (which includes npm) installed.
*   **Backend Services**: The demo application requires the following backend services to be running.
    *   [Training service](https://github.com/cyberrangecz/backend-training)
    *   [User and group service](https://github.com/cyberrangecz/backend-user-and-group)
    *   Alternatively, refer to the [devops-helm deployment](https://github.com/cyberrangecz/devops-helm) for a comprehensive setup.

### Installation Steps

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/cyberrangecz/frontend-user-and-group-agenda.git
    cd frontend-user-and-group-agenda
    ```

2.  **Configure Environment**:
    Edit the `src/environments/environment.ts` file (or `src/environments/environment.local.ts` if a specific local config is used) to point to your running backend services.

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

As mentioned, active development and ongoing maintenance for this project are now conducted within the `frontend-platform` monorepo. This repository serves primarily as the distribution source for the `@crczp/user-and-group-agenda` npm package and a standalone demonstration of its capabilities.
