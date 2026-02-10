# Services Reference

> Technical reference for all service classes used by the API.

---

## Table of Contents

- [ValidationService](#validationservice)
- [PasswordService](#passwordservice)
- [TokenService](#tokenservice)
- [ResponseBuilder](#responsebuilder)
- [UserRepository](#userrepository)

---

## ValidationService

**File:** `src/Services/ValidationService.php`

Handles all input validation. Returns `null` on success or an error string on failure.

### Methods

#### `validateSignup(username, password, email, phone): ?string`

Validates all signup fields.

| Check | Rule | Error Message |
|-------|------|---------------|
| All fields non-empty | Required | `"All fields are required"` |
| Username length | 3–50 characters | `"Username must be 3-50 characters"` |
| Username format | `/^[a-zA-Z0-9_]+$/` | `"Username can only contain letters, numbers, and underscores"` |
| Email format | `FILTER_VALIDATE_EMAIL` | `"Invalid email format"` |
| Password length | Min 6 chars | `"Password must be at least 6 characters"` |
| Phone format | `/^[0-9]{10}$/` | `"Phone must be 10 digits"` |

#### `validateLogin(username, password): ?string`

| Check | Rule | Error Message |
|-------|------|---------------|
| Both non-empty | Required | `"Username and password are required"` |

#### `validateEmail(email): ?string`

| Check | Rule | Error Message |
|-------|------|---------------|
| Non-empty & valid | `FILTER_VALIDATE_EMAIL` | `"Valid email is required"` |

#### `validatePassword(password): ?string`

| Check | Rule | Error Message |
|-------|------|---------------|
| Length | Min 6 chars | `"Password must be at least 6 characters"` |

#### `validateToken(token): ?string`

| Check | Rule | Error Message |
|-------|------|---------------|
| Non-empty | Required | `"Token is required"` |

---

## PasswordService

**File:** `src/Services/PasswordService.php`

Handles password hashing and verification using bcrypt.

### Constructor

Reads `BCRYPT_COST` from environment (default: `10`).

### Methods

#### `hash(password): string`

Hashes a plaintext password using `PASSWORD_BCRYPT` with configured cost.

```php
$service = new PasswordService();
$hash = $service->hash('myPassword123');
// Returns: "$2y$10$..."
```

#### `verify(password, hash): bool`

Verifies a plaintext password against a bcrypt hash.

```php
$valid = $service->verify('myPassword123', $storedHash);
// Returns: true or false
```

#### `needsRehash(hash): bool`

Returns `true` if the hash was generated with a different bcrypt cost than currently configured.

#### `rehashIfNeeded(userRepo, userId, password, currentHash): void`

If the hash needs updating (cost changed), generates a new hash and updates the database. Called transparently during login.

---

## TokenService

**File:** `src/Services/TokenService.php`

Generates cryptographically secure random tokens and manages expiry.

### Methods

#### `generate(): string`

Generates a 64-character hex string using `random_bytes(32)`.

```php
$service = new TokenService();
$token = $service->generate();
// Returns: "a1b2c3d4e5f6...64 chars total"
```

#### `getExpiry(seconds): string`

Returns an ISO datetime string `seconds` from now.

```php
$expiry = $service->getExpiry(3600);
// Returns: "2026-02-10 15:30:00" (1 hour from now)
```

#### `isExpired(expiresAt): bool`

Checks if a datetime string is in the past.

```php
$expired = $service->isExpired('2026-02-09 12:00:00');
// Returns: true (if current time is past this)
```

---

## ResponseBuilder

**File:** `src/Services/ResponseBuilder.php`

Static methods that build standardized response arrays.

### Methods

#### `error(message): array`

```php
ResponseBuilder::error('Something went wrong');
// Returns: ['status' => 'FAILED', 'error' => 'Something went wrong']
```

#### `success(message, extra): array`

```php
ResponseBuilder::success('Done!', ['user_id' => 42]);
// Returns: ['status' => 'SUCCESS', 'msg' => 'Done!', 'user_id' => 42]
```

#### `loginResponse(user, session, message): array`

Builds the standardized login response:

```php
// Returns:
[
    'status' => 'SUCCESS',
    'msg' => 'Login successful',
    'user' => [
        'id' => 42,
        'username' => 'johndoe',
        'email' => 'john@example.com',
        'phone' => '9876543210',
        'created_at' => '2026-02-01 10:00:00'
    ],
    'access_token' => '...',
    'refresh_token' => '...',
    'expires_at' => '...'
]
```

#### `signupResponse(userId, username, emailSent, expiresAt): array`

Builds the standardized signup response.

#### `verificationNeeded(): array`

Returns the "email not verified" error:

```php
// Returns:
[
    'status' => 'FAILED',
    'error' => 'Please verify your email before logging in...',
    'verified' => false
]
```

---

## UserRepository

**File:** `src/Services/UserRepository.php`

All database queries related to the `users` table. Uses prepared statements exclusively.

### Query Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `findByUsernameOrEmail(identifier)` | Find user by username OR email (blocks blocked users) | `?array` |
| `findByEmail(email)` | Find user by email | `?array` |
| `findByVerificationToken(token)` | Find user by verification token | `?array` |
| `findByResetToken(token)` | Find user by password reset token | `?array` |
| `exists(username, email)` | Check if username or email is already taken | `?string` (error msg or null) |
| `findActiveSession(userId)` | Find non-expired session for a user | `?array` |

### Mutation Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `create(username, hash, email, phone, token, expiry)` | Insert new user | `?int` (user ID) |
| `markAsVerified(userId)` | Set `verified = 1`, clear verification token | `bool` |
| `updateVerificationToken(userId, token, expiry)` | Update verification token | `bool` |
| `updateResetToken(userId, token, expiry)` | Update password reset token | `bool` |
| `updatePassword(userId, hash)` | Update password, clear reset token | `bool` |
| `updatePasswordHash(userId, hash)` | Update password hash only (for rehash) | `bool` |

### Helper Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `isVerified(user)` | Check if user array has `verified = 1` | `bool` |

---

## Class Dependency Graph

```
Controller (base)
├── uses Session (token validation)
├── uses User (get authenticated user)
│
SignupController
└── uses Auth
    ├── ValidationService
    ├── UserRepository
    ├── PasswordService
    ├── TokenService
    ├── Email
    └── ResponseBuilder

LoginController
└── uses Auth
    ├── ValidationService
    ├── UserRepository
    ├── PasswordService
    ├── Session (create)
    └── ResponseBuilder

LogoutController
└── uses Session (delete)

RefreshController
└── uses Session (refresh)

VerifyController
└── uses Auth
    ├── ValidationService
    ├── UserRepository
    ├── TokenService
    └── ResponseBuilder

UserExistsController
└── uses User (lookup)

IsLoggedInController
└── uses Controller.getAuthenticatedUser()
    └── uses User (lookup)
```

---

*See also: [Architecture](Architecture.md) · [Database Schema](Database-Schema.md)*
