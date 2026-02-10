# POST `/notedelete`

Delete a note permanently. Must be the note owner.

---

## Request

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `id` | int | Yes | Note ID to delete |

### Headers

```
Authorization: Bearer <access_token>
```

### Example

```bash
curl -X POST https://api.selfmade.express/notedelete \
  -H "Authorization: Bearer <access_token>" \
  -d "id=1"
```

---

## Response

### Success (200)

```json
{
  "status": "SUCCESS",
  "msg": "Note deleted"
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
const deleteNote = async (id) => {
  const res = await fetch("https://api.selfmade.express/notedelete", {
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
