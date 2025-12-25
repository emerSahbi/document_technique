# Technical Installation Guide: backend-elasticsearch-documents

This document provides a technical guide on how to install and use the `backend-elasticsearch-documents` Java library.

## Overview

`backend-elasticsearch-documents` is a Java library that defines the structured data models (documents) used for storing and retrieving information in Elasticsearch within the CyberRangeCZ Platform. It provides a consistent and type-safe way for other backend services to interact with Elasticsearch, typically for event logging, metrics, or other structured data storage.

## Prerequisites

To build and use this library, you need the following:

*   **Java Development Kit (JDK)**: Version 17 or higher.
*   **Maven**: Version 3.x or higher.

## Installation

This library is not a standalone application; it is designed to be included as a Maven dependency in other Java projects that need to interact with Elasticsearch in a structured manner within the CyberRangeCZ ecosystem.

### 1. Build the Project (Optional)

If you wish to build the JAR file locally or install it to your local Maven repository, you can do so by running Maven in the project's root directory:

```bash
git clone https://github.com/cyberrangecz/backend-elasticsearch-documents.git
cd backend-elasticsearch-documents
mvn clean install
```
This command will compile the project, run tests, and install the `crczp-elasticsearch-documents` JAR into your local Maven repository.

### 2. Add as a Maven Dependency

To use this library in your Java project, add the following dependency to your project's `pom.xml` file:

```xml
<dependency>
    <groupId>cz.cybersecurityhub.maven</groupId>
    <artifactId>crczp-elasticsearch-documents</artifactId>
    <version>1.2.0</version> <!-- Use the appropriate version -->
</dependency>
```
**Note**: Ensure you replace `1.2.0` with the actual version of the `crczp-elasticsearch-documents` library you intend to use.

## Usage

Once added as a dependency, you can import and use the document classes defined in this library within your Java code. These classes represent the structure of data that can be indexed into and retrieved from Elasticsearch.

For example, if the library defines a `SandboxEventDocument` class, you would import and use it like any other Java class:

```java
import cz.cybersecurityhub.platform.elasticsearch.documents.event.SandboxEventDocument;

public class MyService {
    public void createAndStoreEvent() {
        SandboxEventDocument event = new SandboxEventDocument();
        event.setEventType("LOGIN_SUCCESS");
        event.setTimestamp(System.currentTimeMillis());
        // ... set other fields
        // Then, use an Elasticsearch client to index this document
    }
}
```

## What the Library Provides:

The `backend-elasticsearch-documents` library provides:
*   **Structured Document Models**: Java classes and interfaces that define the schema for various types of data stored in Elasticsearch, ensuring data consistency and type safety.
*   **Annotations**: Utilizes `swagger-annotations` and `jackson-annotations` for API documentation and JSON serialization/deserialization, respectively.
*   **Lombok**: Employs Lombok for reducing boilerplate code (e.g., getters, setters, constructors).

By centralizing the definition of Elasticsearch documents, this library promotes consistency across services that log or retrieve data from Elasticsearch within the CyberRangeCZ platform.
