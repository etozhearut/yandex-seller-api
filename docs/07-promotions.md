# Promotions

Yandex Market Partner API — Promotions. 2 method(s).

- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/promos` — Getting a list of shares
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/promos/offers` — Getting a list of products that participate or may participate in the promotion

---

## Getting a list of shares

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/promos`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- pricing:read-only — [View prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing_read-only)
- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- promotion:read-only — [View promotion information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns information about the Market's promotions. It does not return data about the shares that the seller created.

By default, promotions in which the seller participates or may participate are returned.

To get current or completed promotions, pass the parameter `participation`.

Types of shares that are returned in the response:

- direct discount;
- flash promotion;
- discount by promo code.

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/promos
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
  "participation": "PARTICIPATING_NOW",
  "mechanics": "DIRECT_DISCOUNT"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *mechanics* | **Type**: string  Type of promotion:   - `DIRECT_DISCOUNT` — direct discount. - `BLUE_FLASH` — a flash promotion. - `MARKET_PROMOCODE` — discount by promo code.   *Enum:* `DIRECT_DISCOUNT`, `BLUE_FLASH`, `MARKET_PROMOCODE` |
| *participation* | **Type**: string  Without specifying a filter, the promotions in which the seller participates or may participate are returned.  Which shares will be returned when the filter is specified:   - `PARTICIPATING_NOW` — current promotions in which the seller participates. - `PARTICIPATED` — completed promotions that the seller has participated in over the past year. If there were less than 15 of them in a year, the response will show the last 15 shares for all time.   *Enum:* `PARTICIPATING_NOW`, `PARTICIPATED` |

### Responses

### 200 OK

The list of Market shares.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "promos": [
      {
        "id": "example",
        "name": "example",
        "period": {},
        "participating": true,
        "assortmentInfo": {},
        "mechanicsInfo": {},
        "bestsellerInfo": {},
        "channels": [
          null
        ],
        "constraints": {}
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *promos* | **Type**: object[] |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | | *assortmentInfo* | **Type**: object |  |  | | --- | --- | | *activeOffers* | **Type**: integer  The number of products that participate or participated in the promotion.  Products that were added automatically are not counted.  Read about the automatic and manual addition of products to the promotion [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/marketing/promos/market/index). | | *potentialOffers* | **Type**: integer  The number of available products in the promotion.  The parameter is returned only for current and future promotions. | | *processing* | **Type**: boolean  Are there any changes in the product range that have not yet been applied? Saving changes takes some time.  The parameter is returned only for current and future promotions. |  Information about the products in the promotion. **Example** ``` {   "activeOffers": 0,   "potentialOffers": 0,   "processing": true } ``` | | *bestsellerInfo* | **Type**: object |  |  | | --- | --- | | *bestseller* | **Type**: boolean  Is the promotion a "Market Bestseller"? Read more about this promotion [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/marketing/promos/market/bestsellers). | | *entryDeadline* | **Type**: string<date-time>  By what date can I add an item to the "Bestsellers of the Market" promotion?  The parameter is returned only for current and future Bestsellers Market promotions.  *Example:* `2025-01-01T00:00:00Z` | | *renewalEnabled* | **Type**: boolean  Whether the automatic transfer of the assortment between the "Bestsellers of the Market" promotions is enabled. Read about how it works. [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/promos/market/bestsellers#next).  The parameter is returned only for current and future Bestsellers Market promotions. |  Information about the "Bestsellers of the Market" promotion. **Example** ``` {   "bestseller": true,   "entryDeadline": "2025-01-01T00:00:00Z",   "renewalEnabled": true } ``` | | *id* | **Type**: string  The ID of the promotion.  *Example:* `example` | | *mechanicsInfo* | **Type**: object |  |  | | --- | --- | | *type* | **Type**: string  Type of promotion:  - `DIRECT_DISCOUNT` — direct discount. - `BLUE_FLASH` — a flash promotion. - `MARKET_PROMOCODE` — discount by promo code. *Enum:* `DIRECT_DISCOUNT`, `BLUE_FLASH`, `MARKET_PROMOCODE` | | *promocodeInfo* | **Type**: object |  |  | | --- | --- | | *discount* | **Type**: integer  The discount percentage for the promo code. | | *promocode* | **Type**: string  The promo code.  *Example:* `example` |  Information for the type `MARKET_PROMOCODE`.  The parameter is filled in only for this type of promotion. **Example** ``` {   "promocode": "example",   "discount": 0 } ``` |  Information about the type of promotion. **Example** ``` {   "type": "DIRECT_DISCOUNT",   "promocodeInfo": {     "promocode": "example",     "discount": 0   } } ``` | | *name* | **Type**: string  The name of the promotion.  *Example:* `example` | | *participating* | **Type**: boolean  Whether or not the seller participates in this promotion.  For current and future promotions, it is returned with the value `true` if there are products in the promotion that were added manually. If the products are not included in the promotion or are added to it automatically, the parameter is returned with the value `false`.  For past promotions, it is always returned with the value `true`.  Read about the automatic and manual addition of products to the promotion [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/marketing/promos/market/index). | | *period* | **Type**: object |  |  | | --- | --- | | *dateTimeFrom* | **Type**: string<date-time>  The date and time of the start of the promotion.  *Example:* `2025-01-01T00:00:00Z` | | *dateTimeTo* | **Type**: string<date-time>  The date and time of the end of the promotion.  *Example:* `2025-01-01T00:00:00Z` |  The time of the promotion. **Example** ``` {   "dateTimeFrom": "2025-01-01T00:00:00Z",   "dateTimeTo": "2025-01-01T00:00:00Z" } ``` | | *channels* | **Type**: string[] | null  A list of product promotion channels.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "PUSH" ] ``` | | *constraints* | **Type**: object |  |  | | --- | --- | | *warehouseIds* | **Type**: integer[] | null  Ids of warehouses for which the promotion is valid. Goods stored in other warehouses will not be sold under the promotion.  The parameter is returned only if there is a stock restriction in the terms of the promotion.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   0 ] ``` |  Restrictions on promotions. **Example** ``` {   "warehouseIds": [     0   ] } ``` |  Yandex. Market promotions. **Example** ``` [   {     "id": "example",     "name": "example",     "period": {       "dateTimeFrom": "2025-01-01T00:00:00Z",       "dateTimeTo": "2025-01-01T00:00:00Z"     },     "participating": true,     "assortmentInfo": {       "activeOffers": 0,       "potentialOffers": 0,       "processing": true     },     "mechanicsInfo": {       "type": "DIRECT_DISCOUNT",       "promocodeInfo": {         "promocode": "example",         "discount": 0       }     },     "bestsellerInfo": {       "bestseller": true,       "entryDeadline": "2025-01-01T00:00:00Z",       "renewalEnabled": true     },     "channels": [       "PUSH"     ],     "constraints": {       "warehouseIds": [         0       ]     }   } ] ``` |  Information about the Market's promotions. **Example** ``` {   "promos": [     {       "id": "example",       "name": "example",       "period": {         "dateTimeFrom": "2025-01-01T00:00:00Z",         "dateTimeTo": "2025-01-01T00:00:00Z"       },       "participating": true,       "assortmentInfo": {         "activeOffers": 0,         "potentialOffers": 0,         "processing": true       },       "mechanicsInfo": {         "type": "DIRECT_DISCOUNT",         "promocodeInfo": {           "promocode": "example",           "discount": 0         }       },       "bestsellerInfo": {         "bestseller": true,         "entryDeadline": "2025-01-01T00:00:00Z",         "renewalEnabled": true       },       "channels": [         "PUSH"       ],       "constraints": {         "warehouseIds": [           0         ]       }     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "promos": [
        {
          "id": "example",
          "name": "example",
          "period": {
            "dateTimeFrom": "2025-01-01T00:00:00Z",
            "dateTimeTo": "2025-01-01T00:00:00Z"
          },
          "participating": true,
          "assortmentInfo": {
            "activeOffers": 0,
            "potentialOffers": 0,
            "processing": true
          },
          "mechanicsInfo": {
            "type": "DIRECT_DISCOUNT",
            "promocodeInfo": {}
          },
          "bestsellerInfo": {
            "bestseller": true,
            "entryDeadline": "2025-01-01T00:00:00Z",
            "renewalEnabled": true
          },
          "channels": [
            "PUSH"
          ],
          "constraints": {
            "warehouseIds": [
              null
            ]
          }
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Getting a list of products that participate or may participate in the promotion

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/promos/offers`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- pricing:read-only — [View prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing_read-only)
- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- promotion:read-only — [View promotion information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a list of products that participate or may participate in the promotion.

Условия участия в акциях могут меняться

For example, `maxPromoPrice`.

The set prices will not change. — `price` and `promoPrice`.

| **⚙️ Limit:** 5 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/promos/offers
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
| *limit* | **Type**: integer  The number of values per page.  *Default:* `250`  *Min value:* `1`  *Max value:* `500` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "promoId": "example",
  "statusType": "MANUALLY_ADDED",
  "statuses": [
    "MANUALLY_ADDED"
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *promoId* | **Type**: string  The ID of the promotion.  *Example:* `example` |
| *statuses* | **Type**: string[] | null  Filter for products that can participate in the promotion. You can set multiple values.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "MANUALLY_ADDED" ] ``` |
| *statusType* | **Type**: string  Filter for products that are added to the promotion manually:   - `MANUALLY_ADDED` — products that were added manually. - `NOT_MANUALLY_ADDED`— products that are not included in the promotion and those that are added automatically.   Read about the automatic and manual addition of products to the promotion [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/marketing/promos/market/index).  *Enum:* `MANUALLY_ADDED`, `NOT_MANUALLY_ADDED` |

### Responses

### 200 OK

A list of products that participate or may participate in the promotion.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "offers": [
      {
        "offerId": "example",
        "status": "AUTO",
        "params": {},
        "autoParticipatingDetails": {}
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *offers* | **Type**: object[] |  |  | | --- | --- | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *params* | **Type**: object |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | | *discountParams* | **Type**: object |  |  | | --- | --- | | *maxPromoPrice* | **Type**: integer  The maximum possible price to participate in the promotion. If the value is not filled in, there is no restriction.  Indicated in rubles. | | *price* | **Type**: integer  Crossed out price — the price at which the product was sold before the promotion.  Indicated in rubles.  It is refunded only if the product participates in the promotion. | | *promoPrice* | **Type**: integer  Share price — the one you want to sell the product at.  Indicated in rubles.  It is refunded only if the product participates in the promotion. |  Product parameters in the promotion with the type `DIRECT_DISCOUNT` or `BLUE_FLASH`. **Example** ``` {   "price": 0,   "promoPrice": 0,   "maxPromoPrice": 0 } ``` |  Product parameters in the promotion.  The parameter that corresponds to the type of the promotion is returned. **Example** ``` {   "discountParams": {     "price": 0,     "promoPrice": 0,     "maxPromoPrice": 0   } } ``` | | *status* | **Type**: string  Product status in the promotion:  - `AUTO` — added automatically in all cabinet stores where the product is available for purchase. - `PARTIALLY_AUTO` — added automatically for some stores. - `MANUAL` — added manually. - `NOT_PARTICIPATING` — does not participate in the promotion. - `RENEWED` — successfully transferred from the previous "Bestsellers of the Market" promotion. Only for "Bestsellers of the Market" promotions. - `RENEW_FAILED` — it was not possible to transfer from the previous "Bestsellers of the Market" promotion. Only for "Bestsellers of the Market" promotions. - `MINIMUM_FOR_PROMOS` — participates in an action with a price `maxPromoPrice` (A minimum price has been set for shares, which corresponds to the threshold `maxPromoPrice`). Only for "Bestsellers of the Market" promotions. Read about the automatic and manual addition of products to the promotion [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/marketing/promos/market/index).  *Enum:* `AUTO`, `PARTIALLY_AUTO`, `MANUAL`, `NOT_PARTICIPATING`, `RENEWED`, `RENEW_FAILED`, `MINIMUM_FOR_PROMOS` | | *autoParticipatingDetails* | **Type**: object |  |  | | --- | --- | | *campaignIds* | **Type**: integer[] | null  The campaign IDs of those stores where the product is added to the promotion automatically.  Refunded if the product's status is in the promotion — `PARTIALLY_AUTO`.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   1 ] ``` |  Information about the automatic product addition to the promotion.  The reasons why the product was not added automatically in other stores can be found in the seller's account on the Market on the promotion page.  Read about the automatic and manual addition of products to the promotion [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/marketing/promos/market/index). **Example** ``` {   "campaignIds": [     1   ] } ``` |  Products that participate or may participate in the promotion. **Example** ``` [   {     "offerId": "example",     "status": "AUTO",     "params": {       "discountParams": {         "price": 0,         "promoPrice": 0,         "maxPromoPrice": 0       }     },     "autoParticipatingDetails": {       "campaignIds": [         1       ]     }   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  A list of products that participate or may participate in the promotion. **Example** ``` {   "offers": [     {       "offerId": "example",       "status": "AUTO",       "params": {         "discountParams": {           "price": 0,           "promoPrice": 0,           "maxPromoPrice": 0         }       },       "autoParticipatingDetails": {         "campaignIds": [           1         ]       }     }   ],   "paging": {     "nextPageToken": "example"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "offers": [
        {
          "offerId": "example",
          "status": "AUTO",
          "params": {
            "discountParams": {}
          },
          "autoParticipatingDetails": {
            "campaignIds": [
              null
            ]
          }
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

