# Compound Components, Controllable State & Headless Hooks

## 1. Compound Components Pattern
Instead of a prop-bloated `<Tabs tabs={[...]} renderTab={...} tabClassName={...} />`, split into cooperative subcomponents sharing implicit Context:
```tsx
<Tabs defaultValue="profile">
  <Tabs.List>
    <Tabs.Trigger value="profile">Profile</Tabs.Trigger>
    <Tabs.Trigger value="billing">Billing</Tabs.Trigger>
  </Tabs.List>
  <Tabs.Panel value="profile">Profile Content</Tabs.Panel>
  <Tabs.Panel value="billing">Billing Content</Tabs.Panel>
</Tabs>
```
- **Guard the hook:** Throw a clear error if `<Tabs.Trigger>` is used outside `<Tabs>`:
  ```tsx
  function useTabsContext() {
    const ctx = useContext(TabsContext);
    if (!ctx) throw new Error('Tabs.* must be rendered inside <Tabs>');
    return ctx;
  }
  ```

---

## 2. Controlled vs Uncontrolled (`useControllableState`)
Great reusable components work **both** ways:
- **Uncontrolled:** `<Toggle defaultChecked onChange={...} />` (component manages its own state)
- **Controlled:** `<Toggle checked={isOn} onChange={setIsOn} />` (parent owns state)

```tsx
export function useControllableState<T>({
  value,
  defaultValue,
  onChange,
}: {
  value?: T;
  defaultValue: T;
  onChange?: (next: T) => void;
}): [T, (next: T) => void] {
  const [internal, setInternal] = useState(defaultValue);
  const isControlled = value !== undefined;
  const current = isControlled ? value : internal;

  const setValue = useCallback(
    (next: T) => {
      if (!isControlled) setInternal(next);
      onChange?.(next);
    },
    [isControlled, onChange]
  );

  return [current, setValue];
}
```

---

## 3. Headless UI Hooks & Prop Getters
Separate **behavior, state, and accessibility** from **markup and styling** (used by TanStack Table, Downshift, Radix):
```tsx
function useDropdown() {
  const [isOpen, setIsOpen] = useState(false);

  const getTriggerProps = (userProps?: React.ButtonHTMLAttributes<HTMLButtonElement>) => ({
    'aria-expanded': isOpen,
    'aria-haspopup': 'listbox' as const,
    ...userProps,
    onClick: (e: React.MouseEvent<HTMLButtonElement>) => {
      setIsOpen((o) => !o);
      userProps?.onClick?.(e);
    },
  });

  return { isOpen, setIsOpen, getTriggerProps };
}
```
Notice how `getTriggerProps` composes the user's `onClick` instead of overwriting it!
