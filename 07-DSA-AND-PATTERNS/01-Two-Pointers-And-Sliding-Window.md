# Two Pointers and Sliding Window

## 1. Two Pointers Pattern (Opposite & Same Direction)

Use left/right pointers on sorted arrays or strings (pair sum, palindrome) and slow/fast pointers for in-place array compaction (`Move Zeroes`).

## 2. Fixed-Size Sliding Window

Maintain a window of size `k`, adding the entering element and removing the leaving element in `O(1)` per step.

## 3. Variable-Size Sliding Window

Expand `right` to satisfy a condition, then shrink `left` while maintaining validity (e.g., Longest Substring Without Repeating Characters).

## 4. Complexity Analysis

Both patterns reduce naive `O(n^2)` nested loops to `O(n)` time and `O(1)` or `O(k)` space.

## Reference Example

```js
function maxSubarraySum(nums, k) {
  let sum = 0, best = -Infinity;
  for (let i = 0; i < nums.length; i++) {
    sum += nums[i];
    if (i >= k) sum -= nums[i - k];
    if (i >= k - 1) best = Math.max(best, sum);
  }
  return best;
}
```
