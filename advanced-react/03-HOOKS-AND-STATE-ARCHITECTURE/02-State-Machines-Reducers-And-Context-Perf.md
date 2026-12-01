# State Machines, Reducers & Context Performance

## 1. Eliminating Impossible States with `useReducer` + Discriminated Unions
Boolean flags like `isLoading`, `isError`, `isSuccess` create $2^3 = 8$ combinations—most of them invalid (e.g., `isLoading: true` AND `isError: true`).

Model explicit **Finite State Machines (FSM)** using TypeScript discriminated unions:
```tsx
type FetchState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: string };

type FetchAction<T> =
  | { type: 'FETCH_START' }
  | { type: 'FETCH_SUCCESS'; payload: T }
  | { type: 'FETCH_ERROR'; error: string }
  | { type: 'RESET' };

function fetchReducer<T>(state: FetchState<T>, action: FetchAction<T>): FetchState<T> {
  switch (action.type) {
    case 'FETCH_START':
      return { status: 'loading' };
    case 'FETCH_SUCCESS':
      return { status: 'success', data: action.payload };
    case 'FETCH_ERROR':
      return { status: 'error', error: action.error };
    case 'RESET':
      return { status: 'idle' };
    default: {
      const _exhaustive: never = action;
      return state;
    }
  }
}
```
Notice the `never` exhaustiveness check—TypeScript fails at compile time if you add an action and forget a `case`.

---

## 2. Context API Performance Pitfalls & Fixes
**The Trap:** Every consumer calling `useContext(AppContext)` re-renders whenever the `value` reference changes—even if that consumer only uses `dispatch` or an unrelated slice of state.

### Fix 1: Split State and Dispatch Contexts
`dispatch` from `useReducer` is guaranteed to have a **stable identity** across renders:
```tsx
const StateContext = createContext<State | null>(null);
const DispatchContext = createContext<React.Dispatch<Action> | null>(null);
```
Components that only trigger actions (`useDispatch()`) **never** re-render when `state` changes.

### Fix 2: Memoize the Provider Value + Colocate State
If passing an object `{ user, theme }`, wrap it in `useMemo(() => ({ user, theme }), [user, theme])`. Better yet, keep high-frequency state (like hover/scroll/input) out of global Context.

### Fix 3: Selector-Based External Store (Zustand / RTK Pattern)
Context has no built-in selector bailout. For frequently updated global state, build or use an external store with `useSyncExternalStore` + a `selector(state)` function so components only re-render when their selected slice changes.
