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
- [Authentication Overview](Authentication-Overview)
- [Error Handling](Error-Handling)
- [Database Schema](Database-Schema)

### Endpoints — Authentication
| # | Endpoint | Wiki | Auth Required |
|---|----------|------|:---:|
| 1 | `POST /signup` | [Signup](Signup) | No |
| 2 | `POST /login` | [Login](Login) | No |
| 3 | `POST /logout` | [Logout](Logout) | Yes |
| 4 | `POST /refresh` | [Refresh Token](Refresh) | No |

### Endpoints — Email Verification
| # | Endpoint | Wiki | Auth Required |
|---|----------|------|:---:|
| 5 | `POST /verify` | [Verify Email](Verify) | No |
| 6 | `POST /resendverification` | [Resend Verification](ResendVerification) | No |

### Endpoints — Password Reset
| # | Endpoint | Wiki | Auth Required |
|---|----------|------|:---:|
| 7 | `POST /requestpasswordreset` | [Request Password Reset](RequestPasswordReset) | No |
| 8 | `POST /resetpassword` | [Reset Password](ResetPassword) | No |

### Endpoints — User
| # | Endpoint | Wiki | Auth Required |
|---|----------|------|:---:|
| 9 | `POST /userexists` | [User Exists](UserExists) | Optional |
| 10 | `POST /isloggedin` | [Is Logged In](IsLoggedIn) | Yes |
| 11 | `POST /about` | [About](About) | Yes |
| 12 | `POST /test` | [Test / Debug](Test) | Yes |

### Endpoints — Notes (Folders)
| # | Endpoint | Wiki | Auth Required |
|---|----------|------|:---:|
| 13 | `POST /foldercreate` | [Create Folder](FolderCreate) | Yes |
| 14 | `POST /folderlist` | [List Folders](FolderList) | Yes |
| 15 | `POST /folderrename` | [Rename Folder](FolderRename) | Yes |
| 16 | `POST /folderdelete` | [Delete Folder](FolderDelete) | Yes |
| 17 | `POST /foldernotes` | [Folder Notes](FolderNotes) | Yes |

### Endpoints — Notes (Notes)
| # | Endpoint | Wiki | Auth Required |
|---|----------|------|:---:|
| 18 | `POST /notecreate` | [Create Note](NoteCreate) | Yes |
| 19 | `POST /noteget` | [Get Note](NoteGet) | Yes |
| 20 | `POST /noteedit` | [Edit Note](NoteEdit) | Yes |
| 21 | `POST /notedelete` | [Delete Note](NoteDelete) | Yes |

### Architecture
- [Project Structure](Architecture)
- [Services Reference](Services-Reference)
- [Environment Variables](Environment-Variables)
- [Notes Module — Building on Top of Auth](Notes-Module)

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
