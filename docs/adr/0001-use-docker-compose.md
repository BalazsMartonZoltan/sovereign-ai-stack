
# ADR-0001: Use Docker Compose for Service Orchestration

## Status

Accepted

## Context

The project consists of multiple AI infrastructure
components, including an API gateway, databases,
inference servers, AI agents and RAG services.

The infrastructure must support:

- Reproducible deployments.
- Multiple development machines.
- Limited laptop resources.
- GPU-accelerated workstations.
- Independent service lifecycle management.
- Optional components and deployment modes.

## Considered Alternatives

1. Native installation of all services.
2. Docker Compose.
3. Kubernetes.

## Decision

Docker Compose will be used as the primary service
orchestration mechanism.

Services will be containerized where technically
appropriate.

Hardware-dependent inference services and desktop
applications may run outside the container environment.

Optional services will be managed using Docker Compose
profiles and environment-specific configuration.

## Consequences

### Positive

- Reproducible service configuration.
- Simplified deployment and dependency management.
- Isolated runtime environments.
- Portable infrastructure.
- Lower operational complexity than Kubernetes.
- Support for optional services.

### Negative

- Additional container runtime overhead.
- Hardware acceleration may require host-specific
  configuration.
- Persistent data requires explicit management.
- Docker Compose does not provide native multi-node
  orchestration.

## Future Considerations

Kubernetes may be evaluated in the future if the
project requires distributed deployment, horizontal
scaling or advanced orchestration capabilities.
