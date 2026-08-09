# CircuitTecture Security Policy & Architecture

## Overview
CircuitTecture is an interactive IoT circuit simulator designed for secure execution of embedded simulation logic, circuit net solving, and administrative controls.

## Threat Model & Security Controls

### 1. Database & Injection Defenses
- **SQLite Parameterized Statements**: All database operations use `better-sqlite3` parameterized statements. Raw SQL string concatenation is strictly prohibited.
- **Input Sanitization**: User inputs (names, project labels, descriptions, code, custom components) are validated and sanitized at the REST boundary.
- **XSS Protection**: User-generated content rendered in the DOM is escaped using `CS.esc()` or rendered inside isolated iframe/Worker sandboxes.

### 2. Session Management & Auth
- **Cookie Security**: Authentication session cookies (`cf_session` / `cs_sid`) are flagged with `HttpOnly`, `SameSite=Lax`, and `Secure` (in production).
- **Session Lifespan & Rotation**: Sessions expire after 7 days by default. Password changes immediately invalidate all active sessions for that user.
- **Passswords**: Hashed using `crypto.scryptSync` with unique 16-byte random salts and constant-time comparison (`crypto.timingSafeEqual`).

### 3. CSRF & Rate Limiting
- **CSRF Tokens**: All state-changing API endpoints (`POST`, `PUT`, `DELETE`, `PATCH`) validate the `X-CSRF-Token` header matching the active session CSRF secret.
- **Rate Limiting**: Per-IP sliding-window rate limiting is enforced on sensitive routes including signup, login, project creation, password change, and administrative settings updates.

### 4. Custom Component Sandbox
- **Web Worker Isolation**: User-defined custom component simulation scripts run inside an isolated Web Worker sandbox with no direct DOM or network access.

### 5. Security Headers
The server automatically applies the following security headers to all responses:
- `Content-Security-Policy`: Restricts scripts, styles, fonts, workers, and connections to trusted origins.
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN`
- `Referrer-Policy: strict-origin-when-cross-origin`

### 6. Observability & Health Checks
- **Structured Logging**: HTTP requests log method, path, status, latency, and request correlation IDs.
- **Health Checks**: `/healthz` and `/api/health` verify active database query execution before returning HTTP 200 OK.
