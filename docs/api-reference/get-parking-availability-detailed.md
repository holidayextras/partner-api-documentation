# GET /v2/products/parking/detailed

Returns available parking products for a location and date range, with product content included in each result. Use this endpoint when you want pricing and content in a single call.

> **Review data availability:** Parking review fields are included under `content.reviews`. The rating value, review count, and summary are nullable, so they return `null` when review data is not available for a car park. The rating scale metadata is always present.

---

## Request

```http
GET https://api.holidayextras.com/partner-api/v2/products/parking/detailed
```

### Headers

| Header | Required | Description |
|---|---|---|
| `Authorization` | Yes | `Bearer {token}` - see [Authentication](../integration-guides/02-authentication.md) |
| `accept-language` | Yes | Language for content fields. One of: `en-GB`, `de-DE`, `nl-NL`, `fr-FR`, `es-ES`, `it-IT`, `pt-PT`, `pl-PL` |

### Query parameters

**Required**

| Parameter | Type | Description |
|---|---|---|
| `location_type` | string | Must be `iata` |
| `location_code` | string | Three-letter IATA airport code, e.g. `LHR` |
| `currency` | string | `GBP` or `EUR` |

**Parking window**

Every search needs a parking window. The window has two ends, both required, and each end can be specified in one of two ways - whichever matches the information you hold for the customer's trip.

| End of window | Either - parking time | Or - flight time |
|---|---|---|
| Start | `parking_entry_datetime` | `outbound_departure_datetime` |
| End | `parking_exit_datetime` | `inbound_arrival_datetime` |

Send one value for each end. The two ends are independent, so the forms can be mixed: send a parking time for the start and a flight time for the end, or the reverse. Sending neither value for an end returns `400`.

| Parameter | Format | Description |
|---|---|---|
| `parking_entry_datetime` | `YYYY-MM-DDTHH:MM:SS` | When the customer expects to arrive at the car park, in airport local time |
| `parking_exit_datetime` | `YYYY-MM-DDTHH:MM:SS` | When the customer expects to leave the car park after returning to the airport, in airport local time |
| `outbound_departure_datetime` | `YYYY-MM-DDTHH:MM:SS` | Scheduled departure time of the customer's outbound flight from the airport where they will park |
| `inbound_arrival_datetime` | `YYYY-MM-DDTHH:MM:SS` | Scheduled arrival time of the customer's return flight back at the airport where they parked |

**Optional**

| Parameter | Type | Description |
|---|---|---|
| `outbound_flight_number` | string | Outbound flight number, e.g. `BA123`. Filters results to the correct terminal at multi-terminal airports |
| `inbound_flight_number` | string | Inbound flight number, e.g. `BA456` |

### Specifying the parking window

The two ends of the window are independent, so there are four valid combinations:

| Start of window | End of window | Use when |
|---|---|---|
| `parking_entry_datetime` | `parking_exit_datetime` | You ask the customer when they want to drop off and collect their car |
| `outbound_departure_datetime` | `inbound_arrival_datetime` | You ask the customer for their flight details |
| `parking_entry_datetime` | `inbound_arrival_datetime` | You know the drop-off precisely and only have a flight time for the return |
| `outbound_departure_datetime` | `parking_exit_datetime` | You only have a flight time for the outbound and know the collection precisely |

```
parking_entry_datetime=2026-06-01T06:00:00
parking_exit_datetime=2026-06-15T18:00:00
```

```
outbound_departure_datetime=2026-06-01T08:30:00
inbound_arrival_datetime=2026-06-15T19:45:00
```

```
parking_entry_datetime=2026-06-01T06:00:00
inbound_arrival_datetime=2026-06-15T19:45:00
```

`inbound_arrival_datetime` is the return flight's scheduled arrival time at the airport where the customer parked their car. For a customer who parks at Gatwick and flies to Alicante, use the time their return flight lands back at Gatwick, not the time they arrive in Alicante.

**If you send both.** Sending both options for the same end is accepted rather than rejected, and the parking time takes precedence. Send `parking_entry_datetime=2026-06-01T06:00:00` alongside `outbound_departure_datetime=2026-06-01T08:30:00` and the window starts at 06:00.

### How flight times become a parking window

When you send a flight time, we derive the corresponding parking time by allowing time before scheduled departure for drop-off or after scheduled arrival for collection.

| You send | We derive |
|---|---|
| `outbound_departure_datetime` | `parking_entry_datetime` |
| `inbound_arrival_datetime` | `parking_exit_datetime` |

