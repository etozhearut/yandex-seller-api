# Authorization & tokens

Yandex Market Partner API — Authorization & tokens. 1 method(s).

- POST `https://api.partner.market.yandex.ru/v2/auth/token` — Getting information about the authorization token

---

## Getting information about the authorization token

`POST https://api.partner.market.yandex.ru/v2/auth/token`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- pricing:read-only — [View prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing_read-only)
- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- offers-and-cards-management:read-only — [View products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management_read-only)
- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- promotion:read-only — [View promotion information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- settings-management — [Store settings](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/settings-management)
- supplies-management:read-only — [View FBY requests](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/supplies-management_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Метод доступен только для Api-Key-токена.

Returns information about the transmitted authorization token.

| **⚙️ Limit:** 100 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/auth/token
```

### Responses

### 200 OK

Information about the authorization token.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "apiKey": {
      "name": "example",
      "authScopes": [
        "ALL_METHODS"
      ]
    }
  }
}
```

**Type**: object

**All of 2 types**

- **Type**: object

  |  |  |
  | --- | --- |
  | *status* | **Type**: string  The type of response. Possible values:  - `OK` — There are no errors. - `ERROR` — an error occurred while processing the request. *Enum:* `OK`, `ERROR` |

  The standard wrapper for server responses.

  **Example**

  ```
  {
    "status": "OK"
  }
  ```
- **Type**: object

  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *apiKey* | **Type**: object |  |  | | --- | --- | | *authScopes* | **Type**: string[]  Access to software methods Api-Key- the token.  *Unique items:* `true` **Example** ``` [   "ALL_METHODS" ] ``` | | *name* | **Type**: string  The name of the token.  *Min length:* `1`  *Max length:* `100`  *Example:* `example` |  Information about Api-Key- the token. **Example** ``` {   "name": "example",   "authScopes": [     "ALL_METHODS"   ] } ``` |  Information about the authorization token. **Example** ``` {   "apiKey": {     "name": "example",     "authScopes": [       "ALL_METHODS"     ]   } } ``` |

  **Example**

  ```
  {
    "result": {
      "apiKey": {
        "name": "example",
        "authScopes": [
          "ALL_METHODS"
        ]
      }
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

