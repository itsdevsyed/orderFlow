# OrderFlow

### Production-Oriented, Event-Driven Order Management Backend

OrderFlow is a backend engineering project focused on building a scalable, reliable, and observable order management system using Node.js, TypeScript, PostgreSQL, Redis, and Apache Kafka.

The goal is not simply to build another CRUD application. The goal is to understand and implement the engineering concepts used in real-world backend systems: concurrency control, database transactions, distributed systems, asynchronous processing, fault tolerance, and observability.

---

## Why Are We Building OrderFlow?

In a real e-commerce platform, creating an order is not just inserting a record into a database.

Consider what happens when a customer places an order:

1. The system validates the customer and their request.
2. It checks product availability.
3. It reserves inventory.
4. It creates the order.
5. It processes payment.
6. It publishes an order event.
7. It notifies the customer.
8. It updates the order lifecycle.

Now imagine thousands of customers placing orders simultaneously.

What happens if two customers try to purchase the last available item?

What happens if the database transaction succeeds but Kafka fails?

What happens if a consumer processes the same event twice?

What happens if Redis becomes unavailable?

What happens if the application crashes halfway through processing an order?

These are the problems OrderFlow aims to solve.

**The objective is to understand how production backend systems handle failures, concurrency, consistency, and scale—not just how to make APIs work.**

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| TypeScript | Type safety and maintainable code |
| Express 5 | HTTP API framework |
| PostgreSQL | Primary relational database |
| Prisma | Database ORM |
| Neon | Managed PostgreSQL hosting |
| Redis | Caching, rate limiting, and distributed coordination |
| Apache Kafka | Asynchronous event-driven communication |
| KafkaJS | Kafka integration for Node.js |
| Docker | Containerization |
| Pino | Structured application logging |
| Prometheus | Metrics collection (planned) |
| Grafana | Monitoring dashboards (planned) |
| OpenTelemetry | Distributed tracing (planned) |

---

## Architecture Overview

OrderFlow follows a modular backend architecture.

```text
                    CLIENT
                       |
                       v
                EXPRESS API
                       |
              Middleware Layer
                       |
          +------------+------------+
          |            |            |
          v            v            v
        AUTH        PRODUCTS       ORDERS
          |            |            |
          +------------+------------+
                       |
                       v
                   SERVICES
                       |
             +---------+---------+
             |         |         |
             v         v         v
         PostgreSQL  Redis     Kafka
                                |
                                v
                         Event Consumers
                                |
                     +----------+----------+
                     |          |          |
                     v          v          v
                  Notifications Inventory Analytics
```

This is a conceptual target architecture. Individual modules and integrations will be implemented incrementally.

---

## Core Engineering Concepts

### 1. Database Transactions

Ensure that related database operations succeed or fail together.

Example: An order should not be created successfully if inventory reservation fails.

### 2. Concurrency Control

Prevent race conditions when multiple customers attempt to purchase the same inventory.

Concepts:
- Row-level locking
- Database isolation levels
- Optimistic and pessimistic locking
- Atomic database operations

### 3. Idempotency

Prevent duplicate operations when clients retry requests.

Example: A customer submits an order, experiences a timeout, and retries the same request. The system should not accidentally create two orders.

### 4. Transactional Outbox Pattern

Solve the dual-write problem between PostgreSQL and Kafka.

The order and its corresponding event are stored in the same database transaction. A separate publisher delivers pending events to Kafka.

### 5. Event-Driven Architecture

Use Kafka to communicate asynchronous business events.

Example events:
- ORDER_CREATED
- ORDER_CONFIRMED
- ORDER_CANCELLED
- PAYMENT_COMPLETED
- INVENTORY_RESERVED

### 6. Reliable Kafka Consumers

Build consumers that can handle:
- Duplicate messages
- Failed processing
- Retries
- Dead-letter queues
- Consumer group coordination
- Message delivery and processing guarantees

### 7. Redis

Use Redis for:
- API rate limiting
- Caching
- Temporary data
- Distributed coordination where appropriate

### 8. Observability

Understand what is happening inside the application.

Planned capabilities:
- Structured logging with Pino
- Request ID tracking
- Prometheus metrics
- Grafana dashboards
- Distributed tracing with OpenTelemetry
- Centralized log management

---

## Project Structure

The project follows a modular structure.

```text
src/
├── config/
│   ├── prisma.ts
│   ├── redis.ts
│   ├── kafka.ts
│   ├── kafka-topics.ts
│   └── logger.ts
│
├── middleware/
│   ├── logger.middleware.ts
│   ├── error.middleware.ts
│   └── validate.middleware.ts
│
├── modules/
│   ├── auth/
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   ├── auth.routes.ts
│   │   └── auth.schema.ts
│   │
│   ├── products/
│   ├── inventory/
│   ├── orders/
│   ├── payments/
│   └── users/
│
├── app.ts
└── server.ts
```

Each business module will own its routes, controllers, services, and validation logic as the project grows.

---

## Development Roadmap

### Phase 1 — Backend Foundation
- [x] Express 5 and TypeScript setup
- [x] PostgreSQL and Prisma integration
- [x] Redis integration
- [x] Kafka integration
- [x] Docker Compose infrastructure
- [x] Application health checks
- [x] Structured logging with Pino
- [x] HTTP request logging
- [x] Request ID generation
- [x] Centralized error handling
- [ ] Complete authentication and authorization

### Phase 2 — Core Business Logic
- [ ] User management
- [ ] Product management
- [ ] Inventory management
- [ ] Order creation and lifecycle
- [ ] Database transactions
- [ ] Row-level locking
- [ ] Idempotent order creation
- [ ] Payment workflow

### Phase 3 — Event-Driven Architecture
- [ ] Kafka event publishing
- [ ] Kafka consumers
- [ ] Transactional Outbox Pattern
- [ ] Event deduplication
- [ ] Retry mechanisms
- [ ] Dead-letter queues
- [ ] Reliable event processing

### Phase 4 — Performance and Reliability
- [ ] Redis caching
- [ ] Distributed rate limiting
- [ ] Background jobs
- [ ] Failure recovery
- [ ] Graceful shutdown improvements
- [ ] Database query optimization
- [ ] Load and stress testing

### Phase 5 — Observability
- [ ] Prometheus metrics
- [ ] Grafana dashboards
- [ ] OpenTelemetry tracing
- [ ] Centralized log management
- [ ] Application performance monitoring

### Phase 6 — Deployment and Production Readiness
- [ ] Production Docker configuration
- [ ] CI/CD with GitHub Actions
- [ ] Environment and secrets management
- [ ] Reverse proxy
- [ ] Deployment
- [ ] Production monitoring

---

## What Makes OrderFlow Different?

The focus is on understanding the engineering decisions behind the implementation.

For example:

- Not just using transactions, but understanding why they are necessary.
- Not just adding Kafka, but understanding message delivery, retries, and failure
