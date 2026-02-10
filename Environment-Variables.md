# Environment Variables

> All configuration variables used by the API, loaded from the `.env` file.

---

## Setup

Environment variables are loaded from the `.env` file in the project root using [vlucas/phpdotenv](https://github.com/vlucas/phpdotenv).

Create a `.env` file in the project root:

```bash
cp .env.example .env
```

---

## Required Variables

### Database

| Variable | Type | Example | Description |
|----------|------|---------|-------------|
| `DB_SERVER` | `string` | `127.0.0.1` | MySQL server hostname/IP |
| `DB_USERNAME` | `string` | `root` | MySQL username |
| `DB_PASSWORD` | `string` | `secret` | MySQL password |
| `DB_NAME` | `string` | `api_db` | Database name |
| `DB_CONNECT_TIMEOUT` | `integer` | `5` | Connection timeout in seconds (default: 5) |

### Authentication

| Variable | Type | Example | Description |
|----------|------|---------|-------------|
| `SESSION_TOKEN_EXPIRE` | `integer` | `86400` | Access token lifetime in seconds (86400 = 24 hours) |
| `VERIFICATION_TOKEN_EXPIRE` | `integer` | `86400` | Email verification token lifetime in seconds |
| `BCRYPT_COST` | `integer` | `10` | Bcrypt hashing cost factor (higher = more secure but slower) |

### Email

| Variable | Type | Example | Description |
|----------|------|---------|-------------|
| `EMAIL` | `string` | `noreply@example.com` | Gmail address for sending emails |
| `EMAIL_PASSWORD` | `string` | `app-password` | Gmail App Password (not regular password) |
| `EMAIL_FROM_NAME` | `string` | `Guruprasanth API` | Sender display name |
| `APP_URL` | `string` | `https://your-domain.com` | Base URL for verification/reset links in emails |

### Development

| Variable | Type | Example | Description |
|----------|------|---------|-------------|
| `DEVELOPMENT_MODE` | `string` | `true` | When `"true"`, emails are logged instead of sent |

---

## Example `.env` File

```env
# Database Configuration
DB_SERVER=127.0.0.1
DB_USERNAME=root
DB_PASSWORD=your_mysql_password
DB_NAME=guruprasanth_api

# Session Configuration  
SESSION_TOKEN_EXPIRE=86400
VERIFICATION_TOKEN_EXPIRE=86400
BCRYPT_COST=10

# Email Configuration (Gmail SMTP)
EMAIL=your-email@gmail.com
EMAIL_PASSWORD=your-app-password
EMAIL_FROM_NAME=Guruprasanth API
APP_URL=https://your-domain.com

# Development Mode (set to false in production)
DEVELOPMENT_MODE=true
```

---

## Notes

- **Gmail App Password:** You need to generate an "App Password" in your Google Account settings (Security → 2-Step Verification → App Passwords). Regular Gmail passwords won't work.
- **DEVELOPMENT_MODE:** When set to `"true"`, email sending is skipped and logged to `error_log` instead. Set to `"false"` in production.
- **BCRYPT_COST:** The default of `10` is fine for most cases. Increasing it makes hashing slower (more secure against brute force). If you change this value, existing passwords are automatically rehashed on next login.
- **SESSION_TOKEN_EXPIRE:** This value in seconds determines how long a session lasts. `86400` = 1 day, `604800` = 1 week, `2592000` = 30 days.

---

## Defaults

If a variable is not set, these defaults are used:

| Variable | Default |
|----------|---------|
| `DB_SERVER` | `127.0.0.1` |
| `DB_USERNAME` | `root` |
| `DB_PASSWORD` | *(empty)* |
| `DB_NAME` | *(empty)* |
| `DB_CONNECT_TIMEOUT` | `5` |
| `SESSION_TOKEN_EXPIRE` | *(none — required)* |
| `VERIFICATION_TOKEN_EXPIRE` | `86400` |
| `BCRYPT_COST` | `10` |
| `EMAIL` | *(empty)* |
| `EMAIL_PASSWORD` | *(empty)* |
| `EMAIL_FROM_NAME` | `API` |
| `APP_URL` | *(empty)* |
| `DEVELOPMENT_MODE` | `false` |

---

*See also: [Architecture](Architecture.md) · [Database Schema](Database-Schema.md)*
