# Crowd-Source

Crowd-Source is a civic issue reporting platform built as a small monorepo:

- `Crowd-Source/` contains a Spring Boot backend API
- `Flutter_FrontEnd/crowd_source_civic_app/` contains a Flutter client

The project lets users register, log in, submit civic complaints, and view complaint data through a mobile-friendly interface backed by PostgreSQL and JWT authentication.

## Repository Layout

```text
.
|-- Crowd-Source/
|   |-- pom.xml
|   `-- src/
|       |-- main/java/com/sih/crowdsource/
|       `-- main/resources/application.properties
`-- Flutter_FrontEnd/
    `-- crowd_source_civic_app/
        |-- lib/
        |   |-- pages/
        |   |-- services/
        |   `-- Data/
        `-- pubspec.yaml
```

## Features

- User registration and JWT-based login
- Complaint submission with title, description, location, and department
- Complaint status tracking with `OPEN`, `IN_PROGRESS`, `RESOLVED`, and `REJECTED`
- Department listing and creation
- Complaint listing for all complaints and the current user's complaints
- Seeded roles and sample departments on backend startup
- Flutter screens for home, map, reporting, messages, and profile
- Swagger/OpenAPI documentation for the backend

## Tech Stack

### Backend

- Java 21
- Spring Boot 3
- Spring Security
- Spring Data JPA
- PostgreSQL
- JWT (`jjwt`)
- springdoc OpenAPI / Swagger UI

### Frontend

- Flutter
- Dart
- `http`
- `geolocator`
- `shared_preferences`
- `image_picker`
- `record`
- `permission_handler`

## Prerequisites

- Java 21
- PostgreSQL running locally
- Flutter SDK compatible with Dart `3.10.x`
- A device, emulator, or desktop target for Flutter

## Backend Setup

1. Create a PostgreSQL database named `Crowdsource`.

```sql
CREATE DATABASE "Crowdsource";
```

2. Review and update the database settings in [application.properties](./Crowd-Source/src/main/resources/application.properties).

The current local configuration points to:

- Host: `localhost`
- Port: `5432`
- Database: `Crowdsource`
- Username: `postgres`

3. Start the backend from the Spring Boot project directory.

```powershell
cd .\Crowd-Source
.\mvnw.cmd spring-boot:run
```

4. The API will start on `http://127.0.0.1:8080`.

5. Swagger UI will be available at:

- `http://127.0.0.1:8080/swagger-ui/index.html`
- `http://127.0.0.1:8080/swagger-ui.html`

### Backend Startup Seed Data

On startup, the backend initializes the following roles if they do not exist:

- `ROLE_USER`
- `ROLE_ADMIN`
- `ROLE_DEPARTMENT`

It also creates sample departments when the department table is empty:

- Public Works
- Health Services
- Transportation
- Utilities
- Environment

## Frontend Setup

1. Open a new terminal and move into the Flutter app directory.

```powershell
cd .\Flutter_FrontEnd\crowd_source_civic_app
flutter pub get
flutter run
```

2. The frontend API base URL is already configured in [api_service.dart](./Flutter_FrontEnd/crowd_source_civic_app/lib/services/api_service.dart):

- Android emulator: `http://10.0.2.2:8080/api`
- Desktop / Web: `http://127.0.0.1:8080/api`

## API Overview

All endpoints except login, registration, and Swagger docs require a Bearer token.

| Method | Endpoint | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/users/register` | No | Register a new user |
| `POST` | `/api/auth/login` | No | Authenticate and receive a JWT |
| `GET` | `/api/users/{id}` | Yes | Fetch a user by ID |
| `GET` | `/api/users` | Yes | Fetch all users |
| `POST` | `/api/complaints` | Yes | Create a complaint |
| `GET` | `/api/complaints` | Yes | Fetch all complaints |
| `GET` | `/api/complaints/my` | Yes | Fetch complaints for the logged-in user |
| `PUT` | `/api/complaints/{id}/status` | Yes | Update complaint status |
| `GET` | `/api/departments` | Yes | Fetch all departments |
| `POST` | `/api/departments` | Yes | Create a department |

## Development Notes

- CORS is enabled for `http://localhost:*` and `http://127.0.0.1:*`.
- The current Flutter complaint submission flow sends complaint details, location, and department data to the backend.
- The Flutter codebase also contains helper services for image and audio capture that are not yet part of the backend complaint submission flow.
- The checked-in backend config currently contains a plain-text local database password. Replace it with your own local value or an environment-based configuration before sharing or deploying the project.

## Running Tests

### Backend

```powershell
cd .\Crowd-Source
.\mvnw.cmd test
```

### Frontend

```powershell
cd .\Flutter_FrontEnd\crowd_source_civic_app
flutter test
```
