This is the FastAPI backend of the Uniclare Client. It provides endpoints for authentication, student profiles, results, and notifications.

The API wraps Uniclare's internal services and exposes a clean, versioned REST interface for client usage.

### API Access

**Base Information:**
- **Authentication:** Bearer token (obtained via login)
- **Swagger UI / API Docs:** `/docs`
- **OpenAPI Spec:** `/openapi.json`

---

### Endpoints Overview

#### 0. System

**GET /** – Root endpoint with basic API information

Response Body

```json
{
  "name": "uniclare-client-api",
  "version": "string",
  "docs_url": "https://github.com/viraj-sh/uniclare-client"
}
```

**GET /health** – Health check endpoint

Response Body

```json
{
  "status": "healthy"
}
```

---

#### 1. Authentication

**POST /auth/login** – Authenticate student using phone number and password

Request Parameters

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| mobile_no | string | Yes | Student mobile number |
| password | string | Yes | Student password |

Response Body

```json
{
  "session_id": "string",
  "msg": "string"
}
```

**Status Code:** 200

**Error Responses:** 400, 502, 504

---

**POST /auth/logout** – Logout current session

Headers

| Header | Value | Required |
|--------|-------|----------|
| Authorization | Bearer {session_id} | Yes |

**Status Code:** 204 (No Content)

**Error Responses:** 502, 504

---

**POST /auth/send-otp** – Send password reset OTP to registered mobile number

Request Parameters

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| mobile_no | string | Yes | Registered mobile number |

Response Body

```json
{
  // External API response
}
```

**Status Code:** 200

**Error Responses:** 502, 504

---

**POST /auth/reset-password** – Reset password using OTP

Request Parameters

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| mobile_no | string | Yes | Registered mobile number |
| otp | string | Yes | OTP sent to mobile |
| new_password | string | Yes | New password |

Response Body

```json
{
  // External API response
}
```

**Status Code:** 200

**Error Responses:** 502, 504

---

#### 2. User Profile

**GET /user** – Fetch full student profile

Headers

| Header | Value | Required |
|--------|-------|----------|
| Authorization | Bearer {session_id} | Yes |

Response Body

```json
{
  "full_name": "string",
  "fat_name": "string",
  "mot_name": "string",
  "degree": "string",
  "degree_code": "string",
  "college": "string",
  "college_code": "string",
  "photo": "string",
  "category": "string",
  "fee_type": "string",
  "reg_no": "string",
  "mob_no": "string",
  "email": "string",
  "parent_mob_no": "string"
}
```

**Status Code:** 200

**Error Responses:** 502, 504

---

**PATCH /user/change-password** – Change account password

Headers

| Header | Value | Required |
|--------|-------|----------|
| Authorization | Bearer {session_id} | Yes |

Request Parameters

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| current_password | string | Yes | Current password |
| new_password | string | Yes | New password |

Response Body

```json
{
  "status": "string",
  "msg": "string"
}
```

**Status Code:** 200

**Error Responses:** 400, 502, 504

---

#### 3. Results

**GET /result** – Fetch summary list of all exam results

Headers

| Header | Value | Required |
|--------|-------|----------|
| Authorization | Bearer {session_id} | Yes |

Response Body

```json
[
  {
    "year": "string",
    "exam_date": "string",
    "exam_name": "string",
    "result_date": "string",
    "rv_result_date": "string",
    "reg_no": "string",
    "mc_no": "string",
    "status": "string"
  }
]
```

**Status Code:** 200

**Error Responses:** 502, 504

---

**GET /api/v1/result/{exam_no}** -- Fetch detailed result for a specific exam

#### Headers

| Header | Value | Required |
|---|---|---|
| Authorization | Bearer {session_id} | Yes |

#### Path Parameters

| Param | Type | Required | Description |
|---|---|---|---|
| exam_no | string | Yes | Exam number/code |

#### Query Parameters

| Param | Type | Required | Description |
|---|---|---|---|
| reg_no | string | Yes | Registration number |

#### Response Body

```json
{
  "student_details": {
    "sem": "string | null",
    "full_sem": "string | null",
    "exam_date": "string | null",
    "exam_no": "string | null"
  },
  "result": {
    "result": "string | null",
    "cgpa": "string | null",
    "sgpa": "string | null",
    "percentage": "string | null"
  },
  "subjects": [
    {
      "id": "integer | null",
      "sub": "string | null",
      "exam_type": "string | null",
      "ese_marks": "string | null",
      "viva_marks": "string | null",
      "ia_marks": "string | null",
      "total_marks": "string | null",
      "credits": "string | null",
      "grade_points": "string | null",
      "credit_points": "string | null",
      "remarks": "string | null",
      "grade": "string | null"
    }
  ]
}
```

#### Status Code

- 200

#### Error Responses

- 500
- 502
- 504

---

#### 4. Notifications

**GET /notification** – Fetch student notifications

Headers

| Header | Value | Required |
|--------|-------|----------|
| Authorization | Bearer {session_id} | Yes |

Response Body

```json
[
  {
    "title": "string",
    "body": "string",
    "date": "string"
  }
]
```

**Status Code:** 200

**Error Responses:** 502, 504

---

### Response Format

All endpoints return a standard JSON structure or error responses with descriptive messages.

### Error Codes

| Status Code | Description |
|------------|-------------|
| 200 | Success |
| 204 | No Content (Logout) |
| 400 | Bad Request - Invalid parameters |
| 502 | Bad Gateway - Could not reach external API |
| 504 | Gateway Timeout - External API timed out |
| 500 | Internal Server Error - Unexpected error |

---

### Notes

- Sessions are persisted through Bearer token authentication after successful login
- All authenticated endpoints require `Authorization: Bearer {session_id}` header
- The session_id is obtained from the PHPSESSID cookie returned during login
- Network-layer error handling with timeouts and network error recovery
- This is an unofficial API and behavior may change if upstream services change