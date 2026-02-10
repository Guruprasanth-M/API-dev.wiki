# Error Handling

> Comprehensive guide to all error responses returned by the API.

---

## Error Response Structure

All error responses follow a consistent JSON format:

```json
{
  "status": "FAILED",
  "error": "Human-readable error message"
}
```

Or for authorization errors:

```json
{
  "status": "UNAUTHORIZED",
  "msg": "Human-readable error message"
}
```

---

## HTTP Status Codes

| Code | Status Text | Description |
|------|------------|-------------|
| `200` | OK | Request succeeded |
| `201` | Created | Resource created (signup) |
| `400` | Bad Request | Validation error, missing parameters, invalid input |
| `401` | Unauthorized | Authentication failed — missing, invalid, or expired token |
| `403` | Forbidden | Authenticated but email not verified |
| `404` | Not Found | Endpoint not found / User not found |
| `405` | Method Not Allowed | Used GET/PUT/DELETE on a POST-only endpoint |
| `503` | Service Unavailable | Database connection failed |

---

## Common Errors by Category

### Method Errors

**Using wrong HTTP method (e.g., GET instead of POST)**

```
HTTP/1.1 405 Method Not Allowed
```
```json
{
  "status": "FAILED",
  "msg": "Only POST method allowed"
}
```

---

### Parameter Errors

**Missing required parameters**

```
HTTP/1.1 400 Bad Request
```
```json
{
  "status": "FAILED",
  "msg": "POST parameters required: \"username\", \"password\""
}
```

---

### Validation Errors

**Username too short/long**
```json
{
  "status": "FAILED",
  "error": "Username must be 3-50 characters"
}
```

**Username invalid characters**
```json
{
  "status": "FAILED",
  "error": "Username can only contain letters, numbers, and underscores"
}
```

**Invalid email**
```json
{
  "status": "FAILED",
  "error": "Invalid email format"
}
```

**Password too short**
```json
{
  "status": "FAILED",
  "error": "Password must be at least 6 characters"
}
```

**Invalid phone number**
```json
{
  "status": "FAILED",
  "error": "Phone must be 10 digits"
}
```

---

### Authentication Errors

**Missing Bearer token on protected endpoint**
```
HTTP/1.1 401 Unauthorized
```
```json
{
  "status": "UNAUTHORIZED",
  "msg": "Authorization header required: Bearer <access_token>"
}
```

**Invalid or expired access token**
```
HTTP/1.1 401 Unauthorized
```
```json
{
  "status": "UNAUTHORIZED",
  "msg": "Invalid or expired access token"
}
```

**Invalid login credentials**
```
HTTP/1.1 401 Unauthorized
```
```json
{
  "status": "FAILED",
  "error": "Invalid username or email"
}
```

```json
{
  "status": "FAILED",
  "error": "Invalid password"
}
```

---

### Authorization Errors

**Email not verified (on protected routes)**
```
HTTP/1.1 403 Forbidden
```
```json
{
  "status": "FAILED",
  "error": "Please verify your email first",
  "verified": false
}
```

**Email not verified (on login)**
```
HTTP/1.1 401 Unauthorized
```
```json
{
  "status": "FAILED",
  "error": "Please verify your email before logging in. Check your inbox for the verification link.",
  "verified": false
}
```

---

### Duplicate / Conflict Errors

**Username already taken**
```json
{
  "status": "FAILED",
  "error": "Username already exists"
}
```

**Email already registered**
```json
{
  "status": "FAILED",
  "error": "Email already registered"
}
```

---

### Token Errors

**Invalid verification token**
```json
{
  "status": "FAILED",
  "error": "Invalid verification token"
}
```

**Expired verification token**
```json
{
  "status": "FAILED",
  "error": "Verification token has expired. Please request a new one."
}
```

**Invalid refresh token**
```json
{
  "status": "FAILED",
  "error": "Invalid or expired refresh token"
}
```

**Invalid/expired reset token**
```json
{
  "status": "FAILED",
  "error": "Invalid reset token"
}
```

```json
{
  "status": "FAILED",
  "error": "Reset token has expired. Please request a new one."
}
```

---

### User Lookup Errors

**User not found**
```json
{
  "status": "FAILED",
  "error": "User not found"
}
```

**Email not found**
```json
{
  "status": "FAILED",
  "error": "Email not found"
}
```

---

### Server Errors

**Database connection failure**
```
HTTP/1.1 503 Service Unavailable
```
```json
{
  "status": "DATABASE_ERROR",
  "msg": "Database connection failed. Service temporarily unavailable.",
  "code": "DB_CONNECTION_FAILED"
}
```

**Endpoint not found**
```
HTTP/1.1 404 Not Found
```
```json
{
  "status": "FAILED",
  "msg": "Controller not found"
}
```

---

## Handling Errors in Your Client

### JavaScript / React Native Example

```javascript
const callApi = async (endpoint, body = {}, token = null) => {
  const headers = {
    'Content-Type': 'application/x-www-form-urlencoded',
  };

  if (token) {
    headers['Authorization'] = `Bearer ${token}`;
  }

  const response = await fetch(`https://your-domain.com/api/${endpoint}`, {
    method: 'POST',
    headers,
    body: new URLSearchParams(body).toString(),
  });

  const data = await response.json();

  if (data.status === 'FAILED' || data.status === 'UNAUTHORIZED') {
    // Handle specific error cases
    if (response.status === 401) {
      // Token expired — try refresh
      await refreshAccessToken();
    } else if (response.status === 403) {
      // Email not verified
      navigateToVerificationScreen();
    } else {
      // Show error to user
      showError(data.error || data.msg);
    }
    return null;
  }

  return data;
};
```

---

*See also: [Authentication Overview](Authentication-Overview.md) · [Home](Home.md)*
