The EventProcessor and go-sdk ecosystem consists of several components working in harmony to provide a complete security event processing solution.

## Core Components

1. **EventProcessor**: The core engine that processes security events.
2. **EventProcessor Plugins**: Modules that extend the functionality of the EventProcessor (parsing, analysis, etc.).
3. **go-sdk**: A Go SDK that provides common functionality and shared interfaces for both the EventProcessor and its plugins.
4. **Rules**: YAML files defining detection logic for security threats.
5. **Filters**: YAML files defining how to extract and transform data from raw logs.

## Plugin Architecture

The EventProcessor uses a **micro-plugin architecture** where plugins run as separate processes. Communication occurs via **gRPC over Unix domain sockets**.

### Key Benefits
- **Flexibility**: Add new functionality without modifying the core engine.
- **Isolation**: Plugin failures do not necessarily crash the entire processor.
- **Language Independence**: While primarily written in Go, any language with gRPC support can theoretically be used.

For more details on specific plugins, see [Components](Components).