Every result returns the `parking_entry_datetime` and `parking_exit_datetime` actually used for pricing, whichever form you sent. These are the times the customer is buying and the times the car park will hold, so display and store those rather than the flight times you searched with.

### Example request

By parking times:

```bash
curl "https://api.holidayextras.com/partner-api/v2/products/parking/detailed\
?location_type=iata\
&location_code=LGW\
&currency=GBP\
&parking_entry_datetime=2026-06-01T06:00:00\
&parking_exit_datetime=2026-06-15T18:00:00\
&outbound_flight_number=BA2490" \
  -H "Authorization: Bearer {token}" \
  -H "accept-language: en-GB"
```

By flight times:

```bash
curl "https://api.holidayextras.com/partner-api/v2/products/parking/detailed\
?location_type=iata\
&location_code=LGW\
&currency=GBP\
&outbound_departure_datetime=2026-06-01T08:30:00\
&inbound_arrival_datetime=2026-06-15T19:45:00\
&outbound_flight_number=BA2490\
&inbound_flight_number=BA2491" \
  -H "Authorization: Bearer {token}" \
  -H "accept-language: en-GB"
```

---

## Response

### 200 OK

Returns an array of available products.

```json
[
  {
    "code": "prk_lgw_001",
    "parking_entry_datetime": "2026-06-01T06:00:00",
    "parking_exit_datetime": "2026-06-15T18:00:00",
    "pricing": {
      "non_discounted": {
        "amount_major": 99.99,
        "amount_minor": 9999,
        "currency": "GBP"
      },
      "total": {
        "amount_major": 89.99,
        "amount_minor": 8999,
        "currency": "GBP"
      }
    },
    "product_requirements": [
      {
        "name": "vehicle_registration",
        "required_at": "at_booking"
      },
      {
        "name": "vehicle_make",
        "required_at": "before_travel"
      }
    ],
    "policies": {
      "amendments": {
        "permitted": true,
        "until": "2026-05-30T06:00:00.000Z"
      },
      "refunds": [
        {
          "amount": {
            "amount_major": 89.99,
            "amount_minor": 8999,
            "currency": "GBP"
          },
          "until": "2026-05-25T06:00:00.000Z"
        }
      ]
    },
    "product_token": "pgtoken_a1b2c3d4",
    "product_token_valid_until": "2026-06-01T00:00:00.000Z",
    "price_lock_valid_until": "2026-05-20T14:32:00.000Z",
    "content": {
      "product_code": "prk_lgw_001",
      "site_name": "Long Stay South Gatwick",
      "name": "Long Stay South",
      "language": "en-GB",
      "terminal": "South",
      "parking_type": "park_and_ride",
      "is_vehicle_parked_for_you": false,
      "address": "Longbridge Way, Crawley RH6 0NX",
      "longitude": -0.1821,
      "latitude": 51.1537,
      "distance_miles": 1.2,
      "transfer_frequency_minutes": 10,
      "transfer_duration_minutes": 8,
      "transfer_overview": "Shuttle buses run every 10 minutes and take 8 minutes to reach the terminal.",
      "operating_time_earliest": "04:00",
      "operating_time_latest": "23:00",
      "is_electric_charging_available": true,
      "is_electric_charging_included": false,
      "is_under_cover": false,
      "licence_plate_access": true,
      "bar_code_access": false,
      "reviews": {
        "rating": {
          "value": null,
          "scale_min": 1,
          "scale_max": 10
        },
        "count": null,
        "summary": null
      },
      "..."  : "..."
    }
  }
]
```

### Response fields

#### Per product

| Field | Type | Description |
|---|---|---|
| `code` | string | Product code - use this to fetch content separately or reference the product |
| `parking_entry_datetime` | local datetime | Confirmed car park entry time used for pricing. If you searched by flight times, this is derived from the outbound departure time |
| `parking_exit_datetime` | local datetime | Confirmed car park exit time used for pricing. If you searched by flight times, this is derived from the inbound arrival time at the airport where the car is parked |
| `product_token` | string | Use this token to create the booking. It identifies the selected product, parking window, currency, and quoted price |
| `product_token_valid_until` | UTC datetime | The latest time this `product_token` can be used |
| `price_lock_valid_until` | UTC datetime | The quoted `pricing.total` is protected against eligible price increases until this time. See [Price Lock](../integration-guides/07-price-lock.md) for how this works with product-token validity and exceptional changed-price responses. |

