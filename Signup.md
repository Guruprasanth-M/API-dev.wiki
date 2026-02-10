# POST /signup

> Register a new user account. Sends a verification email upon success.

---

## Endpoint

```
POST /signup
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

| Parameter | Type | Required | Constraints | Description |
|-----------|------|:--------:|-------------|-------------|
| `username` | `string` | Yes | 3-50 chars, alphanumeric + underscores only | Unique login identifier |
| `password` | `string` | Yes | Min 6 characters | User password (will be bcrypt-hashed) |
| `email` | `string` | Yes | Valid email format | Unique email address |
| `phone` | `string` | Yes | Exactly 10 digits | Phone number |

---

## Response

### ✅ Success — `201 Created`

```json
{
  "status": "SUCCESS",
  "msg": "User registered successfully. Please check your email to verify your account.",
  "user_id": 42,
  "username": "johndoe",
  "email_sent": true,
  "verification_expires_at": "2026-02-11 14:30:00"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | `"SUCCESS"` |
| `msg` | `string` | Confirmation message |
| `user_id` | `integer` | Newly created user's ID |
| `username` | `string` | Registered username |
| `email_sent` | `boolean` | Whether verification email was sent |
| `verification_expires_at` | `string` | ISO timestamp — verification token expiry |

---

### ❌ Error Responses

#### Missing Parameters — `400`

```json
{
  "status": "FAILED",
  "msg": "POST parameters required: \"username\", \"password\", \"email\", \"phone\""
}
```

#### Validation Errors — `400`

```json
{
  "status": "FAILED",
  "error": "Username must be 3-50 characters"
}
```

```json
{
  "status": "FAILED",
  "error": "Username can only contain letters, numbers, and underscores"
}
```

```json
{
  "status": "FAILED",
  "error": "Invalid email format"
}
```

```json
{
  "status": "FAILED",
  "error": "Password must be at least 6 characters"
}
```

```json
{
  "status": "FAILED",
  "error": "Phone must be 10 digits"
}
```

#### Duplicate User — `400`

```json
{
  "status": "FAILED",
  "error": "Username already exists"
}
```

```json
{
  "status": "FAILED",
  "error": "Email already registered"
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
curl -X POST https://your-domain.com/api/signup \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=johndoe&password=myP@ssw0rd&email=john@example.com&phone=9876543210"
```

### JavaScript (fetch)

```javascript
const signup = async (username, password, email, phone) => {
  const response = await fetch('https://your-domain.com/api/signup', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
    },
    body: new URLSearchParams({
      username,
      password,
      email,
      phone,
    }),
  });

  const data = await response.json();

  if (data.status === 'SUCCESS') {
    console.log('Registered! User ID:', data.user_id);
    console.log('Check email for verification link');
  } else {
    console.error('Signup failed:', data.error || data.msg);
  }

  return data;
};
```

### React Native (Axios)

```javascript
import axios from 'axios';
import qs from 'qs';

const signup = async (username, password, email, phone) => {
  try {
    const { data } = await axios.post(
      'https://your-domain.com/api/signup',
      qs.stringify({ username, password, email, phone }),
      { headers: { 'Content-Type': 'application/x-www-form-urlencoded' } }
    );

    if (data.status === 'SUCCESS') {
      // Navigate to verification screen
      navigation.navigate('VerifyEmail', { email });
    }

    return data;
  } catch (error) {
    console.error('Signup error:', error.response?.data);
  }
};
```

---

## Validation Rules

| Field | Rule | Regex |
|-------|------|-------|
| `username` | 3–50 characters, alphanumeric + underscores | `/^[a-zA-Z0-9_]+$/` |
| `password` | Minimum 6 characters | — |
| `email` | Valid email (PHP `FILTER_VALIDATE_EMAIL`) | — |
| `phone` | Exactly 10 digits | `/^[0-9]{10}$/` |

---

## What Happens Internally

1. Validates all input fields against rules above
2. Checks if username or email already exists in DB
3. Hashes password with bcrypt (cost configured via `BCRYPT_COST` env var)
4. Generates a 64-char verification token via `random_bytes(32)`
5. Inserts user into `users` table with `verified = 0`, `blocked = 0`
6. Sends verification email to the provided email address
7. Returns user ID and verification expiry timestamp

---

## Next Step After Signup

The user must verify their email before they can log in:

→ [POST /verify](Verify.md)

If the verification email wasn't received:

→ [POST /resendverification](ResendVerification.md)

---

*See also: [Login](Login.md) · [Verify](Verify.md) · [Error Handling](../Error-Handling.md)*
