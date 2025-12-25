# Technical Usage Guide: ci-images

This document provides a technical guide on how to use the `ci-images` repository. This repository does not contain a project to be installed in the traditional sense. Instead, it serves as a collection of GitHub Actions workflow definitions, primarily intended for building, testing, and deploying Docker images or other artifacts related to the CyberRangeCZ Platform.

## Overview

The `ci-images` repository is a centralized location for reusable GitHub Actions workflows. These workflows streamline continuous integration and continuous deployment (CI/CD) processes for various components of the CyberRangeCZ ecosystem, ensuring consistency and best practices across different projects.

## Prerequisites

To utilize the workflows provided in this repository, you need:

*   **GitHub Repository**: Your project must be hosted on GitHub.
*   **Understanding of GitHub Actions**: Familiarity with GitHub Actions concepts (workflows, jobs, steps, runners) is beneficial.

## Usage

Using the `ci-images` project involves integrating its workflow definitions into your own GitHub repository.

1.  **Explore Examples**: Review the `examples/` directory within this repository to find workflows that match your project's needs. These examples provide templates for common CI/CD tasks.

    ```bash
    # Assuming you are in the root of the ci-images repository
    ls -F examples/
    ```

2.  **Copy Workflow Definition**: Copy the relevant `.yml` workflow file(s) from the `examples/` directory into the `.github/workflows/` directory of your own GitHub repository.

    For example, if you want to use a workflow for building and pushing a Docker image, you might copy `ci-images/examples/docker-image-build.yml` to `your-repo/.github/workflows/docker-image-build.yml`.

    ```bash
    # From your local clone of the ci-images repo
    cp examples/your-desired-workflow.yml /path/to/your-project-repo/.github/workflows/
    ```

3.  **Customize Workflow**: Open the copied `.yml` file in your project's `.github/workflows/` directory and customize it according to your project's specifics. This may include:
    *   Adjusting `on` triggers (e.g., `push` to specific branches).
    *   Setting environment variables.
    *   Modifying build arguments for Docker images.
    *   Specifying Docker image names and tags.
    *   Configuring secrets (e.g., Docker registry credentials).

4.  **Commit and Push**: Commit the new workflow file to your repository. GitHub Actions will automatically detect the new workflow and start executing it based on its defined triggers.

## What the Project Provides (Examples):

The `ci-images` repository provides ready-to-use patterns for common CI/CD scenarios, which might include:

*   **Docker Image Building**: Workflows to build and tag Docker images from a `Dockerfile`.
*   **Image Pushing**: Workflows to push built Docker images to container registries (e.g., GitHub Container Registry, GitLab Registry).
*   **Testing**: Integration of build and test steps for various language-specific projects.
*   **Code Quality Checks**: Workflows that might run linters, formatters, or security scanners.

By providing these definitions, `ci-images` promotes standardized, efficient, and automated development practices across the CyberRangeCZ Platform.
