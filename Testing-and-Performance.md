# Testing and Performance

## Testing Strategy

The project was tested using multiple testing methods:

1. Manual API testing
2. API-Dog / Postman collection
3. k6 performance testing
4. Docker runtime verification

The main goal of testing was to verify that the backend APIs work correctly, return consistent responses, and can handle basic load testing successfully.

---

## 1. Manual API Testing

Manual API testing was used during development to verify the main backend features.

Main tested modules:

- Authentication
- Current user endpoint
- Checkpoint management
- Checkpoint status history
- Incident management
- Reports and voting
- Alert subscriptions
- Alert records
- Moderation logs
- Route estimation
- Weather data
- Analytics

Examples of tested endpoints:

```http
POST /api/v1/user/login
GET /api/v1/user/current-user
GET /api/v1/checkpoint
GET /api/v1/checkpoint-status-history
GET /api/v1/incident
POST /api/v1/incident
PATCH /api/v1/incident/:id/verify
POST /api/v1/reports
POST /api/v1/reports/:id/vote
GET /api/v1/alert-records
GET /api/v1/route-cache/estimate
GET /api/v1/weather-cache/current
GET /api/v1/analytics/summary
```

Manual testing helped verify the full flow of the system, including authentication, protected endpoints, role-based access, external APIs, and analytics.

---

## 2. API-Dog / Postman Testing

The project includes a numbered API collection.

The collection folders are aligned with the implemented features in the Wiki:

- F1 - Authentication & User Management
- F2 - Checkpoint Management
- F3 - Checkpoint Status History
- F4 - Incident Management
- F5 - Crowdsourced Reports
- F6 - Alert Subscriptions & Alert Records
- F7 - Moderation Logs
- F8 - Route Estimation External API
- F9 - Weather External API
- F10 - Analytics Using Raw SQL

The API collection uses environment variables to make requests reusable.

Environment variables include:

```text
baseUrl
accessToken
refreshToken
incidentId
checkpointId
reportId
alertSubscriptionId
```

The base URL used during local testing is:

```text
http://localhost:3000/api/v1
```

Protected endpoints use Bearer Token authentication:

```text
Authorization: Bearer {{accessToken}}
```

This allows testing all secured APIs after logging in and saving the access token in the environment.

---

## 3. k6 Performance Testing

k6 was used to test backend performance under load.

### Tested Scenario

A read-heavy scenario was tested on the incidents endpoint:

```http
GET /api/v1/incident?page=1&limit=10&sortBy=createdAt&sortOrder=DESC
```

### Test Configuration

```text
Virtual Users: 10
Duration: 30 seconds
Total Requests: 300
```

### Result Summary

```text
checks_succeeded: 100%
checks_failed: 0.00%
http_req_failed: 0.00%
average response time: ~9.51ms
p95 response time: ~10.44ms
total requests: 300
```

### Interpretation

The incidents endpoint handled the tested load successfully with no failed requests.

The response time was low, which indicates good performance for read-heavy API usage during the test.

---

## 4. Docker Runtime Verification

Docker was used to verify that the project can run in a containerized environment.

The Docker setup includes:

- NestJS backend container
- PostgreSQL database container

The following command was used:

```bash
docker compose up --build
```

The backend container started successfully, connected to PostgreSQL, and exposed the API on port 3000.

A user registration request was tested successfully using the Docker environment.

Example tested request:

```http
POST /api/v1/user/register
```

This confirmed that:

- Docker build works successfully.
- PostgreSQL container starts correctly.
- The backend connects to the database container.
- The API works inside the Docker environment.

---

## 5. Build Verification

The project build was verified using:

```bash
npm run build
```

The build completed successfully without TypeScript errors.

The project was also tested in development mode using:

```bash
npm run start:dev
```

The application started successfully and all main routes were mapped under:

```text
/api/v1
```

---

## 6. Notes About Unit Tests

The project includes default NestJS test files.

The main testing focus for this phase was API testing and performance testing because the project evaluation focuses on running and demonstrating the main API endpoints.

Future improvements include adding more automated unit and end-to-end tests for services and controllers.

---

## 7. Testing Summary

The system was tested through:

- Manual endpoint testing
- API-Dog / Postman collection
- k6 performance testing
- Docker runtime testing
- Build verification

Overall, the main backend features were verified successfully, including authentication, incidents, reports, alerts, external APIs, analytics, and Docker execution.
