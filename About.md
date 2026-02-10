# POST /about

> Get API information and the authenticated user's profile. Protected endpoint.

---

## Endpoint

```
POST /about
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
  "msg": "Welcome To about Page",
  "admin": {
    "username": "johndoe",
    "email": "john@example.com",
    "phone": "9876543210",
    "created_at": "2026-02-01 10:00:00"
  },
  "api": {
    "name": "Guruprasanth API",
    "version": "0.1",
    "description": "REST API for backend and security concepts"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | `"SUCCESS"` |
| `msg` | `string` | Welcome message |
| `admin` | `object` | Authenticated user's profile |
| `admin.username` | `string` | Username |
| `admin.email` | `string` | Email address |
| `admin.phone` | `string` | Phone number |
| `admin.created_at` | `string` | Account creation timestamp |
| `api` | `object` | API metadata |
| `api.name` | `string` | API name |
| `api.version` | `string` | Current version |
| `api.description` | `string` | API description |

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

#### Email Not Verified — `403`

```json
{
  "status": "FAILED",
  "error": "Please verify your email first",
  "verified": false
}
```

#### User Not Found — `404`

```json
{
  "status": "FAILED",
  "msg": "User not found"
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
curl -X POST https://your-domain.com/api/about \
  -H "Authorization: Bearer a1b2c3d4e5f6..."
```

### JavaScript (fetch)

```javascript
const getAbout = async () => {
  const token = localStorage.getItem('access_token');

  const response = await fetch('https://your-domain.com/api/about', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${token}`,
    },
  });

  const data = await response.json();

  if (data.status === 'SUCCESS') {
    console.log('User:', data.admin.username);
    console.log('API Version:', data.api.version);
  }

  return data;
};
```

---

## What Happens Internally

1. Validates `POST` method
2. Validates Bearer token (must be present, valid, and non-expired)
3. Checks user's email verification status (`verified = 1`)
4. Loads authenticated user's profile from DB
5. Returns user profile + API metadata

---

## Use Cases

| Use Case | Description |
|----------|-------------|
| Profile page | Display authenticated user's information |
| API health check | Verify API name and version |
| Auth verification | Confirm token works on a protected endpoint |

---

*See also: [Is Logged In](IsLoggedIn.md) · [User Exists](UserExists.md) · [Test](Test.md)*
