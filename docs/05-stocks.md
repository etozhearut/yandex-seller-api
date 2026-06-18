# Stocks

Yandex Market Partner API — Stocks. 7 method(s).

- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers/update` — Changing the terms of sale of goods in the store
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers` — Information about the products that are placed in the specified store
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers/delete` — Removing items from the store's assortment
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers/stocks` — Information about balances and turnover
- PUT `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers/stocks` — Transmitting information about balances
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/promos/offers/update` — Adding products to a promotion or changing their prices
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/promos/offers/delete` — Removing products from the promotion

---

## Changing the terms of sale of goods in the store

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers/update`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/comparison).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- all-methods — Full account management

Changes the parameters of product placement in a particular store: product availability, quantum sales, and applicable VAT.

| **⚙️ Limit without subscription:** 5 000 offers per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers/update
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
  "offers": [
    {
      "offerId": "example",
      "quantum": {
        "minQuantity": 1,
        "stepQuantity": 1
      },
      "available": true,
      "vat": 0
    }
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *offers* | **Type**: object[]  Product placement parameters in the specified store.  *Min items:* `1`  *Max items:* `500` **Example** ``` [   {     "offerId": "example",     "quantum": {       "minQuantity": 1,       "stepQuantity": 1     },     "available": true,     "vat": 0   } ] ``` |

### Responses

### 200 OK

Answer `200` indicates that the new parameters have been received by Yandex.Market and will take effect soon.

#### Body

application/json

```
{
  "status": "OK"
}
```

**Type**: object

**All of 1 type**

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

**Error responses:** 400, 401, 403, 404, 420, 423, 500 — standard `ApiErrorResponse` (see Overview).

---

## Information about the products that are placed in the specified store

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/comparison).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- offers-and-cards-management:read-only — [View products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a list of products that are placed in the specified store. The placement parameters are specified for each product.

| **⚙️ Limit without subscription:** 1 000 requests per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 requests per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *limit* | **Type**: integer  The number of values per page.  *Default:* `100`  *Min value:* `1`  *Max value:* `200` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "offerIds": [
    "example"
  ],
  "statuses": [
    "PUBLISHED"
  ],
  "categoryIds": [
    0
  ],
  "vendorNames": [
    "example"
  ],
  "tags": [
    "example"
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *categoryIds* | **Type**: integer[] | null  Filter by category on the Market.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *offerIds* | **Type**: string[] | null  The IDs of the products that information is needed about.  Такой список возвращается только целиком  Do not use this field at the same time as filters based on card statuses, categories, brands, or tags. If you want to use filters, leave the field empty.  If you are requesting information on specific SKU, do not fill in:   - `pageToken` - `limit`    *Min items:* `1`  *Max items:* `200`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *statuses* | **Type**: string[] | null  Filter by product status.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "PUBLISHED" ] ``` |
| *tags* | **Type**: string[] | null  Filter by tags.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *vendorNames* | **Type**: string[] | null  Filter by brand.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

