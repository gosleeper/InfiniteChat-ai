# InfiniteChat

An experimental real-time communication platform built as a Maven multi-module Java project.

## Overview

InfiniteChat explores how a communication product can be split into focused services while retaining a shared domain foundation. The repository includes authentication, contacts, messaging, moments, offline storage, real-time communication, and gateway modules.

Despite the repository name, the current codebase primarily focuses on communication infrastructure. AI-assisted features are a possible future direction rather than a claimed current capability.

## Architecture

```text
Clients
   │
   ▼
API Gateway
   ├── Authentication Service
   ├── Contact Service
   ├── Messaging Service
   ├── Moment Service
   ├── Real-Time Communication Service
   └── Offline Data Store
          │
          ▼
       Common
```

## Tech Stack

- Java 8 · Spring Boot
- Maven multi-module build
- Docker Compose

## Build

```bash
mvn clean package
```

`docker-compose.service.yml` is included as a starting point for local orchestration. Review all configuration values before running it.

## Roadmap

- Verify a clean local build and startup path
- Document ports and service dependencies
- Add sequence and deployment diagrams
- Add API examples and a minimal client demonstration
- Clarify the future AI-assisted feature boundary

## License

No license has been declared yet. Please contact the author before reusing the code.
