# POST `/folderrename`

Rename an existing folder. Must be the folder owner.

---

## Request

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `id` | int | Yes | Folder ID |
| `name` | string | Yes | New folder name (1–100 characters) |

### Headers

```
Authorization: Bearer <access_token>
```

### Example

```bash
curl -X POST https://api.selfmade.express/folderrename \
  -H "Authorization: Bearer <access_token>" \
  -d "id=2&name=Renamed Folder"
```

---

## Response

### Success (200)

```json
{
  "status": "SUCCESS",
  "msg": "Folder renamed",
  "folder": {
    "id": 2,
    "name": "Renamed Folder",
    "owner_id": 2,
    "created_at": "2026-02-10 12:39:46",
    "updated_at": "2026-02-10 12:40:08"
  }
}
```

### Errors

| Status | Error | When |
|--------|-------|------|
| 401 | `Authorization header required` | Missing Bearer token |
| 403 | `Unauthorized: you don't own this folder` | Not the folder owner |
| 400 | `Folder name must be 1-100 characters` | Name invalid |
| 400 | `Folder not found` | Invalid folder ID |

---

## React Example

```javascript
const renameFolder = async (id, name) => {
  const res = await fetch("https://api.selfmade.express/folderrename", {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${accessToken}`,
      "Content-Type": "application/x-www-form-urlencoded",
    },
    body: new URLSearchParams({ id, name }),
  });
  return await res.json();
};
```
