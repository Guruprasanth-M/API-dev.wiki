# POST `/noteedit`

Update a note's title and/or body. Must be the note owner. You can send just `title`, just `body`, or both.

---

## Request

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `id` | int | Yes | Note ID |
| `title` | string | Optional | New title (1–255 characters) |
| `body` | string | Optional | New body content |

At least one of `title` or `body` must be provided.

### Headers

```
Authorization: Bearer <access_token>
```

### Example

```bash
# Update both
curl -X POST https://api.selfmade.express/noteedit \
  -H "Authorization: Bearer <access_token>" \
  -d "id=1&title=New Title&body=Updated content"

# Update title only
curl -X POST https://api.selfmade.express/noteedit \
  -H "Authorization: Bearer <access_token>" \
  -d "id=1&title=New Title"
```

---

## Response

### Success (200)

```json
{
  "status": "SUCCESS",
  "msg": "Note updated",
  "note": {
    "id": 1,
    "title": "New Title",
    "body": "Updated content",
    "folder_id": 2,
    "owner_id": 2,
    "created_at": "2026-02-10 12:40:15",
    "updated_at": "2026-02-10 12:40:37"
  }
}
```

### Errors

| Status | Error | When |
|--------|-------|------|
| 401 | `Authorization header required` | Missing Bearer token |
| 403 | `Unauthorized: you don't own this note` | Not the note owner |
| 400 | `Nothing to update. Send title and/or body.` | No fields provided |
| 400 | `Title must be 1-255 characters` | Title too long or empty |
| 400 | `Note not found` | Invalid note ID |

---

## React Example

```javascript
const editNote = async (id, title, body) => {
  const params = { id };
  if (title) params.title = title;
  if (body) params.body = body;

  const res = await fetch("https://api.selfmade.express/noteedit", {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${accessToken}`,
      "Content-Type": "application/x-www-form-urlencoded",
    },
    body: new URLSearchParams(params),
  });
  return await res.json();
};
```
