The ecosystem is built on a two-tier architecture: the high-performance **EventProcessor** engine and the **go-sdk** for extensibility.

## EventProcessor
The EventProcessor is a high-performance engine that orchestrates the data pipeline. Its functionality is fully extensible through the public SDK and the custom plugin system.

### Parsing Plugins (Built-in)
Atomic steps used in filters to structure data.
- **Data Extraction**: `json`, `kv`, `csv`, `xml`, `grok`.
- **Transformation**: `rename`, `cast`, `reformat`, `trim`, `add`.
- **Control**: `delete`, `drop`.

### Analysis Engines
- **cel**: The primary engine for evaluating [Rules](Implementing-Rules) using Common Expression Language.
- **feeds**: A threat intelligence engine that correlates logs with ThreatWinds malicious indicators (IPs, Domains, Hashes).

---

## Architecture & Extensibility

### Orchestration
The engine manages adaptive queues and worker pools to ensure high-speed ingestion and processing. It enforces the [Standard Event Schema](Standard-Event-Schema) across all components.

### The Public go-sdk
Every component—both built-in and custom—interfaces with the system via the Open Source [go-sdk](https://github.com/threatwinds/go-sdk).
- **Type Safety**: Common definitions for Logs, Events, and Alerts.
- **Connectivity**: gRPC service definitions for Parsing, Analysis, and Correlation.
- **Development**: Hot-reloading support for custom plugins.
