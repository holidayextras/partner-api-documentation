# POST /v2/bookings/parking

Creates a parking booking using a `product_token` from a product search. Returns a `booking_reference` which is used for all subsequent operations on the booking.

---

## Request

```http
POST https://api.holidayextras.com/partner-api/v2/bookings/parking
```

### Headers

| Header | Required | Description |
|---|---|---|
| `Authorization` | Yes | `Bearer {token}` - see [Authentication](../integration-guides/02-authentication.md) |
| `Content-Type` | Yes | `application/json` |
| `Idempotency-Key` | Yes | A unique key for this request, e.g. a UUID. Prevents duplicate bookings if the request is retried |

### Request body

```json
{
  "product_token": "pgtoken_a1b2c3d4",
  "partner_reference": "YOUR-REF-001",
  "customer": {
    "given_name": "Jane",
    "family_name": "Smith",
    "email": "jane.smith@example.com",
    "language": "en-GB"
  },
  "product_requirements": {
    "vehicle_registration": "AB12 CDE",
    "outbound_flight_number": "BA123",
    "inbound_flight_number": "BA456",
    "mobile_number": "+447700900000"
  }
}
```

### Request fields

**Required**

| Field | Type | Description |
|---|---|---|
| `product_token` | string | Token from the product search response. Use the token for the product and quoted price the customer selected |
| `customer.given_name` | string | Customer's first name |
| `customer.family_name` | string | Customer's last name |
| `customer.email` | string | Customer's email address, up to 50 characters |
| `customer.language` | string | Language for any communication we send the customer about this booking. One of `en-GB`, `fr-FR`, `de-DE`, `nl-NL`, `pl-PL`, `es-ES`, `it-IT`, `pt-PT`. See [Customer language](#customer-language) |

**Optional**

| Field | Type | Description |
|---|---|---|
| `partner_reference` | string | Your own reference for this booking |

#### Customer language

If Holiday Extras sends booking messages to your customers, use `customer.language` to choose the language for those messages. It's required: a missing or unsupported value returns `400 Bad Request`.

You can set the language when you create the booking. It can't be changed later.

If we don't have content for the product in that language, the request returns `422 Unprocessable Entity` with `code: "product_language_unavailable"` and no booking is created.

Use the `accept-language` header to choose the language of translated content in API responses, such as the car park description.

**`product_requirements`**

Which fields to include here varies per product. The search response includes a `product_requirements` array on each product result - each entry has a `required_at` value that tells you when the field needs to be collected:

- **`"at_booking"`** - include in this request. The booking won't complete without it. Vehicle registration is usually in this category.
- **`"before_travel"`** - needed before the customer travels, but the booking completes without it. Fields like vehicle make, model, and colour are often in this category. These can be collected post-purchase and submitted via amendment, which keeps checkout friction low.

Only include fields listed in the product's `product_requirements` array. If you pass a field the product has not declared, the API returns a validation error so you can remove that field and try again.

| Field | Type | Description |
|---|---|---|
| `vehicle_registration` | string | Vehicle registration. Some car parks use it for access or to identify the vehicle |
| `outbound_flight_number` | string | Outbound flight number, e.g. `BA123` |
| `inbound_flight_number` | string | Inbound flight number, e.g. `BA456` |
| `mobile_number` | string | Customer's mobile number |
| `vehicle_make` | string | Vehicle make, e.g. `Toyota` |
| `vehicle_model` | string | Vehicle model, e.g. `Corolla` |
| `vehicle_colour` | string | Vehicle colour, e.g. `Silver` |
| `destination` | string | The customer's destination |
| `number_of_passengers` | integer | Number of people travelling, including children. Minimum `1` |

Some car parks ask for `number_of_passengers` when you book, usually to help them plan transfers. If you leave it out, a default passenger count applies.

The passenger count doesn’t change the booking price. A few car parks charge a transfer fee for extra passengers. If that fee applies, the customer still pays it on site, even if you send the passenger count when you book.

---

## Response

### 201 Created

```json
{
  "booking_reference": "GSFWRJ",
  "partner_reference": "YOUR-REF-001",
  "pricing": {
    "total": {
      "amount_major": 89.99,
      "amount_minor": 8999,
      "currency": "GBP"
    },
    "commission": {
      "amount_major": 12,
      "amount_minor": 1200,
      "currency": "GBP"
    },
    "commission_vat": {
      "amount_major": 2.4,
      "amount_minor": 240,
      "currency": "GBP"
    }
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `booking_reference` | string | The Holiday Extras booking reference. Use this for all subsequent operations |
| `partner_reference` | string | Your reference, echoed back |
| `pricing.total` | Money object | Total price charged |
| `pricing.commission` | Money object | Your commission on this booking |
| `pricing.commission_vat` | Money object or null | VAT on commission where applicable |

Money objects contain `amount_major`, `amount_minor`, and `currency`. Use `amount_major` for display and `amount_minor` for integer minor-unit handling.

---

## Error responses

Errors follow [RFC 9457 Problem Details](../errors.md). Any endpoint can return the [common errors](../errors.md#which-errors-apply-to-which-endpoint) - `400`, `401`, `406`, `500`, `502`, `503`, and `504`. The API gateway can return `403` if your credentials lack access to the operation and `429` if you exceed your rate limit. In sandbox, a request that matches no scenario returns `422`. A wrong HTTP method on this path returns `400`.

A `400` here means a request body field is missing or invalid.

Token validation also applies to retries with an existing `Idempotency-Key`. If the token expires after an attempted write, follow [Token expiry on retries](../errors.md#token-expiry-on-retries) before starting another action.

This endpoint also returns:

| Status | When |
|---|---|
| `409 Conflict` | The quoted price can no longer be accepted, or the product is no longer available. Returned with `code: "price_changed"`. See the price changed response below |
| `409 Conflict` | A booking matching this request already exists. Returned with `code: "duplicate_booking"`. Do not retry under a new key. See [the two kinds of booking conflict](../integration-guides/08-sandbox-scenarios.md#the-two-kinds-of-booking-conflict) |
| `409 Conflict` | This `Idempotency-Key` was already used with a different request body. Returned with `code: "idempotency_conflict"` |
| `415 Unsupported Media Type` | `Content-Type` is missing or is not `application/json` |
| `422 Unprocessable Entity` | Product token has expired. Search again, unless an earlier booking request for this customer timed out or got no response: the booking may already have been made. See [Token expiry on retries](../errors.md#token-expiry-on-retries) |
| `422 Unprocessable Entity` | We don't have content for this product in `customer.language`. Returned with `code: "product_language_unavailable"`. See [Customer language](#customer-language) |
| `425 Too Early` | An earlier request with the same `Idempotency-Key` is still being processed, or its result is not yet confirmed. Wait for `Retry-After`, then retry with the same key |
| `5xx` | A server or booking system error. The action may already have happened: retry with the same `Idempotency-Key` and body. See [Retrying after a server error](../errors.md#retrying-after-a-server-error) |

### Price changed response

When the quoted price can no longer be accepted, or the product is no longer available, the API returns `409 Conflict` with `code: "price_changed"` using the standard problem-details shape before a booking is created. See [Price Lock](../integration-guides/07-price-lock.md) for the partner checkout options when a replacement is available. The response also includes:

| Field | Type | Description |
|---|---|---|
| `validated_price` | Money object or null | The latest price for the selected product. `null` when the product is no longer available |
| `alternative_product_token` | string or null | A fresh token for the same product at the latest price. `null` when one cannot be issued |

Use these two fields to decide what to do next:

- **Both are not `null`:** the product is still available at `validated_price`. You can show the customer the updated price or absorb the difference yourself. If you show the updated price, ask the customer to accept it before continuing. Submit a new booking request with the `alternative_product_token` and a new `Idempotency-Key`.
- **Either is `null`:** you cannot continue with this product. Run a fresh search before showing a new price to the customer. If both are `null`, the product is no longer available and `detail` says so: ask the customer to choose another product.

```json
{
  "type": "https://github.com/holidayextras/partner-api-documentation/tree/main/docs/problems/conflict",
  "title": "Conflict",
  "status": 409,
  "code": "price_changed",
  "detail": "The quote is older than the price lock window.",
  "trace_id": "trace_123",
  "errors": [],
  "validated_price": {
    "amount_major": 94.99,
    "amount_minor": 9499,
    "currency": "GBP"
  },
  "alternative_product_token": "pgtoken_fresh_quote"
}
```

---

## Sandbox examples

Sandbox scenarios are selected by `product_token`. Use the values below rather than a token from a sandbox search; search tokens are illustrative and do not select a scenario. The rest of the body is validated but does not change the outcome. See the [Sandbox scenario catalogue](../integration-guides/08-sandbox-scenarios.md#create-booking-scenarios).

### Happy paths

#### Successful booking - `SBXBOOKING`

Returns `201 Created` with a booking reference and pricing. The returned `booking_reference` does not select any get-booking scenario; use the references in the catalogue for those.

```bash
curl -X POST "https://api-sandbox.holidayextras.com/partner-api/v2/bookings/parking" \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "product_token": "SBXBOOKING",
    "partner_reference": "YOUR-REF-001",
    "customer": {
      "given_name": "Jane",
      "family_name": "Smith",
      "email": "jane.smith@example.com"
    },
    "product_requirements": {
      "vehicle_registration": "AB12 CDE"
    }
  }'
