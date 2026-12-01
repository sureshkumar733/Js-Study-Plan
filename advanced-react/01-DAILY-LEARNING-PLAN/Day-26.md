# Day 26 - Security (XSS), Auth Token Refresh Queue & Route Guards

> **Phase:** Phase 4: Server State, Forms, Testing & Security | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Prevent XSS vulnerabilities in React, implement role-based route guards, and handle **concurrent 401 token refresh** without firing duplicate refresh calls.

## 2. Documentation to Read
- [3-Year React + TypeScript Interview Checklist & Mocks](../08-CAPSTONE-AND-INTERVIEW-PREP/01-3-Year-React-Interview-Checklist-And-Mocks.md)

## 3. Hands-On React + TS Practice (`src/days/day-26/`)
1. **XSS & Safe Rendering Lab:**
   - Demonstrate how React escapes `{userInput}` by default, vs how `dangerouslySetInnerHTML` or `href={userUrl}` (`javascript:alert(1)`) can still cause XSS.
   - Write a `sanitizeUrl(url: string)` helper allowing only `http:` / `https:`.
2. **Concurrent 401 Token Refresh Queue:**
   - Write a mock `apiClient` where 3 parallel requests fail with `401 Unauthorized`.
   - Implement a **single-flight `refreshTokenPromise`** so `/refresh` is called **only once**, and all 3 failed requests automatically retry with the new token!
3. **RBAC `<ProtectedRoute allowedRoles={['admin']} />`:**
   - Gate a component based on auth + role state.

## 4. Interview Practice Questions
1. Does React protect you from all XSS attacks automatically?
2. Why is storing JWTs in `HttpOnly; Secure; SameSite=Lax` cookies safer than `localStorage`?
3. What happens if 5 API calls return `401` simultaneously and you don't queue/deduplicate the refresh token request?

<details>
<summary>Quick Answers</summary>

1. No. `dangerouslySetInnerHTML`, unsanitized `href="javascript:..."`, and SSR hydration injection can still execute scripts.
2. Any JS running on the page (including third-party scripts or XSS) can read `localStorage`, whereas `HttpOnly` cookies are inaccessible to `document.cookie` / JS.
3. All 5 trigger `/refresh` at once. With rotating refresh tokens, the first succeeds and invalidates the old token, causing the other 4 to fail and log the user out!
</details>
