# RentBridge — Test Cases

## 1. Purpose

This document defines test scenarios for the RentBridge frontend, Spring Boot backend, database integration, authentication, and major business workflows.

> Expected results below are test specifications. Record actual results only after executing tests against the current build.

## 2. Testing levels

| Level | Purpose | Example |
|---|---|---|
| Unit | Test isolated methods/classes | Booking date validation |
| Integration | Test collaborating components | Controller, service, repository, PostgreSQL |
| Black-box | Test observable behaviour | Invalid login is rejected |
| White-box | Test internal branches | Expired quotation branch |
| Security | Test access boundaries | User cannot edit another owner's listing |
| End-to-end | Test complete journeys | Search through booking request |

## 3. Black-box functional tests

| ID | Scenario | Action/input | Expected result | Actual result | Status |
|---|---|---|---|---|---|
| BB-01 | Valid sign-in | Submit valid credentials | Authentication succeeds | To record | Not run |
| BB-02 | Invalid sign-in | Submit incorrect password | Authentication rejected safely | To record | Not run |
| BB-03 | Equipment search | Search valid keyword/category | Matching listings displayed | To record | Not run |
| BB-04 | Equipment details | Open existing listing | Correct details displayed | To record | Not run |
| BB-05 | Invalid booking dates | End date before/equal to start | Request rejected | To record | Not run |
| BB-06 | Booking overlap | Request overlapping blocking booking | Conflicting request rejected | To record | Not run |
| BB-07 | Valid booking | Submit valid eligible date range | Booking created in expected state | To record | Not run |
| BB-08 | Owner edits own listing | Update own listing | Permitted changes saved | To record | Not run |
| BB-09 | Cross-owner edit | Edit another owner's listing | Request denied | To record | Not run |
| BB-10 | Inspection creation | Participant submits inspection | Inspection saved | To record | Not run |
| BB-11 | Private evidence access | Unauthorised user requests evidence | Access denied | To record | Not run |
| BB-12 | B2B request | Business member submits requirement | Request saved | To record | Not run |
| BB-13 | Expired quote | Attempt to accept expired quote | Acceptance rejected | To record | Not run |
| BB-14 | Notification ownership | Request another user's notification | Access denied/concealed | To record | Not run |

## 4. White-box tests

| ID | Internal condition | Expected result | Actual result | Status |
|---|---|---|---|---|
| WB-01 | Booking service receives missing equipment ID | Validation fails before persistence | To record | Not run |
| WB-02 | Booking service receives invalid date range | Validation branch rejects request | To record | Not run |
| WB-03 | Self-rental attempted, if disallowed | Business rule rejects request | To record | Not run |
| WB-04 | Availability query detects overlap | Conflict path prevents confirmation | To record | Not run |
| WB-05 | JWT signature invalid | Security filter rejects request | To record | Not run |
| WB-06 | JWT expired | Security filter rejects request | To record | Not run |
| WB-07 | Quote validity timestamp is in past | Acceptance branch rejects request | To record | Not run |
| WB-08 | Business member lacks acceptance permission | Authorisation branch rejects request | To record | Not run |

## 5. Integration tests

- Database connection and schema migrations.
- JPA entity mappings and repository queries against PostgreSQL.
- Controller validation and error response mapping.
- Booking transaction rollback if a later operation fails.
- Storage upload integration and stored object path.
- Private Storage object access restrictions.
- Notification creation after relevant business events.

## 6. Concurrency tests

Submit two booking requests for the same equipment with overlapping dates at nearly the same time.

**Expected:** Both conflicting requests must not be confirmed. A database constraint or transaction-safe concurrency strategy should allow one operation and reject or safely transition the other.

Test duplicate retries of booking and quote acceptance. Use idempotency or equivalent protection where repeated submissions could create duplicate effects.

## 7. Security tests

- Missing JWT on protected endpoint.
- Malformed JWT.
- Expired JWT.
- Invalid JWT signature.
- Renter attempts owner-only operation.
- Owner attempts to edit another owner's listing.
- User attempts to access another user's booking.
- Business member attempts an action outside their permission.
- Unauthorised access to private evidence.
- CORS request from an unapproved origin.

## 8. AI assistant evaluation

If the assistant is enabled, test:
- Questions answerable from approved project documentation.
- Equipment discovery requiring actual search results.
- Questions with no answer in the knowledge base.
- Prompt-injection attempts.
- Requests for another user's private booking data.
- Requests to invent current prices or availability.

**Expected:** Answers are grounded in approved data, respect user permissions, and state when information is unavailable. The assistant must not invent live transactional facts.

## 9. Execution record

| Build/version | Tester | Date | Environment | Notes |
|---|---|---|---|---|
| To be filled | To be filled | To be filled | Local/staging | To be filled |

## 10. Exit criteria

- Critical authentication and authorisation tests pass.
- Listing and search flows work.
- Booking date and concurrency tests pass.
- Inspection and file access rules are verified.
- B2B quote permission and expiry checks pass.
- No unresolved critical defects remain.
- Actual test evidence is recorded.
