# Technical Installation Guide: frontend-assessments-results-visualization

This document provides a technical guide on how to build and use the `frontend-assessments-results-visualization` Angular library.

## Overview

`frontend-assessments-results-visualization` is an Angular library that offers a Material-style visualization component designed to display the results from assessment levels within the CyberRangeCZ Platform's training module. It provides an interactive way to review individual question outcomes, highlight correct answers, and compare participant performance from both an organizer's and a trainee's perspective.

**Note**: The `README.md` indicates that this repository's code has been integrated into the `frontend-platform` monorepo, where active development and maintenance continue. This documentation describes the usage of this standalone repository.

## Prerequisites

To build and use this library, you need the following:

*   **Node.js**: Version 18 or higher (as indicated by `package.json` dependencies compatible with Angular 18).
*   **npm** (Node Package Manager) or **Yarn**: For managing JavaScript dependencies.
*   **Angular CLI**: (Optional, but recommended for development and running the example app). Install globally via `npm install -g @angular/cli`.

## Installation

This library is meant to be consumed by other Angular applications.

### 1. Clone the Repository

First, clone the `frontend-assessments-results-visualization` repository:

```bash
git clone https://github.com/cyberrangecz/frontend-assessments-results-visualization.git
cd frontend-assessments-results-visualization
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
# This typically runs: ng build assessment-visualization --configuration production
```
The built artifacts will be located in the `dist/assessments-results-visualization` directory.

### 4. Package the Library (Optional, for local npm package)

To create a `.tgz` package that can be installed locally or in other projects:

```bash
npm run create-package
# This typically runs: cd dist/assessments-results-visualization && npm pack
```

### 5. Integrate into Another Angular Application

To use this library in another Angular application:

1.  **Install the package**:
    ```bash
    # If using a local .tgz file:
    npm install /path/to/dist/assessments-results-visualization/assessment-visualization-X.Y.Z.tgz
    # Or if published to a registry (e.g., npm, private registry):
    npm install @crczp/assessment-visualization
    ```
2.  **Import the module**: Import `AssessmentsResultsVisualizationModule` into your application's Angular modules and provide the configuration.

    ```typescript
    import { AssessmentsResultsVisualizationModule, AssessmentConfig } from '@crczp/assessment-visualization';

    const myAssessmentConfig: AssessmentConfig = {
      restBaseUrl: 'http://localhost:8080/api/v1', // Configure your backend training service base URL
    };

    @NgModule({
      imports: [
        // ... other modules
        AssessmentsResultsVisualizationModule.forRoot(myAssessmentConfig),
      ],
      // ...
    })
    export class AppModule { }
    ```
3.  **Use Component**: You can then use the `<crczp-assessment-results-visualization>` component in your application's templates, providing the required inputs:

    ```html
    <crczp-assessment-results-visualization
      [trainingDefinitionId]="yourDefinitionId"
      [trainingInstanceId]="yourInstanceId"
      [traineeModeInfo]="yourTraineeModeInfoObject"
    ></crczp-assessment-results-visualization>
    ```

## Running the Example App Locally

The repository includes an example application that demonstrates how to use the library.

1.  **Ensure `backend-training` and `backend-user-and-group` are running**: These services provide the necessary data.
2.  **Install dependencies**: `npm install`.
3.  **Configure environment**: Edit `src/environments/environment.local.ts` to point to your running services.
4.  **Start the app**: `npm run start` (This will typically serve the example app on `https://localhost:4200`).

## What the Library Provides:

The `frontend-assessments-results-visualization` library offers:

*   **Interactive Assessment Visualization**: Graphically represents combined assessment results, with features to highlight individual participant answers.
*   **Role-Based Views**: Adapts the display for both organizers (showing all results) and trainees (showing individual results with anonymized peer comparisons).
*   **Seamless Integration**: Designed to integrate with the `backend-training` service and its event data.
*   **Material Design**: Leverages Angular Material for a modern and consistent UI.
