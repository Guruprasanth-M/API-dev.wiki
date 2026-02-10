# POST /isloggedin

> Check if the current user is authenticated. Returns login status and basic user info.

---

## Endpoint

```
POST /isloggedin
```

## Authentication

**Required** (Bearer token in Authorization header). Returns `NOT_LOGGED_IN` if missing/invalid.

---

## Request

### Headers

| Header | Value | Required |
|--------|-------|:--------:|
| `Authorization` | `Bearer <access_token>` | Yes |

### Body Parameters

None.

---

## Response

### ✅ Logged In — `200 OK`

```json
{
  "status": "LOGGED_IN",
  "logged_in": true,
  "username": "johndoe",
  "email": "john@example.com",
  "user_id": 42
}
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | `"LOGGED_IN"` |
| `logged_in` | `boolean` | `true` |
| `username` | `string` | User's username |
| `email` | `string` | User's email |
| `user_id` | `integer` | User's unique ID |

---

### ❌ Not Logged In — `401 Unauthorized`

**No token provided:**

```json
{
  "status": "NOT_LOGGED_IN",
  "logged_in": false
}
```

**Invalid or expired token:**

```json
{
  "status": "NOT_LOGGED_IN",
  "logged_in": false,
  "msg": "Invalid or expired access token"
}
```

**User not found:**

```json
{
  "status": "NOT_LOGGED_IN",
  "logged_in": false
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
curl -X POST https://your-domain.com/api/isloggedin \
  -H "Authorization: Bearer a1b2c3d4e5f6..."
```

### JavaScript (fetch)

```javascript
const checkLoginStatus = async () => {
  const token = localStorage.getItem('access_token');

  if (!token) {
    return { loggedIn: false };
  }

  const response = await fetch('https://your-domain.com/api/isloggedin', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${token}`,
    },
  });

  const data = await response.json();

  return {
    loggedIn: data.logged_in === true,
    user: data.logged_in ? {
      id: data.user_id,
      username: data.username,
      email: data.email,
    } : null,
  };
};
```

### React Native — Auth Context

```javascript
import { createContext, useContext, useEffect, useState } from 'react';
import AsyncStorage from '@react-native-async-storage/async-storage';

const AuthContext = createContext(null);

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    checkAuth();
  }, []);

  const checkAuth = async () => {
    const token = await AsyncStorage.getItem('access_token');
    if (!token) {
      setLoading(false);
      return;
    }

    try {
      const response = await fetch('https://your-domain.com/api/isloggedin', {
        method: 'POST',
        headers: { 'Authorization': `Bearer ${token}` },
      });
      const data = await response.json();

      if (data.logged_in) {
        setUser({
          id: data.user_id,
          username: data.username,
          email: data.email,
        });
      } else {
        // Token expired — clear storage
        await AsyncStorage.multiRemove(['access_token', 'refresh_token', 'user']);
      }
    } catch (error) {
      console.error('Auth check failed:', error);
    }

    setLoading(false);
  };

  return (
    <AuthContext.Provider value={{ user, loading, checkAuth }}>
      {children}
    </AuthContext.Provider>
  );
};
```

---

## What Happens Internally

1. Validates `POST` method
2. Checks if `Authorization: Bearer <token>` header is present
3. If no token → returns `NOT_LOGGED_IN` (no DB query)
4. Validates token against `sessions` table (checks `expires_at > NOW()`)
5. If invalid/expired → returns `NOT_LOGGED_IN` with message
6. Loads user from `users` table via the session's `user_id`
7. If user not found → returns `NOT_LOGGED_IN`
8. Returns `LOGGED_IN` with user details

---

## Important Behaviors

- This endpoint **does NOT** check email verification status — it only checks token validity
- Returns `401` status code for all "not logged in" cases
- The `logged_in` boolean field makes client-side checks simple
- Useful for app startup to determine if user needs to see login or home screen

---

## Use Cases

| Use Case | When to Call |
|----------|-------------|
| App startup | Check if stored token is still valid |
| Route guarding | Before showing protected screens |
| Session validation | Periodic check if user is still authenticated |
| Token pre-validation | Before making expensive API calls |

---

*See also: [Login](Login.md) · [Refresh](Refresh.md) · [Logout](Logout.md)*
