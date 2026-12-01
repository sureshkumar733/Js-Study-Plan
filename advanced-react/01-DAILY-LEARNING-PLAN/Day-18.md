# Day 18 - Portals, Focus Traps & Accessible Modals

> **Phase:** Phase 3: Component Design, Resilience & Perf | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Build a production-grade accessible `<Modal>` using `createPortal`, focus trapping, focus restoration, and proper ARIA attributes.

## 2. Documentation to Read
- [Error Boundaries, Portals & Accessible Modals](../05-COMPONENT-DESIGN-AND-PATTERNS/02-Error-Boundaries-Portals-And-Resilience.md)

## 3. Hands-On React + TS Practice (`src/days/day-18/`)
1. Build `<Modal isOpen={...} onClose={...} title="...">` using `createPortal(..., document.body)`.
2. Place the trigger button inside a container with `overflow: hidden; position: relative; z-index: 1` to prove the Portal escapes clipping.
3. Implement all 5 production behaviors:
   - `role="dialog"`, `aria-modal="true"`, `aria-labelledby`
   - Close on `Escape` key & backdrop click (with `e.stopPropagation()` on the dialog panel!)
   - **Focus Trap:** `Tab` / `Shift+Tab` wraps inside the modal's focusable elements
   - **Focus Restoration:** Returning focus to the trigger button on close
   - Body scroll lock while open

## 4. Interview Practice Questions
1. In a Portal, if you click inside the modal, why does an `onClick` on the React parent `<div>` still fire?
2. Why is restoring focus on modal close important for accessibility?
3. What is the native HTML `<dialog>` element's `.showModal()` advantage vs a custom Portal?

<details>
<summary>Quick Answers</summary>

1. React's synthetic events bubble through the **React Fiber tree**, not the DOM tree. Even though the DOM node is in `document.body`, its React parent still receives the bubbled event unless `e.stopPropagation()` is called.
2. Keyboard and screen-reader users lose their place on the page if focus drops to `document.body` when the modal closes.
3. `<dialog>.showModal()` natively provides the top-layer stacking context, backdrop (`::backdrop`), Escape handling, and focus trapping/inertness on background content.
</details>
