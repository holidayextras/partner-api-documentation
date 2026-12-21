# Payload Too Large

| Field | Value |
|-------|-------|
| **Status** | 413 |
| **Code** | `payload_too_large` |

The request body is larger than the API accepts. The limit is 5 MiB, well above the size of any valid request, so this usually means the body is not what the integration intended to send.

## Common causes

- A request body built from the wrong data
- A field filled with unbounded content

## Example response

```json
{
  "type": "https://github.com/holidayextras/partner-api-documentation/tree/main/docs/problems/payload-too-large",
  "title": "Payload Too Large",
  "status": 413,
  "detail": "Payload Too Large",
  "code": "payload_too_large",
  "errors": []
}
```

## How to resolve

Check what your integration put in the request body and compare it with the endpoint's request schema. Do not retry with the same body: it will fail again.
