# Technical Installation Guide: `frontend-user-and-group-model`

## Overview

The `frontend-user-and-group-model` repository contains an Angular library that defines the frontend data model for the backend [User and Group service](https://github.com/cyberrangecz/backend-user-and-group). This library provides the necessary data structures and interfaces for representing user, group, and related entities within frontend applications.

The code from this repository has been integrated into the [frontend-platform monorepo](https://github.com/cyberrangecz/frontend-platform), where its development and maintenance continue. This repository now primarily serves as the source for the `@crczp/user-and-group-model` npm package.

## Usage

To incorporate the `user-and-group-model` library into your Angular project:

### 1. Installation

Install the `@crczp/user-and-group-model` npm package:
```bash
npm install @crczp/user-and-group-model
```

### 2. Importing Classes

You can then import and use the provided classes and interfaces in your TypeScript files as needed. For example:
```typescript
import { User, Group } from '@crczp/user-and-group-model';
// ... use User, Group, and other model classes in your code
```

## Development Information

This repository is structured as an Angular library. If you are developing within this library (e.g., as part of the `frontend-platform` monorepo), here are some relevant commands:

### Prerequisites

*   **Node.js and npm**: Ensure you have Node.js (which includes npm) installed.
*   **Angular CLI**: The project uses the Angular CLI for development tasks.

### Available `npm` Scripts

*   `npm run build-library`: Builds the `user-and-group-model` library for production, outputting to the `dist/user-and-group-model` directory. This is the primary command for compiling the library.
*   `npm run lint`: Runs linting checks (ESLint) on the codebase to ensure code quality and style.
*   `npm run prettier-check`: Checks code formatting using Prettier.
*   `npm run prettier-fix`: Automatically fixes code formatting issues using Prettier.
*   `npm run build-and-pack`: Installs dependencies, builds the library, copies static files (README, LICENSE), and creates a tarball package (`.tgz`). This is typically used in CI/CD pipelines.

## Important Note

As mentioned, active development and ongoing maintenance for this project are now conducted within the `frontend-platform` monorepo. This repository serves primarily as the distribution source for the `@crczp/user-and-group-model` npm package and a historical reference.
