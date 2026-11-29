# Arrays and Higher-Order Methods

## 1. Array Internals and Mutating vs Non-Mutating Methods

Arrays are exotic objects with a special `length` property. Mutating: `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`. Non-mutating (ES2023+): `slice`, `concat`, `toSorted`, `toReversed`, `toSpliced`, `with`.

## 2. Transformation: map, filter, reduce

`map` produces a 1:1 transformed array. `filter` selects elements matching a predicate. `reduce` folds an array into any value (number, object, map, array); always supply an initialValue when the array may be empty.

## 3. Search and Predicate Methods

`find`, `findIndex`, `findLast`, `some`, `every`, `includes` (uses SameValueZero, so it finds `NaN`), and `indexOf` (uses strict equality `===`).

## 4. Sorting Pitfalls and Performance

`Array.prototype.sort()` converts elements to strings by default (`[10, 2].sort()` -> `[10, 2]`). Always pass a numeric comparator `(a, b) => a - b`. Avoid `shift`/`unshift` inside tight loops (`O(n)`).

## Reference Example

```js
const nums = [10, 2, 1, 20];
console.log([...nums].sort((a, b) => a - b)); // [1, 2, 10, 20]
const sum = nums.reduce((acc, n) => acc + n, 0);
```
