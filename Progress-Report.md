# Progress Report

## 1. Project Information

**Project Name:** Wasel Palestine Backend  
**Project Type:** Backend System  
**Framework:** NestJS  
**Database:** PostgreSQL  
**ORM:** TypeORM  

---

## 2. Project Goal

The goal of Wasel Palestine is to provide a backend platform for managing road incidents, checkpoints, crowdsourced reports, alerts, and contextual route/weather information.

The system helps users report road conditions, track checkpoint status, verify incidents, receive alerts, and access useful contextual data.

---

## 3. Completed Features

### F1 - Authentication & User Management
Completed:
- User registration
- User login
- JWT access token
- JWT refresh token
- Logout
- Current user endpoint
- Role-based access control

---

### F2 - Checkpoint Management
Completed:
- Create checkpoints
- Retrieve checkpoints
- Search checkpoints
- Retrieve checkpoint by ID
- Update checkpoint status
- Delete checkpoints

---

### F3 - Checkpoint Status History
Completed:
- Automatic checkpoint status history tracking
- Retrieve all status history records
- Retrieve recent status history
- Retrieve status history by checkpoint

---

### F4 - Incident Management
Completed:
- Create incidents
- Retrieve incidents
- Retrieve incident by ID
- Update incidents
- Verify incidents
- Close incidents
- Link incidents to users and checkpoints
- Generate moderation logs during verification/closure

---

### F5 - Crowdsourced Reports
Completed:
- Create reports
- Retrieve reports
- Retrieve report by ID
- Detect possible duplicate reports
- Vote on reports
- Update confidence score

---

### F6 - Alert Subscriptions & Alert Records
Completed:
- Create alert subscriptions
- Retrieve user subscriptions
- Retrieve all subscriptions
- Update subscriptions
- Toggle subscription active status
- Delete subscriptions
- Generate alert records when verified incidents match subscriptions

---

### F7 - Moderation Logs
Completed:
- Store moderation actions
- Retrieve moderation logs
- Track incident verification and closure actions

---

### F8 - Route Estimation External API
Completed:
- Integrated OpenRouteService
- Estimate route distance
- Estimate route duration
- Cache route results

---

### F9 - Weather External API
Completed:
- Integrated Open-Meteo
- Fetch current weather data by coordinates
- Cache weather results

---

### F10 - Analytics Using Raw SQL
Completed:
- Added analytics endpoint
- Count incidents by status
- Count reports by category
- Count verified incidents
- Count alert records
- Used raw SQL queries through TypeORM DataSource

---

### F11 - Docker Support
Completed:
- Added Dockerfile
- Added docker-compose.yml
- Added .dockerignore
- Verified backend and PostgreSQL containers

---

### F12 - Performance Testing
Completed:
- Added k6 test script
- Tested read-heavy incidents endpoint
- Verified successful results under load

---

## 4. External APIs Used

### OpenRouteService
Used for route estimation between two geographic coordinates.

### Open-Meteo
Used for retrieving weather data based on latitude and longitude.

---

## 5. Testing Summary

The project was tested using:

- Manual API testing
- API-Dog / Postman collection
- k6 performance testing
- Docker runtime testing
- Build verification

Main tested modules:

- Authentication
- Current user
- Incidents
- Reports
- Alerts
- Route estimation
- Weather
- Analytics
- Docker setup

---

## 6. Performance Testing Summary

k6 was used to test a read-heavy scenario on the incidents endpoint.

Test configuration:

```text
Virtual Users: 10
Duration: 30 seconds
Total Requests: 300
```

Result summary:

```text
checks_succeeded: 100%
http_req_failed: 0.00%
average response time: ~9.51ms
p95 response time: ~10.44ms
```

---

## 7. Docker Summary

Docker was added to make the project easier to run in a consistent environment.

Docker setup includes:

- Backend container
- PostgreSQL container
- Docker Compose configuration

The following command was used to run the system:

```bash
docker compose up --build
```

---

## 8. GitHub Progress

The project was developed using Git and GitHub.

Used branches include:

- main
- develop
- feature/checkpoint
- feature/checkpoint-history
- feature/incident
- fix/phase-1-versioning-security

Development work was merged into the `develop` branch and prepared for final delivery.

---

## 9. Challenges Faced

Main challenges during development:

- Handling JWT access and refresh tokens correctly
- Preventing current user payload conflicts
- Connecting incident verification with alert generation
- Managing alert subscriptions and alert records
- Integrating external APIs with caching
- Dockerizing the backend with PostgreSQL
- Organizing API documentation and Wiki pages

---

## 10. Future Improvements

Possible future improvements include:

- Real-time notifications using WebSockets
- Frontend dashboard
- Advanced route avoidance logic
- More automated unit and end-to-end tests
- CI/CD pipeline
- More advanced analytics dashboards

---

## 11. Current Project Status

The backend system currently includes the main required features:

- Authentication
- Role-based access control
- Checkpoints
- Checkpoint status history
- Incidents
- Reports
- Alerts
- Moderation logs
- External APIs
- Analytics
- Docker
- API documentation
- Performance testing

The project is ready for demo and final evaluation.
