# Technical Usage Guide: docker-dependencies-mirror

This document provides a technical guide on how to utilize the Docker image mirrors maintained by the `docker-dependencies-mirror` project. This repository does not contain any Dockerfiles or buildable code itself. Instead, it serves as a reference and source for unmodified Docker images of popular upstream services, mirrored to the GitHub Container Registry (GHCR).

## Overview

The `docker-dependencies-mirror` project is a strategic initiative within the CyberRangeCZ Platform to enhance the reliability and efficiency of Docker image procurement for its microservices. By mirroring essential upstream Docker images to `ghcr.io/cyberrangecz/docker-dependencies-mirror/`, the platform ensures consistent access to these dependencies, mitigates risks associated with Docker Hub rate limits, and provides a controlled environment for builds.

The mirrored images are exact copies of their official upstream releases, with no modifications.

## Usage

To use these mirrored dependency images, you simply replace the upstream image reference in your `Dockerfile` or `docker run` command with the corresponding GHCR path provided by this mirror.

### Available Mirrored Images

| Service   | Upstream Source                    | Our Mirror (GHCR)                                    |
| :-------- | :--------------------------------- | :--------------------------------------------------- |
| **Redis** | `redis/redis`                      | `ghcr.io/cyberrangecz/docker-dependencies-mirror/redis:6.2.6` |
| **Syslog-ng** | `syslog-ng/syslog-ng`            | `ghcr.io/cyberrangecz/docker-dependencies-mirror/syslog-ng:latest` |
| **Guacamole** | `apache/guacamole-server`      | `ghcr.io/cyberrangecz/docker-dependencies-mirror/guacd:1.6.0` |

### Example in a Dockerfile

If your `Dockerfile` originally used an upstream image:

```dockerfile
# Original Dockerfile snippet
FROM redis:6.2.6
```

You would update it to use the mirrored image:

```dockerfile
# Modified Dockerfile snippet using the mirror
FROM ghcr.io/cyberrangecz/docker-dependencies-mirror/redis:6.2.6
```

### Example in a `docker run` Command

Similarly, if you were running a container directly:

```bash
# Original docker run command
docker run -d --name my-redis redis:6.2.6
```

You would update it to use the mirrored image:

```bash
# Modified docker run command using the mirror
docker run -d --name my-redis ghcr.io/cyberrangecz/docker-dependencies-mirror/redis:6.2.6
```

## Benefits of Using the Mirror

*   **Reliability**: Reduced reliance on external registries, leading to more stable builds.
*   **Rate Limit Avoidance**: Bypasses Docker Hub's rate limiting policies.
*   **Consistency**: Ensures all CyberRangeCZ projects pull the same, verified versions of common dependencies.
*   **Performance**: Potentially faster pulls for environments configured to prioritize GHCR.
