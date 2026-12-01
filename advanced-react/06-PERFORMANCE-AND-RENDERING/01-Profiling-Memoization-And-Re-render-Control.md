# Profiling, Memoization & Re-render Control

## 1. Golden Rule: Composition Before Memoization
Before reaching for `React.memo` / `useMemo`, try **moving state down** or **lifting content up (`children`)**:

```tsx
// SLOW: <ExpensiveTree /> re-renders on every mousemove/input
function App() {
  const [color, setColor] = useState('red');
  return (
    <div style={{ color }}>
      <input value={color} onChange={(e) => setColor(e.target.value)} />
      <ExpensiveTree />
    </div>
  );
}

// FAST (Zero memo needed!): children prop is created by App, unchanged when ColorWrapper re-renders
function ColorWrapper({ children }: { children: React.ReactNode }) {
  const [color, setColor] = useState('red');
  return (
    <div style={{ color }}>
      <input value={color} onChange={(e) => setColor(e.target.value)} />
      {children}
    </div>
  );
}
```

---

## 2. When `React.memo`, `useMemo`, and `useCallback` Actually Help
- **`React.memo(Comp)`:** Skips re-render if all props pass `Object.is` shallow comparison. **Useless** if you pass inline objects (`style={{}}`), inline arrays, or non-memoized callbacks (`onClick={() => ...}`).
- **`useMemo`:** Use for (1) genuinely expensive computations (> 1–2ms, e.g., sorting/filtering thousands of items) or (2) preserving **referential equality** of an object/array passed to a `React.memo` child or `useEffect` dependency.
- **`useCallback`:** Only useful when passing a callback to a `React.memo` child, or as a `useEffect` dependency. Wrapping every handler in `useCallback` without a memoized consumer adds overhead for zero benefit.

---

## 3. Using React DevTools Profiler
1. Enable **"Record why each component rendered while profiling"**.
2. Look at the **Flamegraph** (wide yellow/orange bars = slow renders) and **Ranked** view.
3. Check if a child rendered because *"Parent rendered"* (candidate for composition or `React.memo`) vs *"Hook changed"*.

*(Note: React Compiler / React 19 automates memoization at build time, but understanding referential equality and composition remains essential for debugging and legacy codebases.)*
