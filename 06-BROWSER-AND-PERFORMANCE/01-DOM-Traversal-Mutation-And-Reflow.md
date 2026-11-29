# DOM Traversal, Mutation, and Reflow/Repaint

## 1. DOM Tree, Nodes vs Elements

Understand `Node` vs `Element`, `querySelector`/`querySelectorAll` (static `NodeList`), vs `getElementsByClassName` (live `HTMLCollection`).

## 2. Safe DOM Manipulation and DocumentFragment

Prefer `textContent` over `innerHTML` to prevent XSS. Batch multiple insertions using `DocumentFragment` or `element.append(...nodes)`.

## 3. Critical Rendering Path: Reflow vs Repaint

Reflow (Layout) recalculates geometry (triggered by `width`, `top`, `font-size`, or reading `offsetHeight` after a write—layout thrashing). Repaint updates pixels (`color`, `background`).

## 4. Compositing and GPU-Accelerated Properties

Animating `transform` and `opacity` stays on the compositor thread, avoiding layout and paint.

## Reference Example

```js
const frag = document.createDocumentFragment();
for (let i = 0; i < 100; i++) {
  const li = document.createElement('li');
  li.textContent = `Item ${i}`;
  frag.appendChild(li);
}
```
