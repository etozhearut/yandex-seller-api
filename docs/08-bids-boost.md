# Bids & boost

Yandex Market Partner API — Bids & boost. 3 method(s).

- PUT `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/bids` — Enabling a sales boost and setting bids
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/bids/info` — Information about the set rates
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/bids/recommendations` — Recommended bids for specified products

---

## Enabling a sales boost and setting bids

`PUT https://api.partner.market.yandex.ru/v2/businesses/{businessId}/bids`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- all-methods — Full account management

Launches a sales boost — creates and activates a campaign, adds products to it and assigns bids on them.

Как в кабинете выглядит кампания, созданная через API

!

When using the query for the first time, Market: creates a single campaign for all business account stores, adds products with the specified rates to it, includes a pricing strategy for them, and launches promotion. Reusing the query will allow you to update bids on products in this campaign or add new ones. Read more about the pricing strategy in [Yandex.Market Help for sellers](https://yandex.ru/support/marketplace/marketing/campaigns.html#price-strategy).

If the product with the specified SKU no, it will be ignored. If there is a product in the catalog in the future with this SKU it will be automatically added to the campaign with the specified bid.

The request always works with the same campaign created via the API. If you delete it in your account, the Market will create a new one the next time you make a request. You will not be able to manage other campaigns via the API. A campaign created through the API always has the highest priority over the others. — it cannot be changed.

Query execution includes the campaign and pricing strategy, if they have been disabled.

You can make other changes to the campaign created via the API in the dashboard:

- disable or enable the campaign.
- change its name;
- disable or enable the pricing strategy.

To stop the promotion of individual products and remove them from the campaign, pass a zero bid for them in the parameter `bid`.

Read more about how the sales boost works in [Yandex.Market Help for sellers](https://yandex.ru/support/marketplace/marketing/campaigns.html).

You can find out the cost of a sales boost by making a request [POST v2/campaigns/{campaignId}/stats/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/stats/getOrdersStats). The amount is contained in the field `bidFee`.

Данные обновляются не мгновенно

It takes up to a few minutes.

| **⚙️ Limit without subscription:** 500 requests per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 000 requests per minute |
| --- |

### Request

PUT

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/bids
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
  "bids": [
    {
      "sku": "example",
      "bid": 570
    }
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *bids* | **Type**: object[] |  |  | | --- | --- | | *bid* | **Type**: integer  The value of the bid.  *Min value:* `0`  *Max value:* `9999` | | *sku* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` |  A list of products and the bids to be placed on them for promotion.  *Min items:* `1`  *Max items:* `1500` **Example** ``` [   {     "sku": "example",     "bid": 570   } ] ``` |

### Responses

### 200 OK

Everything worked out: the bids were set or updated. If necessary, new products have been added and a campaign has been launched.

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

## Information about the set rates

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/bids/info`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- pricing:read-only — [View prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing_read-only)
- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- promotion:read-only — [View promotion information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns the bid values for the specified products.

Получить информацию по кампаниям, созданным в кабинете, не получится

The response returns only the values of the rates that you set through the request. [PUT v2/businesses/{businessId}/bids](https://yandex.ru/dev/market/partner-api/doc/en/reference/bids/putBidsForBusiness).

| **⚙️ Limit without subscription:** 500 requests per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 000 requests per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/bids/info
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
| *limit* | **Type**: integer  The number of values per page.    If the parameter value exceeds the maximum allowed value, it will be reduced to the maximum.  *Default:* `250`  *Min value:* `1`  *Max value:* `500` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "skus": [
    "example"
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *skus* | **Type**: string[] | null  A list of products for which you need to get bid values.  If the list is not specified, all products with bids are returned page by page.  If a list is specified, the results are returned in one page, and the parameters are `pageToken` and `limit` they are ignored.  *Min items:* `1`  *Max items:* `500`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

Bid values for the specified products. The response includes only products for which bids are set.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "bids": [
      {
        "sku": "example",
        "bid": 570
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

  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *bids* | **Type**: object[] |  |  | | --- | --- | | *bid* | **Type**: integer  The value of the bid.  *Min value:* `0`  *Max value:* `9999` | | *sku* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` |  The product list page. **Example** ``` [   {     "sku": "example",     "bid": 570   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  A list of products with the specified bids. **Example** ``` {   "bids": [     {       "sku": "example",       "bid": 570     }   ],   "paging": {     "nextPageToken": "example"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "bids": [
        {
          "sku": "example",
          "bid": 570
        }
      ],
      "paging": {
        "nextPageToken": "example"
      }
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Recommended bids for specified products

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/bids/recommendations`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- pricing:read-only — [View prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing_read-only)
- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- promotion:read-only — [View promotion information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns recommended bids for specified products, which provides your offers with a certain percentage of impressions and additional promotion tools.

One recommended bid or several may be returned for a single product. In the second case, different bids are designed to achieve a different percentage of impressions and obtain additional promotion tools.

If the product has just been added to the catalog, but is not yet on sale, there will be no recommended bid for it.

A single request can contain a maximum of 1,500 products.

| **⚙️ Limit without subscription:** 500 requests per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 000 requests per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/bids/recommendations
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
  "skus": [
    "example"
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *skus* | **Type**: string[]  A list of products for which you need to get recommendations on rates.  *Min items:* `1`  *Max items:* `1500`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

Recommended bids for the specified products.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "recommendations": [
      {
        "sku": "example",
        "bid": 570,
        "bidRecommendations": [
          null
        ],
        "priceRecommendations": [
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *recommendations* | **Type**: object[] |  |  | | --- | --- | | *bid* | **Type**: integer  The value of the bid.  *Min value:* `0`  *Max value:* `9999` | | *sku* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *bidRecommendations* | **Type**: object[] |  |  | | --- | --- | | *bid* | **Type**: integer  The value of the bid.  *Min value:* `0`  *Max value:* `9999` | | *showPercent* | **Type**: integer  The percentage of impressions.  *Min value:* `0`  *Max value:* `100` | | *benefits* | **Type**: string[] | null  A list of available subsidies.  To get the necessary promotion tool, set the bid that will be recommended for this tool or higher.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "BESTS" ] ``` |  A list of recommended bids with the corresponding impression shares and available additional promotion tools.  The higher the bid, the greater the share of impressions it helps to get and the more additional promotion tools are available.  *Min items:* `1` **Example** ``` [   {     "bid": 570,     "showPercent": 0,     "benefits": [       "BESTS"     ]   } ] ``` | | *priceRecommendations* | **Type**: object[] |  |  | | --- | --- | | *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:  - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**. ⚠️ Do not confuse it with:  - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns. *Min value:* `1` | | *price* | **Type**: number  The recommended price of the product. In order for the promotion to work well, the price of the product should not be higher than this value. [More information about recommended prices](https://yandex.ru/support/marketplace/marketing/campaigns.html#prices)  *Min value:* `1` |  Recommended prices.  *Min items:* `1` **Example** ``` [   {     "campaignId": 1,     "price": 1   } ] ``` |  A list of products with recommended rates. **Example** ``` [   {     "sku": "example",     "bid": 570,     "bidRecommendations": [       {         "bid": 570,         "showPercent": 0,         "benefits": [           "BESTS"         ]       }     ],     "priceRecommendations": [       {         "campaignId": 1,         "price": 1       }     ]   } ] ``` |  A list of products with recommended rates. **Example** ``` {   "recommendations": [     {       "sku": "example",       "bid": 570,       "bidRecommendations": [         {           "bid": 570,           "showPercent": 0,           "benefits": [             null           ]         }       ],       "priceRecommendations": [         {           "campaignId": 1,           "price": 1         }       ]     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "recommendations": [
        {
          "sku": "example",
          "bid": 570,
          "bidRecommendations": [
            {}
          ],
          "priceRecommendations": [
            {}
          ]
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

