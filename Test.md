# POST /test

> Debug endpoint. Returns request headers, auth info, and server details. Protected endpoint.

---

## Endpoint

```
POST /test
```

## Authentication

**Required.** Must include a valid `access_token`. User must have a verified email.

---

## Request

### Headers

| Header | Value | Required |
|--------|-------|:--------:|
| `Authorization` | `Bearer <access_token>` | **Yes** |

### Body Parameters

None.

---

## Response

### ✅ Success — `200 OK`

```json
{
  "status": "SUCCESS",
  "msg": "Request Headers & Auth Info",
  "authenticated_user": {
    "id": 42,
    "username": "johndoe",
    "email": "john@example.com",
    "phone": "9876543210",
    "blocked": 0,
    "verified": 1,
    "created_at": "2026-02-01 10:00:00"
  },
  "bearer_token": "a1b2c3d4e5f6a1b2c3d4...",
  "headers": {
    "Host": "your-domain.com",
    "Authorization": "Bearer a1b2c3d4e5f6...",
    "Content-Type": "application/x-www-form-urlencoded",
    "User-Agent": "curl/7.88.1",
    "Accept": "*/*"
  },
  "request_method": "POST",
  "request_uri": "/api/test",
  "remote_addr": "192.168.1.100"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | `"SUCCESS"` |
| `msg` | `string` | `"Request Headers & Auth Info"` |
| `authenticated_user` | `object\|null` | Full user record (excluding password) |
| `bearer_token` | `string\|null` | First 20 chars of token + `"..."` (truncated for security) |
| `headers` | `object` | All HTTP request headers |
| `request_method` | `string` | HTTP method used (`POST`) |
| `request_uri` | `string` | Request URI path |
| `remote_addr` | `string` | Client's IP address |

---

### ❌ Error Responses

Same as other protected endpoints:

#### Missing Bearer Token — `401`
#### Invalid/Expired Token — `401`
#### Email Not Verified — `403`
#### Wrong HTTP Method — `405`

---

## Examples

### cURL

```bash
curl -X POST https://your-domain.com/api/test \
  -H "Authorization: Bearer a1b2c3d4e5f6..."
```

---

## Use Cases

| Use Case | Description |
|----------|-------------|
| Debug authentication | Verify your token is being sent correctly |
| Check headers | See what headers the server receives |
| Verify CORS | Confirm headers pass through proxy/CORS |
| Test connectivity | Verify API is reachable and responsive |

---

## Important Notes

- The `bearer_token` in the response is **truncated** (first 20 chars + `...`) for security
- This endpoint is for **development/debugging only** — consider disabling in production
- Returns the full `authenticated_user` object including `blocked` and `verified` fields

---

*See also: [About](About.md) · [Is Logged In](IsLoggedIn.md)*
