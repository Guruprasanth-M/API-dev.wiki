# POST /verify

> Verify a user's email address using the verification token sent to their email.

---

## Endpoint

```
POST /verify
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
| `token` | `string` | Yes | 64-char verification token from the email |

> This token is generated on signup and sent to the user's email address. It can also be resent via `/resendverification`.

---

## Response

### ✅ Success — `200 OK`

**Email verified for the first time:**

```json
{
  "status": "SUCCESS",
  "msg": "Email verified successfully! You can now log in.",
  "username": "johndoe",
  "email": "john@example.com"
}
```

**Already verified:**

```json
{
  "status": "SUCCESS",
  "msg": "Email already verified",
  "already_verified": true
}
```

---

### ❌ Error Responses

#### Missing Token — `400`

```json
{
  "status": "FAILED",
  "error": "POST parameter required: \"token\""
}
```

#### Invalid Token — `400`

```json
{
  "status": "FAILED",
  "error": "Invalid verification token"
}
```

#### Expired Token — `400`

```json
{
  "status": "FAILED",
  "error": "Verification token has expired. Please request a new one."
}
```

---

## Examples

### cURL

```bash
curl -X POST https://your-domain.com/api/verify \
  -d "token=a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2"
```

### JavaScript (fetch)

```javascript
const verifyEmail = async (token) => {
  const response = await fetch('https://your-domain.com/api/verify', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
    },
    body: new URLSearchParams({ token }),
  });

  const data = await response.json();

  if (data.status === 'SUCCESS') {
    if (data.already_verified) {
      console.log('Email was already verified');
    } else {
      console.log('Email verified! You can now log in.');
    }
  } else {
    console.error('Verification failed:', data.error);
  }

  return data;
};
```

### React Native

```javascript
const verifyEmail = async (token) => {
  const { data } = await axios.post(
    'https://your-domain.com/api/verify',
    qs.stringify({ token }),
    { headers: { 'Content-Type': 'application/x-www-form-urlencoded' } }
  );

  if (data.status === 'SUCCESS' && !data.already_verified) {
    // Navigate to login screen
    navigation.navigate('Login', { 
      message: 'Email verified! Please log in.' 
    });
  }

  return data;
};
```

---

## What Happens Internally

1. Checks that `token` parameter is non-empty
2. Queries `users` table: `WHERE verification_token = ?`
3. If user not found → `"Invalid verification token"`
4. If `verified = 1` already → returns `"Email already verified"`
5. Checks `token_expires_at` against current time
6. If expired → `"Verification token has expired"`
7. Updates user: `SET verified = 1, verification_token = NULL, token_expires_at = NULL`
8. Returns success with username and email

---

## Important Behaviors

- After verification, the `verification_token` is set to `NULL` (cannot be reused)
- Calling verify on an already-verified user returns success with `already_verified: true`
- Token expiry is configured via `VERIFICATION_TOKEN_EXPIRE` env var (default: 86400 seconds = 24 hours)
- This endpoint accepts GET or POST (no `requirePost()` guard) — the `token` can be passed as a query parameter too

---

## Next Step After Verification

→ [POST /login](Login.md)

If the token has expired, request a new one:

→ [POST /resendverification](ResendVerification.md)

---

*See also: [Signup](Signup.md) · [Resend Verification](ResendVerification.md) · [Login](Login.md)*
