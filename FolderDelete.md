# POST `/folderdelete`

Delete a folder and **all notes inside it** (cascade delete). Must be the folder owner.

---

## Request

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `id` | int | Yes | Folder ID to delete |

### Headers

```
Authorization: Bearer <access_token>
```

### Example

```bash
curl -X POST https://api.selfmade.express/folderdelete \
  -H "Authorization: Bearer <access_token>" \
  -d "id=2"
```

---

## Response

### Success (200)

```json
{
  "status": "SUCCESS",
  "msg": "Folder and all its notes deleted"
}
```

### Errors

| Status | Error | When |
|--------|-------|------|
| 401 | `Authorization header required` | Missing Bearer token |
| 403 | `Unauthorized: you don't own this folder` | Not the folder owner |
| 400 | `Folder not found` | Invalid folder ID |

---

## React Example

```javascript
const deleteFolder = async (id) => {
  const res = await fetch("https://api.selfmade.express/folderdelete", {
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
