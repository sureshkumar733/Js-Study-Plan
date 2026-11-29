# Day 06 - Security, Accessibility, i18n & Observability

> **Phase:** Phase 3: Performance, Security & A11y | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Defend against XSS & CSRF, choose safe token storage, design keyboard/screen-reader-accessible widgets, and add RUM/Error Boundaries.

## 2. Documentation to Read
- [Frontend Security (XSS, CSRF, Auth)](../07-SECURITY-A11Y-AND-OBSERVABILITY/01-Frontend-Security-XSS-CSRF-Auth.md)
- [Accessibility, i18n & Observability](../07-SECURITY-A11Y-AND-OBSERVABILITY/02-Accessibility-I18n-And-Observability.md)

## 3. Hands-On Design Drill (30 mins)
Audit a **Rich-Text Comment Box + Modal Dialog**:
1. How do you safely render user-submitted HTML/Markdown?
2. List the 4 keyboard/ARIA requirements for the Modal Dialog.

## 4. Interview Practice Questions
1. Why is storing a refresh token in `HttpOnly` cookie safer than `localStorage`?
2. What is the difference between a **Focus Trap** and **Roving `tabindex`**?
3. How do CSS logical properties (`margin-inline-start`) help with i18n?

<details>
<summary>Quick Answers</summary>

1. `HttpOnly` cookies cannot be read by JavaScript (`document.cookie`), protecting them from XSS theft (pair with `SameSite=Lax/Strict` for CSRF protection).
2. Focus Trap keeps `Tab` cycling inside a modal/drawer; Roving `tabindex` lets `Arrow` keys move focus inside a menu/listbox/toolbar while keeping the whole widget as a single `Tab` stop.
3. They automatically flip left/right spacing when `<html dir="rtl">` is active, eliminating duplicate RTL CSS rules.
</details>
