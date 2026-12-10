# Stage 1: Security and Line-by-Line Vulnerability Remediation

Inspect relevant files point by point and line by line. Fix confirmed issues immediately and clearly.

## Checklist
1. **Secrets and Credentials Exposure:** Check client code, public configs, build output, and tracked files for API keys, tokens, private URLs, or secrets; move them to server-side environment variables and rotate exposed keys.
2. **HTTPS and Transport Security:** Enforce HTTPS/TLS, secure cookie flags (`HttpOnly`, `Secure`, `SameSite`), and safe redirect or protocol handling.
3. **Authentication and Session Management:** Verify credential handling, token or session expiration, refresh or rotation rules, and session invalidation on logout or password and role changes.
4. **Authorization and Access Control:** Verify authentication plus ownership or role checks on every protected route, API endpoint, and admin action (prevent IDOR, broken object or function authorization, and privilege escalation).
5. **Input Validation and Sanitization:** Validate types, schemas, lengths, and allowed values on all untrusted inputs; sanitize or escape outputs to prevent XSS, code or command injection, and SSRF.
6. **Database and Query Safety:** Audit queries for string concatenation or unsafe raw interpolation; enforce parameterized queries, prepared statements, or safe ORM bindings.
7. **File Upload Hardening:** Enforce allowlists for file types and extensions, strict size limits, safe or non-predictable filenames, and storage outside executable web directories.
8. **Rate Limiting and Abuse Protection:** Apply rate limits and throttling to authentication, password resets, OTP or verification flows, and expensive or public endpoints.
9. **Database and Storage Permissions:** Apply least-privilege access on database roles, schemas, buckets, and storage policies.
10. **Dependency and Supply-Chain Scan:** Run the ecosystem's vulnerability audit (such as `npm audit`, `pip-audit`, `cargo audit`, or `govulncheck`) and remediate high or critical risks.
11. **Sanitized Logging:** Remove secrets, tokens, passwords, session IDs, raw payloads, and sensitive PII from application and error logs.
12. **Security Headers and CORS:** Restrict CORS origins to trusted domains (never combine wildcard `*` origins with credentials) and configure appropriate security headers (`Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options` or `frame-ancestors`, `Referrer-Policy`, `Permissions-Policy`).

## Finding Format
- **Location:** `file:line`
- **Issue and Risk:** vulnerability type and impact
- **Fix:** exact change applied (or required deployment step if external)
