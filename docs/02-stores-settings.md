# Stores & settings

Yandex Market Partner API — Stores & settings. 7 method(s).

- GET `https://api.partner.market.yandex.ru/v2/campaigns` — User's Store List
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}` — Store Information
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/settings` — Cabinet Settings
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/settings` — Store Settings
- POST `https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/delivery-options` — Getting available order delivery options
- POST `https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/return-delivery-options` — Getting pick-up points suitable for return
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/stats/skus` — Product Report

---

## User's Store List

`GET https://api.partner.market.yandex.ru/v2/campaigns`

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

**For Api-Key-tokens:** returns the list of stores in the cabinet for which the token was issued. You cannot get a list of only subagency stores.

**For the OAuth token:** returns the list of stores that the user has access to — the owner of the authorization token used in the request. For agency users, the list consists of subagency stores.

Ограничение для параметра `pageSize`

Do not transmit a value greater than 100.

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *limit* | **Type**: integer  The number of values per page.  Warning  This limit does not have a default value.  *Min value:* `1`  *Max value:* `100` |
| *page* | **Type**: integer  Устаревший параметр  Instead of `page` and `pageSize` use pagination by `pageToken` and `limit`.  [Learn more about the types of pagination and their use](https://yandex.ru/dev/market/partner-api/doc/en/concepts/pagination)  The number of the results page.  Used together with the parameter `pageSize`.  *Default:* `1`  *Max value:* `10000` |
| *pageSize* | **Type**: integer  Устаревший параметр  Instead of `page` and `pageSize` use pagination by `pageToken` and `limit`.  [Learn more about the types of pagination and their use](https://yandex.ru/dev/market/partner-api/doc/en/concepts/pagination)  Page size.  Used together with the parameter `page`. |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

### Responses

### 200 OK

The user's stores.

#### Body

application/json

```
{
  "campaigns": [
    {
      "domain": "example",
      "id": 1,
      "clientId": 0,
      "business": {
        "id": 1,
        "name": "example"
      },
      "placementType": "FBS",
      "apiAvailability": "AVAILABLE"
    }
  ],
  "pager": {
    "total": 0,
    "from": 0,
    "to": 0,
    "currentPage": 0,
    "pagesCount": 0,
    "pageSize": 0
  },
  "paging": {
    "nextPageToken": "example"
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaigns* | **Type**: object[] |  |  | | --- | --- | | *apiAvailability* | **Type**: string  The ability to use the API:   - `AVAILABLE` — API methods are available for executing requests. - `DISABLED_BY_INACTIVITY` — API methods are not available because the store has not placed products in the showcase for more than 90 days. - `DISABLED_BY_NO_ACTIVE_CONTRACT` — API methods are unavailable due to the lack of an active contract with Yandex.Market. - `MANUALLY_DISABLED` — API methods are not available because integration is disabled manually. - `DISABLED_BY_NO_PLACEMENT_TYPE` — API methods are not available because the store is not connected to the placement program.   [Detailed instructions for restoring access](https://yandex.ru/dev/market/partner-api/doc/en/concepts/api-access)  *Enum:* `AVAILABLE`, `DISABLED_BY_INACTIVITY`, `DISABLED_BY_NO_ACTIVE_CONTRACT`, `MANUALLY_DISABLED`, `DISABLED_BY_NO_PLACEMENT_TYPE` | | *business* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` | | *name* | **Type**: string  Business name.  *Example:* `example` |  Information about the cabinet. **Example** ``` {   "id": 1,   "name": "example" } ``` | | *clientId* | **Type**: integer  The payer's ID in Yandex.Balance. | | *domain* | **Type**: string  The store's name.  *Example:* `example` | | *id* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` | | *placementType* | **Type**: string  The model that the store uses:   - `FBS` — FBS or Express. - `FBY` — FBY. - `DBS` — DBS. - `LAAS` — LaaS.   *Enum:* `FBS`, `FBY`, `DBS`, `LAAS` |  A list with information about each store. **Example** ``` [   {     "domain": "example",     "id": 1,     "clientId": 0,     "business": {       "id": 1,       "name": "example"     },     "placementType": "FBS",     "apiAvailability": "AVAILABLE"   } ] ``` |
| *pager* | **Type**: object |  |  | | --- | --- | | *currentPage* | **Type**: integer  The current page. | | *from* | **Type**: integer  The initial number of the found element on the page. | | *pagesCount* | **Type**: integer  The total number of pages. | | *pageSize* | **Type**: integer  Page size. | | *to* | **Type**: integer  The final number of the found element on the page. | | *total* | **Type**: integer  How many items were found in total. |  A model for pagination. **Example** ``` {   "total": 0,   "from": 0,   "to": 0,   "currentPage": 0,   "pagesCount": 0,   "pageSize": 0 } ``` |
| *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Store Information

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/comparison).**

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

Returns information about the store.

| **⚙️ Limit:** 5 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |

### Responses

### 200 OK

Information about the store.

#### Body

application/json

```
{
  "campaign": {
    "domain": "example",
    "id": 1,
    "clientId": 0,
    "business": {
      "id": 1,
      "name": "example"
    },
    "placementType": "FBS",
    "apiAvailability": "AVAILABLE"
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaign* | **Type**: object |  |  | | --- | --- | | *apiAvailability* | **Type**: string  The ability to use the API:   - `AVAILABLE` — API methods are available for executing requests. - `DISABLED_BY_INACTIVITY` — API methods are not available because the store has not placed products in the showcase for more than 90 days. - `DISABLED_BY_NO_ACTIVE_CONTRACT` — API methods are unavailable due to the lack of an active contract with Yandex.Market. - `MANUALLY_DISABLED` — API methods are not available because integration is disabled manually. - `DISABLED_BY_NO_PLACEMENT_TYPE` — API methods are not available because the store is not connected to the placement program.   [Detailed instructions for restoring access](https://yandex.ru/dev/market/partner-api/doc/en/concepts/api-access)  *Enum:* `AVAILABLE`, `DISABLED_BY_INACTIVITY`, `DISABLED_BY_NO_ACTIVE_CONTRACT`, `MANUALLY_DISABLED`, `DISABLED_BY_NO_PLACEMENT_TYPE` | | *business* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` | | *name* | **Type**: string  Business name.  *Example:* `example` |  Information about the cabinet. **Example** ``` {   "id": 1,   "name": "example" } ``` | | *clientId* | **Type**: integer  The payer's ID in Yandex.Balance. | | *domain* | **Type**: string  The store's name.  *Example:* `example` | | *id* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` | | *placementType* | **Type**: string  The model that the store uses:   - `FBS` — FBS or Express. - `FBY` — FBY. - `DBS` — DBS. - `LAAS` — LaaS.   *Enum:* `FBS`, `FBY`, `DBS`, `LAAS` |  Information about the store. **Example** ``` {   "domain": "example",   "id": 1,   "clientId": 0,   "business": {     "id": 1,     "name": "example"   },   "placementType": "FBS",   "apiAvailability": "AVAILABLE" } ``` |

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Cabinet Settings

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/settings`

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

Returns information about the account settings, the ID of which is specified in the request.

| **⚙️ Limit:** 100 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/settings
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |

### Responses

### 200 OK

Cabinet settings.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "info": {
      "id": 1,
      "name": "example"
    },
    "settings": {
      "onlyDefaultPrice": true,
      "currency": "RUR"
    },
    "subscriptionLevel": "NONE",
    "traits": [
      "MARKET_YANDEX_GO"
    ]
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *info* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` | | *name* | **Type**: string  Business name.  *Example:* `example` |  Information about the cabinet. **Example** ``` {   "id": 1,   "name": "example" } ``` | | *settings* | **Type**: object |  |  | | --- | --- | | *currency* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *onlyDefaultPrice* | **Type**: boolean  Product price management:  - `false` — You can set a price that is valid:   - in all cabinet stores — [POST v2/businesses/{businessId}/offer-prices/updates](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/updateBusinessPrices);   - in a specific store — [POST v2/campaigns/{campaignId}/offer-prices/updates](https://yandex.ru/dev/market/partner-api/doc/en/reference/assortment/updatePrices). - `true` — You can only set the price that is valid in all stores in the cabinet., — [POST v2/businesses/{businessId}/offer-prices/updates](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/updateBusinessPrices). |  Cabinet settings. **Example** ``` {   "onlyDefaultPrice": true,   "currency": "RUR" } ``` | | *subscriptionLevel* | **Type**: string  Cabinet subscription level:  - `NONE` — there is no subscription. - `LIGHT` — the subscription level is Light. - `MEDIUM` — The subscription level is Medium. *Enum:* `NONE`, `LIGHT`, `MEDIUM` | | *traits* | **Type**: string[] | null  Cabinet properties.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |  Information about the account and its settings. **Example** ``` {   "info": {     "id": 1,     "name": "example"   },   "settings": {     "onlyDefaultPrice": true,     "currency": "RUR"   },   "subscriptionLevel": "NONE",   "traits": [     "MARKET_YANDEX_GO"   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "info": {
        "id": 1,
        "name": "example"
      },
      "settings": {
        "onlyDefaultPrice": true,
        "currency": "RUR"
      },
      "subscriptionLevel": "NONE",
      "traits": [
        "MARKET_YANDEX_GO"
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Store Settings

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/settings`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/comparison).**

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

Returns information about the settings of the store whose ID is specified in the request.

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/settings
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |

### Responses

### 200 OK

Store settings.

#### Body

application/json

```
{
  "settings": {
    "countryRegion": 0,
    "shopName": "example",
    "showInContext": true,
    "showInPremium": true,
    "useOpenStat": true,
    "localRegion": {
      "id": 0,
      "name": "example",
      "type": "OTHER",
      "deliveryOptionsSource": "WEB",
      "delivery": {
        "schedule": {
          "availableOnHolidays": true,
          "customHolidays": [
            null
          ],
          "customWorkingDays": [
            null
          ],
          "period": {},
          "totalHolidays": [
            null
          ],
          "weeklyHolidays": [
            null
          ]
        }
      }
    }
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *settings* | **Type**: object |  |  | | --- | --- | | *countryRegion* | **Type**: integer  ID of the region where the store is located. | | *localRegion* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *delivery* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *schedule* | **Type**: object |  |  | | --- | --- | | *customHolidays* | **Type**: string<date-dd-MM-yyyy>[]  A list of days when the delivery service is closed. The store's days are indicated in the seller's office on the Market.  *Unique items:* `true` **Example** ``` [   "23-09-2022" ] ``` | | *customWorkingDays* | **Type**: string<date-dd-MM-yyyy>[]  A list of weekends and holidays on which the delivery service operates. The store's days are indicated in the seller's office on the Market.  *Unique items:* `true` **Example** ``` [   "23-09-2022" ] ``` | | *totalHolidays* | **Type**: string<date-dd-MM-yyyy>[]  The final list of non-working days of the delivery service. The list is calculated taking into account weekends, non-working days and public holidays. The store indicates information about them in the seller's account on the Market.  *Unique items:* `true` **Example** ``` [   "23-09-2022" ] ``` | | *weeklyHolidays* | **Type**: integer[]  A list of days off and public holidays.  *Unique items:* `true` **Example** ``` [   1 ] ``` | | *availableOnHolidays* | **Type**: boolean  Indicates that the delivery service is open on public holidays. Possible values.   - `false` — The delivery service is closed on public holidays. - `true` — The delivery service is open on public holidays. | | *period* | **Type**: object |  |  | | --- | --- | | *fromDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *toDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` |  The period for which the final list of non-working days of the delivery service is calculated. **Example** ``` {   "fromDate": "23-09-2022",   "toDate": "23-09-2022" } ``` |  The delivery service's schedule in your region. **Example** ``` {   "availableOnHolidays": true,   "customHolidays": [     "23-09-2022"   ],   "customWorkingDays": [     "23-09-2022"   ],   "period": {     "fromDate": "23-09-2022",     "toDate": "23-09-2022"   },   "totalHolidays": [     "23-09-2022"   ],   "weeklyHolidays": [     1   ] } ``` |  Information about delivery in your store's region. **Example** ``` {   "schedule": {     "availableOnHolidays": true,     "customHolidays": [       "23-09-2022"     ],     "customWorkingDays": [       "23-09-2022"     ],     "period": {       "fromDate": "23-09-2022",       "toDate": "23-09-2022"     },     "totalHolidays": [       "23-09-2022"     ],     "weeklyHolidays": [       1     ]   } } ``` | | *deliveryOptionsSource* | **Type**: string  The source of information about the delivery service's schedule. Possible values:   - `WEB` — the information is obtained from the settings of the merchant's account on the Market. - `YML` — The information is obtained from the store's price list.   *Enum:* `WEB`, `YML` | | *id* | **Type**: integer  ID of the region. | | *name* | **Type**: string  The name of the region.  *Example:* `example` | | *type* | **Type**: string  The type of region.  Possible values:   - `CITY_DISTRICT` — the area of the city. - `CITY` — a large city. - `CONTINENT` — the continent. - `COUNTRY_DISTRICT` — area. - `COUNTRY` — country. - `REGION` — region. - `REPUBLIC_AREA` — the district of the subject of the federation. - `REPUBLIC` — the subject of the Federation. - `SUBWAY_STATION` — the metro station. - `VILLAGE` — city. - `OTHER` — unknown region.   *Enum:* `OTHER`, `CONTINENT`, `REGION`, `COUNTRY`, `COUNTRY_DISTRICT`, `REPUBLIC`, `CITY`, `VILLAGE`, `CITY_DISTRICT`, `SUBWAY_STATION`, `REPUBLIC_AREA` |  Information about your store's region. **Example** ``` {   "id": 0,   "name": "example",   "type": "OTHER",   "deliveryOptionsSource": "WEB",   "delivery": {     "schedule": {       "availableOnHolidays": true,       "customHolidays": [         "23-09-2022"       ],       "customWorkingDays": [         "23-09-2022"       ],       "period": {         "fromDate": "23-09-2022",         "toDate": "23-09-2022"       },       "totalHolidays": [         "23-09-2022"       ],       "weeklyHolidays": [         1       ]     }   } } ``` | | *shopName* | **Type**: string  The name of the store on Yandex Market. If the name is missing, the parameter value is output — `null`.  *Example:* `example` | | *showInContext* | **Type**: boolean  Indicates whether the store is located on the websites of Yandex Distribution partners. Possible values:   - `false` — The store is not hosted on the websites of Yandex Distribution partners. - `true` — The store is hosted on the websites of Yandex Distribution partners. | | *showInPremium* | **Type**: boolean  Indicates whether the store's offers are displayed in the block above the search results (special placement). Possible values:   - `false` — offers are not shown in the special placement section. - `true` — offers are shown in the special placement section. | | *useOpenStat* | **Type**: boolean  Indicates the use of external Internet statistics. Possible values:   - `false` — external Internet statistics are not used. - `true` — external Internet statistics are used. |  Store settings. **Example** ``` {   "countryRegion": 0,   "shopName": "example",   "showInContext": true,   "showInPremium": true,   "useOpenStat": true,   "localRegion": {     "id": 0,     "name": "example",     "type": "OTHER",     "deliveryOptionsSource": "WEB",     "delivery": {       "schedule": {         "availableOnHolidays": true,         "customHolidays": [           "23-09-2022"         ],         "customWorkingDays": [           "23-09-2022"         ],         "period": {           "fromDate": "23-09-2022",           "toDate": "23-09-2022"         },         "totalHolidays": [           "23-09-2022"         ],         "weeklyHolidays": [           1         ]       }     }   } } ``` |

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Getting available order delivery options

`POST https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/delivery-options`

**The method is available for the [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas) model.**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- pricing:read-only — [View prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a list of options for order delivery. Select the appropriate delivery option from the response and send it when creating the order.

Specify `courierDelivery` for courier delivery or `pickupDelivery` for delivery to the pick-up point. Do not pass both parameters at the same time.

| **⚙️ Limit:** 1 000 requests per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/delivery-options
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |

#### Body

application/json

```
{
  "items": [
    {
      "offerId": "example",
      "count": 1,
      "warehouseId": 1
    }
  ],
  "pickupDelivery": {
    "logisticPointsIds": [
      1
    ]
  },
  "courierDelivery": {
    "fullAddress": "example"
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *items* | **Type**: object[]  Items in warehouses for which delivery options need to be returned.  Within a single query, all values are `offerId` they must be unique. It is not allowed to transfer two objects with the same name. `offerId`.  *Min items:* `1`  *Max items:* `1000` **Example** ``` [   {     "offerId": "example",     "count": 1,     "warehouseId": 1   } ] ``` |
| *courierDelivery* | **Type**: object |  |  | | --- | --- | | *fullAddress* | **Type**: string  The full address, down to the house number.  *Min length:* `1`  *Max length:* `512`  *Example:* `example` |  Information about courier delivery.  Do not transmit together with `pickupDelivery`. **Example** ``` {   "fullAddress": "example" } ``` |
| *pickupDelivery* | **Type**: object |  |  | | --- | --- | | *logisticPointsIds* | **Type**: integer[]  Ids of the pick-up points.  *Min items:* `1`  *Max items:* `20`  *Unique items:* `true` **Example** ``` [   1 ] ``` |  Information about delivery to the pick-up point.  Do not transmit together with `courierDelivery`. **Example** ``` {   "logisticPointsIds": [     1   ] } ``` |

### Responses

### 200 OK

A list of available shipping options from different warehouses.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "warehousesDeliveryOptions": [
      {
        "warehouseId": 1,
        "deliveryOptions": {},
        "items": [
          null
        ]
      }
    ]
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *warehousesDeliveryOptions* | **Type**: object[] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *deliveryOptions* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *courierDelivery* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *courierDeliveryOptions* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *deliveryDateInterval* | **Type**: object |  |  | | --- | --- | | *fromDate* | **Type**: string<date>  The beginning of the interval.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *toDate* | **Type**: string<date>  End of the interval.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` |  The range of delivery dates. **Example** ``` {   "fromDate": "2025-01-01",   "toDate": "2025-01-01" } ``` | | *deliveryTimeInterval* | **Type**: object |  |  | | --- | --- | | *fromTime* | **Type**: string  The beginning of the interval.  Format: `HH:MM`.  *Pattern:* `^([0-1][0-9]&#124;2[0-3]):[0-5][0-9]$`  *Example:* `example` | | *toTime* | **Type**: string  End of the interval.  Format: `HH:MM`.  *Pattern:* `^([0-1][0-9]&#124;2[0-3]):[0-5][0-9]$`  *Example:* `example` |  The delivery time interval. **Example** ``` {   "fromTime": "example",   "toTime": "example" } ``` | | *price* | **Type**: object **All of 1 type** - **Type**: object     |  |  |   | --- | --- |   | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` |   | *value* | **Type**: number  Meaning. |     Currency and its value. **Example** ```   {     "value": 0.5,     "currencyId": "RUR"   }   ```  The cost that the store must pay for delivery with the selected option. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` |  Information about courier delivery.  *Min items:* `1` **Example** ``` [   {     "deliveryDateInterval": {       "fromDate": "2025-01-01",       "toDate": "2025-01-01"     },     "deliveryTimeInterval": {       "fromTime": "example",       "toTime": "example"     },     "price": {       "value": 0.5,       "currencyId": "RUR"     }   } ] ``` |  Information about courier delivery. **Example** ``` {   "courierDeliveryOptions": [     {       "deliveryDateInterval": {         "fromDate": "2025-01-01",         "toDate": "2025-01-01"       },       "deliveryTimeInterval": {         "fromTime": "example",         "toTime": "example"       },       "price": {         "value": 0.5,         "currencyId": "RUR"       }     }   ] } ``` | | *pickupDelivery* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *pickupOptions* | **Type**: object[] |  |  | | --- | --- | | *logisticPointId* | **Type**: integer  ID of the pick-up point.  It can be found using the method [POST v1/businesses/{businessId}/logistics-points](https://yandex.ru/dev/market/partner-api/doc/en/reference/logistic-points/getLogisticPoints).  *Min value:* `1` | | *options* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *deliveryDateInterval* | **Type**: object |  |  | | --- | --- | | *fromDate* | **Type**: string<date>  The beginning of the interval.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *toDate* | **Type**: string<date>  End of the interval.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` |  The range of delivery dates. **Example** ``` {   "fromDate": "2025-01-01",   "toDate": "2025-01-01" } ``` | | *price* | **Type**: object **All of 1 type** - **Type**: object     |  |  |   | --- | --- |   | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` |   | *value* | **Type**: number  Meaning. |     Currency and its value. **Example** ```   {     "value": 0.5,     "currencyId": "RUR"   }   ```  The cost that the store must pay for delivery with the selected option. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` |  Delivery options in the PVZ.  *Min items:* `1` **Example** ``` [   {     "deliveryDateInterval": {       "fromDate": "2025-01-01",       "toDate": "2025-01-01"     },     "price": {       "value": 0.5,       "currencyId": "RUR"     }   } ] ``` |  Information about delivery to the pick-up point. **Example** ``` [   {     "logisticPointId": 1,     "options": [       {         "deliveryDateInterval": {           "fromDate": "2025-01-01",           "toDate": "2025-01-01"         },         "price": {}       }     ]   } ] ``` |  Information about delivery to the pick-up point. **Example** ``` {   "pickupOptions": [     {       "logisticPointId": 1,       "options": [         {           "deliveryDateInterval": {},           "price": {}         }       ]     }   ] } ``` |  Delivery options. **Example** ``` {   "pickupDelivery": {     "pickupOptions": [       {         "logisticPointId": 1,         "options": [           {}         ]       }     ]   },   "courierDelivery": {     "courierDeliveryOptions": [       {         "deliveryDateInterval": {           "fromDate": "2025-01-01",           "toDate": "2025-01-01"         },         "deliveryTimeInterval": {           "fromTime": "example",           "toTime": "example"         },         "price": {}       }     ]   } } ``` | | *items* | **Type**: object[] |  |  | | --- | --- | | *count* | **Type**: integer  The number of product units.  *Min value:* `1`  *Max value:* `1000` | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` |  The products in the order.  *Min items:* `1` **Example** ``` [   {     "offerId": "example",     "count": 1   } ] ``` | | *warehouseId* | **Type**: integer  ID of the fulfillment warehouse of the Market.  *Min value:* `1` |  Delivery options for different warehouses.  *Min items:* `1` **Example** ``` [   {     "warehouseId": 1,     "deliveryOptions": {       "pickupDelivery": {         "pickupOptions": [           {}         ]       },       "courierDelivery": {         "courierDeliveryOptions": [           {}         ]       }     },     "items": [       {         "offerId": "example",         "count": 1       }     ]   } ] ``` |  A list of available options for different warehouses. **Example** ``` {   "warehousesDeliveryOptions": [     {       "warehouseId": 1,       "deliveryOptions": {         "pickupDelivery": {           "pickupOptions": [             null           ]         },         "courierDelivery": {           "courierDeliveryOptions": [             null           ]         }       },       "items": [         {           "offerId": "example",           "count": 1         }       ]     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "warehousesDeliveryOptions": [
        {
          "warehouseId": 1,
          "deliveryOptions": {
            "pickupDelivery": {},
            "courierDelivery": {}
          },
          "items": [
            {}
          ]
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Getting pick-up points suitable for return

`POST https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/return-delivery-options`

**The method is available for the [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas) model.**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- pricing:read-only — [View prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a list of IDs of the pick-up points that can accept the return of the specified items.

| **⚙️ Limit:** 5 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/return-delivery-options
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |

#### Body

application/json

```
{
  "items": [
    {
      "offerId": "example",
      "count": 1
    }
  ],
  "pickupDelivery": {
    "logisticPointsIds": [
      1
    ]
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *items* | **Type**: object[] |  |  | | --- | --- | | *count* | **Type**: integer  The number of product units.  *Min value:* `1`  *Max value:* `1000` | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` |  Items in the return.  *Min items:* `1`  *Max items:* `1000` **Example** ``` [   {     "offerId": "example",     "count": 1   } ] ``` |
| *pickupDelivery* | **Type**: object |  |  | | --- | --- | | *logisticPointsIds* | **Type**: integer[]  Ids of the pick-up points.  *Min items:* `1`  *Max items:* `20`  *Unique items:* `true` **Example** ``` [   1 ] ``` |  Information about delivery to the pick-up point.  Do not transmit together with `courierDelivery`. **Example** ``` {   "logisticPointsIds": [     1   ] } ``` |

### Responses

### 200 OK

Information about the pick-up points that can accept the return of the specified goods.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "pickupDelivery": {
      "logisticPointIds": [
        1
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

  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  | | --- | --- | --- | --- | | *pickupDelivery* | **Type**: object |  |  | | --- | --- | | *logisticPointIds* | **Type**: integer[]  Ids of the pick-up points.  *Unique items:* `true` **Example** ``` [   1 ] ``` |  Information about pick-up points. **Example** ``` {   "logisticPointIds": [     1   ] } ``` |  Information about the pick-up points that can accept the return of the specified goods. **Example** ``` {   "pickupDelivery": {     "logisticPointIds": [       1     ]   } } ``` |

  **Example**

  ```
  {
    "result": {
      "pickupDelivery": {
        "logisticPointIds": [
          1
        ]
      }
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Product Report

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/stats/skus`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- offers-and-cards-management:read-only — [View products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a detailed report on the products that you have placed on the Market. You can use the report to find out, for example, about stock balances, storage conditions for your goods, and so on.

| **⚙️ Limit without subscription:** 2 000 offers per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 5 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/stats/skus
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |

#### Body

application/json

```
{
  "shopSkus": [
    "example"
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *shopSkus* | **Type**: string[]  The list of your IDs SKU.  *Min items:* `1`  *Max items:* `500`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

Product report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "shopSkus": [
      {
        "shopSku": "example",
        "marketSku": 1,
        "name": "example",
        "price": 0.5,
        "categoryId": 0,
        "categoryName": "example",
        "weightDimensions": {},
        "warehouses": [
          null
        ],
        "tariffs": [
          null
        ],
        "pictures": [
          null
        ]
      }
    ]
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *shopSkus* | **Type**: object[] |  |  | | --- | --- | | *categoryId* | **Type**: integer  The identifier of the product category on the Market. | | *categoryName* | **Type**: string  The name of the product category on the Market.  *Example:* `example` | | *marketSku* | **Type**: integer  The ID of the product card on the Market.  *Min value:* `1` | | *name* | **Type**: string  Product name.  *Example:* `example` | | *pictures* | **Type**: string[] | null  Links (URL) product images in good quality.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` | | *price* | **Type**: number  The price of the product in the currency that is set [in the seller's office on the Market](https://partner.market.yandex.ru/). | | *shopSku* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *tariffs* | **Type**: object[] |  |  | | --- | --- | | *amount* | **Type**: number  The value of the tariff. | | *currency* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *parameters* | **Type**: object[] |  |  | | --- | --- | | *name* | **Type**: string Название параметра. Parameter `name` It can take the following values:  **Main parameters:**  - `value` — the value of the tariff. - `billingUnit` — units of measurement for the product. - `valueType` — type of fare value: `absolute` (monetary value) or `relative` (percentage). - `priceDependence` — the dependence of the tariff on the price of the product. **Product price range parameters:**  - `priceFrom` — the minimum price of the product from which the tariff is applied. - `priceTo` — the maximum price of the product to which the tariff applies. **Parameters of the tariff value restrictions:**  - `minValue` — the minimum value of the tariff. - `maxValue` — the maximum value of the tariff. **Parameters of the day ranges:**  - `dayFrom` — the day on which the tariff (for storage) begins to apply. - `dayTo` — the day on which the tariff expires (for storage). **Transit delivery route parameters:**  - `xdocFrom` — the starting point of the route. - `xdocTo` — the end point of the route. **Frequency Parameters:**  - `frequency` — the frequency of payments. - `paymentDelayWeeks` — postponement of payments on a weekly schedule — how many weeks ago were the orders delivered, for which the payment is coming. **Warehouse and logistics parameters:**  - `transitWarehouseType` — the type of place where the goods were brought by the seller. - `orderCargoType` — the type of the order's cargo. **Turnover parameters:**  - `turnoverFrom` — the lower limit of the turnover range, starting from which the tariff is applied. - `turnoverTo` — the upper limit of the turnover range, excluding which the tariff is applied. **Rating parameters:**  - `ratingLowerBound` — the lower limit of the rating range for which the tariff is applied. - `ratingUpperBound` — the upper limit of the rating range for which the tariff is applied. **Order quantity parameters:**  - `fromOrders` — the number of orders starting from which the tariff is applied (inclusive). - `toOrders` — the number of orders up to which the tariff is applied (not inclusive). **Delivery parameters from abroad:**  - `shippingPrice` — the cost of the shipment upon delivery from abroad. - `totalSurchargeForWeight` — the amount of the extra charge for the weight of the shipment upon delivery from abroad. Не все параметры возвращаются для каждого тарифа.  The set of parameters depends on the type of service and the terms of the tariff.  *Example:* `example` | | *value* | **Type**: string  The value of the parameter.  *Example:* `example` |  Tariff calculation parameters. **Example** ``` [   {     "name": "example",     "value": "example"   } ] ``` | | *type* | **Type**: string  A Market service or an additional tariff to the placement service:  - `AGENCY_COMMISSION` — accepting the buyer's payment. - `PAYMENT_TRANSFER` — transfer of the buyer's payment. - `STORAGE` — storage of goods in the Market warehouse during the day. - `SURPLUS` — storage of surpluses in the Market warehouse. - `WITHDRAW` — export of goods from the Market warehouse. - `FEE` — product placement on the Market. - `DELIVERY_TO_CUSTOMER` — delivery to the buyer. - `CROSSREGIONAL_DELIVERY` — delivery to the federal district, city or town. - `CROSSREGIONAL_DELIVERY_RETURN` — delivery of non-purchases and refunds. - `DISPOSAL` — disposal. - `SORTING_CENTER_STORAGE` — storage of non-purchases and refunds. - `EXPRESS_DELIVERY` — express delivery to the buyer. - `FF_XDOC_SUPPLY_BOX` — delivery of goods through a transit warehouse (per box). - `FF_XDOC_SUPPLY_PALLET` — delivery of goods through a transit warehouse (per pallet). - `SORTING` — order processing. - `MIDDLE_MILE` — the average mile. - `RETURN_PROCESSING` — processing of non-purchases and refunds. - `EXPRESS_CANCELLED_BY_PARTNER` — cancellation of an order with express delivery. - `CROSSBORDER_DELIVERY` — delivery from abroad. - `INTAKE_SORTING_BULKY_CARGO` — sorting orders with bulky items that the Market has picked up from the seller's warehouse. - `INTAKE_SORTING_SMALL_GOODS` — sorting orders with small-sized items that the Market has taken from the seller's warehouse. - `INTAKE_SORTING_DAILY` — organizing the collection of orders from the seller's warehouse. - `FF_STORAGE_BILLING` — storage of goods in a warehouse. - `CANCELLED_ORDER_FEE_QI` — cancellation of the order is the fault of the seller. - `LATE_ORDER_EXECUTION_FEE_QI` — late shipment or delivery. - `VOLUME_STORAGE` — the cost of storing goods in a warehouse — based on one cubic meter per day. - `GOODS_ACCEPTANCE` — final acceptance of the goods in the warehouse. - `CARGO_ACCEPTANCE` — the initial acceptance of the goods in the warehouse. - `ORDER_PROCESSING` — order processing. - `WITHDRAW_EXTERNAL` — shipping to an external marketplace. - `ITEM_BOOKING` — booking of the product. Read more about Yandex.Market services [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/introduction/rates/index.html).  *Enum:* `AGENCY_COMMISSION`, `PAYMENT_TRANSFER`, `STORAGE`, `WITHDRAW`, `SURPLUS`, `FEE`, `DELIVERY_TO_CUSTOMER`, `CROSSREGIONAL_DELIVERY`, `CROSSREGIONAL_DELIVERY_RETURN`, `DISPOSAL`, `SORTING_CENTER_STORAGE`, `EXPRESS_DELIVERY`, `FF_XDOC_SUPPLY_BOX`, `FF_XDOC_SUPPLY_PALLET`, `SORTING`, `MIDDLE_MILE`, `RETURN_PROCESSING`, `EXPRESS_CANCELLED_BY_PARTNER`, `CROSSBORDER_DELIVERY`, `INTAKE_SORTING_BULKY_CARGO`, `INTAKE_SORTING_SMALL_GOODS`, `INTAKE_SORTING_DAILY`, `FF_STORAGE_BILLING`, `CANCELLED_ORDER_FEE_QI`, `LATE_ORDER_EXECUTION_FEE_QI`, `VOLUME_STORAGE`, `GOODS_ACCEPTANCE`, `CARGO_ACCEPTANCE`, `ORDER_PROCESSING`, `WITHDRAW_EXTERNAL`, `ITEM_BOOKING` | | *percent* | **Type**: number  The tariff value is expressed as a percentage. |  Information about the tariffs that you need to pay for Yandex.Market services.  For some services, several different values may be returned. For example, in the model FBS the cost of the service `SORTING` (order processing) depends on the shipping method and the number of orders in the shipment. Read more about the tariffs for services [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/introduction/rates/models/).  *Min items:* `1` **Example** ``` [   {     "type": "AGENCY_COMMISSION",     "percent": 0.5,     "amount": 0.5,     "currency": "RUR",     "parameters": [       {         "name": "example",         "value": "example"       }     ]   } ] ``` | | *warehouses* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *stocks* | **Type**: object[] |  |  | | --- | --- | | *count* | **Type**: integer  The value of the leftovers. | | *type* | **Type**: string  The type of remaining goods in the warehouse:  - `AVAILABLE` (corresponds to the "Available to order" type in the "Stock balances" report in the seller's office on the Market) — an item available for sale. - `DEFECT` (corresponds to the "Marriage" type) — a defective product. - `EXPIRED` (corresponds to the "Overdue" type) — an expired product. - `FIT` (corresponds to the "Fit" type) — An item that is available for sale or has already been reserved. - `FREEZE` — the product that is reserved for orders. - `QUARANTINE` (corresponds to the "Quarantine" type) — An item that is temporarily unavailable for sale (for example, an item is being moved from one warehouse to another). - `UTILIZATION` — the product that will be disposed of. *Enum:* `FIT`, `FREEZE`, `AVAILABLE`, `QUARANTINE`, `UTILIZATION`, `DEFECT`, `EXPIRED` |  Information about the remaining goods in the warehouse. **Example** ``` [   {     "type": "FIT",     "count": 0   } ] ``` | | *id* | **Type**: integer  The warehouse ID. | | *name* | **Type**: string  The name of the warehouse.  *Example:* `example` |  Information about the warehouses where the goods are stored.  The parameter is not received if the product is not in any warehouse.  *Min items:* `1` **Example** ``` [   {     "id": 0,     "name": "example",     "stocks": [       {         "type": "FIT",         "count": 0       }     ]   } ] ``` | | *weightDimensions* | **Type**: object |  |  | | --- | --- | | *height* | **Type**: number  The height of the product in centimeters. | | *length* | **Type**: number  The length of the product in centimeters. | | *weight* | **Type**: number  The weight of the product in kilograms. | | *width* | **Type**: number  The width of the product in centimeters. |  Information about the weight and dimensions of the product.  If the product is already linked to the card (`marketSku`), the response will return the dimensions from the Market card, not the dimensions that you provide. **Example** ``` {   "length": 0.5,   "width": 0.5,   "height": 0.5,   "weight": 0.5 } ``` |  The list of products. **Example** ``` [   {     "shopSku": "example",     "marketSku": 1,     "name": "example",     "price": 0.5,     "categoryId": 0,     "categoryName": "example",     "weightDimensions": {       "length": 0.5,       "width": 0.5,       "height": 0.5,       "weight": 0.5     },     "warehouses": [       {         "id": 0,         "name": "example",         "stocks": [           {}         ]       }     ],     "tariffs": [       {         "type": "AGENCY_COMMISSION",         "percent": 0.5,         "amount": 0.5,         "currency": "RUR",         "parameters": [           {}         ]       }     ],     "pictures": [       "example"     ]   } ] ``` |  Product report. **Example** ``` {   "shopSkus": [     {       "shopSku": "example",       "marketSku": 1,       "name": "example",       "price": 0.5,       "categoryId": 0,       "categoryName": "example",       "weightDimensions": {         "length": 0.5,         "width": 0.5,         "height": 0.5,         "weight": 0.5       },       "warehouses": [         {           "id": 0,           "name": "example",           "stocks": [             null           ]         }       ],       "tariffs": [         {           "type": "AGENCY_COMMISSION",           "percent": 0.5,           "amount": 0.5,           "currency": "RUR",           "parameters": [             null           ]         }       ],       "pictures": [         "example"       ]     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "shopSkus": [
        {
          "shopSku": "example",
          "marketSku": 1,
          "name": "example",
          "price": 0.5,
          "categoryId": 0,
          "categoryName": "example",
          "weightDimensions": {
            "length": 0.5,
            "width": 0.5,
            "height": 0.5,
            "weight": 0.5
          },
          "warehouses": [
            {}
          ],
          "tariffs": [
            {}
          ],
          "pictures": [
            "example"
          ]
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

