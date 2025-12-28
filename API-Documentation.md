This is the FastAPI backend of the **Uniclare Client**.
It provides endpoints for authentication, student profiles, results, timetables, and notifications.

The API wraps Uniclare’s internal services and exposes a clean, versioned REST interface for client usage.

---

## API Access

Once the client is running, the API can be accessed at:

* **API Base URL:** `http://localhost:8000/api`
* **Swagger UI / API Docs:** `http://localhost:8000/docs`
* **OpenAPI Spec:** `/openapi.json`

---

## Endpoints Overview

### 1. System

* **GET `/api/v1/`** – Root endpoint with basic API info
* **GET `/api/v1/health`** – Health check

---

### 2. Authentication

* **POST `/api/v1/auth/login`** – Authenticate student using phone number and password
* **GET `/api/v1/auth/validate-session`** – Validate current PHP session ID
* **POST `/api/v1/auth/logout`** – Logout current session

#### Password Management

* **POST `/api/v1/auth/password-reset/send-otp`** – Send password reset OTP to registered mobile number
* **POST `/api/v1/auth/password-reset/confirm`** – Confirm password reset using OTP
* **POST `/api/v1/auth/password-check`** – Verify current password
* **POST `/api/v1/auth/password-update`** – Update account password

---

### 3. Profile

* **GET `/api/v1/profile`** – Fetch full student profile
* **GET `/api/v1/profile/editable`** – Fetch editable profile fields
* **PATCH `/api/v1/profile/edit`** – Update editable profile fields

---

### 4. Results

* **GET `/api/v1/results`** – Fetch summary list of all exam results
* **GET `/api/v1/results/{exam_code}`** – Fetch detailed result for a specific exam
* **GET `/api/v1/results/{exam_code}/detailed`** – Fetch very detailed exam result data

---

### 5. Timetable

* **GET `/api/v1/timetable/practical`** – Fetch practical timetable

---

### 6. Notifications

* **GET `/api/v1/notification`** – Fetch student notifications

---

## Notes

* Sessions are persisted locally after successful login.
* Network-layer caching is used to reduce repeated upstream calls.
* All endpoints return structured JSON responses containing:

  * `status`
  * `data`
  * `error` (if applicable)
* This is an **unofficial API** and behavior may change if upstream services change.
