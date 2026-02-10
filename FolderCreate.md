# POST `/foldercreate`

Create a new folder to organize notes.

---

## Request

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `name` | string | Yes | Folder name (1–100 characters) |

### Headers

```
Authorization: Bearer <access_token>
```

### Example

```bash
curl -X POST https://api.selfmade.express/foldercreate \
  -H "Authorization: Bearer <access_token>" \
  -d "name=My Folder"
```

---

## Response

### Success (201)

```json
{
  "status": "SUCCESS",
  "msg": "Folder created",
  "folder": {
    "id": 1,
    "name": "My Folder",
    "owner_id": 2,
    "created_at": "2026-02-10 12:39:46",
    "updated_at": "2026-02-10 12:39:46"
  }
}
```

### Errors

| Status | Error | When |
|--------|-------|------|
| 401 | `Authorization header required` | Missing Bearer token |
| 400 | `Folder name must be 1-100 characters` | Name too short or too long |
| 405 | `Only POST method allowed` | Non-POST request |

---

## React Example

```javascript
const createFolder = async (name) => {
  const res = await fetch("https://api.selfmade.express/foldercreate", {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${accessToken}`,
      "Content-Type": "application/x-www-form-urlencoded",
    },
    body: new URLSearchParams({ name }),
  });
  return await res.json();
};
```
