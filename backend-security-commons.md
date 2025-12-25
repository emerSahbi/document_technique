# Technical Installation Guide: backend-security-commons

This document provides a technical guide on how to install and use the `backend-security-commons` Java library.

## Overview

`backend-security-commons` is a foundational Java library designed to provide common security definitions and utilities for other backend microservices within the CyberRangeCZ Platform. It standardizes key security aspects such as OAuth2 resource server configuration, microservice registration with a central user management service, and role-based access control. It is distributed as a Maven JAR artifact, intended for inclusion in other Spring Boot projects.

## Prerequisites

To build and use this library, you need the following:

*   **Java Development Kit (JDK)**: Version 21 or higher.
*   **Maven**: Version 3.x or higher.
*   **Spring Boot Project**: This library is designed to be used within a Spring Boot application.

## Installation

This library is not a standalone application; it is designed to be included as a Maven dependency in other Spring Boot Java projects that require standardized security features.

### 1. Build the Project (Optional)

If you wish to build the JAR file locally or install it to your local Maven repository, you can do so by running Maven in the project's root directory:

```bash
git clone https://github.com/cyberrangecz/backend-security-commons.git
cd backend-security-commons
mvn clean install
```
This command will compile the project, run tests, and install the `crczp-security-commons` JAR into your local Maven repository.

### 2. Add as a Maven Dependency

To use this library in your Spring Boot project, add the following dependency to your project's `pom.xml` file:

```xml
<dependency>
    <groupId>cz.cybersecurityhub.maven</groupId>
    <artifactId>crczp-security-commons</artifactId>
    <version>2.3.1</version> <!-- Use the appropriate version -->
</dependency>
```
**Note**: Ensure you replace `2.3.1` with the actual version of the `crczp-security-commons` library you intend to use.

## Usage and Configuration

Once added as a dependency, your Spring Boot application can leverage the functionalities provided by `crczp-security-commons` by importing specific configuration classes into your main application or a configuration class.

### 1. Register Microservice

To enable automatic registration of your microservice with the `user-and-group` service (which manages roles and user access), add the following import to one of your Spring `@Configuration` classes:

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Import;
import cz.cyberrange.platform.commons.startup.config.MicroserviceRegistrationConfiguration;

@Configuration
@Import(value = MicroserviceRegistrationConfiguration.class)
public class MyServiceConfig {
    // ...
}
```
You will also need to define a `roles.json` file in your project's classpath, specifying the initial roles for your microservice.

### 2. Configure OAuth2 Security

To set up OAuth2 resource server security, allowing your microservice to validate JWT tokens, add the following import:

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Import;
import cz.cyberrange.platform.commons.security.config.ResourceServerSecurityConfig;

@Configuration
@Import(value = ResourceServerSecurityConfig.class)
public class MyServiceSecurityConfig {
    // ...
}
```
Additionally, you will need to configure properties related to your OpenID Connect provider in your application's `application.properties` or `application.yml` file, as shown in the `security-commons-example.properties` file found in the library's `etc/` directory. This includes details like the JWK Set URI for token validation.

## What the Library Provides:

The `backend-security-commons` library offers:

*   **OAuth2 Resource Server**: Pre-configured security filters and beans for validating OAuth2 tokens.
*   **Microservice Registration**: Mechanisms to register and define roles for your microservice with the platform's user management system.
*   **Centralized Security Logic**: Promotes consistent security practices across all backend services in the CyberRangeCZ Platform.
*   **Common Utility Classes**: Includes common classes for various HTTP and security-related operations.
