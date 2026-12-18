# POST /v2/bookings/parking/{ref}/cancellations/confirm

Confirms a cancellation using the `cancellation_token` from a quote. The booking is cancelled immediately on success.

---

## Request

```http
POST https://api.holidayextras.com/partner-api/v2/bookings/parking/{ref}/cancellations/confirm
```

### Headers

| Header | Required | Description |
|---|---|---|
| `Authorization` | Yes | `Bearer {token}` - see [Authentication](../integration-guides/02-authentication.md) |
| `Content-Type` | Yes | `application/json` |
| `Idempotency-Key` | Yes | A unique key for this request, e.g. a UUID. Ensures the cancellation is only applied once, even if the request is retried |

### Path parameters

| Parameter | Description |
|---|---|
| `ref` | The `booking_reference` of the booking being cancelled |

### Request body

```json
{
  "cancellation_token": "cantoken_p3q2r1"
}
```

| Field | Type | Description |
|---|---|---|
| `cancellation_token` | string | Token from the cancellation quote response |

---

## Response

### 200 OK

```json
{
  "booking_status": "cancelled",
  "pricing": {
    "refund": {
      "amount_major": 89.99,
      "amount_minor": 8999,
      "currency": "GBP"
    }
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `booking_status` | string | Updated booking status. After a successful cancellation this will be `cancelled` |
| `pricing.refund` | Money object | Amount to be refunded |

Money objects contain `amount_major`, `amount_minor`, and `currency`. Use `amount_major` for display and `amount_minor` for integer minor-unit handling.

---

## Error responses

Errors follow [RFC 9457 Problem Details](../errors.md). Any endpoint can return the [common errors](../errors.md#which-errors-apply-to-which-endpoint) - `400`, `401`, `406`, `500`, `502`, `503`, and `504`. The API gateway can return `403` if your credentials lack access to the operation and `429` if you exceed your rate limit. In sandbox, a request that matches no scenario returns `422`. A wrong HTTP method on this path returns `400`.

A `400` here means the request body is missing or invalid.

Token validation also applies to retries with an existing `Idempotency-Key`. If the token expires after an attempted write, follow [Token expiry on retries](../errors.md#token-expiry-on-retries) before starting another action.

This endpoint also returns:

| Status | When |
|---|---|
| `404 Not Found` | The booking reference is unknown or the booking is unavailable to your account. Both cases return `code: "resource_not_found"` |
| `409 Conflict` | Cancellation token has expired. Returned with `code: "token_expired"`. Get a new quote, unless an earlier confirm request for this cancellation timed out or got no response: check the booking first, as it may already have been cancelled. See [Token expiry on retries](../errors.md#token-expiry-on-retries) |
| `409 Conflict` | The booking has already been cancelled. Returned with `code: "conflict"` |
| `409 Conflict` | The token could not be verified. Returned with `code: "invalid_token"` |
| `409 Conflict` | The token does not match the booking reference. Returned with `code: "token_mismatch"` |
| `409 Conflict` | The token type does not match this operation. Returned with `code: "wrong_token_type"` |
| `409 Conflict` | This `Idempotency-Key` was already used for a different booking. Returned with `code: "idempotency_conflict"` |
| `415 Unsupported Media Type` | `Content-Type` is missing or is not `application/json` |
| `422 Unprocessable Entity` | The cancellation could not be processed, for example because the booking contains no parking product or the refund or fee could not be calculated. Returned with `code: "unprocessable_entity"` |
| `425 Too Early` | An earlier request with the same `Idempotency-Key` is still being processed, or its result is not yet confirmed. Wait for `Retry-After`, then retry with the same key |
| `5xx` | A server or booking system error. The action may already have happened: retry with the same `Idempotency-Key` and body. See [Retrying after a server error](../errors.md#retrying-after-a-server-error) |

---

## Sandbox examples

Sandbox scenarios are selected by the booking reference in the path. The `cancellation_token` must be present but its value is not checked in sandbox; any string works. See the [Sandbox scenario catalogue](../integration-guides/08-sandbox-scenarios.md#cancellation-confirm-scenarios).

### Happy paths

#### Cancellation confirmed - `SBXSUCCESS`

Returns `200 OK` with `booking_status: "cancelled"`.

```bash
curl -X POST "https://api-sandbox.holidayextras.com/partner-api/v2/bookings/parking/SBXSUCCESS/cancellations/confirm" \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "cancellation_token": "{token_from_quote}"
  }'
```

---

### Error scenarios

Same request with the booking reference shown.

| Scenario | Booking reference | Response |
|---|---|---|
| Cancellation token expired | `SBXEXPIRED` | `409 Conflict` with `code: "token_expired"` - ask the customer to quote again |
| Idempotency conflict | `SBXCONFLICT` | `409 Conflict` with `code: "idempotency_conflict"` - the key was already used for a different booking |
| Idempotency processing | `SBXTOOEARLY` | `425 Too Early` with `Retry-After` - an earlier request with the same key is still processing |
| Cancellation failed | `SBXERROR` | `502 Bad Gateway` |

---

## Related

- [GET /v2/bookings/parking/{ref}/cancellations/quote](./get-parking-cancellation-quote.md) - request a quote before confirming
- [GET /v2/bookings/parking/{ref}](./get-parking-booking.md) - retrieve the updated booking after confirming
