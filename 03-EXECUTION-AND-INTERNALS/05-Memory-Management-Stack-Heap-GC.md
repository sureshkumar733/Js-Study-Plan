# Memory Management: Stack, Heap, and Garbage Collection

## 1. Stack vs Heap Allocation

Primitives and execution frames live on the Stack (fast, fixed-size). Objects, arrays, functions, and closure environments live on the Heap.

## 2. Reachability and Mark-and-Sweep GC

Garbage collectors (like V8's Orinoco) start from roots (`globalThis`, active stack frames) and mark all reachable objects; unmarked objects are swept.

## 3. Generational GC (Young vs Old Generation)

Most objects die young (Scavenger / Minor GC in New Space). Survivors are promoted to Old Space (Major GC: Mark-Sweep-Compact).

## 4. Common Memory Leaks in Frontend Apps

Accidental globals, forgotten `setInterval` timers, unremoved event listeners, detached DOM nodes, and unbounded closure/Map caches.

## Reference Example

```js
let cache = new WeakMap();
function track(obj) {
  cache.set(obj, Date.now());
}
```
