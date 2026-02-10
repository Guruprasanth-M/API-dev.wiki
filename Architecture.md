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
│           └── 04_password_reset.down.sql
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

**Convention:** To add a new endpoint, create `{Name}Controller.php` in `src/Controllers/`. The endpoint URL is the class name minus "Controller", lowercased.

| File Name | URL Endpoint |
|-----------|-------------|
| `SignupController.php` | `/signup` |
| `LoginController.php` | `/login` |
| `UserExistsController.php` | `/userexists` |
| `RequestPasswordResetController.php` | `/requestpasswordreset` |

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
- `Migration.php` — auto-runs `.up.sql` files on startup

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

*See also: [Services Reference](Services-Reference) · [Database Schema](Database-Schema) · [Environment Variables](Environment-Variables)*
