# 01 - Frontend Security (XSS, CSRF, CSP & Auth)

## 1. Cross-Site Scripting (XSS)

Attacker injects malicious JS into your page, stealing tokens or acting as the user.
- **Types:** Stored (from DB), Reflected (from URL query), DOM-based (client JS writes `location.search` to `innerHTML`).
- **Defenses:**
  1. Use framework auto-escaping (JSX `{value}` escapes HTML) and `textContent` instead of `innerHTML`.
  2. If rich HTML is required, sanitize with **DOMPurify** before rendering.
  3. **CSP (Content-Security-Policy):** `default-src 'self'; script-src 'self' 'nonce-...'` blocks inline scripts and unauthorized external domains.

---

## 2. Cross-Site Request Forgery (CSRF)

Malicious site tricks the user's browser into sending an authenticated request (cookies are attached automatically).
- **Defenses:**
  1. `Set-Cookie: SameSite=Lax` (or `Strict`) + `HttpOnly` + `Secure`.
  2. Anti-CSRF token (double-submit cookie or custom header `X-CSRF-Token` verified by server).
  3. Check `Origin` / `Referer` headers on state-changing requests.

---

## 3. Auth Token Storage Tradeoffs

| Storage | XSS Vulnerable? | CSRF Vulnerable? | Recommendation |
|---------|-----------------|------------------|----------------|
| `localStorage` | **Yes** (any JS can read it) | No | Avoid for sensitive JWTs/refresh tokens |
| `HttpOnly` Cookie | **No** (JS cannot read it) | Mitigated with `SameSite=Lax/Strict` | **Best** for session/refresh tokens |
| In-Memory (JS variable) | Only during active session | No | **Best** for short-lived access tokens (paired with `HttpOnly` refresh token) |
