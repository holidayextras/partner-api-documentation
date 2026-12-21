# Resource Not Found

| Field | Value |
|-------|-------|
| **Status** | 404 |
| **Code** | `resource_not_found` |

The requested resource does not exist or the booking is unavailable to your account. For booking requests, both cases return the same response.

This problem means the endpoint exists but the resource it names does not, for example an unknown booking reference. A path that matches no endpoint returns a [Bad Request](../bad-request/README.md) instead.

## Common causes

- Booking reference does not exist
- The booking reference was mistyped, or belongs to a different environment
- The booking is unavailable to the account making the request

## Example response

```json
{
  "type": "https://github.com/holidayextras/partner-api-documentation/tree/main/docs/problems/resource-not-found",
  "title": "Resource not found",
  "status": 404,
  "code": "resource_not_found",
  "errors": [
    {
      "field": "reference",
      "message": "Booking with reference ZZZZZZQ not found"
    }
  ]
}
```

## How to resolve

Check the booking reference, account and environment before retrying.
