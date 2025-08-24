# Shared Components

Shared utilities, libraries, and deployment configurations for the Movie Rating System microservices.

## Architecture

This repository contains common components used across the [Movie Rating System](https://github.com/movie-rating-system) microservices:

- **metadata-service** - Movie metadata management
- **movie-service** - Data aggregation service
- **rating-service** - User ratings and reviews
- **shared-components** - This repository (common utilities and infrastructure)

## Components

### Kit - Common Utilities
Located in `kit/` directory:

- **Discovery Service** - Service discovery utilities for microservice communication
- **Common Interfaces** - Shared interfaces and contracts
- **Utilities** - Helper functions and common patterns

### Compose - Docker Infrastructure  
Located in `compose/` directory:

- **Docker Compose configurations** for local development
- **Service orchestration** files
- **Infrastructure setup** (databases, message queues, etc.)

## Kit Components

### Service Discovery
The `kit/discovery` package provides service discovery functionality:

```go
// In-memory discovery for development
discovery := inmem.NewRegistry()

// Consul-based discovery for production
discovery := consul.NewRegistry("consul:8500")
```

**Supported Backends:**
- In-memory (for development and testing)
- HashiCorp Consul (for production)

## Docker Compose

### Local Development Setup
```bash
# Start all services with dependencies
docker-compose -f compose/docker-compose-consul-fixed.yml up

# Services will be available at:
# - Metadata Service: http://localhost:8081
# - Movie Service: http://localhost:8082  
# - Rating Service: http://localhost:8083
# - Consul UI: http://localhost:8500
```

### Configuration Files
- `docker-compose-consul-fixed.yml` - Full stack with Consul service discovery

## Usage in Services

### Using Kit Components

Add as a dependency in your service:
```go
import "github.com/movie-rating-system/shared-components/kit/discovery"
```

Or use as a Go module:
```bash
go mod init your-service
go get github.com/movie-rating-system/shared-components
```

### Service Discovery Example

```go
package main

import (
    "github.com/movie-rating-system/shared-components/kit/discovery"
    "github.com/movie-rating-system/shared-components/kit/discovery/inmem"
)

func main() {
    // Initialize service discovery
    registry := inmem.NewRegistry()
    
    // Register a service
    err := registry.Register("metadata-service", "localhost:8081")
    if err != nil {
        panic(err)
    }
    
    // Discover a service
    services, err := registry.Discover("metadata-service")
    if err != nil {
        panic(err)
    }
    
    // Use the discovered service
    endpoint := services[0]
    // ... make HTTP/gRPC calls to endpoint
}
```

## Development Workflow

### Using Shared Components in Services

1. **Import the package** in your service
2. **Use discovery utilities** for service communication
3. **Follow common patterns** established in the kit

### Local Development with Docker

1. **Start infrastructure:**
   ```bash
   docker-compose -f compose/docker-compose-consul-fixed.yml up -d consul
   ```

2. **Run services individually** for development:
   ```bash
   # Terminal 1 - Metadata Service
   cd metadata-service && go run cmd/main.go
   
   # Terminal 2 - Rating Service  
   cd rating-service && go run cmd/main.go
   
   # Terminal 3 - Movie Service
   cd movie-service && go run cmd/main.go
   ```

3. **Or run everything with Docker:**
   ```bash
   docker-compose -f compose/docker-compose-consul-fixed.yml up
   ```

## Project Structure

```
├── kit/                    # Common utilities and libraries
│   └── discovery/         # Service discovery package
│       ├── pkg/
│       │   └── discovery/ # Discovery interfaces and implementations
│       │       ├── consul/    # Consul-based discovery
│       │       └── inMem/     # In-memory discovery
│       ├── go.mod
│       └── README.md
├── compose/               # Docker infrastructure
│   └── docker-compose-consul-fixed.yml
├── .gitignore
└── README.md
```

## Kit Package Details

### Discovery Package
- **Interface-based design** for pluggable backends
- **Error handling** with custom error types  
- **Thread-safe implementations**
- **Health checking** capabilities

### Supported Service Discovery
- **Consul** - Production-ready service discovery
- **In-Memory** - Development and testing

## Contributing

1. Fork the repository
2. Create a feature branch for your shared component
3. Add tests for new utilities
4. Update documentation
5. Submit a pull request

### Adding New Shared Components

1. **Create a new package** in `kit/`
2. **Follow Go best practices**
3. **Add comprehensive tests**
4. **Update this README**
5. **Update service examples**

## Versioning

This repository follows semantic versioning. Services should pin to specific versions:

```go
require (
    github.com/movie-rating-system/shared-components v1.2.3
)
```

## Related Services

- [Metadata Service](https://github.com/movie-rating-system/metadata-service)
- [Movie Service](https://github.com/movie-rating-system/movie-service)  
- [Rating Service](https://github.com/movie-rating-system/rating-service)

## License

This project is licensed under the MIT License.
