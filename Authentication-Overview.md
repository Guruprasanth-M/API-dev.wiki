# Authentication Overview

> How authentication works in Guruprasanth API — tokens, sessions, and authorization.

---

## Token-Based Authentication

This API uses **opaque token authentication** (not JWT). Tokens are random 64-character hex strings stored server-side in the `sessions` table.

### Token Types

| Token | Purpose | Lifetime | How to Get |
|-------|---------|----------|------------|
| `access_token` | Authenticate API requests | Configured via `SESSION_TOKEN_EXPIRE` env var | Returned on `/login` |
| `refresh_token` | Get a new `access_token` when expired | Same as session | Returned on `/login` |
| `verification_token` | Verify user email | Configured via `VERIFICATION_TOKEN_EXPIRE` env var | Sent to email on `/signup` |
| `reset_token` | Reset forgotten password | 1 hour | Returned on `/requestpasswordreset` |

---

## How to Authenticate Requests

Protected endpoints require the `Authorization` header with a Bearer token:

```
Authorization: Bearer <access_token>
```

### Example (cURL)

```bash
curl -X POST https://your-domain.com/api/about \
  -H "Authorization: Bearer a1b2c3d4e5f6789012345678abcdef..."
```

### Example (JavaScript / fetch)

```javascript
const response = await fetch('https://your-domain.com/api/about', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${accessToken}`
  }
});

const data = await response.json();
```

### Example (React Native / Axios)

```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: 'https://your-domain.com/api',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded'
  }
});

// Add token to every request
api.interceptors.request.use(config => {
  const token = getStoredAccessToken(); // from AsyncStorage
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

---

## Session Lifecycle

```
1. User calls POST /login with credentials
        │
        ▼
2. Server creates session in DB
   ├── access_token  (for API calls)
   ├── refresh_token (for renewing access)
   └── expires_at    (expiration timestamp)
        │
        ▼
3. Client stores both tokens (localStorage, AsyncStorage, SecureStore, etc.)
        │
        ▼
4. Client sends access_token in Authorization header for every protected request
        │
        ▼
5. When access_token expires → call POST /refresh with refresh_token
        │
        ▼
6. Server issues new access_token, same refresh_token
        │
        ▼
7. When user logs out → POST /logout (deletes session from DB)
```

---

## What Happens on Protected Routes

When you call a protected endpoint (e.g., `/about`, `/logout`, `/isloggedin`), the server:

1. **Extracts** the `Authorization: Bearer <token>` header
2. **Queries** the `sessions` table for a matching `access_token`
3. **Checks** if `expires_at > NOW()` (not expired)
4. **Loads** the associated user from the `users` table
5. **Verifies** the user's email is verified (`verified = 1`)
6. If all checks pass → executes the controller logic
7. If any check fails → returns `401 Unauthorized` or `403 Forbidden`

### Unauthorized Response

```json
{
  "status": "UNAUTHORIZED",
  "msg": "Authorization header required: Bearer <access_token>"
}
```

```json
{
  "status": "UNAUTHORIZED",
  "msg": "Invalid or expired access token"
}
```

### Email Not Verified Response (403)

```json
{
  "status": "FAILED",
  "error": "Please verify your email first",
  "verified": false
}
```

---

## Re-login Behavior

If a user calls `/login` and already has an active (non-expired) session, the API **returns the existing session tokens** instead of creating a new one. The response message will be `"Already logged in"`.

---

## Token Refresh Flow

```
Client                                Server
  │                                      │
  │  POST /refresh                       │
  │  body: refresh_token=abc123...       │
  │─────────────────────────────────────▶│
  │                                      │ 1. Find session by refresh_token
  │                                      │ 2. Check expires_at > NOW()
  │                                      │ 3. Generate new access_token
  │                                      │ 4. Update session row in DB
  │◀─────────────────────────────────────│
  │  { access_token, expires_at }        │
  │                                      │
```

> **Note:** The `refresh_token` itself does NOT change. Only the `access_token` and `expires_at` are updated.

---

## Security Notes

- Tokens are generated using `random_bytes(32)` → cryptographically secure
- Passwords are hashed with `bcrypt` (configurable cost via `BCRYPT_COST` env var)
- Passwords are auto-rehashed if the bcrypt cost changes
- All database queries use prepared statements (SQL injection safe)
- Blocked users (`blocked = 1`) cannot log in
- Email verification is mandatory before login

---

*See also: [Login](endpoints/Login.md) · [Logout](endpoints/Logout.md) · [Refresh](endpoints/Refresh.md) · [Environment Variables](Environment-Variables.md)*
