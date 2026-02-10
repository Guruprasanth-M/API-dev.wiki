# POST /refresh

> Refresh an expired access token using the refresh token. Returns a new access token.

---

## Endpoint

```
POST /refresh
```

## Authentication

None required (the refresh_token itself serves as authentication).

---

## Request

### Headers

| Header | Value | Required |
|--------|-------|:--------:|
| `Content-Type` | `application/x-www-form-urlencoded` | Yes |

### Body Parameters

| Parameter | Type | Required | Description |
|-----------|------|:--------:|-------------|
| `refresh_token` | `string` | Yes | The refresh token received during login |

---

## Response

### ✅ Success — `200 OK`

```json
{
  "status": "SUCCESS",
  "access_token": "new_a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6...",
  "expires_at": "2026-02-11 14:30:00"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | `"SUCCESS"` |
| `access_token` | `string` | New 64-char hex access token |
| `expires_at` | `string` | New expiration timestamp for the access token |

> **Note:** The `refresh_token` stays the same. Only the `access_token` and `expires_at` are updated.

---

### ❌ Error Responses

#### Missing Parameter — `401`

```json
{
  "status": "FAILED",
  "msg": "POST parameters required: \"refresh_token\""
}
```

#### Invalid or Expired Refresh Token — `401`

```json
{
  "status": "FAILED",
  "error": "Invalid or expired refresh token"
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
curl -X POST https://your-domain.com/api/refresh \
  -d "refresh_token=f6e5d4c3b2a1f6e5d4c3b2a1f6e5d4c3b2a1..."
```

### JavaScript (fetch)

```javascript
const refreshAccessToken = async () => {
  const refreshToken = localStorage.getItem('refresh_token');

  const response = await fetch('https://your-domain.com/api/refresh', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
    },
    body: new URLSearchParams({ refresh_token: refreshToken }),
  });

  const data = await response.json();

  if (data.status === 'SUCCESS') {
    // Update stored access token
    localStorage.setItem('access_token', data.access_token);
    console.log('Token refreshed! New expiry:', data.expires_at);
  } else {
    // Refresh token expired — user must log in again
    console.log('Session expired. Please log in again.');
    localStorage.clear();
    window.location.href = '/login';
  }

  return data;
};
```

### React Native — Auto-Refresh with Axios Interceptor

```javascript
import axios from 'axios';
import AsyncStorage from '@react-native-async-storage/async-storage';
import qs from 'qs';

const api = axios.create({
  baseURL: 'https://your-domain.com/api',
});

// Request interceptor — attach access token
api.interceptors.request.use(async (config) => {
  const token = await AsyncStorage.getItem('access_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Response interceptor — auto-refresh on 401
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;

    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;

      const refreshToken = await AsyncStorage.getItem('refresh_token');

      if (!refreshToken) {
        // No refresh token — force logout
        await AsyncStorage.multiRemove(['access_token', 'refresh_token', 'user']);
        return Promise.reject(error);
      }

      try {
        const { data } = await axios.post(
          'https://your-domain.com/api/refresh',
          qs.stringify({ refresh_token: refreshToken }),
          { headers: { 'Content-Type': 'application/x-www-form-urlencoded' } }
        );

        if (data.status === 'SUCCESS') {
          await AsyncStorage.setItem('access_token', data.access_token);
          originalRequest.headers.Authorization = `Bearer ${data.access_token}`;
          return api(originalRequest); // Retry original request
        }
      } catch (refreshError) {
        // Refresh failed — force logout
        await AsyncStorage.multiRemove(['access_token', 'refresh_token', 'user']);
      }
    }

    return Promise.reject(error);
  }
);

export default api;
```

---

## What Happens Internally

1. Validates that `refresh_token` is provided
2. Queries `sessions` table: `WHERE refresh_token = ? AND expires_at > NOW()`
3. If not found → returns error (token invalid or session expired entirely)
4. Generates new `access_token` via `random_bytes(32)`
5. Updates session row: `SET access_token = ?, expires_at = ?`
6. Returns new `access_token` and `expires_at`

---

## Important Behaviors

- The `refresh_token` **does NOT change** — only the `access_token` rotates
- The `expires_at` is reset to `NOW() + SESSION_TOKEN_EXPIRE`
- If the entire session has expired (including refresh), user must log in again
- This endpoint does **not** require a Bearer token header

---

## Token Refresh Flow Diagram

```
  [Access Token Expired]
         │
         ▼
  POST /refresh
  body: { refresh_token }
         │
    ┌────┴────┐
    │ Valid?  │
    └────┬────┘
    Yes  │  No
    │    │    │
    ▼    │    ▼
  New    │  Force
  Token  │  Re-login
    │    │
    ▼    │
  Retry  │
  Original
  Request
```

---

*See also: [Login](Login.md) · [Logout](Logout.md) · [Authentication Overview](../Authentication-Overview.md)*
