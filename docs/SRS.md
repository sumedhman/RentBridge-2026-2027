# Software Requirements Specification (SRS)

## 1. Introduction

### 1.1 Purpose
This document defines the functional and non-functional requirements for RentBridge, a P2P and B2B equipment rental marketplace. It is a shared reference for the project team, mentor, developers, and testers.

### 1.2 Scope
RentBridge is intended to let equipment owners publish equipment for rental and allow individuals or businesses to discover and request it. The scope includes listing management, search and comparison, date-based booking, digital handover records, B2B quotations, trust and verification, notifications, owner analytics, and an AI Rental Assistant.

### 1.3 Intended users
- Individual renters
- Equipment owners
- Business customers
- Equipment suppliers
- Platform administrators

### 1.4 Terms
| Term | Meaning |
|---|---|
| P2P | Peer-to-peer rental between individual users |
| B2B | Business-to-business rental workflow |
| Listing | Equipment item published for rental |
| Booking | Request/reservation for a defined rental period |
| Handover inspection | Record of equipment condition at pickup or return |
| JWT | JSON Web Token used for authenticated API access |
| RAG | Retrieval-Augmented Generation; grounding generated answers in retrieved information |

## 2. Overall description

### 2.1 Product perspective
The React.js frontend communicates with a Java Spring Boot REST backend. Spring Security and JWT protect authenticated operations. Supabase PostgreSQL stores relational data, while Supabase Storage stores uploaded files.

### 2.2 User classes
| User | Access needs |
|---|---|
| Renter | Search, compare, manage own bookings, view own notifications |
| Owner | Manage own listings and rental activity |
| Business member | Manage permitted business requests and quotations |
| Supplier | View relevant requests and submit quotations |
| Administrator | Perform authorised administrative functions |

### 2.3 Constraints and assumptions
- The backend is authoritative for business rules and protected data.
- Privileged database and Storage credentials must never be exposed in the React bundle.
- Access is controlled by authentication, role, and resource ownership.
- Availability and booking decisions must use current backend/database data.
- AI must not invent live prices, availability, or booking status.
- An internal deposit record alone must not be described as escrow; escrow depends on a supported provider arrangement.

## 3. Functional requirements

| ID | Requirement | Description |
|---|---|---|
| FR-01 | Registration | User can create an account using supported fields. |
| FR-02 | Sign in | Registered user can authenticate with valid credentials. |
| FR-03 | Profile | User can view and update permitted profile fields. |
| FR-04 | Role-based access | Backend enforces role and resource-level permissions. |
| FR-05 | Equipment listing | Owner can create and manage own listings. |
| FR-06 | Listing images | Authorised owner can upload listing images. |
| FR-07 | Search | User can search and filter equipment. |
| FR-08 | Comparison | User can compare selected listings. |
| FR-09 | Availability | System checks dates against existing bookings. |
| FR-10 | Booking | Authenticated renter can submit a booking request. |
| FR-11 | Booking history | User can view bookings where they are an authorised participant. |
| FR-12 | Inspection | Booking participant can create pickup/return inspection records. |
| FR-13 | Evidence | Participant can attach evidence images to an inspection. |
| FR-14 | Business profile | Authorised user can create/manage a business profile. |
| FR-15 | B2B request | Business member can submit a bulk rental requirement. |
| FR-16 | Supplier quote | Eligible supplier can submit a quotation. |
| FR-17 | Quote decision | Authorised business member can accept/reject a valid quote. |
| FR-18 | Verification | Platform can record and display permitted verification status. |
| FR-19 | Reviews | Eligible user can review a qualifying completed rental. |
| FR-20 | Notifications | User can retrieve and mark own notifications as read. |
| FR-21 | Owner analytics | Owner can view own rental and utilisation metrics. |
| FR-22 | AI assistant | User can ask platform questions and receive grounded answers. |

## 4. Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Security | Protected endpoints require valid authentication. |
| NFR-02 | Authorisation | Users cannot access resources outside their permissions. |
| NFR-03 | Confidentiality | Private verification and inspection files are not publicly exposed. |
| NFR-04 | Integrity | Booking and quotation state changes preserve consistency. |
| NFR-05 | Concurrency | Conflicting bookings cannot both be confirmed. |
| NFR-06 | Maintainability | Backend separates controllers, services, repositories, models, and DTOs. |
| NFR-07 | Usability | Forms and validation messages are clear. |
| NFR-08 | Performance | Search is paginated and supported by suitable indexes. |
| NFR-09 | Compatibility | Web interface supports modern browsers. |
| NFR-10 | Auditability | Important state changes can be traced. |

## 5. External interfaces

- **User interface:** sign-in, search, listing details, comparison, dashboards, booking, inspections, B2B quotations, notifications, AI assistant.
- **Software interface:** React communicates with Spring Boot using REST/JSON; Spring Boot connects to Supabase PostgreSQL and Storage.
- **Communication:** HTTPS in deployed environments; Bearer JWT for protected APIs.

## 6. Core use cases

### UC-01: Sign in
**Actor:** Registered user  
**Precondition:** Account exists.  
**Flow:** User enters credentials → React sends login request → backend verifies credentials → backend returns configured authentication response/token → frontend uses token for protected requests.  
**Alternative:** Invalid credentials are rejected with a safe error.

### UC-02: Publish equipment
**Actor:** Owner  
**Precondition:** Owner is authenticated.  
**Flow:** Owner enters listing details → frontend submits request → backend validates owner and fields → listing is saved → images are uploaded to Storage and associated with the listing.

### UC-03: Request booking
**Actor:** Renter  
**Precondition:** Renter is authenticated and listing is eligible.  
**Flow:** Renter selects equipment/dates → backend validates dates and listing → checks conflicts safely → calculates amount server-side → persists booking → returns booking state.

### UC-04: Submit B2B requirement
**Actor:** Business member  
**Precondition:** User has appropriate business permission.  
**Flow:** Member enters requirements/quantities → backend checks membership → saves request → eligible suppliers submit quotes → business member reviews and decides.

## 7. Acceptance criteria

- Valid users can authenticate.
- Protected endpoints reject missing or invalid authentication.
- Owners cannot modify another owner's listing.
- Search results come from current application data.
- Invalid booking dates are rejected.
- Conflicting bookings cannot both become confirmed.
- Inspection records are linked to the correct booking and authorised actor.
- Quote actions enforce membership, status, and expiry.
- Notifications and analytics are user-scoped.
- AI does not fabricate live transactional information or reveal private data.

## 8. Items to confirm against source code

Confirm exact registration fields, role names, booking lifecycle, payment-provider scope, Storage bucket policies, AI provider, and implemented routes before approving this as the final as-built SRS.
