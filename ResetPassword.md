# POST /resetpassword

> Reset a user's password using the reset token received via email.

---

## Endpoint

```
POST /resetpassword
```

## Authentication

None required. The `token` parameter serves as proof of identity.

---

## Request

### Headers

| Header | Value | Required |
|--------|-------|:--------:|
| `Content-Type` | `application/x-www-form-urlencoded` | Yes |

### Body Parameters

| Parameter | Type | Required | Constraints | Description |
|-----------|------|:--------:|-------------|-------------|
| `token` | `string` | Yes | 64-char hex string | Reset token from email |
| `password` | `string` | Yes | Min 6 characters | New password |

---

## Response

### ✅ Success — `200 OK`

```json
{
  "status": "SUCCESS",
  "msg": "Password reset successfully! You can now log in with your new password.",
  "username": "johndoe",
  "email": "john@example.com"
}
```

---

### ❌ Error Responses

#### Missing Parameters — `400`

```json
{
  "status": "FAILED",
  "msg": "POST parameters required: \"token\", \"password\""
}
```

#### Password Too Short — `400`

```json
{
  "status": "FAILED",
  "error": "Password must be at least 6 characters"
}
```

#### Invalid Token — `400`

```json
{
  "status": "FAILED",
  "error": "Invalid reset token"
}
```

#### Expired Token — `400`

```json
{
  "status": "FAILED",
  "error": "Reset token has expired. Please request a new one."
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
curl -X POST https://your-domain.com/api/resetpassword \
  -d "token=a1b2c3d4e5f6...&password=newSecureP@ss123"
```

### JavaScript (fetch)

```javascript
const resetPassword = async (token, newPassword) => {
  const response = await fetch('https://your-domain.com/api/resetpassword', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
    },
    body: new URLSearchParams({ token, password: newPassword }),
  });

  const data = await response.json();

  if (data.status === 'SUCCESS') {
    console.log('Password reset! Log in with your new password.');
    // Redirect to login
    window.location.href = '/login';
  } else {
    console.error('Reset failed:', data.error);
  }

  return data;
};
```

### React Native

```javascript
const resetPassword = async (token, newPassword) => {
  const { data } = await axios.post(
    'https://your-domain.com/api/resetpassword',
    qs.stringify({ token, password: newPassword }),
    { headers: { 'Content-Type': 'application/x-www-form-urlencoded' } }
  );

  if (data.status === 'SUCCESS') {
    Alert.alert('Success', 'Password reset! Please log in.');
    navigation.navigate('Login');
  }

  return data;
};
```

---

## What Happens Internally

1. Validates `token` is non-empty
2. Validates new `password` is at least 6 characters
3. Queries `users` table: `WHERE reset_token = ?`
4. If user not found → `"Invalid reset token"`
5. Checks `reset_token_expires_at` against current time
6. If expired → `"Reset token has expired"`
7. Hashes new password with bcrypt
8. Updates user: `SET password = ?, reset_token = NULL, reset_token_expires_at = NULL`
9. Returns success with username and email

---

## Important Behaviors

- After password reset, the `reset_token` is set to `NULL` — it **cannot be reused**
- Existing sessions are **NOT invalidated** — the user stays logged in on other devices
- The new password is hashed with bcrypt at the configured `BCRYPT_COST`
- Token expires **1 hour** after creation

---

## Complete Password Reset Flow

```
  ┌─────────────────────────────────┐
  │ User clicks "Forgot Password"   │
  └───────────────┬─────────────────┘
                  ▼
  POST /requestpasswordreset { email }
                  │
                  ▼
  ┌─────────────────────────────────┐
  │ Email with reset token arrives  │
  └───────────────┬─────────────────┘
                  ▼
  ┌─────────────────────────────────┐
  │ User enters token + new password│
  └───────────────┬─────────────────┘
                  ▼
  POST /resetpassword { token, password }
                  │
                  ▼
  ┌─────────────────────────────────┐
  │ Password updated — login again  │
  └─────────────────────────────────┘
```

---

*See also: [Request Password Reset](RequestPasswordReset.md) · [Login](Login.md)*
