# Project Architecture

> How the codebase is organized and how requests flow through the system.

---

## Directory Structure

```
api/
├── .env                          # Environment variables (DB, email, tokens)
├── composer.json                 # PHP dependencies (vlucas/phpdotenv)
├── vendor/                       # Composer autoload & dependencies
│
├── htdocs/                       # Web-accessible root
│   ├── index.php                 # API entry point — instantiates API class
│   └── web.php                   # API dashboard (HTML UI)
│
├── src/                          # Application source code
│   ├── load.php                  # Bootstrap — loads all classes in order
│   │
│   ├── Core/                     # Framework core
│   │   ├── REST.php              # HTTP handler — parses input, sends responses
│   │   ├── Controller.php        # Base controller — auth helpers, param extraction
│   │   └── Router.php            # Auto-discovers and dispatches controllers
│   │
│   ├── Controllers/              # Endpoint handlers (one per endpoint)
│   │   ├── SignupController.php
│   │   ├── LoginController.php
│   │   ├── LogoutController.php
│   │   ├── RefreshController.php
│   │   ├── VerifyController.php
│   │   ├── ResendVerificationController.php
│   │   ├── RequestPasswordResetController.php
│   │   ├── ResetPasswordController.php
│   │   ├── UserExistsController.php
│   │   ├── IsLoggedInController.php
│   │   ├── AboutController.php
│   │   └── TestController.php
│   │
│   ├── Store/                    # Business logic layer
│   │   ├── Auth.php              # Authentication operations (signup, login, verify, etc.)
│   │   ├── Session.php           # Session CRUD (create, validate, refresh, delete)
│   │   ├── User.php              # User lookup (by username, email, phone, token)
│   │   └── Email.php             # Email sending via raw SMTP
│   │
│   ├── Services/                 # Utility services
│   │   ├── ValidationService.php # Input validation rules
│   │   ├── ResponseBuilder.php   # Standardized response formatting
│   │   ├── TokenService.php      # Token generation and expiry checks
│   │   ├── PasswordService.php   # Bcrypt hashing, verification, rehashing
│   │   └── UserRepository.php    # User database queries (CRUD)
│   │
│   └── Database/                 # Database layer
│       ├── Connection.php        # MySQLi singleton connection
│       ├── Migration.php         # Auto-runs SQL migrations
│       └── migrations/           # SQL migration files (up/down)
│           ├── 01_users.up.sql
│           ├── 01_users.down.sql
│           ├── 02_sessions.up.sql
│           ├── 02_sessions.down.sql
│           ├── 03_verification.up.sql
│           ├── 03_verification.down.sql
│           ├── 04_password_reset.up.sql
│           ├── 04_password_reset.down.sql
│           ├── 05_sessions_oauth.up.sql
│           └── 05_sessions_oauth.down.sql
│
├── notes/                        # Notes module (optional, removable)
│   ├── load.php                  # Module bootstrap — defines NOTES_PATH
│   ├── Controllers/              # Notes endpoint handlers
│   │   ├── FolderCreateController.php
│   │   ├── FolderListController.php
│   │   ├── FolderRenameController.php
│   │   ├── FolderDeleteController.php
│   │   ├── FolderNotesController.php
│   │   ├── NoteCreateController.php
│   │   ├── NoteGetController.php
│   │   ├── NoteEditController.php
│   │   └── NoteDeleteController.php
│   ├── Store/                    # Notes business logic
│   │   ├── Folder.php
│   │   └── Note.php
│   └── Database/
│       └── migrations/
│           ├── 01_folders.up.sql
│           ├── 01_folders.down.sql
│           ├── 02_notes.up.sql
│           └── 02_notes.down.sql
│
└── wiki/                         # This documentation
```

---

## Request Lifecycle

```
  HTTP Request (POST /login)
         │
         ▼
  ┌──────────────────┐
  │   htdocs/index.php │  Entry point
  │   new API()        │  Extends REST
  └────────┬───────────┘
           │
           ▼
  ┌──────────────────┐
  │   REST::__construct() │  Parses input (POST body, GET params, JSON)
  │   REST::inputs()      │  Sanitizes all input
  └────────┬──────────────┘
           │
           ▼
  ┌──────────────────┐
  │   Database::getConnection() │  MySQL persistent connection
  │   Migration::run()          │  Auto-runs pending migrations
  └────────┬────────────────────┘
           │
           ▼
  ┌──────────────────┐
  │   API::processApi() │  Gets endpoint from $_REQUEST['request']
  └────────┬────────────┘
           │
           ▼
  ┌──────────────────┐
  │   Router::dispatch() │  Strips slashes, lowercases endpoint
  │   Router::resolveController() │  Scans Controllers/ for matching class
  └────────┬──────────────────────┘
           │
           ▼
  ┌──────────────────┐
  │   LoginController::handle() │  Controller-specific logic
  │   └── Auth::login()         │  Business logic in Store/
  │       ├── ValidationService │  Validates input
  │       ├── UserRepository    │  DB queries
  │       ├── PasswordService   │  Verifies password
  │       ├── Session::create() │  Creates tokens
  │       └── ResponseBuilder   │  Formats response
  └────────┬────────────────────┘
           │
           ▼
  ┌──────────────────┐
  │   REST::response() │  Sets HTTP status code + headers
  │   json_encode()    │  Outputs JSON
  │   exit             │  Terminates
  └────────────────────┘
```

