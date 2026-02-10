# POST /login

> Authenticate a user with username/email and password. Returns session tokens.

---

## Endpoint

```
POST /login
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
| `username` | `string` | Yes | Username **or** email address |
| `password` | `string` | Yes | Account password |

> **Note:** The `username` field accepts both a username and an email address. The API queries both columns.

---

## Response

### ✅ Success — `200 OK`

**First login (new session created):**

```json
{
  "status": "SUCCESS",
  "msg": "Login successful",
  "user": {
    "id": 42,
    "username": "johndoe",
    "email": "john@example.com",
    "phone": "9876543210",
    "created_at": "2026-02-01 10:00:00"
  },
  "access_token": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2",
  "refresh_token": "f6e5d4c3b2a1f6e5d4c3b2a1f6e5d4c3b2a1f6e5d4c3b2a1f6e5d4c3b2a1f6e5",
  "expires_at": "2026-02-10 20:00:00"
}
```

**Already logged in (existing active session):**

```json
{
  "status": "SUCCESS",
  "msg": "Already logged in",
  "user": {
    "id": 42,
    "username": "johndoe",
    "email": "john@example.com",
    "phone": "9876543210",
    "created_at": "2026-02-01 10:00:00"
  },
  "access_token": "...existing_token...",
  "refresh_token": "...existing_refresh...",
  "expires_at": "2026-02-10 20:00:00"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | `"SUCCESS"` |
| `msg` | `string` | `"Login successful"` or `"Already logged in"` |
| `user` | `object` | User profile data |
| `user.id` | `integer` | User's unique ID |
| `user.username` | `string` | Username |
| `user.email` | `string` | Email address |
| `user.phone` | `string` | Phone number |
| `user.created_at` | `string` | Account creation timestamp |
| `access_token` | `string` | 64-char hex token for API authentication |
| `refresh_token` | `string` | 64-char hex token for refreshing access |
| `expires_at` | `string` | Session expiration timestamp |

---

### ❌ Error Responses

#### Missing Parameters — `401`

```json
{
  "status": "FAILED",
  "msg": "POST parameters required: \"username\", \"password\""
}
```

#### Invalid Username/Email — `401`

```json
{
  "status": "FAILED",
  "error": "Invalid username or email"
}
```

#### Invalid Password — `401`

```json
{
  "status": "FAILED",
  "error": "Invalid password"
}
```

#### Email Not Verified — `401`

```json
{
  "status": "FAILED",
  "error": "Please verify your email before logging in. Check your inbox for the verification link.",
  "verified": false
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
# Login with username
curl -X POST https://your-domain.com/api/login \
  -d "username=johndoe&password=myP@ssw0rd"

# Login with email
curl -X POST https://your-domain.com/api/login \
  -d "username=john@example.com&password=myP@ssw0rd"
```

### JavaScript (fetch)

```javascript
const login = async (username, password) => {
  const response = await fetch('https://your-domain.com/api/login', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
    },
    body: new URLSearchParams({ username, password }),
  });

  const data = await response.json();

  if (data.status === 'SUCCESS') {
    // Store tokens
    localStorage.setItem('access_token', data.access_token);
    localStorage.setItem('refresh_token', data.refresh_token);
    localStorage.setItem('user', JSON.stringify(data.user));
    
    console.log('Logged in as:', data.user.username);
  } else if (data.verified === false) {
    // Redirect to email verification
    console.log('Please verify your email first');
  } else {
    console.error('Login failed:', data.error);
  }

  return data;
};
```

### React Native (Axios + AsyncStorage)

```javascript
import axios from 'axios';
import AsyncStorage from '@react-native-async-storage/async-storage';
import qs from 'qs';

const login = async (username, password) => {
  try {
    const { data } = await axios.post(
      'https://your-domain.com/api/login',
      qs.stringify({ username, password }),
      { headers: { 'Content-Type': 'application/x-www-form-urlencoded' } }
    );

    if (data.status === 'SUCCESS') {
      await AsyncStorage.multiSet([
        ['access_token', data.access_token],
        ['refresh_token', data.refresh_token],
        ['user', JSON.stringify(data.user)],
      ]);

      return { success: true, user: data.user };
    }

    if (data.verified === false) {
      return { success: false, needsVerification: true };
    }

    return { success: false, error: data.error };
  } catch (error) {
    return { success: false, error: 'Network error' };
  }
};
```

---

## What Happens Internally

1. Validates that `username` and `password` are non-empty
2. Queries `users` table: `WHERE (username = ? OR email = ?) AND blocked = 0`
3. Verifies password against stored bcrypt hash
4. Checks if `verified = 1` (email confirmed)
5. If bcrypt cost has changed, auto-rehashes the password
6. Checks for existing active session (`sessions` table, `expires_at > NOW()`)
   - **If session exists:** Returns existing tokens (msg: "Already logged in")
   - **If no session:** Creates new session with `access_token`, `refresh_token`, `expires_at`
7. Returns user profile + session tokens

---

## Important Behaviors

- **Login accepts both username AND email** in the `username` field
- **Blocked users** (`blocked = 1`) will receive "Invalid username or email" — they are filtered out
- **Re-login returns existing session** — no duplicate sessions created
- **Password auto-rehash** — if `BCRYPT_COST` env var changed since last hash, password is transparently re-hashed

---

## After Login

Store both tokens securely:
- `access_token` → Use in `Authorization: Bearer <token>` header
- `refresh_token` → Use when access_token expires → [POST /refresh](Refresh.md)

---

*See also: [Signup](Signup.md) · [Refresh](Refresh.md) · [Logout](Logout.md) · [Is Logged In](IsLoggedIn.md)*
