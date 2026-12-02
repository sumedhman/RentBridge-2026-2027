# RentBridge — System Architecture and Design

## 1. Architecture overview

RentBridge uses a client-server architecture. React.js provides the user interface. Java Spring Boot exposes REST APIs and owns business logic. Spring Security with JWT protects authenticated operations. Supabase PostgreSQL stores relational data and Supabase Storage stores file objects.

```mermaid
flowchart TD
 U[Renters / Owners / Business Users / Admins] --> V[React.js Frontend]
 V -->|HTTPS + JSON + Bearer JWT| SEC[Spring Security + JWT]
 SEC --> C[REST Controllers]
 C --> S[Service Layer - Business Rules]
 S --> R[Spring Data JPA Repositories]
 R --> DB[(Supabase PostgreSQL)]
 S --> ST[(Supabase Storage)]
 S --> AI[AI Provider / Retrieval Service]
```

## 2. Architectural style

The proposed backend is a **modular monolith** using layered MVC-style request handling. A single backend deployment is appropriate for the current project scope while keeping domain modules logically separated.

## 3. MVC and layered design

| Layer | Responsibility | Example |
|---|---|---|
| View | Presentation and user interaction | React pages/components |
| Controller | HTTP routing and request/response handling | Spring REST controllers |
| Service | Validation, permissions, business rules, transactions | BookingService |
| Repository | Database access | Spring Data JPA repositories |
| Model | Domain data | User, Equipment, Booking |
| Infrastructure | Security and external configuration | JWT filter, Storage integration |

### Request lifecycle

```mermaid
flowchart TD
 A[User action in React] --> B[Frontend API client]
 B --> C[Spring Security filter chain]
 C --> D{JWT valid?}
 D -- No --> E[401 Unauthorized]
 D -- Yes --> F[REST Controller]
 F --> G[Request validation]
 G --> H[Service layer]
 H --> I[Role and ownership checks]
 I --> J[Repository / JPA]
 J --> K[(PostgreSQL)]
 K --> L[Response DTO]
 L --> M[React UI update]
```

## 4. Suggested backend package tree

Adapt `<base-package>` to the actual Java package in the repository.

```text
backend/
└── src/main/
    ├── java/<base-package>/rentbridge/
    │   ├── config/
    │   ├── security/
    │   │   ├── SecurityConfig.java
    │   │   ├── JwtAuthenticationFilter.java
    │   │   └── JwtService.java
    │   ├── controller/
    │   ├── dto/
    │   ├── exception/
    │   ├── model/
    │   ├── repository/
    │   ├── service/
    │   ├── equipment/
    │   ├── booking/
    │   ├── inspection/
    │   ├── business/
    │   ├── quotation/
    │   ├── notification/
    │   ├── analytics/
    │   └── ai/
    └── resources/
        ├── application.yml
        └── db/migration/
```

A typical module may contain a controller, service, repository, entity, and DTOs. Follow existing repository conventions if already established.

## 5. Suggested frontend tree

```text
frontend/src/
├── assets/
├── components/
├── pages/
├── routes/
├── services/
├── context/
├── hooks/
├── utils/
├── App.jsx
└── main.jsx
```

`pages/` contains route-level screens; `components/` reusable UI; `services/` API calls; `routes/` route definitions; `context/` shared state; `hooks/` reusable React logic.

## 6. Authentication sequence

```mermaid
sequenceDiagram
 actor User
 participant React
 participant API as Spring Boot API
 participant Auth as Authentication Service
 participant DB as PostgreSQL
 User->>React: Enter email and password
 React->>API: POST /auth/login
 API->>Auth: Authenticate credentials
 Auth->>DB: Load user/credential data
 DB-->>Auth: User record
 Auth-->>API: Authentication result
 alt Credentials valid
  API-->>React: Authentication response + JWT
  React-->>User: Open authenticated area
 else Credentials invalid
  API-->>React: Authentication error
  React-->>User: Show safe error
 end
```

Subsequent protected requests carry `Authorization: Bearer <token>`. The backend validates the token, then checks role and resource ownership. A valid token does not grant unrestricted access.

## 7. Equipment listing flow

```mermaid
flowchart TD
 A[Owner opens listing form] --> B[Enter equipment details]
 B --> C[Frontend validates required fields]
 C --> D[Send listing request]
 D --> E[Backend authenticates owner]
 E --> F[Validate fields and rules]
 F --> G[Save equipment in PostgreSQL]
 G --> H[Upload images to Storage]
 H --> I[Save image paths and metadata]
 I --> J[Return listing response]
```

## 8. Booking workflow

```mermaid
flowchart TD
 A[Renter selects equipment and dates] --> B[Send booking request]
 B --> C[Authenticate renter]
 C --> D[Validate listing and date range]
 D --> E{Dates valid?}
 E -- No --> X[Return validation error]
 E -- Yes --> F[Check overlapping bookings]
 F --> G{Conflict exists?}
 G -- Yes --> Y[Reject conflicting request]
 G -- No --> H[Calculate amount on backend]
 H --> I[Persist booking transactionally]
 I --> J[Create booking event / notification]
 J --> K[Return booking status]
```

**Concurrency:** Two simultaneous requests can pass a simple application-level availability check. Use a database-enforced constraint where feasible or a transaction-safe locking/serialisation strategy. Test concurrent requests. Do not rely only on a client-side availability display.

## 9. Digital handover

1. An authorised booking participant opens pickup or return inspection.
2. The participant records condition notes.
3. Evidence images are uploaded to controlled Storage.
4. Backend stores inspection type, actor, timestamp, and file references.
5. The booking timeline displays records to authorised participants.

## 10. B2B quotation workflow

```mermaid
flowchart TD
 A[Business member creates requirement] --> B[Check business membership]
 B --> C[Save rental request]
 C --> D[Supplier submits quotation]
 D --> E[Save quote and validity]
 E --> F[Business reviews quotations]
 F --> G{Accept?}
 G -- No --> H[Reject or leave pending]
 G -- Yes --> I[Check permission, status and expiry]
 I --> J[Accept transactionally]
 J --> K[Notify relevant parties]
```

## 11. AI Rental Assistant

1. Authenticate the user for personal/account-specific questions.
2. Classify the intent: platform guidance, equipment discovery, or another supported request.
3. Retrieve approved documentation for platform guidance.
4. Use the normal validated equipment search service for discovery.
5. Ground the answer in retrieved results.
6. Return a clear fallback when reliable information is unavailable.

AI must not execute arbitrary SQL, bypass permissions, invent live prices/availability, or make booking/payment decisions.

## 12. Security design

- Keep database passwords, JWT signing keys, and Supabase service-role credentials on the backend.
- Use HTTPS in deployed environments.
- Validate JWT signature and expiry.
- Enforce role and ownership checks in backend services.
- Use private Storage access for sensitive evidence.
- Do not log passwords, tokens, or private documents.
- Configure CORS for approved frontend origins.
- Audit important state changes.

## 13. Confirm against implementation

Verify actual package names, token/refresh design, role names, bucket names/policies, migration mechanism, booking lifecycle, and AI provider.
