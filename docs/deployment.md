# RentBridge — Local Setup and Deployment Guide

## 1. Purpose

This guide describes the general setup process. Exact commands, environment variable names, module paths, and hosting providers must be aligned with the current repository.

## 2. Prerequisites

- Git
- Java JDK compatible with the project's Spring Boot version
- Maven or the repository's Maven Wrapper
- Node.js and npm compatible with the React project
- IDE such as IntelliJ IDEA or VS Code
- Access to the Supabase project
- Postman or another API client

## 3. Clone repository

```bash
git clone <repository-url>
cd <repository-folder>
```

Replace placeholders with the actual repository URL and directory.

## 4. Supabase setup

1. Obtain access to the project Supabase environment.
2. Identify PostgreSQL connection details.
3. Create required Storage buckets.
4. Decide which buckets must be private.
5. Configure Storage policies.
6. Keep database passwords and service-role keys out of source control.

The Spring Boot backend should access privileged resources. Do not expose the Supabase service-role key in React variables.

## 5. Backend configuration

Use the exact configuration keys expected by the application's `application.yml` and configuration classes. Illustrative environment variables:

```properties
SPRING_DATASOURCE_URL=jdbc:postgresql://<host>:5432/<database>
SPRING_DATASOURCE_USERNAME=<database-user>
SPRING_DATASOURCE_PASSWORD=<database-password>
JWT_SECRET=<long-random-secret>
JWT_EXPIRATION=<configured-duration>
SUPABASE_URL=<supabase-project-url>
SUPABASE_SERVICE_ROLE_KEY=<backend-only-secret>
```

These are examples, not guaranteed variable names for the current source code. Never commit secrets.

### Start backend

If Maven Wrapper is present:

```bash
./mvnw spring-boot:run
```

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

Use the actual backend module directory and build scripts.

## 6. Frontend configuration

Set the API base URL using the environment-variable convention supported by the React build tool. Example for Vite:

```env
VITE_API_BASE_URL=http://localhost:8080/api/v1
```

Create React App and other build systems use different variable conventions. Only non-secret configuration belongs in browser variables.

Install and start:

```bash
npm install
npm run dev
```

Use the scripts present in `package.json`.

## 7. Local verification

1. Confirm backend starts.
2. Confirm database connectivity.
3. Confirm schema migrations/setup complete.
4. Confirm frontend starts.
5. Confirm frontend API URL points to backend.
6. Test login and a protected endpoint.
7. Test equipment search/listing.
8. Test booking validation.
9. Test file upload and access permissions.
10. Review browser console and backend logs.

## 8. Deployment checklist

### Backend
- Deploy Spring Boot application to selected host.
- Configure secrets through the host's secret manager.
- Configure production database connectivity and SSL.
- Restrict CORS to intended frontend origins.
- Enable HTTPS.
- Configure health checks and safe logging.
- Apply schema migrations safely.

### Frontend
- Run the production build command from `package.json`.
- Configure production API base URL.
- Deploy frontend to selected hosting provider.
- Configure SPA route fallback if required.
- Verify HTTPS and allowed origin.

### Supabase
- Review database roles and permissions.
- Review Storage bucket policies.
- Restrict private evidence and verification documents.
- Configure backups appropriate to project needs.
- Rotate credentials if exposed.

## 9. Troubleshooting

| Issue | Checks |
|---|---|
| Backend cannot connect to PostgreSQL | JDBC URL, credentials, network, SSL, database status |
| CORS error | Backend allowed origins and methods |
| 401 response | Token presence, signature, expiry, Authorization header |
| 403 response | Role and ownership permissions |
| Upload failure | Bucket, path, file size/type limits, Storage policy |
| Wrong API URL | Frontend environment variable and build configuration |
| Migration failure | Migration order, SQL, database permissions, schema state |

## 10. Deployment record

| Item | Actual value |
|---|---|
| Repository URL | Add URL |
| Frontend host and URL | Add after deployment |
| Backend host and URL | Add after deployment |
| API base URL | Add after deployment |
| Swagger/OpenAPI URL | Add only if enabled |
| Deployment date | Add after deployment |
