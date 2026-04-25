## F1 - Authentication & User Management

### Description
The system supports secure authentication using JWT access tokens and refresh tokens.

### Main Capabilities
- Register new users
- Login users
- Refresh access tokens
- Logout users
- Get current authenticated user
- Role-based access control

### Related Tables
- `users`

### Endpoints
- `POST /api/v1/user/register`
- `POST /api/v1/user/login`
- `POST /api/v1/user/refresh`
- `POST /api/v1/user/logout`
- `GET /api/v1/user/current-user`
- `GET /api/v1/user`

### Notes
Public registration creates citizen users by default. Admin and moderator accounts are managed internally for security reasons.

---

## F2 - Checkpoint Management

### Description
The checkpoint module manages checkpoint data and checkpoint status updates.

### Main Capabilities
- Create checkpoints
- Retrieve all checkpoints
- Search checkpoints
- Retrieve checkpoint by ID
- Update checkpoint status
- Delete checkpoints

### Related Tables
- `checkpoints`
- `checkpoint_status_history`

### Endpoints
- `POST /api/v1/checkpoint`
- `GET /api/v1/checkpoint`
- `GET /api/v1/checkpoint/search`
- `GET /api/v1/checkpoint/:id`
- `PATCH /api/v1/checkpoint/:id`
- `DELETE /api/v1/checkpoint`

---

## F3 - Checkpoint Status History

### Description
The system automatically tracks checkpoint status changes.

### Main Capabilities
- View all status history
- View recent status history
- View history by checkpoint

### Related Tables
- `checkpoint_status_history`

### Endpoints
- `GET /api/v1/checkpoint-status-history`
- `GET /api/v1/checkpoint-status-history/recent`
- `GET /api/v1/checkpoint-status-history/checkpoint/:checkpointId`

---

## F4 - Incident Management

### Description
The incident module handles road incidents reported in the system.

### Main Capabilities
- Create incidents
- Retrieve incidents with pagination and filters
- Retrieve incident by ID
- Update incident
- Verify incident
- Close incident

### Related Tables
- `incidents`
- `moderation_logs`
- `alert_records`

### Endpoints
- `POST /api/v1/incident`
- `GET /api/v1/incident`
- `GET /api/v1/incident/:id`
- `PATCH /api/v1/incident/:id`
- `PATCH /api/v1/incident/:id/verify`
- `PATCH /api/v1/incident/:id/close`

### Notes
When an incident is verified:
- A moderation log is created.
- Matching alert records are generated.

---

## F5 - Crowdsourced Reports

### Description
Citizens can submit reports about road conditions.

### Main Capabilities
- Create reports
- Retrieve reports
- Retrieve report by ID
- Vote up or down
- Update confidence score
- Detect possible duplicates by category and location

### Related Tables
- `reports`
- `report_votes`

### Endpoints
- `POST /api/v1/reports`
- `GET /api/v1/reports`
- `GET /api/v1/reports/:id`
- `POST /api/v1/reports/:id/vote`

---

## F6 - Alert Subscriptions & Alert Records

### Description
Users can subscribe to incident categories within a geographic radius.

### Main Capabilities
- Create alert subscriptions
- Retrieve user subscriptions
- Retrieve all subscriptions
- Update subscriptions
- Toggle subscription active status
- Delete subscriptions
- View alert records

### Related Tables
- `alert_subscription`
- `alert_records`

### Endpoints
- `POST /api/v1/alert-subscriptions`
- `GET /api/v1/alert-subscriptions/my`
- `GET /api/v1/alert-subscriptions`
- `GET /api/v1/alert-subscriptions/:id`
- `PATCH /api/v1/alert-subscriptions/:id`
- `PATCH /api/v1/alert-subscriptions/:id/toggle`
- `DELETE /api/v1/alert-subscriptions/:id`
- `GET /api/v1/alert-records`
- `GET /api/v1/alert-records/my`

---

## F7 - Moderation Logs

### Description
Moderation logs provide auditability for moderator/admin actions.

### Main Capabilities
- Track verification actions
- Track closure actions
- Retrieve moderation logs

### Related Tables
- `moderation_logs`

### Endpoints
- `GET /api/v1/moderation-logs`
- `POST /api/v1/moderation-logs`

---

## F8 - Route Estimation External API

### Description
The system integrates with OpenRouteService to estimate route distance and duration between two points.

### Main Capabilities
- Estimate route distance
- Estimate route duration
- Cache route responses

### Related Tables
- `route_cache`

### Endpoints
- `GET /api/v1/route-cache/estimate`
- `GET /api/v1/route-cache`

---

## F9 - Weather External API

### Description
The system integrates with Open-Meteo to retrieve current weather data.

### Main Capabilities
- Fetch weather by latitude and longitude
- Cache weather responses

### Related Tables
- `weather_cache`

### Endpoints
- `GET /api/v1/weather-cache/current`
- `GET /api/v1/weather-cache`

---

## F10 - Analytics Using Raw SQL

### Description
The analytics module provides summarized system insights using raw SQL queries.

### Main Capabilities
- Count incidents by status
- Count reports by category
- Count verified incidents
- Count alert records

### Related Tables
- `incidents`
- `reports`
- `alert_records`

### Endpoints
- `GET /api/v1/analytics/summary`

---

## F11 - Docker Support

### Description
The project supports containerized execution.

### Files
- `Dockerfile`
- `docker-compose.yml`
- `.dockerignore`

---

## F12 - Performance Testing

### Description
k6 is used to test backend performance.

### Files
- `docs/k6/test.js`

### Tested Scenario
Read-heavy test for the incidents endpoint.