#### `pricing`

`pricing` contains Money objects. Use `amount_major` when displaying a price to customers. Use `amount_minor` when you need integer minor units for payment or reconciliation logic.

| Field | Type | Description |
|---|---|---|
| `non_discounted.amount_major` | number | Original price before any discount, in major units |
| `non_discounted.amount_minor` | integer | Original price before any discount, in minor units |
| `non_discounted.currency` | string | `GBP` or `EUR` |
| `total.amount_major` | number | Price to charge the customer, in major units |
| `total.amount_minor` | integer | Price to charge the customer, in minor units |
| `total.currency` | string | `GBP` or `EUR` |

#### `product_requirements`

Requirements that must be collected from the customer. Each entry has:

| Field | Description |
|---|---|
| `name` | The requirement, e.g. `vehicle_registration` |
| `required_at` | When it must be provided: `at_booking` means before confirming, `before_travel` means before travel. Use this to decide which fields belong in checkout and which can be collected later |

Search tells you whether each requirement is needed at booking or before travel. If a requirement is collected after booking, use [GET /v2/bookings/parking/{ref}](./get-parking-booking.md) to check its `requirement_deadline` before sending reminders or account-area prompts.

#### `policies`

| Field | Type | Description |
|---|---|---|
| `amendments.permitted` | boolean | Whether price-affecting amendments are permitted on the resulting booking. Customer and vehicle details can still be amended even when this is `false`. See the [amendment quote endpoint](./patch-parking-amendment-quote.md) for which fields are price-affecting. |
| `amendments.until` | UTC datetime or null | Deadline for price-affecting amendments. We recommend updating customer and vehicle details by the same cutoff to give suppliers time to prepare on the day. |
| `refunds` | array | Refund tiers, earliest `until` first. Each has an `amount` (Money object) and an `until` (UTC datetime): cancel before `until` and get `amount` back. Use the first tier whose deadline hasn't passed. If every deadline has passed or the list is empty, no refund is available. See [Cancelling on the day of booking](#cancelling-on-the-day-of-booking). |

##### Cancelling on the day of booking

Some products that can’t normally be refunded offer a full refund if the booking is cancelled on the day it’s made and the service starts on a later day.

Check the policies in the API response to see whether a same-day refund is available. If it is, the refund tier shows the exact cancellation cut-off.

For example, a search on 20 May for parking starting on 25 May can return this refund tier:

```json
{
  "refunds": [
    { "amount": { "amount_major": 89.99, "amount_minor": 8999, "currency": "GBP" }, "until": "2026-05-20T21:59:59.999Z" }
  ]
}
```

#### `content`

The `content` object uses the same product content fields as `GET /v2/content/parking`. Content is returned in the language specified by `accept-language`. Every content object includes `product_code`, `language`, `parking_type`, and a `reviews` object. Other content fields are nullable. Review values inside `content.reviews` may be `null` when review data is not available for a car park.

`parking_type` is one of `meet_and_greet`, `return_greet`, `park_and_stroll`, `park_and_ride`, or `economy_parking`.

