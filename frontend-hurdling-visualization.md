# Technical Installation Guide: frontend-hurdling-visualization

This document provides a technical guide on how to build and use the `frontend-hurdling-visualization` Angular library.

## Overview

`frontend-hurdling-visualization` is an Angular library that offers a specialized visualization component to display the progress and performance of trainees during CyberRangeCZ training runs. It provides instructors with a detailed overview of a trainee's walkthrough, including their advancement through training levels and adherence to scheduled timeframes.

**Note**: The `README.md` indicates that this repository's code has been integrated into the `frontend-platform` monorepo, where active development and maintenance continue. This documentation describes the usage of this standalone repository.

## Prerequisites

To build and use this library, you need the following:

*   **Node.js**: Version 18 or higher (as indicated by `package.json` dependencies compatible with Angular 18).
*   **npm** (Node Package Manager) or **Yarn**: For managing JavaScript dependencies.
*   **Angular CLI**: (Optional, but recommended for development and running the example app). Install globally via `npm install -g @angular/cli`.
*   **Backend Services**: The demo application relies on the `backend-training` service for data.

## Installation

This library is meant to be consumed by other Angular applications.

### 1. Clone the Repository

First, clone the `frontend-hurdling-visualization` repository:

```bash
git clone https://github.com/cyberrangecz/frontend-hurdling-visualization.git
cd frontend-hurdling-visualization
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
# This typically runs: ng build trainings-hurdling-viz-lib --configuration production
```
The built artifacts will be located in the `dist/hurdling-visualization` directory.

### 4. Package the Library (Optional, for local npm package)

To create a `.tgz` package that can be installed locally or in other projects:

```bash
npm run create-package
# This typically runs: cd dist/trainings-hurdling-viz-lib && npm pack
```

### 5. Integrate into Another Angular Application

To use this library in another Angular application:

1.  **Install the package**:
    ```bash
    # If using a local .tgz file:
    npm install /path/to/dist/hurdling-visualization/hurdling-visualization-X.Y.Z.tgz
    # Or if published to a registry (e.g., npm, private registry):
    npm install @crczp/hurdling-visualization
    ```
2.  **Import the module**: Import `HurdlingVisualizationModule` (or specific components/services) into your application's Angular modules.

    ```typescript
    import { HurdlingVisualizationModule } from '@crczp/hurdling-visualization';

    @NgModule({
      imports: [
        // ... other modules
        HurdlingVisualizationModule,
      ],
      // ...
    })
    export class AppModule { }
    ```
3.  **Use Component**: You can then use the `<crczp-hurdling-visualization>` component in your application's templates, providing the required inputs:

    ```html
    <crczp-hurdling-visualization
      [trainingDefinitionId]="yourDefinitionId"
      [trainingInstanceId]="yourInstanceId"
      view="progress" # or "final"
      [selectedTraineeView]="TraineeView.Avatar" # or .Name, .Both
      [isStandalone]="true" # or false
      [JSONData]="yourVisualizationData" # for simulation/test data
    ></crczp-hurdling-visualization>
    ```

## Running the Demo Application Locally

The repository includes an example application that demonstrates how to use the library.

1.  **Ensure `backend-training` and `backend-user-and-group` are running**: These services provide the necessary data.
2.  **Install dependencies**: `npm install`.
3.  **Configure environment**: Edit `src/environments/environment.local.ts` to point to your running services.
4.  **Start the app**: `npm run start` (This will typically serve the example app on `https://localhost:4200`).

## What the Library Provides:

The `frontend-hurdling-visualization` library offers:

*   **Trainee Walkthrough Visualization**: Presents a graphical overview of trainee progress through various training levels, showing completion status and adherence to schedules.
*   **Delay Indicators**: Visually highlights delays in progress using a color-coded system (green/yellow/red).
*   **Filtering Integration**: Designed to display data for specific trainees, often pre-filtered by other dashboard components.
*   **Standalone Mode**: Allows the visualization to be used independently or as part of a larger dashboard.
*   **Simulation Support**: Provides mechanisms to simulate training runs, useful for testing and analysis.
*   **Reusability**: Designed as a modular Angular library, making its features easily integratable into the main CyberRangeCZ frontend or other applications.
