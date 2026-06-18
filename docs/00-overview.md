# Yandex Market Partner API — Overview

Unofficial Context7 reference for the Yandex Market Partner API. Source:
https://yandex.ru/dev/market/partner-api/doc/

## Base URL

```
https://api.partner.market.yandex.ru
```

All endpoints in this documentation are absolute paths under that host, e.g.
`GET https://api.partner.market.yandex.ru/v2/campaigns`.

## Authentication

The API uses token authentication. Send your token in the `Api-Key` header:

```
Api-Key: <your-token>
```

OAuth tokens are also supported (passed in the `Authorization` header). API-Key
tokens are scoped — each method below lists the access scopes that allow calling
it, and the token must hold at least one of them. Common scopes include:

- `inventory-and-order-processing` — order processing and inventory
- `pricing` — manage prices
- `offers-and-cards-management` — manage products and cards
- `promotion` — product promotion
- `finance-and-accounting` — financial data and reports
- `communication` — customer communication
- `settings-management` — store settings
- `all-methods` — full account management (and `:read-only` variants for read access)

## Identifiers

Most endpoints are keyed by one of:

- `businessId` — the cabinet (business account); cabinet-wide operations.
- `campaignId` — a single store/campaign; store-level operations.

Many features expose both a `/businesses/{businessId}/...` and a
`/campaigns/{campaignId}/...` variant — choose the one matching the id you have.

## Pagination

Use cursor-based pagination: pass `limit` and the `nextPageToken` returned by the
previous response. The legacy `page` / `pageSize` parameters are **deprecated**.

## Asynchronous reports

Report and document endpoints under `/v2/reports/.../generate` are asynchronous.
They return a `reportId`; poll `GET /v2/reports/info/{reportId}` until the report
status is `DONE`, then download the result.

## Standard error response (`ApiErrorResponse`)

All methods return the same error envelope for `400`, `401`, `403`, `404`, `420`,
`423` and `500` responses:

```json
{
  "status": "ERROR",
  "errors": [
    {
      "code": "string",
      "message": "string"
    }
  ]
}
```

- `status` — `OK` or `ERROR`.
- `errors[].code` — machine-readable error code.
- `errors[].message` — human-readable explanation.

Per-method sections below document the success (`2xx`) response in full and list
which error codes that method can return.

## Sections

- [Authorization & tokens](01-authorization-tokens.md)
- [Stores & settings](02-stores-settings.md)
- [Catalog: products & cards](03-catalog-products-cards.md)
- [Prices](04-prices.md)
- [Stocks](05-stocks.md)
- [Hidden & archived offers](06-hidden-archived-offers.md)
- [Promotions](07-promotions.md)
- [Bids & boost](08-bids-boost.md)
- [Orders (FBS/DBS)](09-orders-fbs-dbs.md)
- [Returns & refunds](10-returns-refunds.md)
- [Shipments (first mile)](11-shipments-first-mile.md)
- [FBY supply requests](12-fby-supply-requests.md)
- [Outlets (pickup points)](13-outlets-pickup-points.md)
- [Reports & documents](14-reports-documents.md)
- [Reviews & questions](15-reviews-questions.md)
- [Chats](16-chats.md)
- [Quality index](17-quality-index.md)
- [Warehouses](18-warehouses.md)
- [Regions & delivery](19-regions-delivery.md)
- [Other](20-other.md)
