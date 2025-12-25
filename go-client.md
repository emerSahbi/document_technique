# Technical Installation Guide: `go-client`

## Overview

The `crczp-go-client` is a client library written in Go designed to interact with various CyberRangeᶜᶻ Platform (CRCZP) APIs. It provides a convenient way for Go applications to programmatically access and manage resources within the CRCZP ecosystem.

### Supported API Calls:

The library currently supports the following API functionalities:

*   Login to Keycloak
*   Sandbox Definition (Get, Create, Delete)
*   Sandbox Pool (Get, Create, Delete, Cleanup)
*   Sandbox Allocation Unit (Get, CreateAllocation, CreateAllocationAwait, CancelAllocation, CreateCleanup, CreateCleanupAwait, GetAllocationOutput)
*   Training Definition (Get, Create, Delete)
*   Training Definition Adaptive (Get, Create, Delete)

## Usage

To use the `crczp-go-client` library in your Go project:

### 1. Installation

Add the library to your Go project using `go get`:

```bash
go get github.com/cyberrangecz/go-client
```

This will add the module to your `go.mod` file.

### 2. Import the Library

Import the library into your Go source code:

```go
import "github.com/cyberrangecz/go-client"
```

### 3. Create a Client Instance

To interact with the CRCZP APIs, you first need to create a client instance, typically by logging in with a username and password:

```go
package main

import (
	"log"
	"context"
	"github.com/cyberrangecz/go-client"
)

func main() {
	client, err := czcrp.NewClient("https://your.crczp.ex", "CRCZP-Client", "username", "password")
	if err != nil {
		log.Fatalf("Failed to create CRCZP client: %v", err)
	}
	// The client is now authenticated and ready to make API calls
	log.Println("CRCZP client created successfully.")
}
```
*Replace `"https://your.crczp.ex"`, `"CRCZP-Client"`, `"username"`, and `"password"` with your actual CRCZP instance details and credentials.*

### 4. Example API Call: Creating a Sandbox Definition

Once the client is initialized, you can use its methods to call the supported APIs. Here's an example of how to create a sandbox definition:

```go
package main

import (
	"context"
	"log"

	"github.com/cyberrangecz/go-client"
)

func main() {
	client, err := czcrp.NewClient("https://your.crczp.ex", "CRCZP-Client", "username", "password")
	if err != nil {
		log.Fatalf("Failed to create CRCZP client: %v", err)
	}

	sandboxDefinition, err := client.CreateSandboxDefinition(context.Background(),
		"https://github.com/cyberrangecz/library-demo-training.git", "master")

	if err != nil {
		log.Fatalf("Failed to create sandbox definition: %v", err)
	}

	log.Printf("Successfully created sandbox definition with ID: %s\n", sandboxDefinition.ID)
}
```

## Development Information

### Go Version

The project is developed using Go version `1.23`.

### Dependencies

The main dependencies are listed in `go.mod`:

*   `github.com/stretchr/testify`: For testing utilities.
*   `golang.org/x/exp`: For experimental Go packages.

## Important Notes

*   Ensure proper error handling in your application when using the client.
*   The client handles authentication with Keycloak internally upon creation.
