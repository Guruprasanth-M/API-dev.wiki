# Notes Module — Building on Top of the Auth API

The **Notes module** is a real-world example of how to build a feature on top of this authentication API. It implements a complete notes-taking system with folders and notes — all protected by Bearer token authentication.

> **This is meant as a template.** You can strip out the notes module and replace it with your own feature (e-commerce, blog, chat, etc.) using the exact same patterns.

---

## How Auth + Notes Work Together

```
User signs up → Verifies email → Logs in → Gets access_token
                                                  ↓
                                    Uses Bearer token to call:
                                    /foldercreate, /notecreate, etc.
                                                  ↓
                                    API validates token → Gets user_id
                                    → Runs business logic with ownership checks
```

Every notes endpoint:
1. Validates the `Bearer` token (same as `/about`, `/test`, etc.)
2. Gets the authenticated user's ID
3. Checks ownership before allowing read/write
4. Returns JSON response

---

## Module Structure

```
notes/
├── load.php                          # Module loader (auto-loads store + controllers)
├── Database/
│   └── migrations/
│       ├── 01_folders.up.sql         # CREATE TABLE folders
│       └── 02_notes.up.sql          # CREATE TABLE notes
├── Store/
│   ├── Folder.php                    # Folder CRUD + ownership verification
│   └── Note.php                      # Note CRUD + ownership verification
└── Controllers/
    ├── FolderCreateController.php    # POST /foldercreate
    ├── FolderListController.php      # POST /folderlist
    ├── FolderRenameController.php    # POST /folderrename
    ├── FolderDeleteController.php    # POST /folderdelete
    ├── FolderNotesController.php     # POST /foldernotes
    ├── NoteCreateController.php      # POST /notecreate
    ├── NoteGetController.php         # POST /noteget
    ├── NoteEditController.php        # POST /noteedit
    └── NoteDeleteController.php      # POST /notedelete
```

---

## The Pattern: How Each Controller Uses Auth

Every controller follows the same 4-step pattern:

```php
class FolderCreateController extends Controller
{
    public function handle(): array
    {
        // Step 1: Require POST method
        if ($error = $this->requirePost()) return $error;

        // Step 2: Validate Bearer token (from Authorization header)
        if ($error = $this->validateBearerToken()) return $error;

        // Step 3: Get the authenticated user
        $user = $this->getAuthenticatedUser();

        // Step 4: Run business logic using $user['id'] for ownership
        $folder = new Folder($this->db);
        return $folder->create($this->param('name'), (int)$user['id']);
    }
}
```

**That's it.** The auth system handles token validation, session lookup, and user retrieval. Your controller just calls `$this->getAuthenticatedUser()` and uses the user ID.

---

## Database Schema

### `folders` table

| Column | Type | Description |
|--------|------|-------------|
| `id` | INT AUTO_INCREMENT | Primary key |
| `name` | VARCHAR(100) | Folder name |
| `owner_id` | INT (FK → users.id) | Who owns this folder |
| `created_at` | TIMESTAMP | Auto-set on create |
| `updated_at` | TIMESTAMP | Auto-updated on modify |

### `notes` table

| Column | Type | Description |
|--------|------|-------------|
| `id` | INT AUTO_INCREMENT | Primary key |
| `title` | VARCHAR(255) | Note title |
| `body` | LONGTEXT | Note content |
| `folder_id` | INT (FK → folders.id) | Parent folder (CASCADE delete) |
| `owner_id` | INT (FK → users.id) | Who owns this note (CASCADE delete) |
| `created_at` | TIMESTAMP | Auto-set on create |
| `updated_at` | TIMESTAMP | Auto-updated on modify |

Both tables use `ON DELETE CASCADE` — deleting a folder removes all its notes, deleting a user removes all their folders and notes.

---

## API Endpoints

### Folder Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|:----:|
| `POST` | `/foldercreate` | Create a folder | Yes |
| `POST` | `/folderlist` | List all folders (with note counts) | Yes |
| `POST` | `/folderrename` | Rename a folder | Yes |
| `POST` | `/folderdelete` | Delete folder + all notes | Yes |
| `POST` | `/foldernotes` | List notes in a folder | Yes |

### Note Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|:----:|
| `POST` | `/notecreate` | Create note in folder | Yes |
| `POST` | `/noteget` | Get a single note | Yes |
| `POST` | `/noteedit` | Edit title/body | Yes |
| `POST` | `/notedelete` | Delete a note | Yes |

---

## Full Usage Example (curl)

```bash
# 1. Login to get access token
TOKEN=$(curl -s -X POST https://api.selfmade.express/login \
  -d "username=myuser&password=mypass" | jq -r '.access_token')

# 2. Create a folder
curl -X POST https://api.selfmade.express/foldercreate \
  -H "Authorization: Bearer $TOKEN" \
  -d "name=Work Notes"

# 3. Create a note in folder (id=1)
curl -X POST https://api.selfmade.express/notecreate \
  -H "Authorization: Bearer $TOKEN" \
  -d "title=Meeting Notes&body=Discuss project timeline&folder_id=1"

# 4. List all folders
curl -X POST https://api.selfmade.express/folderlist \
  -H "Authorization: Bearer $TOKEN"

# 5. Get notes in folder
curl -X POST https://api.selfmade.express/foldernotes \
  -H "Authorization: Bearer $TOKEN" \
  -d "id=1"

# 6. Edit a note
curl -X POST https://api.selfmade.express/noteedit \
  -H "Authorization: Bearer $TOKEN" \
  -d "id=1&title=Updated Meeting Notes"

# 7. Delete a note
curl -X POST https://api.selfmade.express/notedelete \
  -H "Authorization: Bearer $TOKEN" \
  -d "id=1"
```

---

## React / React Native Integration

```javascript
// --- api.js — Reusable API helper ---
const API_URL = "https://api.selfmade.express";

const api = async (endpoint, params = {}, token = null) => {
  const headers = { "Content-Type": "application/x-www-form-urlencoded" };
  if (token) headers["Authorization"] = `Bearer ${token}`;

  const res = await fetch(`${API_URL}/${endpoint}`, {
    method: "POST",
    headers,
    body: new URLSearchParams(params),
  });
  return await res.json();
};

// --- Usage ---

// Login
const { access_token, refresh_token } = await api("login", {
  username: "myuser",
  password: "mypass",
});

// Create folder
await api("foldercreate", { name: "My Folder" }, access_token);

// List folders
const { folders } = await api("folderlist", {}, access_token);

// Create note
await api("notecreate", {
  title: "Hello",
  body: "World",
  folder_id: folders[0].id,
}, access_token);

// Get folder notes
const { notes } = await api("foldernotes", { id: folders[0].id }, access_token);

// Edit note
await api("noteedit", { id: notes[0].id, body: "Updated!" }, access_token);

// Refresh token when expired
const { access_token: newToken } = await api("refresh", { refresh_token });
```

---

## How to Replace Notes With Your Own Module

1. **Copy the `notes/` folder** and rename it (e.g. `products/`, `chat/`, `blog/`)
2. **Edit `load.php`** — change `NOTES_PATH` to your module name
3. **Write your migrations** in `Database/migrations/` — they auto-run
4. **Write Store classes** — your business logic (CRUD, validation, ownership)
5. **Write Controllers** — follow the same `requirePost → validateBearerToken → getAuthenticatedUser → business logic` pattern
6. **Update `src/load.php`** — add a `require_once` for your module loader
7. **Update `index.php`** — add a `Migration::run()` call for your module's migrations path

The auth system, token management, session handling, and user lookup are all handled for you. You just focus on your feature.

---

*Last updated: February 2026*
