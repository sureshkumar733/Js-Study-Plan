# Stacks, Queues, and Recursion

## 1. Stack Applications and Monotonic Stack

Use arrays (`push`/`pop`) for bracket matching, undo history, and monotonic stacks (Next Greater Element / Daily Temperatures).

## 2. Queues and Circular/Two-Stack Queues

Avoid `arr.shift()` (`O(n)`) in performance-critical BFS; use a head index pointer or two-stack queue for amortized `O(1)` dequeue.

## 3. Recursion Anatomy: Base Case, Recursive Step, Call Stack

Every recursive function needs a base case and progress toward it. Watch stack depth (`~10,000` frames in V8).

## 4. Memoization and Dynamic Programming Intro

Cache overlapping subproblem results in a `Map`/array to turn exponential recursion into linear/polynomial time.

## Reference Example

```js
function isValid(s) {
  const stack = [];
  const pairs = { ')': '(', ']': '[', '}': '{' };
  for (const ch of s) {
    if (ch in pairs) {
      if (stack.pop() !== pairs[ch]) return false;
    } else stack.push(ch);
  }
  return stack.length === 0;
}
```
