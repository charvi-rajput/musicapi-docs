# Rate limits

The Music API limits how many requests one API key can send in a set time. Limits keep the API fast and fair for every developer. When you go over a limit, the API returns `429 Too Many Requests` until the time window resets.

> **Note:** The Music API is a sample project. The limits below are example values.

## Limits

| Request type | Methods | Limit | Time window |
| --- | --- | --- | --- |
| Read | `GET` | 100 requests | 1 minute |
| Write | `POST`, `DELETE` | 30 requests | 1 minute |

Limits apply to each API key, not to each IP address or each endpoint.

## Rate limit headers

Every response includes headers that show where you stand. Keep a check on them to avoid hitting the limit.

| Header | Meaning | Example |
| --- | --- | --- |
| `X-RateLimit-Limit` | The maximum requests allowed in the current window. | `100` |
| `X-RateLimit-Remaining` | The requests you have left in the current window. | `42` |
| `X-RateLimit-Reset` | The time the window resets, as a Unix timestamp in seconds. | `1767600000` |
| `Retry-After` | Sent only with a `429`. The seconds to wait before you retry. | `30` |

## When you exceed the limit

Send a request after your limit is used up, and the API returns a `429` response.

```bash
curl -i -X GET "https://api.muzicplayz.com/v3/playlist?limit=10" \
  -H "Authorization: basauth[]" \
  -H "Accept: application/json"
```

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 30
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1767600030

{
  "error": "rate_limit_exceeded",
  "message": "Too many requests. Retry after 30 seconds.",
  "retry_after": 30
}
```

This response means: you may send 100 read requests per minute, you have used all 100, and you must wait 30 seconds.

## What to do when you get a 429

1. Stop sending requests with that API key.
2. Read the `Retry-After` header and wait that many seconds.
3. Send the request again.
4. If you get another `429`, wait longer each time. This is called backoff.

| Attempt | Wait before retrying |
| --- | --- |
| 1 | 1 second |
| 2 | 2 seconds |
| 3 | 4 seconds |
| 4 | 8 seconds |
| 5 | Stop and report the problem |

If `Retry-After` is present, always use its value instead of this table.

## Stay under the limit

- Cache responses that rarely change, such as a song's details.
- Check `X-RateLimit-Remaining` and slow down before it reaches 0.
- Spread requests over the time window instead of sending them all at once.
- Do not retry in a tight loop. It uses up your limit faster.

## Related

- [Errors and status codes](errors.md)
- [Authentication](authentication.md)