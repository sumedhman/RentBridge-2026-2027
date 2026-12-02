# RentBridge — Database Design

## 1. Overview

RentBridge uses **Supabase PostgreSQL** for relational application data. The Spring Boot backend is expected to connect using server-side credentials and Spring Data JPA/Hibernate. Supabase Storage holds uploaded file objects; PostgreSQL stores their paths and metadata.

> This is a conceptual schema proposal. Reconcile it with the current Supabase project before creating migrations or describing it as implemented.

## 2. Conceptual ER diagram

```mermaid
erDiagram
 USERS ||--o{ EQUIPMENT : owns
 USERS ||--o{ BOOKINGS : rents
 EQUIPMENT ||--o{ EQUIPMENT_IMAGES : has
 EQUIPMENT ||--o{ BOOKINGS : receives
 BOOKINGS ||--o{ BOOKING_EVENTS : records
 BOOKINGS ||--o{ INSPECTIONS : has
 INSPECTIONS ||--o{ INSPECTION_PHOTOS : includes
 BUSINESSES ||--o{ BUSINESS_MEMBERS : has
 USERS ||--o{ BUSINESS_MEMBERS : joins
 BUSINESSES ||--o{ RENTAL_REQUESTS : creates
 RENTAL_REQUESTS ||--o{ QUOTES : receives
 QUOTES ||--o{ QUOTE_ITEMS : contains
 USERS ||--o{ NOTIFICATIONS : receives
```

## 3. Proposed core entities

### users
| Column | Suggested type | Notes |
|---|---|---|
| id | UUID | Primary key |
| email | VARCHAR | Unique, required |
| full_name | VARCHAR | Display name |
| password_hash | VARCHAR | Only if backend manages credentials; never plaintext |
| status | VARCHAR | Account status |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Update time |

If a separate identity provider is used, adapt this table to the actual identity model.

### user_roles
| Column | Suggested type | Notes |
|---|---|---|
| user_id | UUID | FK to users |
| role | VARCHAR | Role identifier |

### businesses and business_members
`businesses`: `id UUID` (PK), `name VARCHAR`, `verification_status VARCHAR`, `created_at TIMESTAMPTZ`.

`business_members`: `business_id UUID` (FK), `user_id UUID` (FK), `member_role VARCHAR`. A composite primary key may be used.

### equipment
| Column | Suggested type | Notes |
|---|---|---|
| id | UUID | Primary key |
| owner_id | UUID | FK to users |
| title | VARCHAR | Listing title |
| description | TEXT | Listing description |
| category_id | UUID | Category reference if implemented |
| daily_rate | NUMERIC(12,2) | Rental rate |
| currency | CHAR(3) | Currency code |
| status | VARCHAR | Listing state |
| created_at | TIMESTAMPTZ | Creation time |

### equipment_images
`id UUID` (PK), `equipment_id UUID` (FK), `storage_path TEXT`, `sort_order INTEGER`, `created_at TIMESTAMPTZ`.

### bookings
| Column | Suggested type | Notes |
|---|---|---|
| id | UUID | Primary key |
| equipment_id | UUID | FK to equipment |
| renter_id | UUID | FK to users |
| start_at | TIMESTAMPTZ | Rental start |
| end_at | TIMESTAMPTZ | Rental end |
| status | VARCHAR | Booking lifecycle state |
| total_amount | NUMERIC(12,2) | Server-calculated amount |
| currency | CHAR(3) | Currency code |
| created_at | TIMESTAMPTZ | Creation time |

Require `end_at > start_at`. Define which statuses block availability. Prevent overlapping confirmed bookings with a database exclusion constraint where feasible, or a transaction-safe locking/serialisation strategy.

### booking_events
`id UUID` (PK), `booking_id UUID` (FK), `event_type VARCHAR`, `actor_id UUID`, `created_at TIMESTAMPTZ`, `details JSONB` (optional).

### inspections and inspection_photos
- `inspections`: `id UUID` (PK), `booking_id UUID` (FK), `inspection_type VARCHAR`, `condition_notes TEXT`, `created_by UUID`, `acknowledged_at TIMESTAMPTZ`, `created_at TIMESTAMPTZ`.
- `inspection_photos`: `id UUID` (PK), `inspection_id UUID` (FK), `storage_path TEXT`, `created_at TIMESTAMPTZ`.

### rental_requests
`id UUID` (PK), `business_id UUID` (FK), `created_by UUID`, `requirements JSONB or TEXT`, `status VARCHAR`, `created_at TIMESTAMPTZ`.

### quotes and quote_items
- `quotes`: `id UUID` (PK), `request_id UUID` (FK), `supplier_id UUID`, `amount NUMERIC(12,2)`, `currency CHAR(3)`, `valid_until TIMESTAMPTZ`, `status VARCHAR`, `created_at TIMESTAMPTZ`.
- `quote_items`: `id UUID` (PK), `quote_id UUID` (FK), `equipment_id UUID` (optional FK), `quantity INTEGER`, `unit_rate NUMERIC(12,2)`.

### notifications
`id UUID` (PK), `user_id UUID` (FK), `type VARCHAR`, `payload JSONB`, `read_at TIMESTAMPTZ`, `created_at TIMESTAMPTZ`.

## 4. Relationships

- One user can own many equipment listings.
- One equipment item can have many images and many bookings over time.
- One renter can create many bookings.
- One booking can have multiple events and inspection records.
- One inspection can reference multiple evidence images.
- One business can have many members and rental requests.
- One rental request can receive multiple quotations.
- One quote can contain multiple quote items.
- One user can receive multiple notifications.

## 5. Integrity and indexing recommendations

- Use primary keys, foreign keys, required fields, and appropriate unique constraints.
- Use fixed-precision numeric types for money, not floating point.
- Store currency explicitly.
- Use `TIMESTAMPTZ` for booking and event timestamps.
- Index frequently filtered/joined columns after reviewing query patterns.
- Use transactions for multi-step state changes.
- Enforce booking overlap protection at the database/transaction level.
- Use versioned database migrations.

## 6. File storage

Store file bytes in Supabase Storage. Store object paths and metadata in PostgreSQL. Logical file groups may include equipment images, pickup evidence, return evidence, and private verification documents. Sensitive files require private buckets or equivalent access policies and authorised access/signed URLs.

## 7. Migration management

If Flyway is used in the actual backend, each migration should have a unique version, be committed to version control, be tested against a development database, and contain no secrets. If another migration method is used, document that method instead.

## 8. Confirm before implementation

Check whether the live schema also contains categories, payments, deposits, reviews, verification cases, conversations, chat messages, or audit logs. Do not create duplicate or unused tables simply because they appear in this conceptual design.
