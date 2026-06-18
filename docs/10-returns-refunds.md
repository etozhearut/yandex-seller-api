# Returns & refunds

Yandex Market Partner API — Returns & refunds. 4 method(s).

- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/returns` — List of non-purchases and refunds
- POST `https://api.partner.market.yandex.ru/v1/businesses/{businessId}/returns/decisions` — Getting possible refund solutions
- POST `https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/returns/create` — Creating a refund
- POST `https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/returns/cancel` — Cancellation of the refund

---

## List of non-purchases and refunds

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/returns`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/comparison).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Gets a list of non-purchases and refunds.

To get information on one non-purchase or refund, make a request [GET v2/campaigns/{campaignId}/orders/{orderId}/returns/{returnId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getReturn).

Подключите API-уведомления

Yandex.Market will send you a request. [POST notification](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/reference/sendNotification) when there is a new non-purchase or refund.

[How to work with notifications](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/)

| **⚙️ Limit:** 5 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/returns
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
| *from\_date* | **Type**: string<date>  Вместо него используйте `fromDate`.  The starting date for filtering non-purchases or refunds by update date.  *Example:* `2022-10-31` |
| *fromDate* | **Type**: string<date>  The starting date for filtering non-purchases or refunds by update date.  Format: `YYYY-MM-DD`.  *Example:* `2022-10-31` |
| *limit* | **Type**: integer  The number of values per page.    If the parameter value exceeds the maximum allowed value, it will be reduced to the maximum.  *Default:* `50`  *Min value:* `1`  *Max value:* `100` |
| *orderIds* | **Type**: integer[]  Order IDs — to filter the results.  Several identifiers are separated by commas without spaces.  *Max items:* `50`  *Unique items:* `true`  *Example:* `` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |
| *shipmentStatuses* | **Type**: string[]  Filter by logistical status of non-purchases and refunds.  Several statuses are separated by commas.  *Unique items:* `true`  *Example:* `READY_FOR_PICKUP,IN_TRANSIT` |
| *statuses* | **Type**: string[]  Filter by refund statuses for refunds.  Several statuses are separated by commas.  *Unique items:* `true`  *Example:* `STARTED_BY_USER,WAITING_FOR_DECISION` |
| *to\_date* | **Type**: string<date>  Вместо него используйте `toDate`.  The end date for filtering non-purchases or refunds by update date.  *Example:* `2022-11-30` |
| *toDate* | **Type**: string<date>  The end date for filtering non-purchases or refunds by update date.  Format: `YYYY-MM-DD`.  *Example:* `2022-11-30` |
| *type* | **Type**: string  Order type for filtering:   - `UNREDEEMED` — non-purchase. - `RETURN` — refund.   If you do not specify it, the response will include both non-purchases and refunds.  Type of filtration:   - `UNREDEEMED` — non-purchases. - `RETURN` — refunds.   If you do not specify it, the response will include both non-purchases and refunds.  *Enum:* `UNREDEEMED`, `RETURN` |

### Responses

### 200 OK

Page-by-page non-purchases or refunds of the store.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "paging": {
      "nextPageToken": "example"
    },
    "returns": [
      {
        "id": 0,
        "orderId": 0,
        "creationDate": "2020-02-02T14:30:30+03:00",
        "updateDate": "2020-02-02T14:30:30+03:00",
        "refundStatus": "STARTED_BY_USER",
        "logisticPickupPoint": {},
        "pickupTillDate": "2020-02-02T14:30:30+03:00",
        "shipmentRecipientType": "SHOP",
        "shipmentStatus": "CREATED",
        "refundAmount": 0,
        "amount": {},
        "items": [
          null
        ],
        "returnType": "UNREDEEMED",
        "fastReturn": true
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *returns* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: integer  ID of a non-purchase or refund. | | *items* | **Type**: object[] |  |  | | --- | --- | | *count* | **Type**: integer  The number of product units. | | *shopSku* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *decisions* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *amount* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` | | *comment* | **Type**: string  Comment.  *Example:* `example` | | *count* | **Type**: integer  The number of product units. | | *decisionType* | **Type**: string  Refund decision:  - `FAST_REFUND_MONEY` — return the money to the buyer without returning the product. - `REFUND_MONEY` — refund the money for the product to the buyer. - `REFUND_MONEY_INCLUDING_SHIPMENT` — refund the buyer the money for the product and the return shipment. - `REPAIR` — repair the product. - `REPLACE` — replace the product. - `SEND_TO_EXAMINATION` — take the product for examination. - `DECLINE_REFUND` — refuse a refund. - `PARTIAL_MONEY_REFUND` — partial refund. - `OTHER_DECISION` — another solution. - `UNKNOWN` — not specified. *Enum:* `FAST_REFUND_MONEY`, `REFUND_MONEY`, `REFUND_MONEY_INCLUDING_SHIPMENT`, `REPAIR`, `REPLACE`, `SEND_TO_EXAMINATION`, `DECLINE_REFUND`, `PARTIAL_MONEY_REFUND`, `OTHER_DECISION`, `UNKNOWN` | | *images* | **Type**: string[] | null  A list of hash codes of product photos from the buyer.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` | | *partnerCompensation* | **Type**: integer  Вместо него используйте `partnerCompensationAmount`.  Compensation for return shipping in pennies. | | *partnerCompensationAmount* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` | | *reasonType* | **Type**: string  Reasons for the refund:  - `BAD_QUALITY` — defective product (there are disadvantages). - `DOES_NOT_FIT` — the product did not fit. - `WRONG_ITEM` — The wrong product was delivered. - `DAMAGE_DELIVERY` — the product is damaged during delivery. - `LOYALTY_FAIL` — it is impossible to identify the perpetrator of the marriage/re-abortion. - `CONTENT_FAIL` — an erroneous product description is the fault of Yandex.Market. - `DELIVERY_FAIL` — the product was not delivered. - `UNKNOWN` — the reason is not known. *Enum:* `BAD_QUALITY`, `DOES_NOT_FIT`, `WRONG_ITEM`, `DAMAGE_DELIVERY`, `LOYALTY_FAIL`, `CONTENT_FAIL`, `DELIVERY_FAIL`, `UNKNOWN` | | *refundAmount* | **Type**: integer  Вместо него используйте `amount`.  The refund amount is in kopecks. | | *returnItemId* | **Type**: integer  The product ID in the refund. | | *subreasonType* | **Type**: string  Details of the reasons for the refund:  - `DOES_NOT_FIT`:    - `USER_DID_NOT_LIKE` — I didn't like the product.   - `USER_CHANGED_MIND` — changed my mind about buying.   - `DELIVERED_TOO_LONG` — I changed my mind about buying because of the long delivery time. - `BAD_QUALITY`:    - `BAD_PACKAGE` — the factory packaging is damaged.   - `DAMAGED` — scratches, chips.   - `NOT_WORKING` — won't turn on, won't work.   - `INCOMPLETENESS` — incomplete (there are not enough parts in the set for the product).   - `WRAPPING_DAMAGED` — The shipping package is damaged.   - `ITEM_WAS_USED` — traces of use on the product.   - `BROKEN` — the product is broken.   - `BAD_FLOWERS` — low-quality flowers. - `WRONG_ITEM`:    - `WRONG_ITEM` — the wrong product.   - `WRONG_COLOR` — the color does not match the declared one.   - `DID_NOT_MATCH_DESCRIPTION` — the description or characteristics do not match the stated ones.   - `WRONG_ORDER` — someone else's order was delivered.   - `WRONG_AMOUNT_DELIVERED` — incorrect quantity of the product.   - `PARCEL_MISSING` — part of the order is missing.   - `INCOMPLETE` — the order was not delivered in full. - `UNKNOWN` — the details of the reason are not specified. *Enum:* `USER_DID_NOT_LIKE`, `USER_CHANGED_MIND`, `DELIVERED_TOO_LONG`, `BAD_PACKAGE`, `DAMAGED`, `NOT_WORKING`, `INCOMPLETENESS`, `WRONG_ITEM`, `WRONG_COLOR`, `DID_NOT_MATCH_DESCRIPTION`, `WRONG_ORDER`, `WRONG_AMOUNT_DELIVERED`, `WRAPPING_DAMAGED`, `ITEM_WAS_USED`, `BROKEN`, `BAD_FLOWERS`, `PARCEL_MISSING`, `INCOMPLETE`, `UNKNOWN` |  A list of refund solutions.  *Min items:* `1` **Example** ``` [   {     "returnItemId": 0,     "count": 0,     "comment": "example",     "reasonType": "BAD_QUALITY",     "subreasonType": "USER_DID_NOT_LIKE",     "decisionType": "FAST_REFUND_MONEY",     "refundAmount": 0,     "amount": {       "value": 0.5,       "currencyId": "RUR"     },     "partnerCompensation": 0,     "partnerCompensationAmount": {       "value": 0.5,       "currencyId": "RUR"     },     "images": [       "example"     ]   } ] ``` | | *instances* | **Type**: object[] |  |  | | --- | --- | | *cis* | **Type**: string  The unit identification code in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers Market Yandex Go).  *Example:* `example` | | *imei* | **Type**: string  The international identifier of the mobile equipment.  *Example:* `example` | | *status* | **Type**: string  The logistical status of a specific product:  - `CREATED` — refund has been created. - `RECEIVED` — The refund was accepted from the sender. - `IN_TRANSIT` — the return is on the way. - `READY_FOR_PICKUP` — The refund is ready to be issued to the store. - `PICKED` — The refund was issued to the store. - `RECEIVED_ON_FULFILLMENT` — The refund is accepted at the Market warehouse. - `CANCELLED` — The refund has been canceled. - `LOST` — the refund is lost. - `UTILIZED` — the refund has been disposed of. - `PREPARED_FOR_UTILIZATION` — the return is ready for disposal. - `EXPROPRIATED` — The items in the return are sent for resale. - `NOT_IN_DEMAND` — The refund was not picked up from the mail. *Enum:* `CREATED`, `RECEIVED`, `IN_TRANSIT`, `READY_FOR_PICKUP`, `PICKED`, `RECEIVED_ON_FULFILLMENT`, `CANCELLED`, `LOST`, `UTILIZED`, `PREPARED_FOR_UTILIZATION`, `EXPROPRIATED`, `NOT_IN_DEMAND` | | *stockType* | **Type**: string  Type of stock remaining:  - `FIT` — good enough. - `DEFECT` — defective. - `ANOMALY` — an anomaly. - `SURPLUS` — excess. - `EXPIRED` — overdue. - `MISGRADING` — re-sorting. - `UNDEFINED` — with an unknown status. - `INCORRECT_IMEI` — an item with an incorrect [IMEI](https://ru.wikipedia.org/wiki/IMEI). - `INCORRECT_SERIAL_NUMBER` — an item with an incorrect serial number. - `INCORRECT_CIS` — an item with an incorrect unit identification code in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers Market Yandex Go). - `PART_MISSING` — the shortage. - `NON_COMPLIENT` — a product with multiple inconsistencies. - `NOT_ACCEPTABLE` — a product that the Market does not accept. - `SERVICE` — service drain. - `MARKDOWN` — markdown. - `DEMO` — the demo. - `REPAIR` — repair. - `FIRMWARE` — the firmware. - `UNKNOWN` — unknown type of product. *Enum:* `FIT`, `DEFECT`, `ANOMALY`, `SURPLUS`, `EXPIRED`, `MISGRADING`, `UNDEFINED`, `INCORRECT_IMEI`, `INCORRECT_SERIAL_NUMBER`, `INCORRECT_CIS`, `PART_MISSING`, `NON_COMPLIENT`, `NOT_ACCEPTABLE`, `SERVICE`, `MARKDOWN`, `DEMO`, `REPAIR`, `FIRMWARE`, `UNKNOWN` |  A list of logistics return items.  *Min items:* `1` **Example** ``` [   {     "stockType": "FIT",     "status": "CREATED",     "cis": "example",     "imei": "example"   } ] ``` | | *marketSku* | **Type**: integer  The ID of the product card on the Market.  *Min value:* `1` | | *tracks* | **Type**: object[] |  |  | | --- | --- | | *trackCode* | **Type**: string  The track code of the mail item.  *Example:* `example` |  A list of track codes for mail items.  *Min items:* `1` **Example** ``` [   {     "trackCode": "example"   } ] ``` |  The list of items in non-purchase or return. **Example** ``` [   {     "marketSku": 1,     "shopSku": "example",     "count": 0,     "decisions": [       {         "returnItemId": 0,         "count": 0,         "comment": "example",         "reasonType": "BAD_QUALITY",         "subreasonType": "USER_DID_NOT_LIKE",         "decisionType": "FAST_REFUND_MONEY",         "refundAmount": 0,         "amount": {           "value": 0.5,           "currencyId": "RUR"         },         "partnerCompensation": 0,         "partnerCompensationAmount": {           "value": 0.5,           "currencyId": "RUR"         },         "images": [           "example"         ]       }     ],     "instances": [       {         "stockType": "FIT",         "status": "CREATED",         "cis": "example",         "imei": "example"       }     ],     "tracks": [       {         "trackCode": "example"       }     ]   } ] ``` | | *orderId* | **Type**: integer  The order number. | | *returnType* | **Type**: string  Type of filtration:  - `UNREDEEMED` — non-purchases. - `RETURN` — refunds. If you do not specify it, the response will include both non-purchases and refunds.  *Enum:* `UNREDEEMED`, `RETURN` | | *amount* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` | | *creationDate* | **Type**: string<date-time>  The date when the non-purchase or refund was created.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2020-02-02T14:30:30+03:00` | | *fastReturn* | **Type**: boolean  Is the option used? **A quick refund for a cheap marriage**.  Relevant only for `returnType=RETURN`. | | *logisticPickupPoint* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *address* | **Type**: object |  |  | | --- | --- | | *city* | **Type**: string  City.  *Example:* `Москва` | | *country* | **Type**: string  A country.  *Example:* `Россия` | | *house* | **Type**: string  The house number.  *Example:* `9к2` | | *postcode* | **Type**: string  Postal code.  *Example:* `123518` | | *street* | **Type**: string  Street.  *Example:* `Стрелецкая улица` |  The delivery address. **Example** ``` {   "country": "Россия",   "city": "Москва",   "street": "Стрелецкая улица",   "house": "9к2",   "postcode": "123518" } ``` | | *id* | **Type**: integer  ID of the pickup point. | | *instruction* | **Type**: string  Additional instructions for export.  *Example:* `example` | | *logisticPartnerId* | **Type**: integer  ID of the logistics partner that the logistics point belongs to. | | *name* | **Type**: string  The name of the pick-up point.  *Example:* `example` | | *type* | **Type**: string  Type of logistics point:  - `WAREHOUSE` — warehouse. - `PICKUP_POINT` — the usual point of issue of orders (PVZ). - `PICKUP_TERMINAL` — parcel automat. - `PICKUP_POST_OFFICE` — post office (OPS). - `PICKUP_MIXED` — trading floor and order pick-up point. - `PICKUP_RETAIL` — trading floor. *Enum:* `WAREHOUSE`, `PICKUP_POINT`, `PICKUP_TERMINAL`, `PICKUP_POST_OFFICE`, `PICKUP_MIXED`, `PICKUP_RETAIL` |  Description of the pick-up point for the return. **Example** ``` {   "id": 0,   "name": "example",   "address": {     "country": "Россия",     "city": "Москва",     "street": "Стрелецкая улица",     "house": "9к2",     "postcode": "123518"   },   "instruction": "example",   "type": "WAREHOUSE",   "logisticPartnerId": 0 } ``` | | *pickupTillDate* | **Type**: string<date-time>  The date before which you can pick up the product.  Only for non-purchases and refunds in the logistical status `READY_FOR_PICKUP`.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2020-02-02T14:30:30+03:00` | | *refundAmount* | **Type**: integer  Вместо него используйте `amount`.  The refund amount is in kopecks. | | *refundStatus* | **Type**: string  Refund status:  - `STARTED_BY_USER` — created by the buyer from his personal account. - `REFUND_IN_PROGRESS` — awaiting a decision on a refund (pending). - `REFUNDED` — The money has been refunded. - `FAILED` — It is not possible to make a refund to the buyer. - `WAITING_FOR_DECISION` — awaiting a decision (DBS). - `DECISION_MADE` — A decision has been made on the refund (DBS). - `REFUNDED_WITH_BONUSES` — The refund is made with Plus points or a promo code. - `REFUNDED_BY_SHOP` — The store made a refund on its own. - `COMPLETE_WITHOUT_REFUND` — No refund is required. - `CANCELLED` — The refund has been canceled. - `REJECTED` — The refund was rejected by moderation or by the PVZ. - `PREMODERATION_DISPUTE` — There is a dispute over the refund (FBY, FBS and Express). - `PREMODERATION_DECISION_WAITING` — awaiting a decision (FBY, FBS and Express). - `PREMODERATION_DECISION_MADE` — A decision has been made on the refund (FBY, FBS and Express). - `PREMODERATION_SELECT_DELIVERY` — the user chooses the delivery method (FBY, FBS and Express). - `UNKNOWN` — unknown status, please contact support. *Enum:* `STARTED_BY_USER`, `REFUND_IN_PROGRESS`, `REFUNDED`, `FAILED`, `WAITING_FOR_DECISION`, `DECISION_MADE`, `REFUNDED_WITH_BONUSES`, `REFUNDED_BY_SHOP`, `CANCELLED`, `REJECTED`, `COMPLETE_WITHOUT_REFUND`, `PREMODERATION_DISPUTE`, `PREMODERATION_DECISION_WAITING`, `PREMODERATION_DECISION_MADE`, `PREMODERATION_SELECT_DELIVERY`, `UNKNOWN` | | *shipmentRecipientType* | **Type**: string  The buyer's return method:  - `SHOP` — to the store's point of return. - `DELIVERY_SERVICE` — send it by courier. - `POST` — mail. *Enum:* `SHOP`, `DELIVERY_SERVICE`, `POST` | | *shipmentStatus* | **Type**: string  Refund or non-purchase transfer status:  - `CREATED` — The refund or non-purchase was created by the buyer (issued). - `RECEIVED` — The refund is ready for shipment (accepted from the buyer). - `IN_TRANSIT` — refund or non-purchase on the way (shipped). - `READY_FOR_PICKUP` — The refund or non-purchase is ready for delivery to the store. - `PICKED` — refund or non-purchase has been issued to the store. - `LOST` — refund or non-purchase is lost (during transportation). - `EXPIRED` — The buyer did not bring the product for return on time (the refund was canceled). - `CANCELLED` — The refund or non-purchase has been canceled. - `FULFILMENT_RECEIVED` — refund or non-purchase is accepted at the Market warehouse. - `PREPARED_FOR_UTILIZATION` — The refund or non-purchase has been placed in the disposal queue. - `NOT_IN_DEMAND` — The refund or non-purchase was not picked up from the post office. - `UTILIZED` — refund or non-purchase is disposed of. - `READY_FOR_EXPROPRIATION` — returned or non-repurchased goods are sent for resale (checking before sale). - `RECEIVED_FOR_EXPROPRIATION` — returned or non-repurchased goods are accepted for resale (sale). - `UNKNOWN` — unknown status, please contact support. *Enum:* `CREATED`, `RECEIVED`, `IN_TRANSIT`, `READY_FOR_PICKUP`, `PICKED`, `LOST`, `EXPIRED`, `CANCELLED`, `FULFILMENT_RECEIVED`, `PREPARED_FOR_UTILIZATION`, `NOT_IN_DEMAND`, `UTILIZED`, `READY_FOR_EXPROPRIATION`, `RECEIVED_FOR_EXPROPRIATION`, `UNKNOWN` | | *updateDate* | **Type**: string<date-time>  The date of the non-purchase or refund update.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2020-02-02T14:30:30+03:00` |  A list of non-purchases or refunds. **Example** ``` [   {     "id": 0,     "orderId": 0,     "creationDate": "2020-02-02T14:30:30+03:00",     "updateDate": "2020-02-02T14:30:30+03:00",     "refundStatus": "STARTED_BY_USER",     "logisticPickupPoint": {       "id": 0,       "name": "example",       "address": {         "country": "Россия",         "city": "Москва",         "street": "Стрелецкая улица",         "house": "9к2",         "postcode": "123518"       },       "instruction": "example",       "type": "WAREHOUSE",       "logisticPartnerId": 0     },     "pickupTillDate": "2020-02-02T14:30:30+03:00",     "shipmentRecipientType": "SHOP",     "shipmentStatus": "CREATED",     "refundAmount": 0,     "amount": {       "value": 0.5,       "currencyId": "RUR"     },     "items": [       {         "marketSku": 1,         "shopSku": "example",         "count": 0,         "decisions": [           {}         ],         "instances": [           {}         ],         "tracks": [           {}         ]       }     ],     "returnType": "UNREDEEMED",     "fastReturn": true   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  Non-purchases or refunds. **Example** ``` {   "paging": {     "nextPageToken": "example"   },   "returns": [     {       "id": 0,       "orderId": 0,       "creationDate": "2020-02-02T14:30:30+03:00",       "updateDate": "2020-02-02T14:30:30+03:00",       "refundStatus": "STARTED_BY_USER",       "logisticPickupPoint": {         "id": 0,         "name": "example",         "address": {           "country": "Россия",           "city": "Москва",           "street": "Стрелецкая улица",           "house": "9к2",           "postcode": "123518"         },         "instruction": "example",         "type": "WAREHOUSE",         "logisticPartnerId": 0       },       "pickupTillDate": "2020-02-02T14:30:30+03:00",       "shipmentRecipientType": "SHOP",       "shipmentStatus": "CREATED",       "refundAmount": 0,       "amount": {         "value": 0.5,         "currencyId": "RUR"       },       "items": [         {           "marketSku": 1,           "shopSku": "example",           "count": 0,           "decisions": [             null           ],           "instances": [             null           ],           "tracks": [             null           ]         }       ],       "returnType": "UNREDEEMED",       "fastReturn": true     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "paging": {
        "nextPageToken": "example"
      },
      "returns": [
        {
          "id": 0,
          "orderId": 0,
          "creationDate": "2020-02-02T14:30:30+03:00",
          "updateDate": "2020-02-02T14:30:30+03:00",
          "refundStatus": "STARTED_BY_USER",
          "logisticPickupPoint": {
            "id": 0,
            "name": "example",
            "address": {},
            "instruction": "example",
            "type": "WAREHOUSE",
            "logisticPartnerId": 0
          },
          "pickupTillDate": "2020-02-02T14:30:30+03:00",
          "shipmentRecipientType": "SHOP",
          "shipmentStatus": "CREATED",
          "refundAmount": 0,
          "amount": {
            "value": 0.5,
            "currencyId": "RUR"
          },
          "items": [
            {}
          ],
          "returnType": "UNREDEEMED",
          "fastReturn": true
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Getting possible refund solutions

`POST https://api.partner.market.yandex.ru/v1/businesses/{businessId}/returns/decisions`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a list of available refund solutions.

| **⚙️ Limit:** 5 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/businesses/{businessId}/returns/decisions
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
  "campaignId": 1,
  "returnId": 1
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *returnId* | **Type**: integer  ID of a non-purchase or refund.  *Min value:* `1` |

### Responses

### 200 OK

Possible refund solutions.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "availableDecisions": [
      {
        "decisionType": "FAST_REFUND_MONEY",
        "decisionReasonTypes": [
          null
        ],
        "partialCompensationBounds": {}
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *availableDecisions* | **Type**: object[] |  |  | | --- | --- | | *decisionType* | **Type**: string  Refund decision:  - `FAST_REFUND_MONEY` — return the money to the buyer without returning the product. - `REFUND_MONEY` — refund the money for the product to the buyer. - `REFUND_MONEY_INCLUDING_SHIPMENT` — refund the buyer the money for the product and the return shipment. - `REPAIR` — repair the product. - `REPLACE` — replace the product. - `SEND_TO_EXAMINATION` — take the product for examination. - `DECLINE_REFUND` — refuse a refund. - `PARTIAL_MONEY_REFUND` — partial refund. - `OTHER_DECISION` — another solution. - `UNKNOWN` — not specified. *Enum:* `FAST_REFUND_MONEY`, `REFUND_MONEY`, `REFUND_MONEY_INCLUDING_SHIPMENT`, `REPAIR`, `REPLACE`, `SEND_TO_EXAMINATION`, `DECLINE_REFUND`, `PARTIAL_MONEY_REFUND`, `OTHER_DECISION`, `UNKNOWN` | | *decisionReasonTypes* | **Type**: string[] | null  Possible reasons for refusal (only for the DECLINE\_REFUND solution).  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "ISSUE_WITH_THE_PRODUCT_WAS_NOT_CONFIRMED" ] ``` | | *partialCompensationBounds* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *maxAmount* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |  The price of the product. **Example** ``` {   "value": 0,   "currencyId": "RUR" } ``` | | *maxPercent* | **Type**: integer  The upper limit of the percentage of the position amount that can be compensated (in percent). | | *minAmount* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |  The price of the product. **Example** ``` {   "value": 0,   "currencyId": "RUR" } ``` |  Limits on the amount of partial compensation. Used only in the element with `decisionType` = `PARTIAL_MONEY_REFUND`. **Example** ``` {   "minAmount": {     "value": 0,     "currencyId": "RUR"   },   "maxAmount": {     "value": 0,     "currencyId": "RUR"   },   "maxPercent": 0 } ``` |  A list of available solutions. **Example** ``` [   {     "decisionType": "FAST_REFUND_MONEY",     "decisionReasonTypes": [       "ISSUE_WITH_THE_PRODUCT_WAS_NOT_CONFIRMED"     ],     "partialCompensationBounds": {       "minAmount": {         "value": 0,         "currencyId": "RUR"       },       "maxAmount": {         "value": 0,         "currencyId": "RUR"       },       "maxPercent": 0     }   } ] ``` |  Possible refund solutions. **Example** ``` {   "availableDecisions": [     {       "decisionType": "FAST_REFUND_MONEY",       "decisionReasonTypes": [         "ISSUE_WITH_THE_PRODUCT_WAS_NOT_CONFIRMED"       ],       "partialCompensationBounds": {         "minAmount": {           "value": 0,           "currencyId": "RUR"         },         "maxAmount": {           "value": 0,           "currencyId": "RUR"         },         "maxPercent": 0       }     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "availableDecisions": [
        {
          "decisionType": "FAST_REFUND_MONEY",
          "decisionReasonTypes": [
            "ISSUE_WITH_THE_PRODUCT_WAS_NOT_CONFIRMED"
          ],
          "partialCompensationBounds": {
            "minAmount": {},
            "maxAmount": {},
            "maxPercent": 0
          }
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Creating a refund

`POST https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/returns/create`

**The method is available for the [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas) model.**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Creates a new refund.

This can only be done for an order with the status `DELIVERED`.

Перед вызовом метода

Check if the pick-up points are suitable for returning the specified items., — [POST v1/campaigns/{campaignId}/return-delivery-options](https://yandex.ru/dev/market/partner-api/doc/en/reference/delivery-options/getReturnDeliveryOptions).

| **⚙️ Limit:** 5 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/returns/create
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
  "newReturn": {
    "externalReturnId": "example",
    "orderId": 0,
    "items": [
      {
        "offerId": "example",
        "count": 1,
        "reasonType": "BAD_QUALITY",
        "subreasonType": "USER_DID_NOT_LIKE",
        "comment": "example",
        "pictures": [
          "example"
        ]
      }
    ],
    "customer": {
      "firstName": "example",
      "lastName": "example",
      "middleName": "example",
      "phone": "example"
    },
    "returnOption": {
      "pickupReturn": {
        "logisticPointId": 1
      }
    }
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *newReturn* | **Type**: object |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *customer* | **Type**: object |  |  | | --- | --- | | *firstName* | **Type**: string  Name.  *Min length:* `1`  *Max length:* `512`  *Example:* `example` | | *lastName* | **Type**: string  Surname.  *Min length:* `1`  *Max length:* `512`  *Example:* `example` | | *phone* | **Type**: string  Phone number.  Format: `+<country code><region_code><phone number>`.  *Min length:* `5`  *Max length:* `16`  *Pattern:* `^\+[0-9]+$`  *Example:* `example` | | *middleName* | **Type**: string  Middle name.  *Min length:* `1`  *Max length:* `512`  *Example:* `example` |  Details of the recipient of the order or the sender of the refund. **Example** ``` {   "firstName": "example",   "lastName": "example",   "middleName": "example",   "phone": "example" } ``` | | *externalReturnId* | **Type**: string  The external identifier of the refund in the store's system.  *Min length:* `1`  *Example:* `example` | | *items* | **Type**: object[] |  |  | | --- | --- | | *count* | **Type**: integer  The number of product units.  *Min value:* `1`  *Max value:* `1000` | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *reasonType* | **Type**: string  Reasons for the refund:   - `BAD_QUALITY` — defective product (there are disadvantages). - `DOES_NOT_FIT` — the product did not fit. - `WRONG_ITEM` — The wrong product was delivered.   *Enum:* `BAD_QUALITY`, `DOES_NOT_FIT`, `WRONG_ITEM` | | *subreasonType* | **Type**: string  Details of the reasons for the refund:   - `DOES_NOT_FIT`:    - `USER_DID_NOT_LIKE` — I didn't like the product.   - `USER_CHANGED_MIND` — changed my mind about buying.   - `DELIVERED_TOO_LONG` — I changed my mind about buying because of the long delivery time. - `BAD_QUALITY`:    - `BAD_PACKAGE` — the factory packaging is damaged.   - `DAMAGED` — scratches, chips.   - `NOT_WORKING` — won't turn on, won't work.   - `INCOMPLETENESS` — incomplete (there are not enough parts in the set for the product). - `WRONG_ITEM`:    - `WRONG_ITEM` — the wrong product.   - `WRONG_COLOR` — the color does not match the declared one.   - `DID_NOT_MATCH_DESCRIPTION` — the description or characteristics do not match the stated ones.   *Enum:* `USER_DID_NOT_LIKE`, `USER_CHANGED_MIND`, `DELIVERED_TOO_LONG`, `BAD_PACKAGE`, `DAMAGED`, `NOT_WORKING`, `INCOMPLETENESS`, `WRONG_ITEM`, `WRONG_COLOR`, `DID_NOT_MATCH_DESCRIPTION` | | *comment* | **Type**: string  Product comment in the return.  *Min length:* `1`  *Max length:* `3000`  *Example:* `example` | | *pictures* | **Type**: string[] | null  Links (URL) on the product images in the return.  *Min items:* `1`  *Max items:* `10`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |  The list of items in the refund.  *Min items:* `1`  *Max items:* `1000` **Example** ``` [   {     "offerId": "example",     "count": 1,     "reasonType": "BAD_QUALITY",     "subreasonType": "USER_DID_NOT_LIKE",     "comment": "example",     "pictures": [       "example"     ]   } ] ``` | | *orderId* | **Type**: integer  The ID of the order to make a refund for. | | *returnOption* | **Type**: object |  |  |  |  | | --- | --- | --- | --- | | *pickupReturn* | **Type**: object |  |  | | --- | --- | | *logisticPointId* | **Type**: integer  ID of the pick-up point.  It can be found using the method [POST v1/businesses/{businessId}/logistics-points](https://yandex.ru/dev/market/partner-api/doc/en/reference/logistic-points/getLogisticPoints).  *Min value:* `1` |  Information about the pick-up point to return the goods to.  [How to get a list of suitable pick-up points](https://yandex.ru/dev/market/partner-api/doc/en/reference/delivery-options/getReturnDeliveryOptions) **Example** ``` {   "logisticPointId": 1 } ``` |  Information about the refund method. **Example** ``` {   "pickupReturn": {     "logisticPointId": 1   } } ``` |  Information about the refund. **Example** ``` {   "externalReturnId": "example",   "orderId": 0,   "items": [     {       "offerId": "example",       "count": 1,       "reasonType": "BAD_QUALITY",       "subreasonType": "USER_DID_NOT_LIKE",       "comment": "example",       "pictures": [         "example"       ]     }   ],   "customer": {     "firstName": "example",     "lastName": "example",     "middleName": "example",     "phone": "example"   },   "returnOption": {     "pickupReturn": {       "logisticPointId": 1     }   } } ``` |

### Responses

### 200 OK

Information about the created refund.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "id": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  The refund ID. |  Information about the created refund. **Example** ``` {   "id": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "id": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Cancellation of the refund

`POST https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/returns/cancel`

**The method is available for the [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas) model.**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Cancels the refund.

This can only be done before acceptance at the pick-up point (`"shipmentStatus": "CREATED"`).

Возврат отменяется не мгновенно

Cancellation of the refund is applied within a few minutes and only if the operation is completed successfully. [How to check the operation status](https://yandex.ru/dev/market/partner-api/doc/en/reference/operations/getOperations)

Используйте этот метод в подобных ситуациях

You have created a refund in which you specified 3 items. But the buyer changed his mind and decided to return only 2. Cancel the refund and create a new one.

| **⚙️ Limit:** 5 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/returns/cancel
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
  "returnId": 0
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *returnId* | **Type**: integer  The refund ID. |

### Responses

### 200 OK

Information about the refund cancellation operation.

Ответ `200` не значит, что возврат отменен

If the request is successful, it will happen after a while. [How to check the operation status](https://yandex.ru/dev/market/partner-api/doc/en/reference/operations/getOperations)

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "operation": {
      "id": "example",
      "type": "ORDER_RECIPIENT_UPDATE"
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
  | *result* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *operation* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: string  ID of the operation.  *Min length:* `1`  *Max length:* `1000`  *Example:* `example` | | *type* | **Type**: string  Type of operation:  - `ORDER_RECIPIENT_UPDATE` — changing the recipient's data. - `ORDER_DELIVERY_INTERVAL_UPDATE` — changing the delivery date interval. - `ORDER_STATUS_UPDATE` — updating the order status to cancel it. - `RETURN_CANCELLATION` — cancellation of the refund. *Enum:* `ORDER_RECIPIENT_UPDATE`, `ORDER_DELIVERY_INTERVAL_UPDATE`, `ORDER_STATUS_UPDATE`, `RETURN_CANCELLATION` |  Information about the operation. **Example** ``` {   "id": "example",   "type": "ORDER_RECIPIENT_UPDATE" } ``` |  Information about the refund cancellation operation. **Example** ``` {   "operation": {     "id": "example",     "type": "ORDER_RECIPIENT_UPDATE"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "operation": {
        "id": "example",
        "type": "ORDER_RECIPIENT_UPDATE"
      }
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

