# POST /userexists

> Check if a user exists by username, email, phone, or access token. Returns user profile data.

---

## Endpoint

```
POST /userexists
```

## Authentication

**Optional.** If a Bearer token is provided, look up user by token. Otherwise, search by username/email/phone.

---

## Request

### Headers

| Header | Value | Required |
|--------|-------|:--------:|
| `Content-Type` | `application/x-www-form-urlencoded` | Yes |
| `Authorization` | `Bearer <access_token>` | Optional |

### Body Parameters (when no Bearer token)

| Parameter | Type | Required | Description |
|-----------|------|:--------:|-------------|
| `username` | `string` | Optional* | Search by username |
| `email` | `string` | Optional* | Search by email |
| `phone` | `string` | Optional* | Search by phone number |

> *At least one parameter is required if no Bearer token is provided.

### Priority Order

The API checks parameters in this order and uses the **first non-empty** value:

1. `Bearer token` (from Authorization header)
2. `username` (from body)
3. `email` (from body)
4. `phone` (from body)

---

## Response

### ✅ Success — Single User Found — `200 OK`

```json
{
  "status": "SUCCESS",
  "user": {
    "id": 42,
    "username": "johndoe",
    "email": "john@example.com",
    "phone": "9876543210",
    "blocked": 0,
    "verified": 1,
    "created_at": "2026-02-01 10:00:00"
  },
  "access_token": "a1b2c3d4e5f6...",
  "refresh_token": "f6e5d4c3b2a1...",
  "expires_at": "2026-02-10 20:00:00"
}
```

> **Note:** `access_token`, `refresh_token`, and `expires_at` are only included if the user has an active session.

### ✅ Success — Multiple Users by Phone — `200 OK`

When searching by phone and multiple users share the same phone:

```json
{
  "status": "SUCCESS",
  "count": 2,
  "users": [
    {
      "id": 42,
      "username": "johndoe",
      "email": "john@example.com",
      "phone": "9876543210",
      "blocked": 0,
      "verified": 1,
      "created_at": "2026-02-01 10:00:00"
    },
    {
      "id": 43,
      "username": "janedoe",
      "email": "jane@example.com",
      "phone": "9876543210",
      "blocked": 0,
      "verified": 1,
      "created_at": "2026-02-02 11:00:00"
    }
  ]
}
```

---

### ❌ Error Responses

#### User Not Found — `404`

```json
{
  "status": "FAILED",
  "error": "User not found"
}
```

#### No Search Parameter — `404`

```json
{
  "status": "FAILED",
  "error": "POST parameter required: username, email, phone, access_token, or refresh_token"
}
```

#### Wrong HTTP Method — `405`

```json
{
  "status": "FAILED",
  "msg": "Only POST method allowed"
}
```

---

## Examples

### cURL — Search by Username

```bash
curl -X POST https://your-domain.com/api/userexists \
  -d "username=johndoe"
```

### cURL — Search by Email

```bash
curl -X POST https://your-domain.com/api/userexists \
  -d "email=john@example.com"
```

### cURL — Lookup by Bearer Token

```bash
curl -X POST https://your-domain.com/api/userexists \
  -H "Authorization: Bearer a1b2c3d4e5f6..."
```

### JavaScript (fetch)

```javascript
// Check if username is taken (useful for signup form)
const checkUsername = async (username) => {
  const response = await fetch('https://your-domain.com/api/userexists', {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({ username }),
  });

  const data = await response.json();
  return data.status === 'SUCCESS'; // true = username exists
};

// Get current user profile using stored token
const getCurrentUser = async () => {
  const token = localStorage.getItem('access_token');

  const response = await fetch('https://your-domain.com/api/userexists', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${token}`,
    },
  });

  const data = await response.json();

  if (data.status === 'SUCCESS') {
    return data.user;
  }
  return null;
};
```

---

## What Happens Internally

1. If Bearer token is present → lookup user by `access_token` in `sessions` table
2. Else if `username` provided → lookup by `username` in `users` table
3. Else if `email` provided → lookup by `email`
4. Else if `phone` provided → lookup by `phone` (can return multiple results)
5. For single-user results: also fetches active session tokens if they exist
6. Returns user profile (and session tokens if available)

---

## Use Cases

| Use Case | Parameters |
|----------|------------|
| Check username availability during signup | `username=desired_name` |
| Check email availability during signup | `email=desired@email.com` |
| Get current authenticated user profile | Bearer token |
| Search users by phone number | `phone=9876543210` |

---

## Important Behaviors

- **Does NOT require authentication** for public search (username/email/phone)
- **Session tokens are included** in the response if the user has an active session
- Phone search can return **multiple users** (phone is not unique)
- Returns user `blocked` and `verified` status — useful for client-side checks
- The `password` field is **never** returned in the response

---

*See also: [Is Logged In](IsLoggedIn.md) · [About](About.md) · [Signup](Signup.md)*
