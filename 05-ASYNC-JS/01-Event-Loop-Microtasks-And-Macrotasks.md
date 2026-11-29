# Event Loop, Microtasks, and Macrotasks

## 1. Browser Runtime Architecture

JS Engine (Call Stack + Heap) + Web APIs (`setTimeout`, `fetch`, DOM events) + Callback/Task Queue + Microtask Queue + Event Loop.

## 2. Microtask Queue vs Macrotask (Task) Queue

Microtasks: `Promise.then/catch/finally`, `queueMicrotask`, `MutationObserver`. Macrotasks: `setTimeout`, `setInterval`, `MessageChannel`, UI events.

## 3. Event Loop Execution Order

1) Run current synchronous script until Call Stack is empty. 2) Drain ALL microtasks (including newly queued microtasks!). 3) Render/paint if needed. 4) Pick ONE macrotask and repeat.

## 4. Starvation and Long Tasks

An infinite microtask loop starves rendering and macrotasks. Break heavy CPU work into chunks using `setTimeout` or `scheduler.yield`.

## Reference Example

```js
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('4');
// Output: 1, 4, 3, 2
```
