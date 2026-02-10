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
└─────────────────────────┬────────────────────────────────┘
                          │ 1:N
                          ▼
┌──────────────────────────────────────────────────────────┐
│                        sessions                          │
├──────────────────┬───────────────────────────────────────┤
│ id               │ INT, AUTO_INCREMENT, PRIMARY KEY      │
│ user_id          │ INT, NOT NULL, FK → users(id)         │
│ access_token     │ VARCHAR(512), NOT NULL, UNIQUE        │
│ refresh_token    │ VARCHAR(512), NOT NULL, UNIQUE        │
│ expires_at       │ DATETIME, NOT NULL                    │
│ created_at       │ TIMESTAMP, DEFAULT CURRENT_TIMESTAMP  │
├──────────────────┴───────────────────────────────────────┤
│ INDEXES: idx_user_id, idx_access_token, idx_refresh_token│
│ FK: user_id → users(id) ON DELETE CASCADE                │
└──────────────────────────────────────────────────────────┘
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

Stores active user sessions with access and refresh tokens.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `INT` | `AUTO_INCREMENT`, `PRIMARY KEY` | Unique session identifier |
| `user_id` | `INT` | `NOT NULL`, `FK → users(id)` | Associated user |
| `access_token` | `VARCHAR(512)` | `NOT NULL`, `UNIQUE` | Token for authenticating API requests |
| `refresh_token` | `VARCHAR(512)` | `NOT NULL`, `UNIQUE` | Token for refreshing expired access tokens |
| `expires_at` | `DATETIME` | `NOT NULL` | Session expiration time |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Session creation time |

### Indexes
- `PRIMARY KEY` on `id`
- `UNIQUE` on `access_token`
- `UNIQUE` on `refresh_token`
- `idx_user_id` on `user_id`
- `idx_access_token` on `access_token`
- `idx_refresh_token` on `refresh_token`

### Foreign Keys
- `user_id` → `users(id)` with `ON DELETE CASCADE` (when user is deleted, all their sessions are removed)

---

## Migration Files

Migrations are located in `src/Database/migrations/` and run automatically on each API request via `Migration::run()`.

| File | Action |
|------|--------|
| `01_users.up.sql` | Creates `users` table |
| `01_users.down.sql` | Drops `users` table |
| `02_sessions.up.sql` | Creates `sessions` table with FK to users |
| `02_sessions.down.sql` | Drops `sessions` table |
| `03_verification.up.sql` | Adds `verified`, `verification_token`, `token_expires_at` to users |
| `03_verification.down.sql` | Removes verification columns from users |
| `04_password_reset.up.sql` | Adds `reset_token`, `reset_token_expires_at` to users |
| `04_password_reset.down.sql` | Removes password reset columns from users |

---

## Engine & Charset

- **Engine:** InnoDB (supports transactions and foreign keys)
- **Charset:** utf8mb4 (full Unicode support including emojis)

---

*See also: [Environment Variables](Environment-Variables.md) · [Architecture](Architecture.md)*
