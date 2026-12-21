# Error handling

The OpenAPI schema describes the error response shape for each endpoint. This guide explains how to respond to those errors in your integration: when to retry, when to ask the customer to take action, what to show in your UI, and what to send Holiday Extras if you need support.

Partner API errors use Problem Details, the standard error format defined by [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html). Error responses carry the `application/problem+json` content type. Parse the body as Problem Details whatever the content type, and match on the status code and the `code` field. Each error response tells you what went wrong, but your integration should still decide how to handle it based on the status code, error type, and where the customer is in the journey.

---

## Error response shape

Most API errors use this shape:

```json
{
  "type": "https://github.com/holidayextras/partner-api-documentation/tree/main/docs/problems/bad-request",
  "title": "Bad Request",
  "status": 400,
  "detail": "Request validation failed",
  "code": "bad_request",
  "trace_id": "7b2f9b0d6b8f4c8d9f2a123456789abc",
  "errors": [
    {
      "message": "must have required property 'location_code'",
      "field": "location_code",
      "code": "required"
    }
  ]
}
```

| Field | Description |
|---|---|
| `type` | Stable URI for the class of problem. It resolves to that class's page in the [problem type reference](./problems/README.md). Several `code` values can share one `type` |
| `title` | Short summary of the error |
| `status` | HTTP status code |
| `code` | Machine-readable code for this specific error, such as `bad_request` or `price_changed`. It can be more specific than `type`, so branch on `code` |
| `detail` | Human-readable explanation of this occurrence. May be `null`, for example on a `5xx` raised by the API itself. Useful in logs and support tickets - do not show it to customers |
| `trace_id` | Identifier Holiday Extras can use to investigate the request. Absent on errors raised at the API gateway, including `401` for an invalid token, `403` for insufficient access, `429` for rate limiting, and `400` for an unsupported method or path |
| `errors` | Validation or request-specific error details. This may be an empty array, and is always empty on `5xx` responses |

Items in `errors` usually include:

| Field | Description |
|---|---|
| `message` | Human-readable explanation of the specific error |
| `code` | Optional machine-readable code for the specific error, such as `required` |
| `field` | Optional field path related to the error. Some errors apply to the whole request rather than one field |

The OpenAPI schema remains the source of truth for the exact response object. This guide focuses on the partner behaviour that sits around it.

---

## General handling rules