```

---

### Price Lock and price validation

Each of these returns `409 Conflict` with `validated_price` and `alternative_product_token`. Continue only when both are not `null`: show the customer the updated price or absorb the difference, then submit a new booking request with a new `Idempotency-Key`. See [Price Lock](../integration-guides/07-price-lock.md). In sandbox the alternative token is illustrative and does not select a scenario.

#### Price increased above threshold - `SBXLOCKINCREASE`

```bash
curl -X POST "https://api-sandbox.holidayextras.com/partner-api/v2/bookings/parking" \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "product_token": "SBXLOCKINCREASE",
    "partner_reference": "YOUR-REF-001",
    "customer": {
      "given_name": "Jane",
      "family_name": "Smith",
      "email": "jane.smith@example.com"
    },
    "product_requirements": {
      "vehicle_registration": "AB12 CDE"
    }
  }'
```

#### Price Lock window expired - `SBXLOCKEXPIRED`

Same request with `"product_token": "SBXLOCKEXPIRED"`.

#### Product no longer available - `SBXNOAVAIL`

Returns `validated_price: null`. Ask the customer to choose another product. Same request with `"product_token": "SBXNOAVAIL"`.

---

### Error scenarios

Same request with the `product_token` shown.

| Scenario | `product_token` | Response |
|---|---|---|
| Duplicate booking | `SBXDUPLICATE` | `409 Conflict` with `code: "duplicate_booking"` - a booking matching this request already exists. Do not retry under a new key; check your records for the earlier booking |
| Idempotency conflict | `SBXCONFLICT` | `409 Conflict` with `code: "idempotency_conflict"` - the key was already used with a different body |
| Idempotency processing | `SBXPROCESSING` | `425 Too Early` with `Retry-After` - an earlier request with the same key is still processing |
| Booking failed | `SBXFAIL` | `502 Bad Gateway` |
| Downstream timeout | `SBXTIMEOUT` | `504 Gateway Timeout` - retry with the same `Idempotency-Key` |

---

## Related

- [GET /v2/products/parking/detailed](./get-parking-availability-detailed.md) - get a `product_token` to use in this request
- [GET /v2/bookings/parking/{ref}](./get-parking-booking.md) - retrieve the booking after creation
- [Selling Parking](../user-guides/selling-parking.md) - what to collect from customers at booking
