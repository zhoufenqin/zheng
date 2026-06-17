# Assessment Overview

This directory contains supplementary analysis documents generated alongside the automated AppCAT assessment. Each document provides a different lens on the application's current state, supporting migration planning and modernization decisions.

## Supplementary Documents

| Document | Description |
|---|---|
| [Architecture Diagram](./architecture-diagram.md) | Component architecture and relationship diagrams showing the full multi-module topology, technology stack, and data-storage overview. |
| [Dependency Map](./dependency-map.md) | Categorized inventory of all external library dependencies with Mermaid diagram, version compatibility risks, and notable observations. |
| [API and Service Contracts](./api-service-contracts.md) | Service catalog (14 services with ports), endpoint inventory (~50 HTTP endpoints), Dubbo RPC contracts, messaging communication patterns, and a sequence diagram for the SSO handshake. |
| [Data Architecture](./data-architecture.md) | Full ER diagram (30+ entities across 4 bounded contexts), repository method inventory, caching strategy, data ownership boundaries, and PII/data sensitivity classification. |
| [Configuration Inventory](./configuration-inventory.md) | All configuration sources, Maven build profiles, runtime profiles, properties inventory by module, startup dependency chain, secrets and sensitive configuration analysis, and framework version table. |
| [Business Workflows](./business-workflows.md) | Domain entity catalog, service-to-domain mapping, primary workflow walkthroughs (SSO, CMS browse, Alipay payment, RBAC management, OSS upload), cross-service data flow analysis, and business rules reference. |
