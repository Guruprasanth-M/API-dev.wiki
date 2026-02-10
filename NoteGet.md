# POST `/noteget`

Get the full content of a single note. Must be the note owner.

---

## Request

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `id` | int | Yes | Note ID |

### Headers

```
Authorization: Bearer <access_token>
```

### Example

```bash
curl -X POST https://api.selfmade.express/noteget \
  -H "Authorization: Bearer <access_token>" \
  -d "id=1"
```

---

## Response

### Success (200)

```json
{
  "status": "SUCCESS",
  "note": {
    "id": 1,
    "title": "My Note",
    "body": "Full note content here...",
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
| 400 | `Note not found` | Invalid note ID |

---

## React Example

```javascript
const getNote = async (id) => {
  const res = await fetch("https://api.selfmade.express/noteget", {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${accessToken}`,
      "Content-Type": "application/x-www-form-urlencoded",
    },
    body: new URLSearchParams({ id }),
  });
  return await res.json();
};
```
