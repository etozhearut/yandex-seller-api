# Yandex Market Partner API — Context7 documentation

Clean, LLM-friendly Markdown reference for the [Yandex Market Partner API](https://yandex.ru/dev/market/partner-api/doc/),
packaged for [Context7](https://context7.com).

It covers **155 methods** across 20 sections (stores, catalog, prices, stocks,
promotions, bids, orders, returns, shipments, reports, reviews, chats,
warehouses, regions and more). Each method documents:

- HTTP verb + full endpoint URL
- required API-Key access scopes
- path and query parameters
- request body (JSON example + schema)
- success (`2xx`) response (JSON example + schema)
- the error codes it can return (shared `ApiErrorResponse`, see `docs/00-overview.md`)

## Structure

```
context7.json          # Context7 configuration
docs/
  00-overview.md       # base URL, auth, scopes, pagination, error schema
  01-authorization-tokens.md
  02-stores-settings.md
  ...
  20-other.md
```

## Publishing to Context7

Context7 indexes public GitHub repositories that contain a `context7.json` file.

1. Create a **public** GitHub repository (e.g. `yandex-market-partner-api-docs`).
2. Copy this folder's contents (`context7.json` + `docs/`) into the repo root and push.
3. Go to https://context7.com/add-library and submit your repository URL.
4. Context7 parses the files in `docs/` (per `folders` in `context7.json`) into
   searchable snippets. Once indexed, the library is available to any MCP client
   via its Context7 ID, e.g. `/your-username/yandex-market-partner-api-docs`.

To refresh after the API changes, regenerate the Markdown and push; Context7
re-indexes from the repository.

## Using it via the Context7 MCP server

After indexing, an MCP client (Claude, Cursor, etc.) configured with the Context7
server can pull these docs on demand, for example:

```
use context7: how do I update product prices for a whole business in Yandex Market?
```

Context7 will return the relevant snippets (here, the `offer-prices/updates`
endpoint) with the exact request/response shapes.

## Notes

- Documentation language: English (as published by Yandex).
- Error responses (`4xx`/`5xx`) are summarized as a code list per method because
  they all share the single `ApiErrorResponse` schema documented in the overview.
- This is an **unofficial** community packaging of public documentation. Always
  confirm against the official docs at the source URL above before going to production.
