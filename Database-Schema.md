# Database Schema

## Database

The project uses **PostgreSQL** as the main relational database.

The database schema is managed using TypeORM entities, and the exported SQL schema contains tables, enums, primary keys, foreign keys, and indexes.

---

## Database Enums

### users_usertype_enum
Used for user roles:
- admin
- moderator
- citizen

### checkpoints_status_enum
Used for checkpoint status:
- open
- closed
- restricted

### incidents_type_enum
Used for incident type:
- road_closure
- delay
- accident
- weather_hazard
- checkpoint_issue
- traffic
- other

### incidents_severity_enum
Used for incident severity:
- low
- medium
- high
- critical

### incidents_status_enum
Used for incident status:
- open
- verified
- closed

### moderation_logs_entity_type_enum
Used for moderation target:
- report
- incident

### moderation_logs_action_enum
Used for moderation actions:
- approve
- reject
- verify
- close
- update

### alert_records_delivery_status_enum
Used for alert delivery status:
- pending
- sent
- failed

---

## Main Tables

---

## 1. users

Stores system users.

### Main Columns
- `id`
- `fullName`
- `email`
- `phone`
- `isActive`
- `password`
- `createdAt`
- `updatedAt`
- `userType`
- `refreshTokenHash`

### Constraints
- Primary key on `id`
- Unique constraint on `email`
- Unique constraint on `phone`

### Relations
- User can create checkpoints.
- User can create incidents.
- User can verify incidents.
- User can close incidents.
- User can create reports.
- User can vote on reports.
- User can create alert subscriptions.

---

## 2. checkpoints

Stores checkpoint information.

### Main Columns
- `id`
- `name`
- `city`
- `latitude`
- `longitude`
- `status`
- `description`
- `createdAt`
- `updatedAt`
- `createdById`

### Constraints
- Primary key on `id`
- Foreign key `createdById` references `users(id)`

### Relations
- Checkpoint belongs to a user.
- Checkpoint can have many status history records.
- Checkpoint can be linked to incidents.

---

## 3. checkpoint_status_history

Stores checkpoint status changes.

### Main Columns
- `id`
- `previousStatus`
- `newStatus`
- `changedAt`
- `checkpointId`
- `changedById`

### Constraints
- Primary key on `id`
- Foreign key `checkpointId` references `checkpoints(id)` with cascade delete
- Foreign key `changedById` references `users(id)`

### Purpose
This table provides an audit trail for checkpoint status changes.

---

## 4. incidents

Stores road incidents.

### Main Columns
- `id`
- `title`
- `description`
- `type`
- `severity`
- `status`
- `latitude`
- `longitude`
- `createdAt`
- `updatedAt`
- `verifiedAt`
- `closedAt`
- `createdById`
- `verifiedById`
- `closedById`
- `checkpointId`

### Constraints
- Primary key on `id`
- Foreign key `createdById` references `users(id)`
- Foreign key `verifiedById` references `users(id)`
- Foreign key `closedById` references `users(id)`
- Foreign key `checkpointId` references `checkpoints(id)`

### Purpose
This table stores incidents created by users and later verified or closed by moderators/admins.

---

## 5. reports

Stores crowdsourced reports.

### Main Columns
- `id`
- `user_id`
- `category`
- `description`
- `latitude`
- `longitude`
- `status`
- `confidence_score`
- `duplicate_of_id`
- `created_at`
- `updated_at`

### Constraints
- Primary key on `id`
- Foreign key `user_id` references `users(id)`
- Foreign key `duplicate_of_id` references `reports(id)`

### Purpose
This table stores citizen reports and supports duplicate detection using `duplicate_of_id`.

---

## 6. report_votes

Stores user votes on reports.

### Main Columns
- `id`
- `report_id`
- `user_id`
- `vote_type`
- `created_at`

### Constraints
- Primary key on `id`
- Unique constraint on `(report_id, user_id)`
- Foreign key `report_id` references `reports(id)` with cascade delete
- Foreign key `user_id` references `users(id)` with cascade delete

### Purpose
Prevents duplicate voting and supports report confidence score calculation.

---

## 7. alert_subscription

Stores user alert subscription preferences.

### Main Columns
- `id`
- `user_id`
- `center_latitude`
- `center_longitude`
- `radius_km`
- `category`
- `is_active`
- `created_at`

### Constraints
- Primary key on `id`
- Foreign key `user_id` references `users(id)` with cascade delete

### Purpose
Users subscribe to incident categories within a geographic radius.

---

## 8. alert_records

Stores generated alert records.

### Main Columns
- `id`
- `incident_id`
- `subscription_id`
- `delivery_status`
- `triggered_at`

### Constraints
- Primary key on `id`
- Foreign key `incident_id` references `incidents(id)` with cascade delete
- Foreign key `subscription_id` references `alert_subscription(id)` with cascade delete

### Purpose
When an incident is verified and matches an active subscription, an alert record is created.

---

## 9. moderation_logs

Stores moderation actions.

### Main Columns
- `id`
- `entity_type`
- `entity_id`
- `moderator_id`
- `action`
- `notes`
- `created_at`

### Constraints
- Primary key on `id`

### Purpose
Tracks moderator/admin actions such as verifying or closing incidents.

---

## 10. route_cache

Stores cached route estimation responses.

### Main Columns
- `id`
- `origin_hash`
- `destination_hash`
- `constraints_hash`
- `route_data`
- `cached_at`
- `expires_at`

### Constraints
- Primary key on `id`
- Unique index on:
  - `origin_hash`
  - `destination_hash`
  - `constraints_hash`

### Purpose
Caches OpenRouteService responses to reduce external API usage and improve performance.

---

## 11. weather_cache

Stores cached weather responses.

### Main Columns
- `id`
- `latitude`
- `longitude`
- `weather_data`
- `cached_at`
- `expires_at`

### Constraints
- Primary key on `id`
- Index on:
  - `latitude`
  - `longitude`

### Purpose
Caches Open-Meteo weather responses to improve performance.

---

## Important Note

The database dump also contains an older table named `report_vote`.  
The active report voting feature uses the `report_votes` table.