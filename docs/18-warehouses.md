# Warehouses

Yandex Market Partner API — Warehouses. 3 method(s).

- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/warehouses` — List of warehouses
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/warehouse/status` — Changing the warehouse status
- GET `https://api.partner.market.yandex.ru/v2/warehouses` — Ids of the Market's fulfillment warehouses

---

## List of warehouses

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/warehouses`

**The method is available for models: [FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a list of warehouses and information about them.

| **⚙️ Limit:** 100 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/warehouses
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *limit* | **Type**: integer  The number of values per page.  *Default:* `15`  *Min value:* `1`  *Max value:* `30` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "components": [
    "ADDRESS"
  ],
  "campaignIds": [
    1
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignIds* | **Type**: integer[] | null  A list of campaign IDs of those stores whose warehouses need to be returned.  You can find them using a query. [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market — click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not use store IDs instead, which are listed in the seller's account on the Market next to the store name and in some reports.  *Min items:* `1`  *Max items:* `25`  *Unique items:* `true` **Example** ``` [   1 ] ``` |
| *components* | **Type**: string[] | null  Properties of warehouses that need to be returned. If some parameter value is omitted, this information will not be included in the response.  Pass the parameter only if you need the information it returns.  You can pass multiple values at once.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "ADDRESS" ] ``` |

### Responses

### 200 OK

