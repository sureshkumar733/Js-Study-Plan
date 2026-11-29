# Events, Bubbling, Capturing, and Delegation

## 1. Event Propagation Phases

1) Capturing phase (`window` -> target), 2) Target phase, 3) Bubbling phase (target -> `window`). Add capturing listeners with `{ capture: true }`.

## 2. target vs currentTarget & Propagation Control

`e.target` is the element that triggered the event; `e.currentTarget` is the element the listener is attached to. `e.stopPropagation()` stops bubbling; `e.preventDefault()` cancels default browser behavior.

## 3. Event Delegation Pattern

Attach one listener to a parent container and use `e.target.closest(selector)` to handle dynamic children with minimal memory overhead.

## 4. CustomEvent and Passive Listeners

Dispatch custom events with `new CustomEvent('name', { detail, bubbles: true })`. Use `{ passive: true }` on scroll/touch listeners for smooth scrolling.

## Reference Example

```js
list.addEventListener('click', (e) => {
  const btn = e.target.closest('button[data-id]');
  if (!btn) return;
  console.log(btn.dataset.id);
});
```
