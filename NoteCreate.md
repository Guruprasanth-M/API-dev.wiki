# POST `/notecreate`

Create a new note inside a folder. The folder must belong to the authenticated user.

---

## Request

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `title` | string | Yes | Note title (1–255 characters) |
| `body` | string | Yes | Note body (any length) |
| `folder_id` | int | Yes | ID of the folder to put the note in |

### Headers

```
Authorization: Bearer <access_token>
```

### Example

```bash
curl -X POST https://api.selfmade.express/notecreate \
  -H "Authorization: Bearer <access_token>" \
  -d "title=My Note&body=Hello world&folder_id=2"
```

---

## Response

### Success (201)

```json
{
  "status": "SUCCESS",
  "msg": "Note created",
  "note": {
    "id": 1,
    "title": "My Note",
    "body": "Hello world",
    "folder_id": 2,
    "owner_id": 2,
    "created_at": "2026-02-10 12:40:15",
    "updated_at": "2026-02-10 12:40:15"
  }
}
```

### Errors

| Status | Error | When |
|--------|-------|------|
| 401 | `Authorization header required` | Missing Bearer token |
| 400 | `Title must be 1-255 characters` | Title too long or empty |
| 400 | `Unauthorized: folder does not belong to you` | Folder owned by someone else |
| 400 | `Folder not found` | Invalid folder_id |

---

## React Example

```javascript
const createNote = async (title, body, folderId) => {
  const res = await fetch("https://api.selfmade.express/notecreate", {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${accessToken}`,
      "Content-Type": "application/x-www-form-urlencoded",
    },
    body: new URLSearchParams({ title, body, folder_id: folderId }),
  });
  return await res.json();
};
```
