# Stage 1: Security & Line-by-Line Vulnerability Remediation

Inspect relevant files point by point and line by line. Fix confirmed issues immediately and clearly.

## Checklist
1. **Secrets & Credentials Exposure:** Check client code, public configs, build output, and tracked files for API keys, tokens, private URLs, or secrets; move them to server-side environment variables and rotate exposed keys.
2. **HTTPS & Transport Security:** Enforce HTTPS/TLS, secure cookie flags (`HttpOnly`, `Secure`, `SameSite`), and safe redirect/protocol handling.
3. **Authentication & Session Management:** Verify credential handling, token/session expiration, refresh/rotation rules, and session invalidation on logout or password/role changes.
4. **Authorization & Access Control:** Verify authentication + ownership/role checks on every protected route, API endpoint, and admin action (prevent IDOR, broken object/function authorization, and privilege escalation).
5. **Input Validation & Sanitization:** Validate types, schemas, lengths, and allowed values on all untrusted inputs; sanitize/escape outputs to prevent XSS, code/command injection, and SSRF.
6. **Database & Query Safety:** Audit queries for string concatenation or unsafe raw interpolation; enforce parameterized queries, prepared statements, or safe ORM bindings.
7. **File Upload Hardening:** Enforce allowlists for file types/extensions, strict size limits, safe/non-predictable filenames, and storage outside executable web directories.
8. **Rate Limiting & Abuse Protection:** Apply rate limits and throttling to authentication, password resets, OTP/verification, and expensive or public endpoints.
9. **Database & Storage Permissions:** Apply least-privilege access on database roles, schemas, buckets, and storage policies.
10. **Dependency & Supply-Chain Scan:** Run the ecosystem's vulnerability audit (e.g., `npm audit`, `pip-audit`, `cargo audit`, `govulncheck`, etc.) and remediate high/critical risks.
11. **Sanitized Logging:** Remove secrets, tokens, passwords, session IDs, raw payloads, and sensitive PII from application and error logs.
12. **Security Headers & CORS:** Restrict CORS origins to trusted domains (never combine wildcard `*` origins with credentials) and configure appropriate security headers (`Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options` / `frame-ancestors`, `Referrer-Policy`, `Permissions-Policy`).

## Finding Format
- **Location:** `file:line`
- **Issue & Risk:** vulnerability type and impact
- **Fix:** exact change applied (or required deployment step if external)
