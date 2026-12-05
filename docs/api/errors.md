# Errors & Status Codes

The Music API uses standard HTTP status codes to indicate success or failure.

## Success Responses

| Code | Description             | Comments                              |
|------|-------------------------| ------------------------------------- |
| 200  | OK                      |Successful Response for all operations | 


## Error Responses

| S.No | Code | Description             | Comments                             |
|------|------|-------------------------| -------------------------------------|
| 1.   | 401  | Unauthorised            | Already Deleted for Delete operation |


### Example Error

```json
{
  "errormsg": "This playlist is already deleted."
}
```


| S.No | Code | Description             | Comments                             |
|------|------|-------------------------| -------------------------------------|
| 2.   | 429 Too Many Request  | Your API key sent more requests than its limit allows in the current time window.            | Already Deleted for Delete operation |

### Example Error

```json
{ "error": "rate_limit_exceeded", "message": "Too many requests. Retry after 30 seconds.", "retry_after": 30 
}
```