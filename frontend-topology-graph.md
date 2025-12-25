# Technical Installation Guide: `frontend-topology-graph`

## Overview

The `frontend-topology-graph` repository provides an Angular library designed to visualize network graph topologies using D3.js. It allows for dynamic representation of network structures, often used in conjunction with backend services that provide topology data.

The code from this repository has been integrated into the [frontend-platform monorepo](https://github.com/cyberrangecz/frontend-platform), where its development and maintenance continue. This repository now primarily serves as the source for the `@crczp/topology-graph` npm package and includes a demo application to showcase its functionality.

## Usage in Projects (As a Library)

To incorporate the `topology-graph` library into your Angular project:

### 1. Installation

Install the `@crczp/topology-graph` npm package:
```bash
npm install @crczp/topology-graph
```

### 2. Configuration (`TopologyGraphConfig`)

The component requires a configuration object of type `TopologyGraphConfig` to function. This typically includes:
*   `topologyRestUrl`: The endpoint of the [Sandbox service](https://github.com/cyberrangecz/backend-sandbox-service) from which topology data is fetched.
*   `pollingPeriod`: How often (in milliseconds) the component should poll the `topologyRestUrl` for updates.
*   `retryAttempts`: The number of times to retry fetching data if an error occurs.
*   `guacamoleConfig`: Configuration details for integrating with a Guacamole service, including `url`, `username`, and `password`.

### 3. Asset Integration

To ensure icons and other assets used by the topology graph are available in your application, include them in your `angular.json` file under your project's `assets` array:

```json
"assets": [
    {
        "glob": "**/*",
        "input": "node_modules/@crczp/topology-graph/assets",
        "output": "assets/topology-graph"
    },
    // ... other assets
]
```
Alternatively, you can provide your own icons at the same path (`assets/topology-graph`) with matching names.

### 4. Module Import

Import `TopologyGraphModule` into your Angular module (e.g., `AppModule`) and configure it using `forRoot()` with your `TopologyGraphConfig`:

```typescript
import { TopologyGraphModule, TopologyGraphConfig } from '@crczp/topology-graph';

const myTopologyConfig: TopologyGraphConfig = {
    topologyRestUrl: 'YOUR_SANDBOX_SERVICE_URL',
    pollingPeriod: 5000, // e.g., 5 seconds
    retryAttempts: 3,
    guacamoleConfig: {
        url: 'YOUR_GUACAMOLE_SERVICE_URL',
        username: 'YOUR_GUACAMOLE_USERNAME',
        password: 'YOUR_GUACAMOLE_PASSWORD'
    }
};

@NgModule({
    imports: [
        // ... other modules
        TopologyGraphModule.forRoot(myTopologyConfig)
    ],
    // ...
})
export class YourAppModule { }
```

### 5. Component Usage

Integrate the `<crczp-topology-graph>` component into your templates. You can bind the `sandboxUuid` input property and subscribe to the `onTopologyLoaded` event:

```html
<crczp-topology-graph
    [sandboxUuid]="yourSandboxIdVariable"
    (onTopologyLoaded)="handleTopologyLoaded($event)">
</crczp-topology-graph>
```

### 6. Loading and Error Handling

The library provides `topologyLoadingService` and `topologyErrorService` observables to manage loading states and display error messages in a standardized way within your application. Subscribe to these services to react to changes:

```typescript
import { TopologyLoadingService, TopologyErrorService } from '@crczp/topology-graph';

constructor(
    private topologyLoadingService: TopologyLoadingService,
    private topologyErrorService: TopologyErrorService
) {
    this.topologyLoadingService.isLoading.subscribe(loading => {
        // Handle loading state (e.g., show/hide spinner)
    });
    this.topologyErrorService.errors.subscribe(error => {
        // Handle errors (e.g., display error message)
    });
}
```

## Running the Demo Application Locally

To set up and run the example application that demonstrates the `topology-graph` library:

### Prerequisites

*   **Node.js and npm**: Ensure you have Node.js (which includes npm) installed.
*   **Backend Services**: The demo application requires the following backend services to be running for full functionality.
    *   [User and group service](https://github.com/cyberrangecz/backend-user-and-group)
    *   Alternatively, use the entire [deployment](https://github.com/cyberrangecz/devops-helm) for a complete setup.

### Installation Steps

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/cyberrangecz/frontend-topology-graph.git
    cd frontend-topology-graph
    ```

2.  **Configure Environment**:
    Configure the `src/environments/environment.ts` file to point the `authorizationUrl` to your running User and Group service.

3.  **Install Dependencies**:
    Install the project's dependencies:
    ```bash
    npm install
    ```

4.  **Run the Application and Mock Backend**:
    The demo typically runs with a mock backend provided by `json-server`. Open two separate terminal windows:
    *   **Terminal 1 (Mock API)**:
        ```bash
        npm run api
        ```
    *   **Terminal 2 (Angular App)**:
        ```bash
        npm run start
        ```
    The `npm run start` command uses the `--ssl` flag, so the application will run with a self-signed certificate.

5.  **Access the Application**:
    Once both services are running, open your web browser and navigate to `http://localhost:4200/`. You will need to accept the self-signed certificate if prompted by your browser.

## Important Note

As mentioned, active development and ongoing maintenance for this project are now conducted within the `frontend-platform` monorepo. This repository serves primarily as the distribution source for the `@crczp/topology-graph` npm package and a standalone demonstration of the topology graph capabilities.
