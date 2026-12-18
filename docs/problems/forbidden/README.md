# Forbidden

| Field | Value |
|-------|-------|
| **Status** | 403 |
| **Code** | `forbidden` |

The API gateway can return this error when valid credentials lack access to an authenticated Partner API v2 operation. For example, the API products associated with the access token may not include the operation.

## Example gateway response

```json
{
  "type": "https://github.com/holidayextras/partner-api-documentation/tree/main/docs/problems/forbidden",
  "title": "Forbidden",
  "status": 403,
  "detail": "Forbidden",
  "code": "forbidden",
  "errors": []
}
```

## How to resolve

Check your account permissions. If you expect your account to have access to the operation, contact Holiday Extras with the request time, host and path.
