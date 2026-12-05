# System Design

Define components, data flows and trade-offs to meet functional and non-functional requirements. The goal is to reason about constraints, bottlenecks, failure modes and trade-offs—not memorise diagrams.

## 1. Foundations
- [ ] Functional vs non-functional requirements
- [ ] Availability, reliability, scalability and maintainability
- [ ] Latency, throughput and capacity estimation
- [ ] Monoliths, modular monoliths and microservices
- [ ] Synchronous vs asynchronous communication

## 2. Networking and request flow
- [ ] DNS, TCP, TLS and HTTP
- [ ] Reverse proxies and API gateways
- [ ] Load balancing and health checks
- [ ] Rate limiting and throttling
- [ ] Timeouts, retries, backoff and circuit breakers

## 3. Data architecture
- [ ] Relational vs NoSQL databases
- [ ] Indexes and query performance
- [ ] Transactions and isolation levels
- [ ] Replication and read replicas
- [ ] Partitioning and sharding
- [ ] Consistency models and CAP theorem
- [ ] Data modelling and denormalisation

## 4. Performance and scale
- [ ] Caching strategies and invalidation
- [ ] CDN and edge caching
- [ ] Horizontal vs vertical scaling
- [ ] Stateless services and session storage
- [ ] Bottleneck identification and capacity planning

## 5. Distributed systems
- [ ] Message queues and publish/subscribe
- [ ] Event-driven architecture
- [ ] Delivery semantics and idempotency
- [ ] Eventual consistency
- [ ] Distributed locks and coordination
- [ ] Sagas and transactional outbox
- [ ] Service discovery and configuration

## 6. Reliability and operations
- [ ] Logs, metrics and traces
- [ ] Monitoring, alerting and SLOs
- [ ] Fault tolerance and graceful degradation
- [ ] Backups and disaster recovery
- [ ] Security boundaries and secrets management

## 7. Architecture patterns
- [ ] Layered and hexagonal architecture
- [ ] Domain-driven design fundamentals
- [ ] CQRS and event sourcing (including when not to use them)
- [ ] Modular monolith vs microservices trade-offs

## Design exercises
- [ ] URL shortener
- [ ] Appointment booking and queue management
- [ ] Notification delivery service
- [ ] File upload and processing service
- [ ] Chat / real-time messaging
- [ ] E-commerce order processing

For each exercise: clarify requirements, estimate scale, define APIs and data models, draw components and flows, identify failure scenarios, then explain trade-offs and future evolution.
