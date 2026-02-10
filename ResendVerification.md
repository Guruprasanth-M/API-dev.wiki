# POST /resendverification

> Resend the email verification link to a user who hasn't verified their email yet.

---

## Endpoint

```
POST /resendverification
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
| `email` | `string` | Yes | The email address of the unverified account |

---

## Response

### ✅ Success — `200 OK`

**Verification email resent:**

```json
{
  "status": "SUCCESS",
  "msg": "Verification email sent. Please check your inbox.",
  "email_sent": true,
  "expires_at": "2026-02-11 14:30:00"
}
```

**Already verified:**

```json
{
  "status": "SUCCESS",
  "msg": "Email is already verified",
  "already_verified": true
}
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | `"SUCCESS"` |
| `msg` | `string` | Confirmation message |
| `email_sent` | `boolean` | Whether the email was successfully sent |
| `expires_at` | `string` | New verification token expiry timestamp |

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
curl -X POST https://your-domain.com/api/resendverification \
  -d "email=john@example.com"
```

### JavaScript (fetch)

```javascript
const resendVerification = async (email) => {
  const response = await fetch('https://your-domain.com/api/resendverification', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
    },
    body: new URLSearchParams({ email }),
  });

  const data = await response.json();

  if (data.status === 'SUCCESS') {
    if (data.already_verified) {
      console.log('Already verified — you can log in!');
    } else {
      console.log('Verification email sent! Check your inbox.');
    }
  } else {
    console.error('Error:', data.error || data.msg);
  }

  return data;
};
```

---

## What Happens Internally

1. Validates email format
2. Queries `users` table by email
3. If user not found → error
4. If `verified = 1` → returns "already verified" (no email sent)
5. Generates new 64-char verification token
6. Updates `verification_token` and `token_expires_at` in DB
7. Sends verification email with new token
8. Returns success with expiry timestamp

---

## Important Behaviors

- A **new token** is generated each time — old tokens are overwritten and invalidated
- Token expiry is reset based on `VERIFICATION_TOKEN_EXPIRE` env var
- If the user is already verified, the API returns success (not an error) with `already_verified: true`

---

*See also: [Signup](Signup.md) · [Verify](Verify.md) · [Login](Login.md)*
