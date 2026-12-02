# RentBridge — REST API Documentation

## 1. Overview

The React frontend communicates with the Spring Boot backend using REST/JSON. A suggested versioned prefix is `/api/v1`.

> **Proposed API contract:** Routes below are derived from the RentBridge scope. They are not proof that these endpoints already exist. Update paths, DTO fields, status codes, and access rules to match the actual controller mappings.

## 2. Conventions

- Base path: `/api/v1`
- JSON requests use `Content-Type: application/json`.
- Use HTTPS in deployed environments.
- Protected requests use `Authorization: Bearer <JWT>`.
- Use consistent pagination, such as `page` and `size`.
- Do not expose password hashes, private verification data, or privileged Storage credentials.

Illustrative error body:

```json
{
  "timestamp": "2026-12-01T10:30:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "The requested date range is invalid",
  "path": "/api/v1/bookings"
}
```

Align the actual response with the application's exception handler.

## 3. Authentication and user

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/auth/register` | Register user | Public |
| POST | `/auth/login` | Authenticate and issue JWT | Public |
| POST | `/auth/refresh` | Refresh token, if implemented | Token policy |
| POST | `/auth/logout` | End/revoke session, if supported | Authenticated |
| GET | `/users/me` | Get current profile | Authenticated |
| PATCH | `/users/me` | Update permitted profile fields | Authenticated |

Example login request:

```json
{
  "email": "user@example.com",
  "password": "example-password"
}
```

Example illustrative response:

```json
{
  "accessToken": "<jwt-token>",
  "tokenType": "Bearer",
  "expiresIn": 3600
}
```


## 4. Equipment

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/equipment` | Search/list equipment | As configured |
| POST | `/equipment` | Create listing | Owner |
| GET | `/equipment/{id}` | Listing details | As configured |
| PATCH | `/equipment/{id}` | Update own listing | Listing owner |
| DELETE | `/equipment/{id}` | Deactivate/delete listing, if supported | Listing owner |
| GET | `/equipment/{id}/availability` | Check availability | As configured |
| GET | `/equipment/compare` | Compare selected IDs | As configured |
| POST | `/equipment/{id}/images` | Associate uploaded image | Listing owner |

Example search: `GET /api/v1/equipment?keyword=drill&category=tools&page=0&size=10`

Example create-listing request:

```json
{
  "title": "Cordless Drill",
  "description": "Cordless drill available for short-term rental",
  "categoryId": "<category-uuid>",
  "dailyRate": 350.00,
  "currency": "INR"
}
```

The backend must derive owner identity from the authenticated principal, not trust a client-supplied owner ID.

## 5. Booking and inspection

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/bookings` | Create booking request | Authenticated renter |
| GET | `/bookings/my` | List current user's bookings | Authenticated |
| GET | `/bookings/{id}` | Booking details | Participant/authorised admin |
| POST | `/bookings/{id}/confirm` | Confirm, if separate step exists | Authorised actor |
| POST | `/bookings/{id}/cancel` | Cancel according to policy | Authorised actor |
| GET | `/bookings/{id}/timeline` | Booking event history | Participant |
| POST | `/bookings/{id}/inspections` | Create pickup/return inspection | Participant |
| POST | `/inspections/{id}/photos` | Attach evidence photo | Inspection participant |
| GET | `/bookings/{id}/inspections` | Retrieve inspections | Participant |

Example booking request:

```json
{
  "equipmentId": "<equipment-uuid>",
  "startAt": "2026-12-10T09:00:00+05:30",
  "endAt": "2026-12-12T18:00:00+05:30"
}
```

Backend validates date order, listing status, permissions, availability, pricing, and concurrency. It calculates amounts rather than trusting a browser-supplied total.

## 6. Business and quotation

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/businesses` | Create business profile | Authenticated |
| GET | `/businesses/{id}` | Get business details | Permitted user |
| POST | `/rental-requests` | Create B2B requirement | Business member |
| GET | `/rental-requests` | List permitted requests | Role-dependent |
| GET | `/rental-requests/{id}/quotes` | List quotations | Authorised participant |
| POST | `/rental-requests/{id}/quotes` | Submit supplier quote | Eligible supplier |
| POST | `/quotes/{id}/accept` | Accept valid quote | Business member |
| POST | `/quotes/{id}/reject` | Reject quote | Business member |

Quote acceptance must verify business membership, quote status, expiry, and retry/duplicate-submission behaviour.

## 7. Trust, reviews, notifications, analytics

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/verification-cases` | Submit verification information | Authenticated |
| GET | `/owners/{id}/trust-profile` | Get permitted trust indicators | Configured access |
| POST | `/bookings/{id}/reviews` | Submit eligible review | Eligible participant |
| GET | `/notifications` | List own notifications | Authenticated |
| PATCH | `/notifications/{id}/read` | Mark own notification read | Notification owner |
| GET | `/owner/analytics/summary` | Owner summary | Owner |
| GET | `/owner/analytics/utilization` | Owner utilisation metrics | Owner |
| GET | `/admin/analytics/summary` | Platform summary | Administrator |

All user-specific queries must be scoped to the authenticated user's permissions.

## 8. AI assistant

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/ai/chat` | Submit assistant question |
| GET | `/ai/conversations` | List own conversations, if implemented |
| GET | `/ai/conversations/{id}` | Retrieve own conversation |
| DELETE | `/ai/conversations/{id}` | Delete own conversation, if implemented |
| POST | `/ai/search` | Natural-language equipment discovery, if implemented |

The AI service must use approved knowledge and validated application search. It must not execute arbitrary SQL or bypass access controls.

## 9. HTTP status guidance

| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Resource created |
| 204 | Success, no response body |
| 400 | Invalid request |
| 401 | Missing/invalid authentication |
| 403 | Authenticated user lacks permission |
| 404 | Resource not found or concealed |
| 409 | State conflict, e.g. booking overlap |
| 500 | Unexpected server error |

## 10. Verification checklist

Compare each route with actual `@RequestMapping` annotations; confirm DTO fields, role restrictions, ownership checks, pagination, and error format. Publish Swagger/OpenAPI URL only if it is actually configured.
