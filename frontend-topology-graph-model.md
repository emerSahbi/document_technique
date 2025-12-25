# Technical Installation Guide: `frontend-topology-graph-model`

## Overview

The `frontend-topology-graph-model` repository contains a library that defines the data model for topology graphs within the CyberRangeᶜᶻ Platform. This model includes definitions for nodes (SwitchNode, HostNode, RouterNode, SpecialNode), node ports, links, and relevant enums. It is designed to extend D3.js models, making it compatible with D3.js-based visualization applications.

The code from this repository has been integrated into the [frontend-platform monorepo](https://github.com/cyberrangecz/frontend-platform), where its development and maintenance continue. This repository now primarily serves as the source for the `@crczp/topology-model` npm package.

## Usage

To incorporate the `topology-model` library into your Angular project:

### 1. Installation

Install the `@crczp/topology-model` npm package:
```bash
npm install @crczp/topology-model
```

### 2. Importing Classes

You can then import and use the provided classes and interfaces in your TypeScript files as needed. For example:
```typescript
import { Node, Link, SwitchNode } from '@crczp/topology-model';
// ... use Node, Link, SwitchNode, and other model classes in your code
```

## Development Information

This repository is structured as an Angular library. If you are developing within this library (e.g., as part of the `frontend-platform` monorepo), here are some relevant commands:

### Prerequisites

*   **Node.js and npm**: Ensure you have Node.js (which includes npm) installed.
*   **Angular CLI**: The project uses the Angular CLI for development tasks.

### Available `npm` Scripts

*   `npm run build-library`: Builds the `topology-graph-model` library for production, outputting to the `dist/topology-graph-model` directory. This is the primary command for compiling the library.
*   `npm run lint`: Runs linting checks (ESLint) on the codebase to ensure code quality and style.
*   `npm run prettier-check`: Checks code formatting using Prettier.
*   `npm run prettier-fix`: Automatically fixes code formatting issues using Prettier.
*   `npm run build-and-pack`: Installs dependencies, builds the library, copies static files (README, LICENSE), and creates a tarball package (`.tgz`). This is typically used in CI/CD pipelines.

## Important Note

As mentioned, active development and ongoing maintenance for this project are now conducted within the `frontend-platform` monorepo. This repository serves primarily as the distribution source for the `@crczp/topology-model` npm package and a historical reference.