---

## Auto-Discovery Routing

The `Router` class automatically discovers controllers by scanning the `Controllers/` directory:

```
URL: /api/login
     └─ endpoint = "login"
     └─ scans for: *Controller.php
     └─ matches: LoginController.php
     └─ class name: LoginController
     └─ calls: (new LoginController(...))->handle()
```

**Convention:** To add a new endpoint, create `{Name}Controller.php` in `src/Controllers/` (or in a module's `Controllers/` directory). The endpoint URL is the class name minus "Controller", lowercased.

| File Name | URL Endpoint | Module |
|-----------|-------------|--------|
| `SignupController.php` | `/signup` | Auth |
| `LoginController.php` | `/login` | Auth |
| `UserExistsController.php` | `/userexists` | Auth |
| `RequestPasswordResetController.php` | `/requestpasswordreset` | Auth |
| `FolderCreateController.php` | `/foldercreate` | Notes |
| `NoteCreateController.php` | `/notecreate` | Notes |

---

## Layer Responsibilities

### Controllers (`src/Controllers/`)
- Thin — only HTTP-level concerns
- Validate HTTP method (`requirePost()`)
- Check required parameters (`requireParams()`)
- Validate authentication (`validateBearerToken()`)
- Delegate to Store/Service classes
- Set HTTP status code

### Store (`src/Store/`)
- Business logic and orchestration
- `Auth.php` — coordinates signup, login, verify, reset
- `Session.php` — token CRUD directly on sessions table
- `User.php` — user lookup by various fields
- `Email.php` — SMTP email delivery

### Services (`src/Services/`)
- Single-responsibility utilities
- `ValidationService` — input format validation
- `PasswordService` — bcrypt operations
- `TokenService` — random token generation + expiry checks
- `ResponseBuilder` — consistent response formatting
- `UserRepository` — all user table queries

### Database (`src/Database/`)
- `Connection.php` — MySQLi singleton with persistent connections
- `Migration.php` — tracks migrations in a `migrations` DB table, auto-runs pending `.up.sql` files on startup (idempotent — safe to re-run)

---

## Adding a New Endpoint

1. Create `src/Controllers/MyFeatureController.php`:

```php
<?php
declare(strict_types=1);

class MyFeatureController extends Controller
{
    public function handle(): array
    {
        if ($error = $this->requirePost()) return $error;
        if ($error = $this->validateBearerToken()) return $error;  // if protected

        // Your logic here

        return [
            'status' => 'SUCCESS',
            'msg' => 'It works!',
            'code' => 200
        ];
    }
}
```

2. The endpoint is **automatically available** at `POST /myfeature`

No routing configuration needed.

---

## Notes Module (Optional)

The `notes/` directory is a **self-contained module** that demonstrates how to build features on top of the auth API. It can be removed entirely without affecting the core auth system.

### How It Plugs In
1. `src/load.php` conditionally loads `notes/load.php` if it exists
2. `notes/load.php` defines `NOTES_PATH` and auto-loads its Store + Controller classes
3. `Router.php` scans `notes/Controllers/` in addition to `src/Controllers/` when `NOTES_PATH` is defined
4. `index.php` runs notes migrations from `notes/Database/migrations/` if the directory exists

### Module Structure
- **Controllers** — 9 endpoints (folder CRUD + note CRUD), all require bearer token authentication
- **Store** — `Folder.php` and `Note.php` handle business logic and DB access
- **Migrations** — separate from auth migrations, tracked in the same `migrations` table

### Building Your Own Module
Replace the `notes/` folder with your own module. Just follow the same pattern:
1. Create `yourmodule/load.php` defining a path constant
2. Add controllers extending `Controller`
3. Add store classes for business logic
4. Add `.up.sql` / `.down.sql` migrations

See [Notes Module Guide](Notes-Module.md) for the complete walkthrough.

---

*See also: [Services Reference](Services-Reference.md) · [Database Schema](Database-Schema.md) · [Environment Variables](Environment-Variables.md)*
