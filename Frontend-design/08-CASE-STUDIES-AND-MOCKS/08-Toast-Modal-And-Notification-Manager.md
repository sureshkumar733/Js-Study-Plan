# Case Study 8: Global Toast, Modal & Notification Manager

> **Prompt:** Design a reusable Toast/Modal/Dialog system used across a large web application.

## R — Requirements
- **Functional:** Trigger toasts/modals imperatively from anywhere (even outside React, e.g., in an Axios/fetch interceptor: `toast.error('Session expired')`), stack multiple toasts, auto-dismiss with pause-on-hover, nested/stacked modals.
- **Non-Functional:** Zero z-index wars, full keyboard & screen-reader accessibility, clean unmount animations.

## A — Architecture
```
[ Any JS / Component ] --toast.success()--> [ Pub-Sub Event Bus / Store ]
                                                      |
                                                      v
                                        [ <ToastContainer /> via Portal ]
```
- **Portal Rendering:** Render into `#portal-root` at the end of `<body>` to escape parent `overflow: hidden` and `z-index` stacking contexts.

## D — Data Model
```ts
interface ToastItem {
  id: string;
  type: 'success' | 'error' | 'info' | 'warning';
  message: string;
  durationMs: number; // e.g., 3000; 0 = sticky
}
```

## I — Interface / API
- **Imperative API:** `toast.success(msg, opts)`, `toast.dismiss(id)`
- **Declarative Modal API:** `<Modal isOpen onClose title returnFocusTo={triggerRef}>...</Modal>`

## O — Optimizations & Deep Dive
1. **Pause Timer on Hover/Focus:** When a user hovers or focuses a toast, pause its `setTimeout` and resume with remaining time on `mouseleave` (critical for accessibility!).
2. **Queue & Max Visible:** Cap visible toasts (e.g., max 3–5) so errors don't cover the entire screen; queue overflow or evict oldest.
3. **Modal Accessibility (Must Mention):**
   - `role="dialog"`, `aria-modal="true"`, `aria-labelledby`.
   - **Focus Trap:** Keep `Tab` / `Shift+Tab` inside the modal.
   - **Focus Restoration:** Save `document.activeElement` on open and restore focus to it on close.
   - **Escape & Backdrop:** Close top-most modal on `Escape`; lock background `body` scroll (`overflow: hidden`).
4. **Toast Accessibility:** Use `aria-live="polite"` for info/success and `role="alert"` (`aria-live="assertive"`) for critical errors.