A list of products placed in the specified store.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "paging": {
      "nextPageToken": "example"
    },
    "offers": [
      {}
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

  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  | | --- | --- | | *offers* | **Type**: object[]  The product list page. **Example** ``` [   {     "offerId": "example",     "quantum": {       "minQuantity": 1,       "stepQuantity": 1     },     "available": true,     "basicPrice": {       "updatedAt": "2025-01-01T00:00:00Z"     },     "campaignPrice": {       "value": 0,       "discountBase": 0,       "currencyId": "RUR",       "vat": 0,       "updatedAt": "2025-01-01T00:00:00Z"     },     "status": "PUBLISHED",     "errors": [       {         "message": "example",         "comment": "example"       }     ],     "warnings": [       {         "message": "example",         "comment": "example"       }     ]   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  The list of products in the specified store. **Example** ``` {   "paging": {     "nextPageToken": "example"   },   "offers": [     {       "offerId": "example",       "quantum": {         "minQuantity": 1,         "stepQuantity": 1       },       "available": true,       "basicPrice": {},       "campaignPrice": {},       "status": "PUBLISHED",       "errors": [         {}       ],       "warnings": [         {}       ]     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "paging": {
        "nextPageToken": "example"
      },
      "offers": [
        {
          "offerId": "example",
          "quantum": {},
          "available": true,
          "basicPrice": {},
          "campaignPrice": {},
          "status": "PUBLISHED",
          "errors": [
            null
          ],
          "warnings": [
            null
          ]
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Removing items from the store's assortment

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers/delete`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/comparison).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- all-methods — Full account management

Deletes the specified products from the specified store.

Запрос удаляет товары из конкретного магазина

It does not affect sales in other stores or the availability of goods in the general catalog.

You will not be able to delete the product if it is stored in the Market warehouses.

| **⚙️ Limit without subscription:** 5 000 offers per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers/delete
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
  "offerIds": [
    "example"
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *offerIds* | **Type**: string[]  Product IDs in the catalog.  *Min items:* `1`  *Max items:* `500`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

If not all products were deleted, the 200 response returns a list of those that were in the request but remained in the store.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "notDeletedOfferIds": [
      "example"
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

  |  |  |  |  |
  | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  | | --- | --- | | *notDeletedOfferIds* | **Type**: string[] | null  List SKU.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |  A list of products that could not be deleted because they were not found or are stored in the Market warehouse. **Example** ``` {   "notDeletedOfferIds": [     "example"   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "notDeletedOfferIds": [
        "example"
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 423, 500 — standard `ApiErrorResponse` (see Overview).

---

## Information about balances and turnover

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers/stocks`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/comparison).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- offers-and-cards-management:read-only — [View products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns data on the remaining items (for all models) and about turnover products (for the model FBY).

По умолчанию данные по оборачивамости не возращаются

To have them in the response, send `true` in the field `withTurnover`.

**For models FBY and LaaS:** information about balances may be returned from several Market warehouses, which will have different `warehouseId`. To get a list of Market warehouses, use the method [GET v2/warehouses](https://yandex.ru/dev/market/partner-api/doc/en/reference/warehouses/getFulfillmentWarehouses).

**For the model FBS:** the response may include not only the partner warehouse, but also the Market's return warehouse. This is possible if the refund was received at the return point specified by the seller and was not picked up for a long time.

| **⚙️ Limit:** 100 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers/stocks
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *limit* | **Type**: integer  The number of values per page.  *Default:* `100`  *Min value:* `1`  *Max value:* `200` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "stocksWarehouseId": 1,
  "hasStocks": true,
  "withTurnover": false,
  "archived": true,
  "offerIds": [
    "example"
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *archived* | **Type**: boolean  Filter by location in the archive.  Pass it on `true` to get information about the remaining items that are archived. If the filter is not filled or passed `false` the response returns information about products that are not archived. |
| *hasStocks* | **Type**: boolean  **For models only FBY and LaaS**  Filter by product availability. Use only together with `stocksWarehouseId`.  Pass it on `false` to get information about products that are not available. With the value `true` The data about the goods that are in the specified warehouse is returned. |
| *offerIds* | **Type**: string[] | null  Filter by your SKU products.  Information about the remaining amounts of all transferred funds is returned. SKU, including items in the archive.  Такой список возвращается только целиком  If you are requesting information on specific SKU, do not fill in:   - `pageToken` - `limit` - `archived` - `stocksOnWarehouse`    *Min items:* `1`  *Max items:* `500`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *stocksWarehouseId* | **Type**: integer  The warehouse ID.  If the parameter is specified, only the goods in the transferred warehouse are returned.  **For models FBY and LaaS:** you can get a list of Market warehouses using the method [GET v2/warehouses](https://yandex.ru/dev/market/partner-api/doc/en/reference/warehouses/getFulfillmentWarehouses).  *Min value:* `1` |
| *withTurnover* | **Type**: boolean  **For models only FBY and LaaS**  Whether to return the turnover information.  Default value: `false`. If the information is needed, pass the value `true`.  *Default:* `false` |

### Responses

### 200 OK

Remnants of goods in warehouses.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "paging": {
      "nextPageToken": "example"
    },
    "warehouses": [
      {
        "warehouseId": 0,
        "offers": [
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *warehouses* | **Type**: object[] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *offers* | **Type**: object[] |  |  | | --- | --- | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *stocks* | **Type**: object[] |  |  | | --- | --- | | *count* | **Type**: integer  The value of the leftovers. | | *type* | **Type**: string  The type of remaining goods in the warehouse:  - `AVAILABLE` (corresponds to the "Available to order" type in the "Stock balances" report in the seller's office on the Market) — an item available for sale. - `DEFECT` (corresponds to the "Marriage" type) — a defective product. - `EXPIRED` (corresponds to the "Overdue" type) — an expired product. - `FIT` (corresponds to the "Fit" type) — An item that is available for sale or has already been reserved. - `FREEZE` — the product that is reserved for orders. - `QUARANTINE` (corresponds to the "Quarantine" type) — An item that is temporarily unavailable for sale (for example, an item is being moved from one warehouse to another). - `UTILIZATION` — the product that will be disposed of. *Enum:* `FIT`, `FREEZE`, `AVAILABLE`, `QUARANTINE`, `UTILIZATION`, `DEFECT`, `EXPIRED` |  Information about balances. **Example** ``` [   {     "type": "FIT",     "count": 0   } ] ``` | | *turnoverSummary* | **Type**: object |  |  | | --- | --- | | *turnover* | **Type**: string  Evaluation of turnover.  |enum|Turnover range|Comment| |-|-|-| |`LOW`|`turnoverDays` ≥ 120|| |`ALMOST_LOW`|100 ≤ `turnoverDays` < 120|| |`HIGH`|45 ≤ `turnoverDays` < 100|| |`VERY_HIGH`|0 ≤ `turnoverDays` < 45|| |`NO_SALES`|—|There are no sales.| |`FREE_STORE`|Any value.|There is no need to pay for the storage of goods in this category.|  *Enum:* `LOW`, `ALMOST_LOW`, `HIGH`, `VERY_HIGH`, `NO_SALES`, `FREE_STORE` | | *turnoverDays* | **Type**: number  The value is in days. |  Information about the turnover of the product.  Read more about the storage and turnover of goods in [Yandex.Market Help for sellers](https://yandex.ru/support/marketplace/ru/storage/logistics#turnover). **Example** ``` {   "turnover": "LOW",   "turnoverDays": 0.5 } ``` | | *updatedAt* | **Type**: string<date-time>  The date and time of the last update of the balance information.  Date and time format: ISO 8601 with an offset relative to UTC. For example, `2023-11-21T00:42:42+03:00`.  *Example:* `2025-01-01T00:00:00Z` |  Information about balances. **Example** ``` [   {     "offerId": "example",     "turnoverSummary": {       "turnover": "LOW",       "turnoverDays": 0.5     },     "stocks": [       {         "type": "FIT",         "count": 0       }     ],     "updatedAt": "2025-01-01T00:00:00Z"   } ] ``` | | *warehouseId* | **Type**: integer  The warehouse ID.  **For models FBY and LaaS:** returns the ID of the Market warehouse.  **For the model FBS:** the identifier of both the partner warehouse and the Market return warehouse can be returned. |  The warehouse list page.  **For models FBY and LaaS:** may contain several Market warehouses.  **For the model FBS:** can contain both a partner warehouse and a Market return warehouse. **Example** ``` [   {     "warehouseId": 0,     "offers": [       {         "offerId": "example",         "turnoverSummary": {           "turnover": "LOW",           "turnoverDays": 0.5         },         "stocks": [           {}         ],         "updatedAt": "2025-01-01T00:00:00Z"       }     ]   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  A list of warehouses with information about the balances on each of them. **Example** ``` {   "paging": {     "nextPageToken": "example"   },   "warehouses": [     {       "warehouseId": 0,       "offers": [         {           "offerId": "example",           "turnoverSummary": {},           "stocks": [             null           ],           "updatedAt": "2025-01-01T00:00:00Z"         }       ]     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "paging": {
        "nextPageToken": "example"
      },
      "warehouses": [
        {
          "warehouseId": 0,
          "offers": [
            {}
          ]
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Transmitting information about balances

`PUT https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers/stocks`

**The method is available for models: [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- all-methods — Full account management

Transmits data about the remaining goods in the showcase.

For a group of warehouses, transfer the leftovers only for **one of any warehouse**. The information for the other warehouses in this group will be updated automatically.

Be sure to specify SKU **Exactly** the way it is listed in the catalog. For example, *557722* and *0557722* — these are two different SKU.

Данные в каталоге обновляются не мгновенно

It takes up to a few minutes.

| **⚙️ Limit:** 100 000 offers per minute |
| --- |

### Request

PUT

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offers/stocks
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
  "skus": [
    {
      "sku": "example",
      "items": [
        {
          "count": 0,
          "updatedAt": "2025-01-01T00:00:00Z"
        }
      ]
    }
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *skus* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *items* | **Type**: object[] |  |  | | --- | --- | | *count* | **Type**: integer  The quantity of the available product.  *Min value:* `0`  *Max value:* `2000000000` | | *updatedAt* | **Type**: string<date-time>  The date and time of the last update of the balance information.    If you did not pass the parameter `updatedAt`, the current time is used.    Date and time format: ISO 8601 with an offset relative to UTC. For example, `2017-11-21T00:42:42+03:00`.  *Example:* `2025-01-01T00:00:00Z` |  Information about the remaining goods.  *Min items:* `1`  *Max items:* `1` **Example** ``` [   {     "count": 0,     "updatedAt": "2025-01-01T00:00:00Z"   } ] ``` | | *sku* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` |  Data on the remaining goods.  Within a single query, all values are `sku` they must be unique. It is not allowed to transfer two objects with the same name. `sku`.  *Min items:* `1`  *Max items:* `2000` **Example** ``` [   {     "sku": "example",     "items": [       {         "count": 0,         "updatedAt": "2025-01-01T00:00:00Z"       }     ]   } ] ``` |

### Responses

### 200 OK

An empty answer.

#### Body

application/json

```
{
  "status": "OK"
}
```

**Type**: object

**All of 1 type**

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

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Adding products to a promotion or changing their prices

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/promos/offers/update`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- all-methods — Full account management

Adds products to the promotion or changes the prices of the products that participate in the promotion.

The changes begin to take effect within 4-6 hours. To find out if they have been applied, use the parameter `processing` in the method's response [POST v2/businesses/{businessId}/promos](https://yandex.ru/dev/market/partner-api/doc/en/reference/promos/getPromos).

| **⚙️ Limit:** 5 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/promos/offers/update
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |

#### Body

application/json

```
{
  "promoId": "example",
  "offers": [
    {
      "offerId": "example",
      "params": {
        "discountParams": {
          "price": 1,
          "promoPrice": 1
        }
      }
    }
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *offers* | **Type**: object[] |  |  | | --- | --- | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *params* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *discountParams* | **Type**: object |  |  | | --- | --- | | *price* | **Type**: integer  Crossed out price — the price at which the product was sold before the promotion.  Indicated in rubles.  The number must be an integer.  *Min value:* `1` | | *promoPrice* | **Type**: integer  Share price — the one you want to sell the product at.  Indicated in rubles.  The number must be an integer.  *Min value:* `1` |  Product parameters in the promotion with the type `DIRECT_DISCOUNT` or `BLUE_FLASH`.  A required parameter for stocks with these types. **Example** ``` {   "price": 1,   "promoPrice": 1 } ``` |  Parameters of the product that participates in the promotion. **Example** ``` {   "discountParams": {     "price": 1,     "promoPrice": 1   } } ``` |  Products that need to be added to the promotion or whose prices need to be changed.  *Min items:* `1`  *Max items:* `500` **Example** ``` [   {     "offerId": "example",     "params": {       "discountParams": {         "price": 1,         "promoPrice": 1       }     }   } ] ``` |
| *promoId* | **Type**: string  The ID of the promotion.  *Example:* `example` |

### Responses

### 200 OK

The result of adding products to the promotion or updating their prices.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "rejectedOffers": [
      {
        "offerId": "example",
        "reason": "OFFER_DOES_NOT_EXIST"
      }
    ],
    "warningOffers": [
      {
        "offerId": "example",
        "warnings": [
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *rejectedOffers* | **Type**: object[] |  |  | | --- | --- | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *reason* | **Type**: string  The reason for rejecting the change:  - `OFFER_DOES_NOT_EXIST` — there is no product in the cabinet with this SKU. - `OFFER_DUPLICATION` — the same product has been transferred several times. - `OFFER_NOT_ELIGIBLE_FOR_PROMO` — The product does not meet the terms of the promotion. - `OFFER_PROMOS_MAX_BYTE_SIZE_EXCEEDED` — The product was not added to the promotion due to technical reasons. - `DEADLINE_FOR_FOCUS_PROMOS_EXCEEDED` — The deadline for adding products to the promotion has expired. - `EMPTY_OLD_PRICE` — The crossed-out price is not indicated. - `EMPTY_PROMO_PRICE` — the price of the promotion is not specified. - `MAX_PROMO_PRICE_EXCEEDED` — the share price exceeds the maximum possible price for participation in the promotion. - `PROMO_PRICE_BIGGER_THAN_MAX` — the share price is more than 95% of the crossed-out price. - `PROMO_PRICE_SMALLER_THAN_MIN` — the share price is less than 1% of the crossed-out price. - `PRICE_TOO_BIG` — The stock price is too high. - `OLD_PRICE_TOO_BIG` — The crossed-out price is too large. *Enum:* `OFFER_DOES_NOT_EXIST`, `OFFER_DUPLICATION`, `OFFER_NOT_ELIGIBLE_FOR_PROMO`, `OFFER_PROMOS_MAX_BYTE_SIZE_EXCEEDED`, `DEADLINE_FOR_FOCUS_PROMOS_EXCEEDED`, `EMPTY_OLD_PRICE`, `EMPTY_PROMO_PRICE`, `MAX_PROMO_PRICE_EXCEEDED`, `PROMO_PRICE_BIGGER_THAN_MAX`, `PROMO_PRICE_SMALLER_THAN_MIN`, `PRICE_TOO_BIG`, `OLD_PRICE_TOO_BIG` |  Changes that were rejected.  It is returned only if there are rejected changes.  *Min items:* `1` **Example** ``` [   {     "offerId": "example",     "reason": "OFFER_DOES_NOT_EXIST"   } ] ``` | | *warningOffers* | **Type**: object[] |  |  | | --- | --- | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *warnings* | **Type**: object[] |  |  | | --- | --- | | *code* | **Type**: string  The warning that appeared when adding the product:  - `DEEP_DISCOUNT_OFFER` — there is a big difference with the price in the catalog. Check if there is an error. - `CATALOG_PRICE_IS_LOWER_THAN_PROMO` — the price, which is valid in all stores, is lower than the price of the promotion. The product price will not be displayed for the promotion. - `SHOP_PRICES_ARE_LOWER_THAN_PROMO` — the price in a separate store is lower than the price of the promotion. The product in the promotion will display the price in the store. The promotion price will apply to all other stores. - `SHOP_OFFER_NOT_ELIGIBLE_FOR_PROMO` — The product in a separate store does not meet the terms of the promotion. *Enum:* `DEEP_DISCOUNT_OFFER`, `CATALOG_PRICE_IS_LOWER_THAN_PROMO`, `SHOP_PRICES_ARE_LOWER_THAN_PROMO`, `SHOP_OFFER_NOT_ELIGIBLE_FOR_PROMO` | | *campaignIds* | **Type**: integer[] | null  The campaign IDs of those stores for which warnings were received.  It is not refunded if the warnings are valid for all stores in the cabinet.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   1 ] ``` |  Warnings that appear when adding an item to a promotion or changing its prices. **Example** ``` [   {     "code": "DEEP_DISCOUNT_OFFER",     "campaignIds": [       1     ]   } ] ``` |  Changes that have warnings. They inform you about possible problems. The product information will be updated.  It is returned only if there are warnings.  *Min items:* `1` **Example** ``` [   {     "offerId": "example",     "warnings": [       {         "code": "DEEP_DISCOUNT_OFFER",         "campaignIds": [           1         ]       }     ]   } ] ``` |  Errors and warnings that appeared when adding products to the promotion. **Example** ``` {   "rejectedOffers": [     {       "offerId": "example",       "reason": "OFFER_DOES_NOT_EXIST"     }   ],   "warningOffers": [     {       "offerId": "example",       "warnings": [         {           "code": "DEEP_DISCOUNT_OFFER",           "campaignIds": [             null           ]         }       ]     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "rejectedOffers": [
        {
          "offerId": "example",
          "reason": "OFFER_DOES_NOT_EXIST"
        }
      ],
      "warningOffers": [
        {
          "offerId": "example",
          "warnings": [
            {}
          ]
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Removing products from the promotion

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/promos/offers/delete`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- all-methods — Full account management

Removes products from the promotion.

The changes begin to take effect within 4-6 hours. To find out if they have been applied, use the parameter `processing` in the method's response [POST v2/businesses/{businessId}/promos](https://yandex.ru/dev/market/partner-api/doc/en/reference/promos/getPromos).

| **⚙️ Limit:** 5 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/promos/offers/delete
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |

#### Body

application/json

```
{
  "promoId": "example",
  "deleteAllOffers": true,
  "offerIds": [
    "example"
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *promoId* | **Type**: string  The ID of the promotion.  *Example:* `example` |
| *deleteAllOffers* | **Type**: boolean  To remove all products from the promotion and no longer participate in it, pass the value `true` and don't pass the parameter. `offerIds`. |
| *offerIds* | **Type**: string[] | null  Products that need to be removed from the promotion.  *Min items:* `1`  *Max items:* `500`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

The result of removing products from the promotion.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "rejectedOffers": [
      {
        "offerId": "example",
        "reason": "OFFER_DOES_NOT_EXIST"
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

  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *rejectedOffers* | **Type**: object[] |  |  | | --- | --- | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *reason* | **Type**: string  Error description:  - `OFFER_DOES_NOT_EXIST` — there is no product in the cabinet with this SKU. *Const:* `OFFER_DOES_NOT_EXIST`  *Example:* `example` |  Products that were deleted with errors.  It is refunded only if there are such items.  *Min items:* `1` **Example** ``` [   {     "offerId": "example",     "reason": "OFFER_DOES_NOT_EXIST"   } ] ``` |  The result of removing products from the promotion.  Returned only if the parameter was passed in the request. `offerIds`. **Example** ``` {   "rejectedOffers": [     {       "offerId": "example",       "reason": "OFFER_DOES_NOT_EXIST"     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "rejectedOffers": [
        {
          "offerId": "example",
          "reason": "OFFER_DOES_NOT_EXIST"
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

