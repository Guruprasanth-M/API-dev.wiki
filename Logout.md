# POST /logout

> Terminate the current session. Deletes the session from the database.

---

## Endpoint

```
POST /logout
```

## Authentication

**Required.** Must include a valid `access_token` in the `Authorization` header.

---

## Request

### Headers

| Header | Value | Required |
|--------|-------|:--------:|
| `Content-Type` | `application/x-www-form-urlencoded` | Optional |
| `Authorization` | `Bearer <access_token>` | **Yes** |

### Body Parameters

None.

---

## Response

### ✅ Success — `200 OK`

```json
{
  "status": "SUCCESS",
  "msg": "Logged out successfully"
}
```

---

### ❌ Error Responses

#### Missing Bearer Token — `401`

```json
{
  "status": "UNAUTHORIZED",
  "msg": "Authorization header required: Bearer <access_token>"
}
```

#### Invalid/Expired Token — `401`

```json
{
  "status": "UNAUTHORIZED",
  "msg": "Invalid or expired access token"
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
curl -X POST https://your-domain.com/api/logout \
  -H "Authorization: Bearer a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6..."
```

### JavaScript (fetch)

```javascript
const logout = async () => {
  const token = localStorage.getItem('access_token');

  const response = await fetch('https://your-domain.com/api/logout', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${token}`,
    },
  });

  const data = await response.json();

  if (data.status === 'SUCCESS') {
    // Clear stored tokens
    localStorage.removeItem('access_token');
    localStorage.removeItem('refresh_token');
    localStorage.removeItem('user');
    
    console.log('Logged out successfully');
  }

  return data;
};
```

### React Native (Axios + AsyncStorage)

```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';

const logout = async () => {
  const token = await AsyncStorage.getItem('access_token');

  try {
    const { data } = await axios.post(
      'https://your-domain.com/api/logout',
      null,
      { headers: { 'Authorization': `Bearer ${token}` } }
    );

    // Always clear local tokens, even on error
    await AsyncStorage.multiRemove(['access_token', 'refresh_token', 'user']);

    return data;
  } catch (error) {
    // Clear tokens anyway — session might already be invalid
    await AsyncStorage.multiRemove(['access_token', 'refresh_token', 'user']);
    throw error;
  }
};
```

---

## What Happens Internally

1. Validates `POST` method
2. Validates Bearer token exists and is not expired
3. Executes `DELETE FROM sessions WHERE access_token = ?`
4. Session row is permanently removed from the database
5. Returns success

---

## Important Behaviors

- After logout, the `access_token` and `refresh_token` are **immediately invalidated**
- Any subsequent API call with the same token returns `401 Unauthorized`
- The `refresh_token` for this session also stops working
- Client should **always clear local token storage** after calling logout

---

*See also: [Login](Login.md) · [Refresh](Refresh.md) · [Is Logged In](IsLoggedIn.md)*
