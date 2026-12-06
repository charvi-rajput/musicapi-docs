# Errors & Status Codes

The Music API uses standard HTTP status codes to show whether a request worked.

## Success responses

| Code | Description | Comments |
| --- | --- | --- |
| 200 | OK | The request worked. Successful response for all operations. |

## Error responses

| Code | Description | Comments |
| --- | --- | --- |
| 401 | Unauthorized | Your credentials are missing or invalid. |
| 404 | Not Found | The playlist does not exist or is already deleted. |
| 429 | Too Many Requests | Your account sent more requests than the limit allows. Wait the number of seconds in the `Retry-After` header, then retry. See [Rate limits](rate-limits.md). |

## Error response format

Every error returns JSON with these fields.

| Field | Type | Description |
| --- | --- | --- |
| `errormsg` | string | A message that describes the error. |


### Example: 401 Unauthorized

```json
{ 
"errormsg": "Missing or invalid credentials" 
}
```


### Example: 404 Not Found

```json
{ 
"errormsg": "Playlist not found." 
}
```

### Example: 429 Too Many Requests

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

```json
{
  "errormsg": "Too many requests. Retry after 30 seconds."
}
```

## Related

- [Rate limits](rate-limits.md)
- [Authentication](authentication.md)