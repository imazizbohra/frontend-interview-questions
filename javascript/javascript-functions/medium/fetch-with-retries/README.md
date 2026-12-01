# Fetch With Retries

Transient network failures can reject a `fetch()` call even when repeating the same request would succeed. Implement `fetchWithRetries(input, init, retries)` to retry those rejected attempts sequentially.

## Arguments

| Argument | Type | Description |
| --- | --- | --- |
| `input` | `RequestInfo \| URL` | First argument passed to every `fetch()` call. |
| `init` | `RequestInit \| undefined` | Second argument passed to every `fetch()` call. |
| `retries` | `number` | Maximum number of attempts after the first. |

Assumptions:

- `retries` is a non-negative integer.
- The request is safe to repeat.
- Any request body can be sent again with the same arguments.

## Examples

```ts
const response = await fetchWithRetries(
  '/api/search?query=keyboard',
  {
    headers: { Accept: 'application/json' },
  },
  2,
);
```

The function makes one initial attempt and at most `retries` additional attempts. For example, `retries = 2` permits up to three calls to `fetch()`.

Return the first fulfilled `Response`. If every attempt rejects, reject with the error from the final attempt.

## Notes

- Start an attempt only after the previous attempt rejects.
- Pass the same `input` and `init` values to every attempt. Do not clone or modify the request payload.
- Retry only rejected fetch promises. A fulfilled response is returned even when `response.ok` is `false`.
- Do not add delays, exponential backoff, timeout handling, cancellation, or HTTP status filtering.
- Keep this behavior separate from a generic Promise retry utility. This function specifically calls the global `fetch()` API.

## References

- Window [fetch](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch)

## Solutions

```ts
export default async function fetchWithRetries(
  input: RequestInfo | URL,
  init: RequestInit | undefined,
  retries: number,
): Promise<Response> {
  return new Promise<Response>(async (resolve, reject) => {
    const attempts = 1 + retries;

    for (let i = 0; i < attempts; i++) {
      try {
        const response = await fetch(input, init);
        resolve(response);
        break;
      } catch (error) {
        // if rejected and last attempt
        if (i === attempts - 1) {
          reject(error);
        }
      }
    }
  });
}
```
