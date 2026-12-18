# POST /oauth2/token

Exchanges your client credentials for a Bearer token. The token is valid for 1 hour and covers all API requests during that window - caching and reusing it keeps your integration efficient.

---

## Request

The token URL depends on your environment. Sandbox and staging use `https://auth-staging.holidayextras.com`; production uses `https://auth.holidayextras.com`. The examples below use production.

```http
POST https://auth.holidayextras.com/oauth2/token
```

### Headers

| Header | Required | Description |
|---|---|---|
| `Authorization` | Yes | `Basic {base64(client_id:client_secret)}` - your credentials encoded as described below |
| `Content-Type` | Yes | `application/x-www-form-urlencoded` |

### Building the Authorization header

Concatenate your `client_id` and `client_secret` with a colon, then base64-encode the result:

```
base64("your_client_id:your_client_secret")
```

### Request body

| Field | Value |
|---|---|
| `grant_type` | `client_credentials` |

Send only this form field. Access is determined by your client credentials.

### Example request

```bash
curl -X POST "https://auth.holidayextras.com/oauth2/token" \
  -H "Authorization: Basic $(echo -n 'your_client_id:your_client_secret' | base64)" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials"
```

---

## Response

### 200 OK

```json
{
  "access_token": "eyJhbGci...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `access_token` | string | The Bearer token to include on all API requests |
| `token_type` | string | Always `Bearer` |
| `expires_in` | integer | Seconds until the token expires. Typically `3600` (1 hour) |

---

## Using the token

Include the token as a Bearer header on every API request:

```http
Authorization: Bearer eyJhbGci...
```

### Caching

A token is valid for `expires_in` seconds. Caching it and refreshing shortly before expiry means one token fetch per hour rather than one per request. A 60-second buffer before `expires_in` ensures a fresh token is always ready:

```js
let tokenCache = { token: null, expiresAt: 0 };

async function getToken() {
  if (tokenCache.token && Date.now() < tokenCache.expiresAt) {
    return tokenCache.token;
  }
  const data = await fetchNewToken();
  tokenCache.token = data.access_token;
  tokenCache.expiresAt = Date.now() + (data.expires_in - 60) * 1000;
  return tokenCache.token;
}
```

---

## Error responses

The auth server is separate from the Partner API, and its errors do **not** use [RFC 9457 Problem Details](../errors.md). A missing `Authorization` header or invalid client credentials return `error` as a string:

```json
{
  "error": "invalid_client"
}
```

A rate-limit error returns `error` as an object:

```json
{
  "error": {
    "message": "Too Many Requests"
  }
}
```

Handle token request errors by HTTP status. When reading the body, allow `error` to be a string or an object.

| Status | When |
|---|---|
| `400 Bad Request` | Missing `Authorization` header. Returned with `"error": "invalid_request"` |
| `400 Bad Request` | Missing or invalid `grant_type` |
| `401 Unauthorized` | Invalid `client_id` or `client_secret`. Returned with `"error": "invalid_client"` |
| `429 Too Many Requests` | The auth server's own rate limit was exceeded. Returned with `"error": { "message": "Too Many Requests" }`. See [Rate limits](../integration-guides/09-rate-limits.md) |

---

## Sandbox and staging example

In sandbox and staging, request tokens from `auth-staging.holidayextras.com`:

```bash
curl -X POST "https://auth-staging.holidayextras.com/oauth2/token" \
  -H "Authorization: Basic $(echo -n 'your_client_id:your_client_secret' | base64)" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials"
```

---

## Related

- [Authentication](../integration-guides/02-authentication.md) - full guide on token management and caching
- [API Overview](../integration-guides/01-api-overview.md) - how authentication fits into the integration journey
