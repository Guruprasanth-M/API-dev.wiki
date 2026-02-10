# Guruprasanth API — Documentation

> **Version:** `0.1`  
> **Base URL:** `https://your-domain.com/api/`  
> **Content-Type:** `application/json`  
> **Authentication:** Bearer Token (access_token)

---

## Overview

Guruprasanth API is a RESTful authentication and user management API built with PHP. It provides a complete auth system including user registration, email verification, session management with token refresh, and password reset flows.

All endpoints accept `POST` requests and return JSON responses. Protected endpoints require a `Bearer` access token in the `Authorization` header.

---

## Table of Contents

### Getting Started
- [Authentication Overview](Authentication-Overview.md)
- [Error Handling](Error-Handling.md)
- [Database Schema](Database-Schema.md)

### Endpoints — Authentication
| # | Endpoint | Wiki | Auth Required |
|---|----------|------|:---:|
| 1 | `POST /signup` | [Signup](endpoints/Signup.md) | No |
| 2 | `POST /login` | [Login](endpoints/Login.md) | No |
| 3 | `POST /logout` | [Logout](endpoints/Logout.md) | Yes |
| 4 | `POST /refresh` | [Refresh Token](endpoints/Refresh.md) | No |

### Endpoints — Email Verification
| # | Endpoint | Wiki | Auth Required |
|---|----------|------|:---:|
| 5 | `POST /verify` | [Verify Email](endpoints/Verify.md) | No |
| 6 | `POST /resendverification` | [Resend Verification](endpoints/ResendVerification.md) | No |

### Endpoints — Password Reset
| # | Endpoint | Wiki | Auth Required |
|---|----------|------|:---:|
| 7 | `POST /requestpasswordreset` | [Request Password Reset](endpoints/RequestPasswordReset.md) | No |
| 8 | `POST /resetpassword` | [Reset Password](endpoints/ResetPassword.md) | No |

### Endpoints — User
| # | Endpoint | Wiki | Auth Required |
|---|----------|------|:---:|
| 9 | `POST /userexists` | [User Exists](endpoints/UserExists.md) | Optional |
| 10 | `POST /isloggedin` | [Is Logged In](endpoints/IsLoggedIn.md) | Yes |
| 11 | `POST /about` | [About](endpoints/About.md) | Yes |
| 12 | `POST /test` | [Test / Debug](endpoints/Test.md) | Yes |

### Endpoints — Notes (Folders)
| # | Endpoint | Wiki | Auth Required |
|---|----------|------|:---:|
| 13 | `POST /foldercreate` | [Create Folder](endpoints/FolderCreate.md) | Yes |
| 14 | `POST /folderlist` | [List Folders](endpoints/FolderList.md) | Yes |
| 15 | `POST /folderrename` | [Rename Folder](endpoints/FolderRename.md) | Yes |
| 16 | `POST /folderdelete` | [Delete Folder](endpoints/FolderDelete.md) | Yes |
| 17 | `POST /foldernotes` | [Folder Notes](endpoints/FolderNotes.md) | Yes |

### Endpoints — Notes (Notes)
| # | Endpoint | Wiki | Auth Required |
|---|----------|------|:---:|
| 18 | `POST /notecreate` | [Create Note](endpoints/NoteCreate.md) | Yes |
| 19 | `POST /noteget` | [Get Note](endpoints/NoteGet.md) | Yes |
| 20 | `POST /noteedit` | [Edit Note](endpoints/NoteEdit.md) | Yes |
| 21 | `POST /notedelete` | [Delete Note](endpoints/NoteDelete.md) | Yes |

### Architecture
- [Project Structure](Architecture.md)
- [Services Reference](Services-Reference.md)
- [Environment Variables](Environment-Variables.md)
- [Notes Module — Building on Top of Auth](Notes-Module.md)

---

## Quick Start

### 1. Register a new user
```bash
curl -X POST https://your-domain.com/api/signup \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=johndoe&password=secret123&email=john@example.com&phone=9876543210"
```

### 2. Verify email
```bash
curl -X POST https://your-domain.com/api/verify \
  -d "token=<verification_token_from_email>"
```

### 3. Login
```bash
curl -X POST https://your-domain.com/api/login \
  -d "username=johndoe&password=secret123"
```

### 4. Use access token on protected routes
```bash
curl -X POST https://your-domain.com/api/about \
  -H "Authorization: Bearer <access_token>"
```

### 5. Refresh expired token
```bash
curl -X POST https://your-domain.com/api/refresh \
  -d "refresh_token=<refresh_token>"
```

### 6. Logout
```bash
curl -X POST https://your-domain.com/api/logout \
  -H "Authorization: Bearer <access_token>"
```

---

## Response Format

All responses follow this structure:

### Success
```json
{
  "status": "SUCCESS",
  "msg": "Human-readable message",
  ...additional fields
}
```

### Error
```json
{
  "status": "FAILED",
  "error": "Human-readable error description"
}
```

### HTTP Status Codes Used

| Code | Meaning | When |
|------|---------|------|
| `200` | OK | Successful operation |
| `201` | Created | User registered successfully |
| `400` | Bad Request | Missing/invalid parameters, validation errors |
| `401` | Unauthorized | Invalid credentials, expired/missing token |
| `403` | Forbidden | Email not verified |
| `404` | Not Found | Endpoint or resource not found |
| `405` | Method Not Allowed | Non-POST request to POST-only endpoint |
| `503` | Service Unavailable | Database connection failure |

---

## Authentication Flow

```
┌──────────┐     ┌──────────┐     ┌──────────────┐     ┌───────────┐
│  Signup   │────▶│  Verify  │────▶│    Login     │────▶│  Use API  │
│           │     │  Email   │     │              │     │           │
└──────────┘     └──────────┘     └──────┬───────┘     └─────┬─────┘
                                         │                    │
                                         ▼                    ▼
                                  ┌──────────────┐    ┌──────────────┐
                                  │ access_token │    │   Refresh    │
                                  │ refresh_token│    │   Token      │
                                  └──────────────┘    └──────────────┘
```

---

*Last updated: February 2026*
