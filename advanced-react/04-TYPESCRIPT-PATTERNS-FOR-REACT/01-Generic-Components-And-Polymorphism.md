# Generic Components, Discriminated Unions & Polymorphism

## 1. Extending Native HTML Props (`ComponentPropsWithoutRef`)
Never manually redeclare `onClick`, `className`, `disabled`, etc. Extend native attributes and omit conflicting keys:
```tsx
import { ComponentPropsWithoutRef } from 'react';

interface ButtonProps extends ComponentPropsWithoutRef<'button'> {
  variant?: 'primary' | 'ghost';
  isLoading?: boolean;
}
```

---

## 2. Discriminated Union Props (Mutually Exclusive Variants)
Prevent invalid prop combinations at compile time:
```tsx
type ActionProps =
  | {
      as: 'link';
      href: string;
      onClick?: never;
    }
  | {
      as: 'button';
      onClick: () => void;
      href?: never;
    };
```
If a caller passes `as="link"` without `href`, or passes both `href` and `onClick`, TypeScript immediately errors.

---

## 3. Generic Components
Great for reusable tables, selects, and lists where row/option types vary:
```tsx
interface Column<T> {
  key: keyof T;
  header: string;
  render?: (value: T[keyof T], row: T) => React.ReactNode;
}

interface DataTableProps<T extends { id: string | number }> {
  rows: T[];
  columns: Column<T>[];
  onRowClick?: (row: T) => void;
}

export function DataTable<T extends { id: string | number }>({
  rows,
  columns,
  onRowClick,
}: DataTableProps<T>) {
  return (
    <table>
      <thead>
        <tr>
          {columns.map((col) => (
            <th key={String(col.key)}>{col.header}</th>
          ))}
        </tr>
      </thead>
      <tbody>
        {rows.map((row) => (
          <tr key={row.id} onClick={() => onRowClick?.(row)}>
            {columns.map((col) => (
              <td key={String(col.key)}>
                {col.render ? col.render(row[col.key], row) : String(row[col.key])}
              </td>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```
*(Tip: In `.tsx` files, use `<T,>` with a trailing comma in arrow functions so JSX doesn't parse `<T>` as a tag.)*

---

## 4. Polymorphic `as` Prop Pattern
Allows `<Text as="a" href="/home">` to inherit `<a>` props and `<Text as="label" htmlFor="email">` to inherit `<label>` props:
```tsx
import { ComponentPropsWithoutRef, ElementType, ReactNode } from 'react';

type PolymorphicProps<E extends ElementType, OwnProps = object> = OwnProps & {
  as?: E;
  children?: ReactNode;
} & Omit<ComponentPropsWithoutRef<E>, keyof OwnProps | 'as' | 'children'>;

export function Text<E extends ElementType = 'p'>({
  as,
  children,
  ...rest
}: PolymorphicProps<E, { size?: 'sm' | 'md' | 'lg' }>) {
  const Component = as ?? 'p';
  return <Component {...rest}>{children}</Component>;
}
```
