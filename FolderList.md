# POST `/folderlist`

List all folders belonging to the authenticated user, with note counts.

---

## Request

No body parameters needed — just the Bearer token.

### Headers

```
Authorization: Bearer <access_token>
```

### Example

```bash
curl -X POST https://api.selfmade.express/folderlist \
  -H "Authorization: Bearer <access_token>"
```

---

## Response

### Success (200)

```json
{
  "status": "SUCCESS",
  "count": 2,
  "folders": [
    {
      "id": 3,
      "name": "Work Notes",
      "note_count": 5,
      "created_at": "2026-02-10 12:39:53",
      "updated_at": "2026-02-10 12:39:53"
    },
    {
      "id": 2,
      "name": "Personal",
      "note_count": 3,
      "created_at": "2026-02-10 12:39:46",
      "updated_at": "2026-02-10 12:39:46"
    }
  ]
}
```

Folders are sorted by `created_at DESC` (newest first). Each folder includes a `note_count` computed from the notes table.

### Errors

| Status | Error | When |
|--------|-------|------|
| 401 | `Authorization header required` | Missing Bearer token |
| 405 | `Only POST method allowed` | Non-POST request |

---

## React Example

```javascript
const listFolders = async () => {
  const res = await fetch("https://api.selfmade.express/folderlist", {
    method: "POST",
    headers: { "Authorization": `Bearer ${accessToken}` },
  });
  return await res.json();
};
```
