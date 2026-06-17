
## API Documentation

API endpoint reference for the Unofficial Uniclare Client. This API provides authentication, profile, results, and notification services through a versioned REST interface.

### API Access

- **API Base URL:** `http://localhost:8000/api/v1`
- **Swagger UI:** `http://localhost:8000/docs`
- **OpenAPI Spec:** `/openapi.json`

### Endpoints

#### System
- `GET /api/v1/` — API information
- `GET /api/v1/health` — Health check

#### Authentication
- `POST /api/v1/auth/login` — Student login
- `POST /api/v1/auth/logout` — End session
- `POST /api/v1/auth/send-otp` — Send password reset OTP
- `POST /api/v1/auth/reset-password` — Reset password

#### Profile
- `GET /api/v1/user` — Fetch student profile
- `PATCH /api/v1/user/change-password` — Change password

#### Results
- `GET /api/v1/result` — Fetch all exam results
- `GET /api/v1/result/{exam_no}` — Fetch detailed exam result

#### Notifications
- `GET /api/v1/notification` — Fetch notifications

### Notes

- Uses Bearer token authentication.
- Authenticated requests require:
```

Authorization: Bearer {session_id}

```
- Includes network error handling and recovery.
- Unofficial API; upstream changes may affect availability.