| Status | Meaning | What your integration should usually do |
|---|---|---|
| `400 Bad Request` | The request is missing required fields or contains invalid values, or uses an HTTP method or path the API does not support | Fix the request before retrying. If the error maps to customer input, show the relevant field message |
| `401 Unauthorized` | The bearer token is missing, invalid, or expired | Fetch a new token and retry once. If it still fails, log the error and investigate credentials |
| `403 Forbidden` | The API gateway can reject valid credentials that lack access to the operation | Check your account permissions. If you expect your account to have access to this operation, contact Holiday Extras |
| `404 Not Found` | The requested resource does not exist or the booking is unavailable to your account | Show a useful not-found state. Check the booking reference, the account and the environment the booking was made in |
| `406 Not Acceptable` | Your `Accept` header does not allow a JSON response | Send `Accept: application/json` or omit the header |
| `409 Conflict` | The request conflicts with the current booking, token, price, or idempotency state | Follow the endpoint-specific guidance and check what changed before retrying |
| `413 Payload Too Large` | The request body is larger than the API accepts | Check what your integration put in the body. Do not retry the same body. See [Payload Too Large](./problems/payload-too-large/README.md) |
| `415 Unsupported Media Type` | The request body is not JSON, or `Content-Type` is missing | Send `Content-Type: application/json`. Only applies to `POST` and `PATCH` requests |
| `422 Unprocessable Entity` | The request is well formed, but cannot be completed in the current business state | Ask the customer to choose another option, refresh the quote, or restart the relevant flow |
| `425 Too Early` | An earlier request with the same `Idempotency-Key` is still being processed, or its result is not yet confirmed. Only the three endpoints that accept an `Idempotency-Key` return it: create booking, confirm amendment, confirm cancellation | Wait for the period given in `Retry-After`, then retry with the same key. See [Retrying while a request is still in flight](#retrying-while-a-request-is-still-in-flight) |
| `429 Too Many Requests` | The request rate limit for your credentials was exceeded | Wait for the period given in `Retry-After`, then retry with exponential backoff. See [Rate limits](./integration-guides/09-rate-limits.md) |
| `500 Internal Server Error` | An unexpected error occurred | Retry when the operation is safe to retry. For writes, retry with the same `Idempotency-Key` and body, which can replay the error. See [Retrying after a server error](#retrying-after-a-server-error). If it persists, send us the `trace_id` |
| `502 Bad Gateway` | A downstream service returned an invalid response | Retry when the operation is safe to retry. For writes, retry with the same `Idempotency-Key` and body, which can replay the error. See [Retrying after a server error](#retrying-after-a-server-error) |
| `503 Service Unavailable` | The service is temporarily unavailable or shedding load | Honour `Retry-After` where present, then retry with exponential backoff. For writes, retry with the same `Idempotency-Key` and body. See [Retrying after a server error](#retrying-after-a-server-error) |
| `504 Gateway Timeout` | A downstream service did not respond in time | Retry when the operation is safe to retry. For writes, retry with the same `Idempotency-Key` and body: the action may already have happened. See [Retrying after a server error](#retrying-after-a-server-error) |

For customer-facing journeys, keep error messages calm and practical. Tell the customer what they can do next; keep technical details such as `trace_id`, raw problem type, and request payloads in your logs.

### Which errors apply to which endpoint

Some of the statuses above can be returned by any endpoint. Others only arise from a particular flow, and are listed in the **Error responses** section of that endpoint's reference page.

Returned by every endpoint:

`400`, `401`, `406`, `500`, `502`, `503`, `504`

Every endpoint calls at least one downstream service, so `502` and `504` can arise anywhere. Where an endpoint's reference page names a `502` specifically, that is the most likely cause on that endpoint rather than the only one.

Returned only by particular endpoints:

| Status | Where it applies |
|---|---|
| `404` | Endpoints that take a booking reference, when the reference is unknown or the booking is unavailable to your account. Both cases return `code: "resource_not_found"` |
| `409` | Booking, amendment, and cancellation endpoints |
| `415` | `POST` and `PATCH` endpoints only. Requests without a body cannot return it |
| `422` | Booking, amendment, and cancellation endpoints, and any request in sandbox that matches no scenario |
| `425` | The three endpoints that accept `Idempotency-Key`: create booking, confirm amendment, confirm cancellation |

The API gateway can return [`403 Forbidden`](./problems/forbidden/README.md) on any authenticated Partner API v2 endpoint if the credentials lack access to the operation. It can also return `429 Too Many Requests` when the request exceeds the rate limit. Both checks happen before the request reaches the application.

A wrong HTTP method, or a path the API does not have, is also rejected at the API gateway. It returns `400` with `code: "bad_request"` and a `detail` naming the unsupported operation. The API does not return `405` to partners.

---

## Validation errors

Validation errors usually mean the request can be fixed without starting the whole journey again.

When `errors` is present, map each item back to the field in your form or integration payload. For example:

```json
{
  "type": "https://github.com/holidayextras/partner-api-documentation/tree/main/docs/problems/bad-request",
  "title": "Bad Request",
  "status": 400,
  "detail": "Request validation failed",
  "code": "bad_request",
  "trace_id": "7b2f9b0d6b8f4c8d9f2a123456789abc",
  "errors": [
    {
      "field": "product_requirements.vehicle_registration",
      "message": "Vehicle registration is required for this product.",
      "code": "required"
    }
  ]
}
```

Recommended behaviour:

1. Keep the customer on the same step.
2. Highlight the affected field where possible.
3. Ask for the missing or corrected information.
4. Submit again only after the request has been corrected.

For customer-facing interfaces, use customer-friendly labels instead of raw API field names.

### Unknown fields

The API rejects any query parameter or body field that the endpoint's schema does not declare, including inside nested objects. Each one is listed in `errors` with `code: additional_property` and its path in `field`, with nested keys separated by `/`:

```json
{
  "field": "customer/nickname",
  "message": "must NOT have additional properties",
  "code": "additional_property"
}
```

Remove the field from the request. Check the OpenAPI schema for the fields each endpoint accepts.

---

## Authentication errors

Partner API uses OAuth 2.0 `client_credentials`. Access tokens are valid for a limited time, so an occasional `401 Unauthorized` can be handled by refreshing the token.

Recommended behaviour:

1. Fetch a new token.
2. Retry the original request once.
3. If the retry also returns `401`, stop retrying and investigate credentials, environment, or account setup.

Cache the token until shortly before it expires. This keeps requests fast and avoids unnecessary calls to the auth endpoint.

---

## Idempotency conflicts

Write endpoints such as booking, amendment confirmation, and cancellation confirmation use `Idempotency-Key` to protect customers from duplicate actions when a request is retried.

To retry a booking, amendment, or cancellation, send the same `Idempotency-Key` and request body. Your authentication and product or confirmation token must still be valid. The API can return the original success or error response. It can also return `425 Too Early`, even if your first attempt returned an error. This means the API cannot yet confirm the result of your original request. Wait for the number of seconds in `Retry-After`, then retry with the same key and body.

A timeout or connection failure does not mean the action failed: the booking, amendment, or cancellation may already have happened. Follow the same retry steps above. Do not use a new key to repeat the action while you are unsure of the result.

If you reuse the same idempotency key with a different request body, or on confirm amendment or confirm cancellation for a different booking, the API returns `409 Conflict` with `code: "idempotency_conflict"`. Treat this as something to fix in your integration, not as a successful customer action.

If you retry a create booking request with the same idempotency key and a new product token, the API can return `409 idempotency_conflict`. If you get a fresh quote for the same amendment or cancellation, confirming it with the original key can return the original result. If you’re unsure whether the original action went through, check its outcome before retrying with a new key.

Not every `409` on booking is about the key. A booking that duplicates one already on the platform is a different condition with different handling: there, the key was fine and the booking is the repeat, so check your records for the earlier booking rather than retrying under a new key. Check the `code` before deciding what to do: `duplicate_booking` is a duplicate booking, `idempotency_conflict` is a reused key, and `price_changed` is a price change caught before booking, which may come with a replacement token (see [Price changed response](./api-reference/post-parking-booking.md#price-changed-response)).

Recommended behaviour:

| Situation | What to do |
|---|---|
| Same key, same body, valid token | You may receive the original success or error response, or `425` if the API cannot yet confirm the result. For `425`, wait for `Retry-After`, then retry with the same key and body |
| Same key, different body, or a different booking on confirm | `409` with `code: "idempotency_conflict"`. Check the request before continuing. Generate a new key only if the customer is genuinely starting a new action |
| Network timeout after a write request | Retry with the same key and body while the token remains valid. If it expires, follow [Token expiry on retries](#token-expiry-on-retries) |
| Customer changes the request before confirming | Use a new idempotency key for the new confirmed action |

Use one idempotency key per customer action. Generate a new UUID v4 for each new booking, amendment or cancellation.

Idempotency keys do not expire. A key you have used stays associated with that action however long you leave it, so do not reuse one for a new customer action.

### Token expiry on retries

If a retry fails because the token has expired, the original request may still have succeeded. Check whether it went through before submitting the same action with a new idempotency key.

### Retrying after a server error

If you receive a `5xx` error and your token is still valid, retry with the same `Idempotency-Key` and request body. The API may return the earlier result or try the action again.

If the retry also returns a `5xx`, stop automatic retries and check whether the original action went through. If you can’t confirm the outcome, contact us with the original `Idempotency-Key` and any `trace_id` you received. Only submit the same action with a new key once you’ve confirmed the original action didn’t go through.

If you receive `425 Too Early`, wait for the time specified in `Retry-After`, then retry with the same key and body. See [Retrying while a request is still in flight](#retrying-while-a-request-is-still-in-flight).

### Retrying while a request is still in flight

If you retry while the original request is still being processed, the API returns `425 Too Early` with a `Retry-After` header giving the number of seconds to wait. Honour that value rather than retrying immediately, and keep the same `Idempotency-Key` on each attempt.

Most `425` responses clear within a few seconds. After a `5xx` on create booking, they can last up to about a minute. If one persists past about two minutes of honouring `Retry-After`, stop retrying that key and contact us with the `trace_id`: the original attempt may have been interrupted in a state that needs checking before it is safe to repeat. Do not start the same customer action again under a new key while a `425` is outstanding, because the original action may already have been applied.

---

## Price and availability changes

Availability and price can change between search and booking, but price changes at booking that are not absorbed by [Price Lock](./integration-guides/07-price-lock.md) are expected to be exceptional. The search response returns a `product_token` and Price Lock details so you can continue through checkout with confidence.

When a booking is made within the Price Lock window, Holiday Extras absorbs eligible price movements. If the price has changed outside that window and the product is still available, the API will return the updated price and a fresh token wherever possible. Your integration can then show the latest price to the customer, or apply your own commercial handling in checkout.

Run a new search when the product is no longer available, or when the response does not include a fresh token for the customer to continue with.

Recommended behaviour:

| Error situation | What it means | What to do |
|---|---|---|
| Price changed since search | The product may still be available, but the quoted price is no longer current | Use the fresh token returned by the API where available, then show the updated price or absorb the difference |
| Product token expired | The token is no longer valid for booking | Run the search again to get a fresh token. If an earlier booking attempt's outcome is uncertain, follow [Token expiry on retries](#token-expiry-on-retries) first |
| Product no longer available | The supplier can no longer fulfil that product for the requested dates | Ask the customer to choose another product |

---

## Amendment and cancellation token errors

Amendments and cancellations use a quote-then-confirm flow. The quote step gives the customer the price or refund impact before they commit. The confirm step uses the token from the quote response.

Recommended behaviour:

| Error situation | What it means | What to do |
|---|---|---|
| Amendment token expired | The customer waited too long after getting the quote | Ask the customer to get a new quote. If an earlier confirm request's outcome is uncertain, follow [Token expiry on retries](#token-expiry-on-retries) first |
| Cancellation token expired | The customer waited too long after getting the quote | Ask the customer to get a new cancellation quote. If an earlier confirm request's outcome is uncertain, follow [Token expiry on retries](#token-expiry-on-retries) first |
| Wrong token type | An amendment token was used for cancellation, or a cancellation token was used for amendment | Correct the request before trying again |
| Amendment no longer permitted | The booking cannot be changed in that way now | Hide or block the unavailable change and explain the available options |
| Cancellation no longer available | The booking can no longer be cancelled, or no refund path applies | Show the latest cancellation outcome from the API |

Where possible, quote again rather than retrying a failed confirmation with the same expired or invalid token.

---

## Sandbox scenario not matched

In sandbox, every request must carry a value from the [Sandbox scenario catalogue](./integration-guides/08-sandbox-scenarios.md). A request that passes validation but uses a value that is not in the catalogue returns `422 Unprocessable Entity`:

```json
{
  "type": "https://github.com/holidayextras/partner-api-documentation/tree/main/docs/problems/unprocessable-entity",
  "title": "Unprocessable Entity",
  "status": 422,
  "code": "unprocessable_entity",
  "detail": "No sandbox scenario matching your request, check your environment",
  "trace_id": "7b2f9b0d6b8f4c8d9f2a123456789abc",
  "errors": [
    {
      "field": "booking_reference",
      "message": "No sandbox scenario is configured for this value"
    }
  ]
}
```

`errors[0].field` names the request field that selects the scenario for that endpoint. Check the value against the catalogue, and check that you are sending the request to sandbox rather than staging. This response only occurs in sandbox.

---

## Retry guidance

Retries are useful for temporary failures. The right retry pattern also protects customers from duplicate bookings, amendments, or cancellations.

Safe default:

- Retry `GET` requests when the failure looks temporary, such as a network error, `429`, or `5xx`.
- Honour `Retry-After` on `429` and `425` responses before retrying. A `429` never reached the booking platform, so the request is always safe to retry. See [Rate limits](./integration-guides/09-rate-limits.md). Retry a `425` with the same `Idempotency-Key`; see [Retrying while a request is still in flight](#retrying-while-a-request-is-still-in-flight).
- Retry write requests with the same `Idempotency-Key` so the API can return the original result instead of creating an unintentional duplicate.
- Change the request before retrying validation errors, permission errors, not-found errors, expired tokens, or booking-rule conflicts. For an expired token on a write whose earlier outcome is uncertain, confirm the outcome first: see [Token expiry on retries](#token-expiry-on-retries).
- Use exponential backoff for repeated retries. This gives temporary issues time to clear and reduces load on both systems.
- Keep customer-facing screens clear while retrying, so the customer understands whether their action is still being processed.

For webhooks, see the [Webhooks guide](./integration-guides/05-webhooks.md). Webhook delivery has its own retry rules.

---

## What to log for support

When raising an issue with Holiday Extras, include enough detail for us to find the request quickly.

Useful information:

- environment: sandbox, staging, or production
- endpoint and HTTP method
- approximate request time, including timezone
- `trace_id` from the error response, if present
- booking reference, if the request relates to a booking
- partner reference, if one was supplied
- idempotency key, for write requests
- webhook `Correlation-Id`, `Webhook-Id`, and `Webhook-Delivery-Id`, for webhook issues
- sanitised request body
- sanitised response body

Keep your `client_secret` out of support tickets.

---

## Endpoint-specific errors

The API reference pages list the status codes for each endpoint. Use those pages for endpoint-specific detail, then use this guide to decide how your integration should respond.

Common examples:

- [Create parking booking](./api-reference/post-parking-booking.md) explains price changes, expired product tokens, unavailable products, and idempotency conflicts.
- [Amendment quote](./api-reference/patch-parking-amendment-quote.md) explains unavailable amendments and invalid amendment requests.
- [Confirm amendment](./api-reference/post-parking-amendment-confirm.md) explains expired or invalid amendment tokens.
- [Cancellation quote](./api-reference/get-parking-cancellation-quote.md) explains unavailable cancellation quotes.
- [Confirm cancellation](./api-reference/post-parking-cancellation-confirm.md) explains expired or invalid cancellation tokens.

The OpenAPI schema remains the source of truth for exact fields and response shapes.

---

Next: [Versioning and changelog](./integration-guides/06-versioning-and-changelog.md)
