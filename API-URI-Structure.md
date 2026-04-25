# API URI Structure

## Base URL

All API endpoints follow a versioned URI structure:

```text
http://localhost:3000/api/v1
```

The `/api/v1` prefix allows future API versions without breaking existing clients.

---

## Main URI Groups

### F1 - Authentication & User Management

```http
POST /api/v1/user/register
POST /api/v1/user/login
POST /api/v1/user/refresh
POST /api/v1/user/logout
GET  /api/v1/user/current-user
GET  /api/v1/user
```

---

### F2 - Checkpoint Management

```http
POST   /api/v1/checkpoint
GET    /api/v1/checkpoint
GET    /api/v1/checkpoint/search
GET    /api/v1/checkpoint/:id
PATCH  /api/v1/checkpoint/:id
DELETE /api/v1/checkpoint
```

---

### F3 - Checkpoint Status History

```http
GET /api/v1/checkpoint-status-history
GET /api/v1/checkpoint-status-history/recent
GET /api/v1/checkpoint-status-history/checkpoint/:checkpointId
```

---

### F4 - Incident Management

```http
POST  /api/v1/incident
GET   /api/v1/incident
GET   /api/v1/incident/:id
PATCH /api/v1/incident/:id
PATCH /api/v1/incident/:id/verify
PATCH /api/v1/incident/:id/close
```

---

### F5 - Crowdsourced Reports

```http
POST /api/v1/reports
GET  /api/v1/reports
GET  /api/v1/reports/:id
POST /api/v1/reports/:id/vote
```

---

### F6 - Alert Subscriptions & Alert Records

```http
POST   /api/v1/alert-subscriptions
GET    /api/v1/alert-subscriptions/my
GET    /api/v1/alert-subscriptions
GET    /api/v1/alert-subscriptions/:id
PATCH  /api/v1/alert-subscriptions/:id
PATCH  /api/v1/alert-subscriptions/:id/toggle
DELETE /api/v1/alert-subscriptions/:id

GET /api/v1/alert-records
GET /api/v1/alert-records/my
```

---

### F7 - Moderation Logs

```http
GET  /api/v1/moderation-logs
POST /api/v1/moderation-logs
```

---

### F8 - Route Estimation External API

```http
GET /api/v1/route-cache/estimate
GET /api/v1/route-cache
```

Example:

```http
GET /api/v1/route-cache/estimate?fromLat=32.1521&fromLng=35.2569&toLat=32.2211&toLng=35.2544
```

---

### F9 - Weather External API

```http
GET /api/v1/weather-cache/current
GET /api/v1/weather-cache
```

Example:

```http
GET /api/v1/weather-cache/current?latitude=32.1521&longitude=35.2569
```

---

### F10 - Analytics Using Raw SQL

```http
GET /api/v1/analytics/summary
```

---

## Response Structure

Most responses follow a standard structure:

```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": {},
  "meta": {}
}
```

Errors follow a consistent format:

```json
{
  "success": false,
  "message": "Error message",
  "data": null,
  "meta": {
    "statusCode": 400,
    "timestamp": "ISO_DATE",
    "path": "/api/v1/..."
  }
}
```
