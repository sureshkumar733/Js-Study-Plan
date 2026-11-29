# 02 - Accessibility (a11y), i18n & Observability

## 1. Accessibility (a11y) Essentials

Interviewers love when you proactively design for keyboard and screen-reader users:
- **Semantic HTML first:** `<button>`, `<nav>`, `<main>`, `<dialog>` over `<div onClick>`.
- **Keyboard Navigation:**
  - **Focus Trap:** Modals/drawers must trap `Tab` / `Shift+Tab` inside and restore focus to the trigger element on close.
  - **Roving `tabindex`:** Menus, toolbars, and typeahead lists use `ArrowUp`/`ArrowDown` with `tabindex="0"` on the active item and `tabindex="-1"` on others.
  - **Escape:** Always closes popovers/modals/autocomplete dropdowns.
- **ARIA:**
  - Typeahead: `role="combobox"`, `aria-expanded`, `aria-controls`, `aria-activedescendant`.
  - Live updates (toasts, chat messages): `aria-live="polite"` (or `"assertive"` for critical errors).

---

## 2. Internationalization (i18n) & RTL

- **Formatting:** Use native `Intl.DateTimeFormat`, `Intl.NumberFormat`, `Intl.PluralRules` instead of hardcoded string templates.
- **RTL Support:** Use CSS logical properties (`margin-inline-start`, `padding-inline-end`, `inset-inline-start`) instead of `left`/`right`, and set `<html dir="rtl" lang="ar">`.
- **Bundle Size:** Load only the active locale dictionary dynamically.

---

## 3. Observability, Error Handling & Rollouts

- **Error Boundaries:** Isolate widget crashes (e.g., a broken chart shouldn't crash the entire dashboard) with a fallback UI + "Retry" button.
- **Global Handlers:** `window.onerror` and `unhandledrejection` sent to Sentry/Datadog with source maps.
- **RUM (Real User Monitoring):** Track real-world LCP, INP, CLS (`web-vitals` library) segmented by device/network.
- **Feature Flags:** Decouple deployment from release; enable instant kill-switches for risky UI changes.
