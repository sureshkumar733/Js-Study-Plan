# Promise Combinators and Error Handling

## 1. Promise.all vs Promise.allSettled

`Promise.all` resolves when all fulfill or rejects immediately on the first rejection (fail-fast). `Promise.allSettled` waits for all to settle and returns `{ status, value | reason }` objects.

## 2. Promise.race vs Promise.any

`Promise.race` settles with the first settled promise (fulfilled or rejected). `Promise.any` resolves with the first fulfilled promise, or rejects with `AggregateError` if all reject.

## 3. Implementing Combinator Polyfills

Writing `myPromiseAll` and `myPromiseAllSettled` tests counter tracking, input order preservation, and handling non-promise values via `Promise.resolve`.

## 4. Unhandled Rejections and Retry Patterns

Always attach `.catch` or `try/catch`. Implement exponential backoff retries and concurrency limiters (`p-limit` pattern).

## Reference Example

```js
const results = await Promise.allSettled([
  Promise.resolve('ok'),
  Promise.reject('fail'),
]);
console.log(results.map((r) => r.status)); // ['fulfilled', 'rejected']
```
