# Faze for Events

Faze for Events helps event attendees find and batch download their photos from an event media pool. The platform is organized as a multi-project architecture that separates user-facing portals, core services, AI media intelligence, background processing, deployment assets, infrastructure definitions, documentation, and shared tests.

## Architecture Overview

The Faze AI architecture is split into the following top-level areas:

- [`organizer-portal/`](organizer-portal/) - Organizer-facing application for event setup, media management, and oversight of AI-assisted matching workflows.
- [`participant-portal/`](participant-portal/) - Participant-facing application for authentication, photo review, and media downloads.
- [`backend/`](backend/) - Core API services, business logic, authentication, event data, media metadata, and service coordination.
- [`ai/`](ai/) - AI and computer-vision components for media analysis, embeddings, matching, prompts, and model utilities.
- [`workers/`](workers/) - Background processors for ingestion, image analysis, thumbnails, notifications, exports, and other asynchronous jobs.
- [`deploy/`](deploy/) - Deployment configuration, release automation, environment templates, and operational runbooks.
- [`infrastructure/`](infrastructure/) - Infrastructure-as-code for cloud resources such as storage, queues, databases, networking, compute, secrets, and observability.
- [`docs/`](docs/) - Product, architecture, API, operations, and contributor documentation.
- [`tests/`](tests/) - Shared end-to-end, integration, contract, fixture, and cross-service test assets.

At a high level, organizers manage events and media through the organizer portal, participants access matched content through the participant portal, and both portals communicate with backend APIs. The backend coordinates persistent data, authentication, AI workflows, and asynchronous work. AI components analyze media and produce matching signals, while workers handle long-running processing outside the request path. Deployment and infrastructure assets support repeatable delivery and operations across environments.

## Setup

This repository currently contains the top-level project structure and placeholder documentation for each subproject. Implementation-specific setup commands will be added as each component is built.

To get started:

1. Clone the repository.
2. Review the subproject README files linked above.
3. Install toolchains required by the subproject you plan to work on once implementation details are added.
4. Follow the setup, test, and deployment instructions in the relevant subproject documentation.

## Subprojects

| Subproject | Purpose |
| --- | --- |
| [`organizer-portal/`](organizer-portal/) | Organizer-facing event and media management experience. |
| [`participant-portal/`](participant-portal/) | Participant-facing media discovery and download experience. |
| [`backend/`](backend/) | Core APIs, domain logic, authentication, and service orchestration. |
| [`ai/`](ai/) | AI media analysis, embeddings, matching, and model utilities. |
| [`workers/`](workers/) | Asynchronous job processing and background workflows. |
| [`deploy/`](deploy/) | Deployment scripts, environment configuration, and runbooks. |
| [`infrastructure/`](infrastructure/) | Infrastructure-as-code and cloud resource definitions. |
| [`docs/`](docs/) | Architecture, product, API, operations, and contributor documentation. |
| [`tests/`](tests/) | Shared test suites, fixtures, contracts, and end-to-end coverage. |
