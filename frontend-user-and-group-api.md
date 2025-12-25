# Technical Installation Guide: `frontend-user-and-group-api`

## Overview

The `frontend-user-and-group-api` repository provides an Angular library that encapsulates the API services for the backend [User and Group service](https://github.com/cyberrangecz/backend-user-and-group). It includes default implementations for API calls and handles the mapping from Data Transfer Objects (DTOs) to the internal frontend model, which is imported from the [User and Group model library](https://github.com/cyberrangecz/frontend-user-and-group-model).

The code from this repository has been integrated into the [frontend-platform monorepo](https://github.com/cyberrangecz/frontend-platform), where its development and maintenance continue. This repository primarily serves as the source for the `@crczp/user-and-group-api` npm package.

## Usage

To incorporate the `user-and-group-api` library into your Angular application:

### 1. Installation

Install the `@crczp/user-and-group-api` npm package:
```bash
npm install @crczp/user-and-group-api
```
Ensure all necessary peer dependencies are also installed.

### 2. Configuration

Create an instance of `UserAndGroupApiConfig` to configure the API service. This typically includes specifying the base URL for the backend User and Group service and any other necessary API settings.

```typescript
import { UserAndGroupApiConfig } from '@crczp/user-and-group-api';

const myUserAndGroupApiConfig: UserAndGroupApiConfig = {
    // Example: configure the base URL for the backend User and Group service
    baseUrl: 'https://your-backend-user-and-group-service.com/api',
    // ... other configuration properties
};
```

### 3. Module Import

Import `UserAndGroupApiModule` into your Angular module (e.g., `AppModule` or a feature module) and pass your `UserAndGroupApiConfig` instance to its `forRoot()` method. This will provide all API services with their default implementations.

```typescript
import { NgModule } from '@angular/core';
import { UserAndGroupApiModule } from '@crczp/user-and-group-api';
import { myUserAndGroupApiConfig } from './path/to/your/user-and-group-api-config'; // Your custom config

@NgModule({
    imports: [
        // ... other modules
        UserAndGroupApiModule.forRoot(myUserAndGroupApiConfig)
    ],
    // ...
})
export class YourAppModule { }
```

### 4. Overriding Default Implementations

If you need to customize the behavior of specific API services, you can extend the relevant abstract API service class and provide your own implementation.

**Example: Overriding `UserApi`**

1.  **Create your custom API service**:
    ```typescript
    import { Injectable } from '@angular/core';
    import { UserApi } from '@crczp/user-and-group-api';
    import { Observable, of } from 'rxjs';

    @Injectable()
    export class MyUserApi extends UserApi {
        // Implement or override methods here
        getUsers(): Observable<any[]> {
            console.log('Using custom UserApi!');
            return of([]); // Return mock data or call a different endpoint
        }
        // ... other methods
    }
    ```

2.  **Provide your custom implementation in your module**:
    ```typescript
    import { NgModule } from '@angular/core';
    import { UserAndGroupApiModule, UserApi } from '@crczp/user-and-group-api';
    import { MyUserApi } from './path/to/my-user-api'; // Your custom API service
    import { myUserAndGroupApiConfig } from './path/to/your/user-and-group-api-config';

    @NgModule({
        imports: [
            // ... other modules
            UserAndGroupApiModule.forRoot(myUserAndGroupApiConfig)
        ],
        providers: [
            // Provide your custom implementation to override the default
            { provide: UserApi, useClass: MyUserApi }
        ],
        // ...
    })
    export class YourFeatureModule { }
    ```

## Development Information

This repository is structured as an Angular library. If you are developing within this library (e.g., as part of the `frontend-platform` monorepo), here are some relevant commands:

### Prerequisites

*   **Node.js and npm**: Ensure you have Node.js (which includes npm) installed.
*   **Angular CLI**: The project uses the Angular CLI for development tasks.

### Available `npm` Scripts

*   `npm run build-library`: Builds the `user-and-group-api` library for production, outputting to the `dist/user-and-group-api` directory. This is the primary command for compiling the library.
*   `npm run lint`: Runs linting checks (ESLint) on the codebase to ensure code quality and style.
*   `npm run prettier-check`: Checks code formatting using Prettier.
*   `npm run prettier-fix`: Automatically fixes code formatting issues using Prettier.
*   `npm run test`: Runs unit tests for the library.
*   `npm run ci-test`: Runs unit tests in a headless Chrome environment.
*   `npm run build-and-pack`: Installs dependencies, builds the library, copies static files (README, LICENSE), and creates a tarball package (`.tgz`). This is typically used in CI/CD pipelines.

## Important Note

As mentioned, active development and ongoing maintenance for this project are now conducted within the `frontend-platform` monorepo. This repository serves primarily as the distribution source for the `@crczp/user-and-group-api` npm package and a historical reference.
