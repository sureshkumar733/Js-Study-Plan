# Hash Maps, Frequency Counting, and Prefix Sums

## 1. O(1) Lookup with Map and Set

Trade `O(n)` space for `O(1)` average lookup time in Two Sum, Anagram checks, and duplicate detection.

## 2. Frequency Counting and Grouping

Use `Map` or fixed-size character arrays (length 26) to count frequencies or group items by canonical keys.

## 3. Prefix Sums Pattern

`prefix[i]` stores the cumulative sum up to index `i`, turning range-sum queries into `O(1)` subtraction.

## 4. Prefix Sum + Hash Map

Track seen prefix sums in a `Map` to count subarrays summing to `k` (`prefix - k`) in `O(n)` time.

## Reference Example

```js
function subarraySum(nums, k) {
  const seen = new Map([[0, 1]]);
  let sum = 0, count = 0;
  for (const n of nums) {
    sum += n;
    count += seen.get(sum - k) ?? 0;
    seen.set(sum, (seen.get(sum) ?? 0) + 1);
  }
  return count;
}
```
