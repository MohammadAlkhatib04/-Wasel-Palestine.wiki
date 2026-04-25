# Demo Guide

This page describes the recommended order for presenting the Wasel Palestine backend demo.

The demo order follows the required evaluation points.

---

## 1. Used Technologies and Tools

Start by explaining the main technologies used in the project:

- NestJS
- TypeScript
- PostgreSQL
- TypeORM
- JWT authentication
- class-validator and class-transformer
- API-Dog / Postman
- k6
- Docker and Docker Compose
- OpenRouteService
- Open-Meteo
- GitHub

---

## 2. Architecture, Details, and Justification

Explain that the project follows a modular NestJS architecture.

Main structure:

- Module
- Controller
- Service
- DTO
- Entity
- Guards
- Interceptors
- Exception filters

Explain the request flow:

1. Client sends an HTTP request.
2. Controller receives the request.
3. Guard checks authentication and roles if needed.
4. DTO validates request data.
5. Service executes business logic.
6. TypeORM communicates with PostgreSQL.
7. Interceptor standardizes the response.
8. Exception filter handles errors.

Justification:

- The modular architecture improves maintainability.
- DTOs improve validation and security.
- Guards protect private endpoints.
- Interceptors and filters make responses consistent.
- TypeORM simplifies database access while still allowing raw SQL where needed.

---

## 3. Database and Schema

Explain that the system uses PostgreSQL.

Show the main tables:

- users
- checkpoints
- checkpoint_status_history
- incidents
- reports
- report_votes
- alert_subscription
- alert_records
- moderation_logs
- route_cache
- weather_cache

Explain main relationships:

- A user can create incidents and reports.
- A checkpoint can have many status history records.
- An incident can be verified or closed by a moderator/admin.
- A report can have votes.
- Alert subscriptions generate alert records when matching incidents are verified.
- Route and weather responses are cached.

---

## 4. URI Structure

Explain that all endpoints use a versioned API structure:

```text
/api/v1
```

Example groups:

- `/api/v1/user`
- `/api/v1/checkpoint`
- `/api/v1/incident`
- `/api/v1/reports`
- `/api/v1/alert-subscriptions`
- `/api/v1/alert-records`
- `/api/v1/route-cache`
- `/api/v1/weather-cache`
- `/api/v1/analytics`

Explain that using `/api/v1` allows future API versions without breaking existing clients.

---

## 5. External APIs

Explain the two external APIs used:

### OpenRouteService
Used for route estimation.

Endpoint:

```http
GET /api/v1/route-cache/estimate
```

It returns:

- distance
- duration
- provider
- source

### Open-Meteo
Used for current weather data.

Endpoint:

```http
GET /api/v1/weather-cache/current
```

It returns:

- temperature
- wind speed
- weather code
- observation time

Explain that both external API responses are cached to improve performance and reduce external calls.

---

## 6. GitHub Repository

Show the GitHub repository and explain:

- `src/` contains the source code.
- `docs/` contains documentation and testing files.
- `docs/api-dog/` contains the API collection and environment.
- `docs/k6/` contains performance testing scripts.
- `Dockerfile` and `docker-compose.yml` are used for Docker.
- `README.md` explains setup and project overview.

Explain branch usage:

- `main` for stable code
- `develop` for development
- feature/fix branches for specific work

---

## 7. How the System Handles the Problem

Explain the main system flow:

1. Users register and login.
2. Users can create reports and incidents.
3. Checkpoints can be managed and status changes are tracked.
4. Moderators/admins verify or close incidents.
5. Verified incidents create moderation logs.
6. Verified incidents are matched with alert subscriptions.
7. Matching subscriptions generate alert records.
8. Route estimation provides travel context.
9. Weather data provides environmental context.
10. Analytics summarizes system activity.

This flow helps users understand road conditions, checkpoint status, incidents, alerts, and contextual route/weather information.

---

## 8. Wiki Description

Show the Wiki pages:

- Home
- Tech Stack and Tools
- Architecture and Design Justification
- Database Schema
- API URI Structure
- Implemented Features
- External APIs
- Testing and Performance
- GitHub Repository Workflow
- Progress Report
- Demo Guide

Explain that the Wiki lists implemented features using feature numbers.

The same feature numbers are used in the Postman/API-Dog collection.

---

## 9. Run the Project and Test APIs

### Run Locally

```bash
npm install
npm run start:dev
```

### Run with Docker

```bash
docker compose up --build
```

### Main APIs to Test During Demo

#### 1. Register

```http
POST /api/v1/user/register
```

#### 2. Login

```http
POST /api/v1/user/login
```

Copy the returned access token into the Postman/API-Dog environment variable:

```text
accessToken
```

#### 3. Current User

```http
GET /api/v1/user/current-user
```

#### 4. Get Incidents

```http
GET /api/v1/incident
```

#### 5. Create Report

```http
POST /api/v1/reports
```

#### 6. Route Estimate

```http
GET /api/v1/route-cache/estimate?fromLat=32.1521&fromLng=35.2569&toLat=32.2211&toLng=35.2544
```

#### 7. Weather

```http
GET /api/v1/weather-cache/current?latitude=32.1521&longitude=35.2569
```

#### 8. Analytics

```http
GET /api/v1/analytics/summary
```

#### 9. Alert Records

```http
GET /api/v1/alert-records
```

---

## 10. Performance Demo

Show the k6 test script:

```text
docs/k6/test.js
```

Run:

```bash
k6 run docs/k6/test.js
```

Explain the result:

- 10 virtual users
- 30 seconds
- 300 requests
- 100% successful checks
- 0% failed requests
- average response time around 9.51ms

---

## 11. Progress Report

Show the Progress Report page in the Wiki.

Mention completed features:

- Authentication
- Checkpoints
- Checkpoint history
- Incidents
- Reports
- Alerts
- Moderation logs
- External APIs
- Analytics
- Docker
- API documentation
- Performance testing

Mention future improvements:

- WebSocket notifications
- Frontend dashboard
- More automated tests
- Advanced analytics
- CI/CD pipeline

---

## 12. Recommended Demo Order Summary

Use this order in the video:

1. Show technologies and tools.
2. Explain architecture.
3. Explain database schema.
4. Explain URI structure.
5. Explain external APIs.
6. Show GitHub repository.
7. Explain how the system solves the problem.
8. Show Wiki pages.
9. Run the project.
10. Test main APIs in Postman/API-Dog.
11. Show k6 performance test.
12. Show progress report.
