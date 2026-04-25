# Architecture and Design Justification

## Architecture Style

The project follows a modular NestJS architecture.

Each main feature is separated into:
- Module
- Controller
- Service
- DTOs
- Entity

---

## Main Modules

- User Module
- Checkpoint Module
- Checkpoint Status History Module
- Incident Module
- Report Module
- Alert Subscription Module
- Alert Record Module
- Moderation Log Module
- Route Cache Module
- Weather Cache Module
- Analytics Module

---

## Request Flow

1. The client sends an HTTP request.
2. The controller receives the request.
3. Guards validate authentication and roles if needed.
4. DTOs validate request data.
5. The service handles business logic.
6. TypeORM repositories interact with PostgreSQL.
7. Interceptors standardize the response format.
8. Exception filters handle errors consistently.

---

## Design Justification

The modular architecture improves maintainability and makes each feature easier to test and extend.

DTOs were used to validate incoming data and prevent invalid requests from reaching the business logic.

Guards were used to protect sensitive endpoints and enforce role-based access.

Caching was added for external API responses to reduce API calls and improve performance.

Raw SQL was used in the analytics module to satisfy the requirement of using raw queries in addition to ORM.