The fields are listed here so the response shape is available alongside the endpoint. For complete descriptions and guidance on where to use each field, see the [parking content field guide](./get-parking-content.md#response-fields).

| Field | Type |
|---|---|
| `product_code` | string |
| `site_name` | string or null |
| `language` | string |
| `name` | string or null |
| `terminal` | string or null |
| `address` | string or null |
| `telephone` | string or null |
| `what3words` | string or null |
| `longitude` | number or null |
| `latitude` | number or null |
| `distance_miles` | number or null |
| `parking_type` | string |
| `is_vehicle_parked_for_you` | boolean or null |
| `licence_plate_access` | boolean or null |
| `bar_code_access` | boolean or null |
| `transfer_overview` | string or null |
| `transfer_frequency_minutes` | number or null |
| `transfer_duration_minutes` | number or null |
| `transfer_maximum_passengers` | number or null |
| `transfer_extra_passengers_price` | number or null |
| `maximum_vehicle_size` | string or null |
| `operating_time_earliest` | string or null |
| `operating_time_latest` | string or null |
| `is_under_cover` | boolean or null |
| `is_electric_charging_available` | boolean or null |
| `is_electric_charging_included` | boolean or null |
| `directions` | string or null |
| `arrival_procedures` | string or null |
| `departure_procedures` | string or null |
| `selling_point` | string or null |
| `information` | string or null |
| `info_tab` | string or null |
| `desktop_image` | string or null |
| `mobile_image` | string or null |
| `wallet_image` | string or null |
| `image_gallery` | array of strings or null |
| `reviews` | object |

#### `content.reviews`

These fields provide site-level review information for the car park. Products that are variants of the same site may share the same review information.

The fields are listed here so the response shape is available alongside the endpoint. For complete descriptions and guidance on where to use each field, see the [reviews section of the parking content field guide](./get-parking-content.md#reviews).

| Field | Type |
|---|---|
| `rating` | object |
| `count` | integer or null |
| `summary` | string or null |

#### `content.reviews.rating`

| Field | Type |
|---|---|
| `value` | number or null |
| `scale_min` | integer |
| `scale_max` | integer |

---

## Error responses

Errors follow [RFC 9457 Problem Details](../errors.md). Any endpoint can return the [common errors](../errors.md#which-errors-apply-to-which-endpoint) - `400`, `401`, `406`, `500`, `502`, `503`, and `504`. The API gateway can return `403` if your credentials lack access to the operation and `429` if you exceed your rate limit. In sandbox, a request that matches no scenario returns `422`. A wrong HTTP method on this path returns `400`.

A `400` here means a query parameter is missing or invalid - most often the [parking window](#specifying-the-parking-window) - or the required `accept-language` header is missing or not one of the supported values. The common `406` is a separate case: it means your `Accept` header does not allow a JSON response.

A search with no matching parking products returns `200 OK` with an empty array.

---

## Sandbox examples

Sandbox scenarios are selected by `location_code`. Send `currency=GBP` and `accept-language: en-GB`; other currencies and languages are not available in sandbox. The dates, prices, and `product_token` values in the response are fixed and do not reflect the dates you send. See the [Sandbox scenario catalogue](../integration-guides/08-sandbox-scenarios.md#parking-search).

### Happy paths

#### Products available - `LGW`

Returns nine products covering every `parking_type`, with a mix of refundable, non-refundable, amendable, and non-amendable policies.

```bash
curl "https://api-sandbox.holidayextras.com/partner-api/v2/products/parking/detailed\
?location_type=iata\
&location_code=LGW\
&currency=GBP\
&parking_entry_datetime=2026-11-03T06:00:00\
&parking_exit_datetime=2026-11-10T22:15:00" \
  -H "Authorization: Bearer {token}" \
  -H "accept-language: en-GB"
```

#### No availability - `ZZZ`

Returns `200 OK` with an empty array. Test that your UI handles zero results gracefully.

```bash
curl "https://api-sandbox.holidayextras.com/partner-api/v2/products/parking/detailed\
?location_type=iata\
&location_code=ZZZ\
&currency=GBP\
&parking_entry_datetime=2026-11-03T06:00:00\
&parking_exit_datetime=2026-11-10T22:15:00" \
  -H "Authorization: Bearer {token}" \
  -H "accept-language: en-GB"
```

---

### Validation errors

Validation runs before scenario selection, so these responses do not depend on the location code.

#### Entry datetime in the past

Triggers a `400` with a validation error. Use any past datetime as `parking_entry_datetime`.

```bash
curl "https://api-sandbox.holidayextras.com/partner-api/v2/products/parking/detailed\
?location_type=iata\
&location_code=LGW\
&currency=GBP\
&parking_entry_datetime=2020-01-01T06:00:00\
&parking_exit_datetime=2026-11-10T22:15:00" \
  -H "Authorization: Bearer {token}" \
  -H "accept-language: en-GB"
```

#### Exit before entry

Triggers a `400` when `parking_exit_datetime` is earlier than `parking_entry_datetime`.

```bash
curl "https://api-sandbox.holidayextras.com/partner-api/v2/products/parking/detailed\
?location_type=iata\
&location_code=LGW\
&currency=GBP\
&parking_entry_datetime=2026-11-10T22:15:00\
&parking_exit_datetime=2026-11-03T06:00:00" \
  -H "Authorization: Bearer {token}" \
  -H "accept-language: en-GB"
```

---

## Related

- [Search endpoints](../integration-guides/04-search-endpoints.md) - when to use this endpoint vs separate search and content endpoints
- [GET /v2/locations](./get-locations.md) - get valid location codes to use in this request
- [Selling Parking](../user-guides/selling-parking.md) - which content fields to surface and how
