# POST `/foldernotes`

List all notes inside a specific folder. Must be the folder owner.

---

## Request

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `id` | int | Yes | Folder ID |

### Headers

```
Authorization: Bearer <access_token>
```

### Example

```bash
curl -X POST https://api.selfmade.express/foldernotes \
  -H "Authorization: Bearer <access_token>" \
  -d "id=2"
```

---

## Response

### Success (200)

```json
{
  "status": "SUCCESS",
  "folder": {
    "id": 2,
    "name": "Personal Notes"
  },
  "count": 2,
  "notes": [
    {
      "id": 1,
      "title": "First Note",
      "body": "Note content here...",
      "created_at": "2026-02-10 12:40:15",
      "updated_at": "2026-02-10 12:40:37"
    },
    {
      "id": 2,
      "title": "Second Note",
      "body": "More content...",
      "created_at": "2026-02-10 12:40:22",
      "updated_at": "2026-02-10 12:40:22"
    }
  ]
}
```

Notes are sorted by `updated_at DESC` (recently edited first).

### Errors

| Status | Error | When |
|--------|-------|------|
| 401 | `Authorization header required` | Missing Bearer token |
| 403 | `Unauthorized: you don't own this folder` | Not the folder owner |
| 400 | `Folder not found` | Invalid folder ID |

---

## React Example

```javascript
const getFolderNotes = async (folderId) => {
  const res = await fetch("https://api.selfmade.express/foldernotes", {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${accessToken}`,
      "Content-Type": "application/x-www-form-urlencoded",
    },
    body: new URLSearchParams({ id: folderId }),
  });
  return await res.json();
};
```
