# Database Schema

> Complete database schema reference for Guruprasanth API.

---

## Entity Relationship Diagram

```
┌──────────────────────────────────────────────────────────┐
│                          users                           │
├──────────────────┬───────────────────────────────────────┤
│ id               │ INT, AUTO_INCREMENT, PRIMARY KEY      │
│ username         │ VARCHAR(128), NOT NULL, UNIQUE        │
│ password         │ VARCHAR(256), NOT NULL                │
│ phone            │ VARCHAR(10), NOT NULL                 │
│ email            │ VARCHAR(64), NOT NULL, UNIQUE         │
│ blocked          │ INT, NOT NULL, DEFAULT 0              │
│ verified         │ TINYINT(1), NOT NULL, DEFAULT 0       │
│ verification_token│ VARCHAR(64), NULL                    │
│ token_expires_at │ TIMESTAMP, NULL                       │
│ reset_token      │ VARCHAR(64), NULL, DEFAULT NULL       │
│ reset_token_expires_at │ DATETIME, NULL, DEFAULT NULL    │
│ created_at       │ TIMESTAMP, DEFAULT CURRENT_TIMESTAMP  │
│ updated_at       │ TIMESTAMP, DEFAULT CURRENT_TIMESTAMP  │
│                  │         ON UPDATE CURRENT_TIMESTAMP    │
├──────────────────┴───────────────────────────────────────┤
│ INDEXES: idx_verification_token (verification_token)     │
└─────────────┬──────────────────────┬─────────────────────┘
              │ 1:N                  │ 1:N
              ▼                      ▼
┌─────────────────────────────┐   ┌─────────────────────────┐
│          sessions           │   │         folders          │
├──────────────┬──────────────┤   ├──────────────┬──────────┤
│ id           │ INT, PK      │   │ id           │ INT, PK  │
│ user_id      │ INT, FK→users│   │ name         │ VARCHAR  │
│ access_token │ VARCHAR, UQ  │   │ owner_id     │ FK→users │
│ refresh_token│ VARCHAR, UQ  │   │ created_at   │ TIMESTAMP│
│ expires_at   │ DATETIME     │   │ updated_at   │ TIMESTAMP│
│ valid        │ TINYINT, 1   │   └──────┬───────┴──────────┘
│ reference_token│ VARCHAR    │          │ 1:N
│ created_at   │ TIMESTAMP    │          ▼
└──────────────┴──────────────┘   ┌─────────────────────────┐
                                  │          notes           │
┌─────────────────────────────┐   ├──────────────┬──────────┤
│        migrations           │   │ id           │ INT, PK  │
├──────────────┬──────────────┤   │ title        │ VARCHAR  │
│ id           │ INT, PK      │   │ body         │ LONGTEXT │
│ migration    │ VARCHAR, UQ  │   │ folder_id    │ FK→folders│
│ ran_at       │ TIMESTAMP    │   │ owner_id     │ FK→users │
└──────────────┴──────────────┘   │ created_at   │ TIMESTAMP│
                                  │ updated_at   │ TIMESTAMP│
                                  └──────────────┴──────────┘
```

---

## Table: `users`

Stores registered user accounts and their verification/reset state.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `INT` | `AUTO_INCREMENT`, `PRIMARY KEY` | Unique user identifier |
| `username` | `VARCHAR(128)` | `NOT NULL`, `UNIQUE` | Login username (alphanumeric + underscores, 3-50 chars) |
| `password` | `VARCHAR(256)` | `NOT NULL` | Bcrypt-hashed password |
| `phone` | `VARCHAR(10)` | `NOT NULL` | 10-digit phone number |
| `email` | `VARCHAR(64)` | `NOT NULL`, `UNIQUE` | User email address |
| `blocked` | `INT` | `NOT NULL`, `DEFAULT 0` | `0` = active, `1` = blocked (cannot login) |
| `verified` | `TINYINT(1)` | `NOT NULL`, `DEFAULT 0` | `0` = email not verified, `1` = verified |
| `verification_token` | `VARCHAR(64)` | `NULL` | Token sent to email for verification |
| `token_expires_at` | `TIMESTAMP` | `NULL` | Expiry time of verification token |
| `reset_token` | `VARCHAR(64)` | `NULL`, `DEFAULT NULL` | Token for password reset |
| `reset_token_expires_at` | `DATETIME` | `NULL`, `DEFAULT NULL` | Expiry time of reset token (1 hour) |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Account creation time |
| `updated_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP ON UPDATE` | Last update time |

### Indexes
- `PRIMARY KEY` on `id`
- `UNIQUE` on `username`
- `UNIQUE` on `email`
- `idx_verification_token` on `verification_token`

---

## Table: `sessions`

