# POST /requestpasswordreset

> Request a password reset token. Sends a reset link/token to the user's email.

---

## Endpoint

```
POST /requestpasswordreset
```

## Authentication

None required.

---

## Request

### Headers

| Header | Value | Required |
|--------|-------|:--------:|
| `Content-Type` | `application/x-www-form-urlencoded` | Yes |

### Body Parameters

| Parameter | Type | Required | Description |
|-----------|------|:--------:|-------------|
| `email` | `string` | Yes | The email address of the account |

---

## Response

### ✅ Success — `200 OK`

```json
{
  "status": "SUCCESS",
  "msg": "Password reset token sent to your email.",
  "token": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2",
  "email_sent": true,
  "expires_at": "2026-02-10 15:30:00"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | `"SUCCESS"` |
| `msg` | `string` | Confirmation message |
| `token` | `string` | 64-char reset token (also sent to email) |
| `email_sent` | `boolean` | Whether the email was successfully sent |
| `expires_at` | `string` | Token expiry timestamp (**1 hour** from now) |

> **Note:** The `token` is returned in the response body AND sent to the email. In production, you may want to remove it from the response body and only send it via email.

---

### ❌ Error Responses

#### Missing Email — `400`

```json
{
  "status": "FAILED",
  "msg": "POST parameters required: \"email\""
}
```

#### Invalid Email Format — `400`

```json
{
  "status": "FAILED",
  "error": "Valid email is required"
}
```

#### Email Not Found — `400`

```json
{
  "status": "FAILED",
  "error": "Email not found"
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

### cURL

```bash
curl -X POST https://your-domain.com/api/requestpasswordreset \
  -d "email=john@example.com"
```

### JavaScript (fetch)

```javascript
const requestPasswordReset = async (email) => {
  const response = await fetch('https://your-domain.com/api/requestpasswordreset', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
    },
    body: new URLSearchParams({ email }),
  });

  const data = await response.json();

  if (data.status === 'SUCCESS') {
    console.log('Reset email sent! Token expires at:', data.expires_at);
    // Navigate to "Enter reset token" screen
  } else {
    console.error('Error:', data.error);
  }

  return data;
};
```

### React Native

```javascript
const requestReset = async (email) => {
  const { data } = await axios.post(
    'https://your-domain.com/api/requestpasswordreset',
    qs.stringify({ email }),
    { headers: { 'Content-Type': 'application/x-www-form-urlencoded' } }
  );

  if (data.status === 'SUCCESS') {
    navigation.navigate('ResetPassword', { email });
  }

  return data;
};
```

---

## What Happens Internally

1. Validates email format
2. Queries `users` table by email
3. If user not found → error
4. Generates 64-char reset token via `random_bytes(32)`
5. Sets `reset_token` and `reset_token_expires_at` (1 hour) in users table
6. Sends password reset email with the token
7. Returns token, email status, and expiry

---

## Important Behaviors

- Reset token expires in **1 hour** (hardcoded to 3600 seconds)
- Requesting a new reset token **overwrites** the previous one (old token becomes invalid)
- The token is returned in the response body for development/testing — consider removing in production

---

## Password Reset Flow

```
1. User forgot password
        │
        ▼
2. POST /requestpasswordreset { email }
        │
        ▼
3. User receives email with reset token
        │
        ▼
4. POST /resetpassword { token, password }
        │
        ▼
5. Password updated — user can log in with new password
```

---

## Next Step

→ [POST /resetpassword](ResetPassword.md)

---

*See also: [Reset Password](ResetPassword.md) · [Login](Login.md)*
