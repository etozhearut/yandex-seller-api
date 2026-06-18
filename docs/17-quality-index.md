# Quality index

Yandex Market Partner API — Quality index. 2 method(s).

- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/ratings/quality` — Store Quality Index
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/ratings/quality/details` — Orders that affected the quality index

---

## Store Quality Index

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/ratings/quality`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- settings-management — [Store settings](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/settings-management)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns the value of the store quality index and its components.

Read more about the quality index. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/quality/score/).

| **⚙️ Limit:** 500 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/ratings/quality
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
  "dateFrom": "2025-01-01",
  "dateTo": "2025-01-01",
  "campaignIds": [
    1
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignIds* | **Type**: integer[]  A list of store campaign IDs.  *Min items:* `1`  *Max items:* `50`  *Unique items:* `true` **Example** ``` [   1 ] ``` |
| *dateFrom* | **Type**: string<date>  The beginning of the period.  Date format: `YYYY‑MM‑DD`.  It cannot be earlier than 30 days from the current date.  *Example:* `2025-01-01` |
| *dateTo* | **Type**: string<date>  End of the period.  Date format: `YYYY‑MM‑DD`.  It cannot be later than the current date.  *Example:* `2025-01-01` |

### Responses

### 200 OK

The value of the store quality index and its components.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "campaignRatings": [
      {
        "campaignId": 1,
        "ratings": [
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
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *campaignRatings* | **Type**: object[] |  |  | | --- | --- | | *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:  - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**. ⚠️ Do not confuse it with:  - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns. *Min value:* `1` | | *ratings* | **Type**: object[] |  |  | | --- | --- | | *calculationDate* | **Type**: string<date>  Date of calculation.  Date format: `YYYY‑MM‑DD`.  *Example:* `2025-01-01` | | *components* | **Type**: object[] |  |  | | --- | --- | | *componentType* | **Type**: string  The components of the quality index.  **For the model DBS:**  - `DBS_CANCELLATION_RATE` — the percentage of cancelled items. - `DBS_LATE_DELIVERY_RATE` — the percentage of orders delivered after the scheduled date. **For models FBS and Express:**  - `FBS_CANCELLATION_RATE` — the percentage of cancelled items. - `FBS_LATE_SHIP_RATE` — the percentage of orders shipped late. **For the model FBY:**  - `FBY_LATE_DELIVERY_RATE` — the percentage of goods that arrived at the warehouse late. - `FBY_CANCELLATION_RATE` — the percentage of cancelled or undelivered items. - `FBY_DELIVERY_DIFF_RATE` — the proportion of goods that did not arrive with the delivery or that were not accepted. - `FBY_LATE_EDITING_RATE` — the percentage of products that were removed from the application late. *Enum:* `DBS_CANCELLATION_RATE`, `DBS_LATE_DELIVERY_RATE`, `FBS_CANCELLATION_RATE`, `FBS_LATE_SHIP_RATE`, `FBY_LATE_DELIVERY_RATE`, `FBY_CANCELLATION_RATE`, `FBY_DELIVERY_DIFF_RATE`, `FBY_LATE_EDITING_RATE` | | *value* | **Type**: number  The value of the component as a percentage.  *Min value:* `0`  *Max value:* `100` |  The components of the quality index. **Example** ``` [   {     "value": 0,     "componentType": "DBS_CANCELLATION_RATE"   } ] ``` | | *rating* | **Type**: integer  The value of the quality index.  *Min value:* `0`  *Max value:* `100` |  A list of quality index values. **Example** ``` [   {     "rating": 0,     "calculationDate": "2025-01-01",     "components": [       {         "value": 0,         "componentType": "DBS_CANCELLATION_RATE"       }     ]   } ] ``` |  A list of stores with information about their quality index. **Example** ``` [   {     "campaignId": 1,     "ratings": [       {         "rating": 0,         "calculationDate": "2025-01-01",         "components": [           {}         ]       }     ]   } ] ``` |  Information about the quality index of stores. **Example** ``` {   "campaignRatings": [     {       "campaignId": 1,       "ratings": [         {           "rating": 0,           "calculationDate": "2025-01-01",           "components": [             null           ]         }       ]     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "campaignRatings": [
        {
          "campaignId": 1,
          "ratings": [
            {}
          ]
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Orders that affected the quality index

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/ratings/quality/details`

**The method is available for models: [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- settings-management — [Store settings](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/settings-management)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a list of orders that affected the store's quality index. To find out the value of the quality index, make a request [POST v2/businesses/{businessId}/ratings/quality](https://yandex.ru/dev/market/partner-api/doc/en/reference/ratings/getQualityRatings).

| **⚙️ Limit:** 5 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/ratings/quality/details
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |

### Responses

### 200 OK

Information about orders that affected the quality index.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "affectedOrders": [
      {
        "orderId": 0,
        "description": "example",
        "componentType": "DBS_CANCELLATION_RATE"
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

  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | | *affectedOrders* | **Type**: object[] |  |  | | --- | --- | | *componentType* | **Type**: string  The components of the quality index.  **For the model DBS:**  - `DBS_CANCELLATION_RATE` — the percentage of cancelled items. - `DBS_LATE_DELIVERY_RATE` — the percentage of orders delivered after the scheduled date. **For models FBS and Express:**  - `FBS_CANCELLATION_RATE` — the percentage of cancelled items. - `FBS_LATE_SHIP_RATE` — the percentage of orders shipped late. *Enum:* `DBS_CANCELLATION_RATE`, `DBS_LATE_DELIVERY_RATE`, `FBS_CANCELLATION_RATE`, `FBS_LATE_SHIP_RATE` | | *description* | **Type**: string  Description of the problem.  *Example:* `example` | | *orderId* | **Type**: integer  The order ID.  *Min value:* `0` |  A list of orders that affected the quality index. **Example** ``` [   {     "orderId": 0,     "description": "example",     "componentType": "DBS_CANCELLATION_RATE"   } ] ``` |  Information about orders that affected the quality index. **Example** ``` {   "affectedOrders": [     {       "orderId": 0,       "description": "example",       "componentType": "DBS_CANCELLATION_RATE"     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "affectedOrders": [
        {
          "orderId": 0,
          "description": "example",
          "componentType": "DBS_CANCELLATION_RATE"
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