Stores active user sessions with access and refresh tokens. Uses OAuth-style token prefixes (`a.` for access, `r.` for refresh) and soft-delete (`valid` flag) for logout.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `INT` | `AUTO_INCREMENT`, `PRIMARY KEY` | Unique session identifier |
| `user_id` | `INT` | `NOT NULL`, `FK → users(id)` | Associated user |
| `access_token` | `VARCHAR(512)` | `NOT NULL`, `UNIQUE` | Token for authenticating API requests (prefixed `a.`) |
| `refresh_token` | `VARCHAR(512)` | `NOT NULL`, `UNIQUE` | Token for refreshing expired access tokens (prefixed `r.`) |
| `expires_at` | `DATETIME` | `NOT NULL` | Session expiration time |
| `valid` | `TINYINT(1)` | `NOT NULL`, `DEFAULT 1` | `1` = active session, `0` = invalidated (logged out or rotated) |
| `reference_token` | `VARCHAR(512)` | `NULL` | Tracks session lineage — `auth_grant` for login, parent refresh token for rotated sessions |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Session creation time |

### Token Lifecycle
- **Login** creates a session with `valid=1` and `reference_token='auth_grant'`
- **Refresh** invalidates the old session (`valid=0`), creates a new one with `reference_token` pointing to the old refresh token
- **Logout** sets `valid=0` (soft-delete, session row preserved for audit)
- **Password reset** invalidates ALL sessions for the user

### Indexes
- `PRIMARY KEY` on `id`
- `UNIQUE` on `access_token`
- `UNIQUE` on `refresh_token`
- `idx_user_id` on `user_id`
- `idx_access_token` on `access_token`
- `idx_refresh_token` on `refresh_token`

### Foreign Keys
- `user_id` → `users(id)` with `ON DELETE CASCADE`

---

## Table: `folders` (Notes Module)

Stores folders for organizing notes. Each folder belongs to one user.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `INT` | `AUTO_INCREMENT`, `PRIMARY KEY` | Unique folder identifier |
| `name` | `VARCHAR(100)` | `NOT NULL` | Folder display name |
| `owner_id` | `INT` | `NOT NULL`, `FK → users(id)` | User who owns this folder |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Folder creation time |
| `updated_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP ON UPDATE` | Last modification time |

### Foreign Keys
- `owner_id` → `users(id)` with `ON DELETE CASCADE` (deleting user removes all their folders)

---

## Table: `notes` (Notes Module)

Stores individual notes. Each note belongs to a folder and a user.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `INT` | `AUTO_INCREMENT`, `PRIMARY KEY` | Unique note identifier |
| `title` | `VARCHAR(255)` | `NOT NULL` | Note title |
| `body` | `LONGTEXT` | `NULL` | Note content (any length) |
| `folder_id` | `INT` | `NOT NULL`, `FK → folders(id)` | Parent folder |
| `owner_id` | `INT` | `NOT NULL`, `FK → users(id)` | User who owns this note |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Note creation time |
| `updated_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP ON UPDATE` | Last edit time |

### Foreign Keys
- `folder_id` → `folders(id)` with `ON DELETE CASCADE` (deleting folder removes all its notes)
- `owner_id` → `users(id)` with `ON DELETE CASCADE` (deleting user removes all their notes)

---

## Table: `migrations`

Tracks which migration files have been executed. Managed automatically by `Migration::run()`.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `INT` | `AUTO_INCREMENT`, `PRIMARY KEY` | Auto-increment ID |
| `migration` | `VARCHAR(255)` | `NOT NULL`, `UNIQUE` | Migration filename (e.g. `01_users.up.sql`) |
| `ran_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | When this migration was executed |

---

## Migration System

Migrations are tracked **in the database** (the `migrations` table), not with flag files. Each migration runs exactly once — if it's already recorded, it's skipped. Safe to re-run on deploy, server restart, or new environments.

### Auth Migrations (`src/Database/migrations/`)

| File | Action |
|------|--------|
| `01_users.up.sql` | Creates `users` table |
| `02_sessions.up.sql` | Creates `sessions` table with FK to users |
| `03_verification.up.sql` | Adds `verified`, `verification_token`, `token_expires_at` to users |
| `04_password_reset.up.sql` | Adds `reset_token`, `reset_token_expires_at` to users |
| `05_sessions_oauth.up.sql` | Adds `valid`, `reference_token` to sessions |

### Notes Migrations (`notes/Database/migrations/`)

| File | Action |
|------|--------|
| `01_folders.up.sql` | Creates `folders` table with FK to users |
| `02_notes.up.sql` | Creates `notes` table with FK to folders and users |

All `.down.sql` files exist for rollback support.

---

## Engine & Charset

- **Engine:** InnoDB (supports transactions and foreign keys)
- **Charset:** utf8mb4 (full Unicode support including emojis)

---

*See also: [Environment Variables](Environment-Variables.md) · [Architecture](Architecture.md)*
