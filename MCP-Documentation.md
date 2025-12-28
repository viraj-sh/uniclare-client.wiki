The MCP server included in the **UniClare Client** provides a **Model Context Protocol (MCP)** interface to interact with the UniClare (unofficial MYDY LMS) API programmatically.

It exposes backend operations as callable MCP tools that can be used by MCP-compatible clients such as VS Code extensions, automation agents, or AI assistants.

---

## MCP Server Access

Once the UniClare client is running, the MCP server is available at:

`http://localhost:8000/mcp`

---

## Configuring MCP Clients

To connect to the UniClare MCP server from a client (for example, VS Code), configure your MCP client as follows:

```json
{
  "servers": {
    "uniclare-client": {
      "type": "http",
      "url": "http://localhost:8000/mcp"
    }
  }
}
```

After saving the configuration, restart or reload your MCP client.
You can now invoke all UniClare MCP tools using natural language or direct tool calls.

For more information on MCP configuration, refer to the Official FastAPI-MCP Documentation.

---

## Available Tools

The UniClare MCP server exposes the following tools:

| Tool Name | Description |
|-----------|-------------|
| `check_system_health` | Returns server health status and uptime. |
| `get_system_info` | Returns general system and API information. |
| `auth_login_post` | Authenticate a user using email or roll number and password. |
| `auth_validate_session_get` | Validate the current authentication session or token. |
| `auth_logout_post` | Logout the current user session. |
| `auth_send_password_reset_otp_post` | Send OTP for password reset. |
| `password_reset_confirm_post` | Confirm password reset using OTP. |
| `get_student_profile` | Fetch the logged-in student profile. |
| `get_editable_profile` | Retrieve editable profile fields. |
| `update_editable_profile_patch` | Update editable profile details. |
| `get_student_results` | Retrieve student exam results summary. |
| `fetchExamResult` | Fetch a specific exam result. |
| `get_detailed_exam_results` | Retrieve detailed exam-wise subject results. |
| `password_check_post` | Validate current password before update. |
| `password_update_endpoint` | Update the user password. |
| `get_notifications` | Fetch academic and system notifications. |
| `get_practical_timetable` | Retrieve the practical examination timetable. |

---

## Example MCP Prompts

Once connected, users can interact with UniClare through natural language prompts or explicit tool calls.

### Authentication and Session

*   **Log in**
    `"Log in to UniClare with email student@example.com and password mypassword."`
*   **Check login status**
    `"Am I currently logged in?"`
*   **Validate session**
    `"Validate my current login session."`
*   **Logout**
    `"Log me out of UniClare."`

### Profile Management

*   **View profile**
    `"Show my student profile."`
*   **View editable fields**
    `"What profile details can I edit?"`
*   **Update profile**
    `"Update my phone number and address in my profile."`

### Password and Security

*   **Send password reset OTP**
    `"Send a password reset OTP to my registered email."`
*   **Confirm password reset**
    `"Reset my password using OTP 123456."`
*   **Check current password**
    `"Verify my current password before updating."`
*   **Update password**
    `"Change my password to a new one."`

### Results and Academics

*   **View overall results**
    `"Show my exam results."`
*   **Fetch a specific exam result**
    `"Get my result for the latest semester exam."`
*   **Detailed results**
    `"Show detailed subject-wise marks for my exams."`

### Notifications

*   **View notifications**
    `"Show my latest academic notifications."`
*   **Check for new alerts**
    `"Do I have any new UniClare notifications?"`

### Practical Timetable

*   **View timetable**
    `"Show my practical exam timetable."`
*   **Upcoming practicals**
    `"What practical exams do I have scheduled?"`

### System and Health

*   **System information**
    `"Give me system information for the UniClare server."`
*   **Health check**
    `"Check the server health and uptime."`

---

## API Context (Reference)

UniClare MCP tools internally map to the **Unofficial MYDY LMS API v1**, including:

*   Authentication and profile endpoints
*   Academic data and exam results
*   Notifications and timetables
*   System health and validation endpoints

This abstraction allows structured, secure, and AI-friendly access without directly handling REST API calls.