The list of warehouses and their properties that you requested.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "warehouses": [
      {
        "id": 0,
        "name": "example",
        "campaignId": 1,
        "express": true,
        "groupInfo": {},
        "address": {},
        "status": {}
      }
    ],
    "paging": {
      "nextPageToken": "example"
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *warehouses* | **Type**: object[] |  |  | | --- | --- | | *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:  - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**. ⚠️ Do not confuse it with:  - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns. *Min value:* `1` | | *express* | **Type**: boolean  Is delivery possible for the model Express. | | *id* | **Type**: integer  The warehouse ID. | | *name* | **Type**: string  The name of the warehouse.  *Example:* `example` | | *address* | **Type**: object |  |  | | --- | --- | | *city* | **Type**: string  City.  *Max length:* `200`  *Example:* `example` | | *gps* | **Type**: object |  |  | | --- | --- | | *latitude* | **Type**: number  Width. | | *longitude* | **Type**: number  Longitude. |  GPS coordinates of latitude and longitude. **Example** ``` {   "latitude": 0.5,   "longitude": 0.5 } ``` | | *block* | **Type**: string  Building number.  *Max length:* `16`  *Example:* `example` | | *building* | **Type**: string  Building number.  *Max length:* `16`  *Example:* `example` | | *number* | **Type**: string  The house number.  *Max length:* `256`  *Example:* `example` | | *street* | **Type**: string  Street.  *Max length:* `512`  *Example:* `example` |  Warehouse address. **Example** ``` {   "city": "example",   "street": "example",   "number": "example",   "building": "example",   "block": "example",   "gps": {     "latitude": 0.5,     "longitude": 0.5   } } ``` | | *groupInfo* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  ID of the warehouse group. | | *name* | **Type**: string  The name of the group that the warehouse belongs to.  *Example:* `example` |  Information about the group to which the warehouse belongs.  It is returned only for warehouses in groups.  [What are warehouse groups and why are they needed?](https://yandex.ru/support/marketplace/assortment/operations/stocks.html#unified-stocks) **Example** ``` {   "name": "example",   "id": 0 } ``` | | *status* | **Type**: object |  |  | | --- | --- | | *status* | **Type**: string  Warehouse status:  - `DISABLED_MANUALLY` – disabled by you. - `OTHER` – different status. For example, a warehouse is enabled or disabled by Yandex. Market. *Enum:* `DISABLED_MANUALLY`, `OTHER` |  Information about the status of the warehouse. **Example** ``` {   "status": "DISABLED_MANUALLY" } ``` |  List of warehouses. **Example** ``` [   {     "id": 0,     "name": "example",     "campaignId": 1,     "express": true,     "groupInfo": {       "name": "example",       "id": 0     },     "address": {       "city": "example",       "street": "example",       "number": "example",       "building": "example",       "block": "example",       "gps": {         "latitude": 0.5,         "longitude": 0.5       }     },     "status": {       "status": "DISABLED_MANUALLY"     }   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  Information about warehouses in the cabinet. **Example** ``` {   "warehouses": [     {       "id": 0,       "name": "example",       "campaignId": 1,       "express": true,       "groupInfo": {         "name": "example",         "id": 0       },       "address": {         "city": "example",         "street": "example",         "number": "example",         "building": "example",         "block": "example",         "gps": {           "latitude": 0.5,           "longitude": 0.5         }       },       "status": {         "status": "DISABLED_MANUALLY"       }     }   ],   "paging": {     "nextPageToken": "example"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "warehouses": [
        {
          "id": 0,
          "name": "example",
          "campaignId": 1,
          "express": true,
          "groupInfo": {
            "name": "example",
            "id": 0
          },
          "address": {
            "city": "example",
            "street": "example",
            "number": "example",
            "building": "example",
            "block": "example",
            "gps": {}
          },
          "status": {
            "status": "DISABLED_MANUALLY"
          }
        }
      ],
      "paging": {
        "nextPageToken": "example"
      }
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Changing the warehouse status

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/warehouse/status`

**The method is available for models: [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Disables or turns on the warehouse.

After the warehouse is shut down, the goods that are in it disappear after 15 minutes. After switching on, they return to the showcase in 15 minutes, and if the warehouse has been shut down for 30 days or longer. — after 4 hours.

| **⚙️ Limit:** 100 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/warehouse/status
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
  "enabled": true
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *enabled* | **Type**: boolean  Warehouse status:   - `true` — included. - `false` — disabled. |

### Responses

### 200 OK

New warehouse status.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "status": "DISABLED_MANUALLY"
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
  | *result* | **Type**: object |  |  | | --- | --- | | *status* | **Type**: string  Warehouse status:  - `DISABLED_MANUALLY` – disabled by you. - `OTHER` – different status. For example, a warehouse is enabled or disabled by Yandex. Market. *Enum:* `DISABLED_MANUALLY`, `OTHER` |  Information about the status of the warehouse. **Example** ``` {   "status": "DISABLED_MANUALLY" } ``` |

  **Example**

  ```
  {
    "result": {
      "status": "DISABLED_MANUALLY"
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Ids of the Market's fulfillment warehouses

`GET https://api.partner.market.yandex.ru/v2/warehouses`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby) and [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas).**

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

Retrieves a list of fulfillment warehouses on the Market with their IDs.

| **⚙️ Limit:** 100 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/warehouses
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The store's campaign ID.  It is indicated if you need to return all the Market warehouses that are linked to a specific store campaign.  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |

### Responses

### 200 OK

List of warehouses.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "warehouses": [
      {
        "id": 0,
        "name": "example",
        "address": {}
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *warehouses* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: integer  The warehouse ID. | | *name* | **Type**: string  The name of the warehouse.  *Example:* `example` | | *address* | **Type**: object |  |  | | --- | --- | | *city* | **Type**: string  City.  *Max length:* `200`  *Example:* `example` | | *gps* | **Type**: object |  |  | | --- | --- | | *latitude* | **Type**: number  Width. | | *longitude* | **Type**: number  Longitude. |  GPS coordinates of latitude and longitude. **Example** ``` {   "latitude": 0.5,   "longitude": 0.5 } ``` | | *block* | **Type**: string  Building number.  *Max length:* `16`  *Example:* `example` | | *building* | **Type**: string  Building number.  *Max length:* `16`  *Example:* `example` | | *number* | **Type**: string  The house number.  *Max length:* `256`  *Example:* `example` | | *street* | **Type**: string  Street.  *Max length:* `512`  *Example:* `example` |  Warehouse address. **Example** ``` {   "city": "example",   "street": "example",   "number": "example",   "building": "example",   "block": "example",   "gps": {     "latitude": 0.5,     "longitude": 0.5   } } ``` |  List of fulfillment warehouses on the Market. **Example** ``` [   {     "id": 0,     "name": "example",     "address": {       "city": "example",       "street": "example",       "number": "example",       "building": "example",       "block": "example",       "gps": {         "latitude": 0.5,         "longitude": 0.5       }     }   } ] ``` |  List of fulfillment warehouses on the Market. **Example** ``` {   "warehouses": [     {       "id": 0,       "name": "example",       "address": {         "city": "example",         "street": "example",         "number": "example",         "building": "example",         "block": "example",         "gps": {           "latitude": 0.5,           "longitude": 0.5         }       }     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "warehouses": [
        {
          "id": 0,
          "name": "example",
          "address": {
            "city": "example",
            "street": "example",
            "number": "example",
            "building": "example",
            "block": "example",
            "gps": {}
          }
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

