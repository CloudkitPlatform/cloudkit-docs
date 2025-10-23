# CloudKit Platform - Documentation

> Technical documentation for CloudKit Platform

## Architecture

CloudKit is built with microservices architecture:

- **API Gateway:** Entry point, routing, authentication
- **Customers Service:** Customer management
- **Orders Service:** Order processing with event-driven flow
- **Inventory Service:** Stock management
- **Notifications Service:** Email/SMS notifications

## Tech Stack

- **Backend:** NestJS, TypeScript
- **Message Queue:** RabbitMQ
- **Database:** PostgreSQL (multi-tenant)
- **Cache:** Redis
- **Frontend:** Next.js 15
- **Infrastructure:** Docker, Kubernetes

## Communication

Services communicate via:
- Synchronous: REST APIs (service-to-service)
- Asynchronous: RabbitMQ events

## Getting Started

Documentation coming soon. Code repositories are private during development.

## Status

🚧 In active development - Private Beta

---

For more information: [website]
