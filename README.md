# Clinic Appointment API
Document No. LabEx-CS-IT-IT_2344-03
Eff. Date 18-MAY-2025
Revision No. 00 Pages 10 of 13
Building a Clinic Appointment API
This project is a simple Clinic Appointment API built using FastAPI and Docker.
## Laboratory Context
This project was developed in an offline Windows 11 laboratory environment.
Python was not installed directly on the computer. The application was executed using Docker and
prebuilt Docker image named clinic-fastapi-base:1.0.
## Features
Create clinic appointments
- View all appointments
View one appointment
Update appointment details
- Cancel appointments
## Technologies Used
- Python
FastAPІ
Docker
Git
## How to Run
docker compose up --build
a
Open http://localhost:8000/docs.
## Authentication

This API uses bearer token authentication to protect appointment-related endpoints.

### Test Account

* Username: admin
* Password: clinic123

### Login Endpoint

Use the following endpoint to get an access token:

```http
POST /login
```

Example Response:

```json
{
  "access_token": "clinic-secret-token",
  "token_type": "bearer"
}
```

### Protected Endpoints

The following endpoints require authentication:

* GET /me
* GET /appointments
* GET /appointments/{appointment_id}
* POST /appointments
* PUT /appointments/{appointment_id}
* DELETE /appointments/{appointment_id}

To access these endpoints, click the **Authorize** button in Swagger UI and enter the token returned by the login endpoint.

### Educational Limitation

This authentication method is intended for educational purposes only. It uses a fixed username, password, and token. In a real-world application, secure password hashing, database-backed users, token expiration, HTTPS, and proper access control should be implemented.
