# Error Boundaries, Portals & Accessible Modals

## 1. Error Boundaries
React Error Boundaries catch **rendering errors, lifecycle errors, and constructor errors** in their child tree. They do **NOT** catch:
- Event handler errors (`onClick`) → handle with `try/catch`
- Async errors (`setTimeout`, `fetch` callbacks) → bridge into render via state (`setError(err)` → `if (error) throw error`)
- Errors inside the Error Boundary itself

### Class Implementation + `resetKeys`
```tsx
interface Props {
  fallback: React.ReactNode | ((reset: () => void) => React.ReactNode);
  resetKeys?: unknown[];
  children: React.ReactNode;
}

export class ErrorBoundary extends React.Component<Props, { hasError: boolean }> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidUpdate(prevProps: Props) {
    if (this.state.hasError && this.props.resetKeys?.some((k, i) => k !== prevProps.resetKeys?.[i])) {
      this.setState({ hasError: false });
    }
  }

  reset = () => this.setState({ hasError: false });

  render() {
    if (this.state.hasError) {
      return typeof this.props.fallback === 'function'
        ? this.props.fallback(this.reset)
        : this.props.fallback;
    }
    return this.props.children;
  }
}
```

---

## 2. Portals (`createPortal`) & Event Bubbling
`createPortal(children, document.body)` renders DOM nodes outside the parent's `overflow: hidden` or `z-index` stacking context—**while preserving React's virtual tree**:
- Context still flows into the portal!
- **Gotcha:** React synthetic events (`onClick`) still bubble up through the **React component tree**, NOT the DOM tree. Call `e.stopPropagation()` inside a modal content box if the parent has a backdrop click handler.

---

## 3. Accessible Modal Checklist (3-Year Dev Standard)
1. `role="dialog"` and `aria-modal="true"` + `aria-labelledby`.
2. **Focus Trap:** `Tab` and `Shift+Tab` cycle only within focusable elements inside the modal.
3. **Focus Restoration:** Save `document.activeElement` before opening; restore focus to that trigger button on close.
4. **Escape Key & Backdrop Click:** Close on `Escape` and clicking outside the dialog panel.
5. **Scroll Lock:** Prevent background `document.body` scroll while open.
