# Tech Stack and Tools

## Backend Framework
- NestJS
- TypeScript

## Database
- PostgreSQL

## ORM
- TypeORM

## Authentication
- JWT Access Tokens
- JWT Refresh Tokens
- Role-Based Access Control

## Validation
- class-validator
- class-transformer

## External APIs
- OpenRouteService for route estimation
- Open-Meteo for weather data

## API Testing and Documentation
- API-Dog / Postman

## Performance Testing
- k6

## Containerization
- Docker
- Docker Compose

## Version Control
- Git
- GitHub

---

## Why These Tools Were Used

NestJS was selected because it provides a modular backend architecture and supports clean separation between controllers, services, entities, DTOs, guards, interceptors, and filters.

PostgreSQL was selected because it is reliable for relational data and supports structured relationships between users, checkpoints, incidents, reports, alerts, and logs.

TypeORM was used to simplify database access while still allowing raw SQL queries where needed, such as the analytics endpoint.

Docker was added to make the backend and database easier to run consistently across different machines.