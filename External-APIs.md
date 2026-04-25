# External APIs

The system integrates with external APIs to improve data accuracy and provide contextual information for road conditions.

---

## 1. OpenRouteService

### Purpose
OpenRouteService is used to estimate route distance and duration between two geographic points.

### Related Feature
F8 - Route Estimation External API

### Endpoint in Wasel Palestine

```http
GET /api/v1/route-cache/estimate
```

### Example

```http
GET /api/v1/route-cache/estimate?fromLat=32.1521&fromLng=35.2569&toLat=32.2211&toLng=35.2544
```

### Returned Data
The backend returns:

- distance in meters
- distance in kilometers
- duration in seconds
- duration in minutes
- provider name
- response source: external API or cache

### Caching
Route responses are stored in the `route_cache` table.

If the same route is requested again before the cache expires, the system returns the cached result instead of calling OpenRouteService again.

### Why It Was Used
Routing is important for a road incidents and checkpoint management system because users may need distance and duration estimations between locations.

---

## 2. Open-Meteo

### Purpose
Open-Meteo is used to fetch current weather data based on latitude and longitude.

### Related Feature
F9 - Weather External API

### Endpoint in Wasel Palestine

```http
GET /api/v1/weather-cache/current
```

### Example

```http
GET /api/v1/weather-cache/current?latitude=32.1521&longitude=35.2569
```

### Returned Data
The backend returns:

- latitude
- longitude
- temperature
- wind speed
- weather code
- observation time
- provider name
- response source: external API or cache

### Caching
Weather responses are stored in the `weather_cache` table.

If the same location is requested again before the cache expires, the system returns the cached result instead of calling Open-Meteo again.

### Why It Was Used
Weather can affect road conditions, visibility, delays, and incident severity. Therefore, it provides useful context for the platform.

---

## External API Handling

The project handles external API integration using:

- environment variables for API keys
- response caching to reduce repeated external requests
- error handling for failed external requests
- standardized API responses
- improved performance by avoiding unnecessary external API calls
