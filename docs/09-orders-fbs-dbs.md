# Orders (FBS/DBS)

Yandex Market Partner API — Orders (FBS/DBS). 33 method(s).

- POST `https://api.partner.market.yandex.ru/v1/businesses/{businessId}/orders` — Information about orders in the cabinet
- PUT `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/boxes` — Order preparation
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/external-id` — Transmitting an external order ID
- PUT `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/status` — Changing the status of an order
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/status-update` — Changing the statuses of multiple orders
- PUT `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/identifiers` — Transfer of unit marking codes
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/identifiers/status` — Marking code verification statuses
- PUT `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/verifyEac` — Sending the confirmation code
- PUT `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/items` — Removing items from an order or reducing their number
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/track` — Sending the parcel's track number
- PUT `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/date` — Changing the order delivery date
- PUT `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/storage-limit` — Order retention period extension
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/buyer` — Information about the buyer — an individual
- PUT `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/cancellation/accept` — Cancellation of the order by the buyer
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/deliverDigitalGoods` — Transfer of digital goods keys
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/business-buyer` — Information about the buyer — a legal entity
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/documents` — Information about documents
- POST `https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/orders/create` — Creating an order
- POST `https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/orders/update` — Changing the order
- POST `https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/orders/update-options` — Getting time intervals for order changes
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/orders/transfer` — Transferring orders to the next shipment
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/shipments/{shipmentId}/boxes/{boxId}/label` — Ready‑made label-sticker for the box in the order
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/labels` — Ready‑made labels-stickers for all boxes in one order
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/labels/data` — Data for self-label production
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/orders/info` — Getting information about the ability to print labels
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/returns/{returnId}` — Information about non-purchase or refund
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/returns/{returnId}/application` — Receiving a refund request
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/returns/{returnId}/decision/{itemId}/image/{imageHash}` — Receiving photos of items in a refund
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/returns/{returnId}/decision/submit` — Transfer of the refund decision
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/stats/orders` — Detailed information on orders
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}` — Information about a single order in the store
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders` — Information about orders in the store
- PUT `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/shipments/{shipmentId}/boxes` — Transfer of the number of cargo places in the order

---

## Information about orders in the cabinet

`POST https://api.partner.market.yandex.ru/v1/businesses/{businessId}/orders`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns information about orders in the merchant profile. The query can be used to track orders and their statuses.

Вы также можете настроить API-уведомления

Yandex.Market will send you [request](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/reference/sendNotification) when a new order appears or its status changes. And full information can be obtained using this method.

[How to work with notifications](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/)

Filtering by parameters is available:

- the date of the order.
- date and time of the order update;
- date of shipment;
- order statuses (`statuses`);
- stages of processing or reasons for cancellation (`substatuses`);
- campaign IDs;
- order IDs;
- external order IDs;
- the type of order (real or test);
- placement models;
- the availability of requests from customers to cancel the order.

Maximum date range per request — 30 days (passed in the parameters `fromDate` and `toDate`). If they are not transmitted, the information for the last 30 days is returned.

The results are returned page by page. To navigate, use the parameters `pageToken` and `limit`.

You can get more detailed information about the buyer and his phone number by requesting [GET v2/campaigns/{campaignId}/orders/{orderId}/buyer](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getOrderBuyerInfo).

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/businesses/{businessId}/orders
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
| *limit* | **Type**: integer  The number of values per page.    If the parameter value exceeds the maximum allowed value, it will be reduced to the maximum.  *Default:* `50`  *Min value:* `1`  *Max value:* `50` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "orderIds": [
    0
  ],
  "externalOrderIds": [
    "example"
  ],
  "programTypes": [
    "FBY"
  ],
  "campaignIds": [
    1
  ],
  "statuses": [
    "PLACING"
  ],
  "substatuses": [
    "RESERVATION_EXPIRED"
  ],
  "dates": {
    "creationDateFrom": "2025-01-01",
    "creationDateTo": "2025-01-01",
    "shipmentDateFrom": "2025-01-01",
    "shipmentDateTo": "2025-01-01",
    "updateDateFrom": "2025-01-01T00:00:00Z",
    "updateDateTo": "2025-01-01T00:00:00Z"
  },
  "fake": true,
  "waitingForCancellationApprove": true,
  "sourcePlatforms": [
    "MARKET"
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignIds* | **Type**: integer[] | null  IDs of store campaigns.  *Min items:* `1`  *Max items:* `50`  *Unique items:* `true` **Example** ``` [   1 ] ``` |
| *dates* | **Type**: object |  |  | | --- | --- | | *creationDateFrom* | **Type**: string<date>  The starting date for filtering orders by checkout date.  Date format: `YYYY-MM-DD`.  Between the start and end date (parameter `creationDateTo`) should be no more than 30 days old.  Default value: 30 days ago from the current date.  The start date is included in the interval for filtering.  *Example:* `2025-01-01` | | *creationDateTo* | **Type**: string<date>  The end date for filtering orders by checkout date.  Date format: `YYYY-MM-DD`.  Between the initial (parameter `creationDateFrom`) and the end date should be no more than 30 days.  Default value: current date.  If the time interval between `creationDateTo` and `creationDateFrom` less than a day, then `creationDateTo` equal to `creationDateFrom` + a day.  The end date is not included in the filtering interval.  *Example:* `2025-01-01` | | *shipmentDateFrom* | **Type**: string<date>  The starting date for filtering orders by the date of shipment to the delivery service (parameter `shipmentDate`).  Date format: `YYYY-MM-DD`.  Between the start and end date (parameter `shipmentDateTo`) should be no more than 30 days old.  The start date is included in the interval for filtering.  *Example:* `2025-01-01` | | *shipmentDateTo* | **Type**: string<date>  The end date for filtering orders by the date of shipment to the delivery service (parameter `shipmentDate`).  Date format: `YYYY-MM-DD`.  Between the initial (parameter `shipmentDateFrom`) and the end date should be no more than 30 days.  If the time interval between `shipmentDateTo` and `shipmentDateFrom` less than a day, then `shipmentDateTo` equal to `shipmentDateFrom` + a day.  The end date is not included in the filtering interval.  *Example:* `2025-01-01` | | *updateDateFrom* | **Type**: string<date-time>  The initial date of the order update (ISO 8601).  *Example:* `2025-01-01T00:00:00Z` | | *updateDateTo* | **Type**: string<date-time>  The end date of the order update (ISO 8601).  *Example:* `2025-01-01T00:00:00Z` |  Filter by order dates. **Example** ``` {   "creationDateFrom": "2025-01-01",   "creationDateTo": "2025-01-01",   "shipmentDateFrom": "2025-01-01",   "shipmentDateTo": "2025-01-01",   "updateDateFrom": "2025-01-01T00:00:00Z",   "updateDateTo": "2025-01-01T00:00:00Z" } ``` |
| *externalOrderIds* | **Type**: string[] | null  External order IDs.  *Min items:* `1`  *Max items:* `50`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *fake* | **Type**: boolean  Order type:   - `false` — the real customer's order. - `true` — [test order](https://yandex.ru/dev/market/partner-api/doc/en/concepts/sandbox) Yandex. Market. |
| *orderIds* | **Type**: integer[] | null  Order IDs.  *Min items:* `1`  *Max items:* `50`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *programTypes* | **Type**: string[] | null  Models of the store's operation on the Market.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "FBY" ] ``` |
| *sourcePlatforms* | **Type**: string[] | null  Platforms are sources of orders.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "MARKET" ] ``` |
| *statuses* | **Type**: string[] | null  Order statuses.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "PLACING" ] ``` |
| *substatuses* | **Type**: string[] | null  Stages of processing or reasons for canceling orders.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "RESERVATION_EXPIRED" ] ``` |
| *waitingForCancellationApprove* | **Type**: boolean  **For the model only DBS**  A filter for receiving orders that have cancellation requests.  With the value `true` only those orders that are in the status are returned. `DELIVERY` or `PICKUP`, and the users decided to cancel them. |

### Responses

### 200 OK

The list of orders in the cabinet.

#### Body

application/json

```
{
  "orders": [
    {
      "orderId": 0,
      "campaignId": 1,
      "programType": "FBY",
      "externalOrderId": "example",
      "status": "PLACING",
      "substatus": "RESERVATION_EXPIRED",
      "creationDate": "2020-02-02T14:30:30+03:00",
      "updateDate": "2020-02-02T14:30:30+03:00",
      "paymentType": "PREPAID",
      "paymentMethod": "CASH_ON_DELIVERY",
      "fake": true,
      "items": [
        {
          "id": 0,
          "offerId": "example",
          "offerName": "example",
          "count": 0,
          "prices": {},
          "instances": [
            null
          ],
          "requiredInstanceTypes": [
            null
          ],
          "tags": [
            null
          ]
        }
      ],
      "prices": {
        "payment": {
          "value": 0.5,
          "currencyId": "RUR"
        },
        "subsidy": {
          "value": 0.5,
          "currencyId": "RUR"
        },
        "cashback": {
          "value": 0.5,
          "currencyId": "RUR"
        },
        "delivery": {
          "payment": {},
          "subsidy": {},
          "vat": "NO_VAT"
        }
      },
      "delivery": {
        "type": "DELIVERY",
        "serviceName": "example",
        "deliveryServiceId": 0,
        "warehouseId": "example",
        "deliveryPartnerType": "SHOP",
        "dispatchType": "UNKNOWN",
        "dates": {
          "fromDate": "2025-01-01",
          "toDate": "2025-01-01",
          "fromTime": "12:00:00",
          "toTime": "12:00:00",
          "realDeliveryDate": "2025-01-01"
        },
        "shipment": {
          "id": 0,
          "shipmentDate": "2025-01-01",
          "shipmentTime": "12:00:00"
        },
        "courier": {
          "address": {},
          "region": {}
        },
        "pickup": {
          "address": {},
          "region": {},
          "logisticPointId": 1,
          "outletCode": "example",
          "outletStorageLimitDate": "2025-01-01"
        },
        "transfer": {
          "courier": {},
          "eac": {}
        },
        "boxesLayout": [
          {}
        ],
        "tracks": [
          {}
        ],
        "estimated": true,
        "receiveBarcode": "example",
        "receiveCode": "example"
      },
      "services": {
        "liftType": "NOT_NEEDED"
      },
      "buyerType": "PERSON",
      "notes": "example",
      "cancelRequested": true,
      "sourcePlatform": "MARKET"
    }
  ],
  "paging": {
    "nextPageToken": "example"
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *orders* | **Type**: object[] |  |  | | --- | --- | | *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` | | *creationDate* | **Type**: string<date-time>  The date and time of the order.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2020-02-02T14:30:30+03:00` | | *delivery* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *dates* | **Type**: object |  |  | | --- | --- | | *fromDate* | **Type**: string<date>  The nearest delivery date.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *fromTime* | **Type**: string<time>  The beginning of the delivery time interval.  It is passed only with the parameter `type=DELIVERY`.  Time format: 24-hour, `HH:MM`. Instead of `mm` always specify `00` (exception — `23:59`).  Minimum value: `00:00`.  *Example:* `12:00:00` | | *realDeliveryDate* | **Type**: string<date>  The date when the product is delivered to the pick-up point (in case of pickup) or to the buyer (if the order is delivered by a courier).  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *toDate* | **Type**: string<date>  The latest delivery date.  If `toDate` omitted, the date in the parameter is considered `fromDate`.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *toTime* | **Type**: string<time>  The end of the delivery time interval.  It is passed only with the parameter `type=DELIVERY`.  Time format: 24-hour, `HH:MM`. Instead of `mm` always specify `00` (exception — `23:59`).  Maximum value: `23:59`.  *Example:* `12:00:00` |  The range of delivery dates. **Example** ``` {   "fromDate": "2025-01-01",   "toDate": "2025-01-01",   "fromTime": "12:00:00",   "toTime": "12:00:00",   "realDeliveryDate": "2025-01-01" } ``` | | *deliveryPartnerType* | **Type**: string  Type of cooperation with the delivery service within a specific order:   - `SHOP` — The store works with the delivery service directly or delivers orders independently. - `YANDEX_MARKET` — The store works with a delivery service through the Market. - `UNKNOWN` — unknown type.   *Enum:* `SHOP`, `YANDEX_MARKET`, `UNKNOWN` | | *deliveryServiceId* | **Type**: integer  The delivery service ID. | | *serviceName* | **Type**: string  The name of the delivery service.  *Example:* `example` | | *type* | **Type**: string  Order delivery method:   - `DELIVERY` — courier delivery. - `PICKUP` — pickup. - `POST` — mail. - `DIGITAL` — for digital goods. - `UNKNOWN` — unknown type.   *Enum:* `DELIVERY`, `PICKUP`, `POST`, `DIGITAL`, `UNKNOWN` | | *boxesLayout* | **Type**: object[] |  |  | | --- | --- | | *barcode* | **Type**: string  ID of the cargo space in the store's system.  *Example:* `example` | | *boxId* | **Type**: integer  The ID of the box. | | *items* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: integer  The product ID in the order.  Parameter `id` in `items`. | | *fullCount* | **Type**: integer  The number of items in a box.  *Min value:* `1` | | *instances* | **Type**: object[] |  |  | | --- | --- | | *cis* | **Type**: string  Identification code product units in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers of the Yandex Go Market).  Не экранируйте косую черту в коде символа-разделителя `\u001d`  ✅ `01030410947874432155Qbag!\u001d93Zjqw`  ❌ `01030410947874432155Qbag!\\u001d93Zjqw`  Escape slashes and quotation marks in other places according to the JSON rules.: `\\` and `\"`  *Example:* `example` | | *countryCode* | **Type**: string  The country of manufacture is in the ISO 3166-1 alpha-2 format. [How to get](https://yandex.ru/dev/market/partner-api/doc/en/reference/regions/getRegionsCodes)  *Min length:* `2`  *Max length:* `2`  *Pattern:* `^[A-Z]{2}$`  *Example:* `RU` | | *gtd* | **Type**: string  Cargo customs declaration.  It is a string of three numbers separated by a slash: XXXXXXXXXX/XXXXXXXX/XXXXXXXX.  The first part — the code of the customs office that registered the declaration for imported goods. Further — date and number of the declaration.  *Example:* `example` | | *rnpt* | **Type**: string  The registration number of the product batch.  It is a string of four numbers separated by slashes: XXXXXXXXXX/XXXXXXXX/XXXXXXXX/XXX.  The first part — the code of the customs office that registered the declaration for the shipment. Further — the date, number of the declaration and the number of the marked product in the declaration.  *Example:* `example` | | *uin* | **Type**: string  The unique identification number of the jewelry.  It is a 16-digit number.  *Example:* `example` |  Transmitted marking codes.  *Min items:* `1` **Example** ``` [   {     "cis": "example",     "uin": "example",     "rnpt": "example",     "gtd": "example",     "countryCode": "RU"   } ] ``` | | *partialCount* | **Type**: object |  |  | | --- | --- | | *current* | **Type**: integer  The part number, starting from 1.  *Min value:* `1` | | *total* | **Type**: integer  The total number of parts the product is divided into.  *Min value:* `2` |  Information about the part of the product in the box. **Example** ``` {   "current": 1,   "total": 2 } ``` |  The list of products in the box.  If there is a part of a large product in the box, there can be only one item in the list.  *Min items:* `1` **Example** ``` [   {     "id": 0,     "fullCount": 1,     "partialCount": {       "current": 1,       "total": 2     },     "instances": [       {         "cis": "example",         "uin": "example",         "rnpt": "example",         "gtd": "example",         "countryCode": "RU"       }     ]   } ] ``` |  The layout of goods in boxes.  *Min items:* `1` **Example** ``` [   {     "items": [       {         "id": 0,         "fullCount": 1,         "partialCount": {           "current": 1,           "total": 2         },         "instances": [           {}         ]       }     ],     "boxId": 0,     "barcode": "example"   } ] ``` | | *courier* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *address* | **Type**: object |  |  | | --- | --- | | *apartment* | **Type**: string  Apartment or office number.  *Example:* `example` | | *block* | **Type**: string  Body.  *Example:* `example` | | *city* | **Type**: string  A city or locality.  *Example:* `example` | | *country* | **Type**: string  A country.  *Example:* `example` | | *district* | **Type**: string  District.  *Example:* `example` | | *entrance* | **Type**: string  Entrance number.  *Example:* `example` | | *entryphone* | **Type**: string  The intercom code.  *Example:* `example` | | *floor* | **Type**: string  Floor.  *Example:* `example` | | *gps* | **Type**: object |  |  | | --- | --- | | *latitude* | **Type**: number  Width. | | *longitude* | **Type**: number  Longitude. |  GPS coordinates of latitude and longitude. **Example** ``` {   "latitude": 0.5,   "longitude": 0.5 } ``` | | *house* | **Type**: string  The house number.  *Example:* `example` | | *postcode* | **Type**: string  Postal code.  *Example:* `example` | | *street* | **Type**: string  Street.  *Example:* `example` | | *subway* | **Type**: string  The metro station.  *Example:* `example` |  The delivery address.  Is specified if the parameter `type` takes the value `DELIVERY`, `POST` or `PICKUP` (for the model only DBS). If `type=PICKUP`, the address of the pick-up point is returned. **Example** ``` {   "country": "example",   "postcode": "example",   "city": "example",   "district": "example",   "subway": "example",   "street": "example",   "house": "example",   "block": "example",   "entrance": "example",   "entryphone": "example",   "floor": "example",   "apartment": "example",   "gps": {     "latitude": 0.5,     "longitude": 0.5   } } ``` | | *region* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  ID of the region. | | *name* | **Type**: string  The name of the region.  *Example:* `example` | | *type* | **Type**: string  The type of region.  Possible values:   - `CITY_DISTRICT` — the area of the city. - `CITY` — a large city. - `CONTINENT` — the continent. - `COUNTRY_DISTRICT` — area. - `COUNTRY` — country. - `REGION` — region. - `REPUBLIC_AREA` — the district of the subject of the federation. - `REPUBLIC` — the subject of the Federation. - `SUBWAY_STATION` — the metro station. - `VILLAGE` — city. - `OTHER` — unknown region.   *Enum:* `OTHER`, `CONTINENT`, `REGION`, `COUNTRY`, `COUNTRY_DISTRICT`, `REPUBLIC`, `CITY`, `VILLAGE`, `CITY_DISTRICT`, `SUBWAY_STATION`, `REPUBLIC_AREA` | | *parent* | **Type**: unknown  Information about the parent region.  Parent regions are specified up to the country level.  *Example:* `null` |  The delivery region. **Example** ``` {   "id": 0,   "name": "example",   "type": "OTHER",   "parent": null } ``` |  Information about courier delivery. **Example** ``` {   "address": {     "country": "example",     "postcode": "example",     "city": "example",     "district": "example",     "subway": "example",     "street": "example",     "house": "example",     "block": "example",     "entrance": "example",     "entryphone": "example",     "floor": "example",     "apartment": "example",     "gps": {       "latitude": 0.5,       "longitude": 0.5     }   },   "region": {     "id": 0,     "name": "example",     "type": "OTHER",     "parent": null   } } ``` | | *dispatchType* | **Type**: string  Shipping method:   - `BUYER` — courier delivery to the buyer. - `MARKET_BRANDED_OUTLET` — delivery to the pick-up point of the Market. - `SHOP_OUTLET` — delivery to the store's order pick-up point. - `UNKNOWN` — unknown type.   *Enum:* `UNKNOWN`, `BUYER`, `MARKET_BRANDED_OUTLET`, `SHOP_OUTLET` | | *estimated* | **Type**: boolean  Whether the delivery date is approximate. | | *pickup* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *address* | **Type**: object |  |  | | --- | --- | | *apartment* | **Type**: string  Apartment or office number.  *Example:* `example` | | *block* | **Type**: string  Body.  *Example:* `example` | | *city* | **Type**: string  A city or locality.  *Example:* `example` | | *country* | **Type**: string  A country.  *Example:* `example` | | *district* | **Type**: string  District.  *Example:* `example` | | *entrance* | **Type**: string  Entrance number.  *Example:* `example` | | *entryphone* | **Type**: string  The intercom code.  *Example:* `example` | | *floor* | **Type**: string  Floor.  *Example:* `example` | | *gps* | **Type**: object |  |  | | --- | --- | | *latitude* | **Type**: number  Width. | | *longitude* | **Type**: number  Longitude. |  GPS coordinates of latitude and longitude. **Example** ``` {   "latitude": 0.5,   "longitude": 0.5 } ``` | | *house* | **Type**: string  The house number.  *Example:* `example` | | *postcode* | **Type**: string  Postal code.  *Example:* `example` | | *street* | **Type**: string  Street.  *Example:* `example` | | *subway* | **Type**: string  The metro station.  *Example:* `example` |  The delivery address.  Is specified if the parameter `type` takes the value `DELIVERY`, `POST` or `PICKUP` (for the model only DBS). If `type=PICKUP`, the address of the pick-up point is returned. **Example** ``` {   "country": "example",   "postcode": "example",   "city": "example",   "district": "example",   "subway": "example",   "street": "example",   "house": "example",   "block": "example",   "entrance": "example",   "entryphone": "example",   "floor": "example",   "apartment": "example",   "gps": {     "latitude": 0.5,     "longitude": 0.5   } } ``` | | *logisticPointId* | **Type**: integer  ID of the pick-up point.  It can be found using the method [POST v1/businesses/{businessId}/logistics-points](https://yandex.ru/dev/market/partner-api/doc/en/reference/logistic-points/getLogisticPoints).  *Min value:* `1` | | *outletCode* | **Type**: string  The pick-up point ID assigned by the store.  *Example:* `example` | | *outletStorageLimitDate* | **Type**: string<date>  The date until which the order will be stored at the pick-up point. Returned when the order status changes to `PICKUP`.  You can change the date once using the method [PUT v2/campaigns/{campaignId}/orders/{orderId}/delivery/storage-limit](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateOrderStorageLimit).  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *region* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  ID of the region. | | *name* | **Type**: string  The name of the region.  *Example:* `example` | | *type* | **Type**: string  The type of region.  Possible values:   - `CITY_DISTRICT` — the area of the city. - `CITY` — a large city. - `CONTINENT` — the continent. - `COUNTRY_DISTRICT` — area. - `COUNTRY` — country. - `REGION` — region. - `REPUBLIC_AREA` — the district of the subject of the federation. - `REPUBLIC` — the subject of the Federation. - `SUBWAY_STATION` — the metro station. - `VILLAGE` — city. - `OTHER` — unknown region.   *Enum:* `OTHER`, `CONTINENT`, `REGION`, `COUNTRY`, `COUNTRY_DISTRICT`, `REPUBLIC`, `CITY`, `VILLAGE`, `CITY_DISTRICT`, `SUBWAY_STATION`, `REPUBLIC_AREA` | | *parent* | **Type**: unknown  Information about the parent region.  Parent regions are specified up to the country level.  *Example:* `null` |  The delivery region. **Example** ``` {   "id": 0,   "name": "example",   "type": "OTHER",   "parent": null } ``` |  Information about delivery to the pick-up point. **Example** ``` {   "address": {     "country": "example",     "postcode": "example",     "city": "example",     "district": "example",     "subway": "example",     "street": "example",     "house": "example",     "block": "example",     "entrance": "example",     "entryphone": "example",     "floor": "example",     "apartment": "example",     "gps": {       "latitude": 0.5,       "longitude": 0.5     }   },   "region": {     "id": 0,     "name": "example",     "type": "OTHER",     "parent": null   },   "logisticPointId": 1,   "outletCode": "example",   "outletStorageLimitDate": "2025-01-01" } ``` | | *receiveBarcode* | **Type**: string  **Only for the LaaS model**  Barcode of receipt of the order for the PVZ.  *Example:* `example` | | *receiveCode* | **Type**: string  **Only for the LaaS model**  The order receipt code for the PVZ.  *Example:* `example` | | *shipment* | **Type**: object |  |  | | --- | --- | | *shipmentDate* | **Type**: string<date>  Date of shipment.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *id* | **Type**: integer | null  Shipment ID. | | *shipmentTime* | **Type**: string<time> | null  Shipping time.  *Example:* `12:00:00` |  Information about the shipment of the order. **Example** ``` {   "id": 0,   "shipmentDate": "2025-01-01",   "shipmentTime": "12:00:00" } ``` | | *tracks* | **Type**: object[] |  |  | | --- | --- | | *deliveryServiceId* | **Type**: integer  The delivery service ID. Information about the delivery service can be obtained by requesting [GET delivery/services](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getDeliveryServices). | | *trackCode* | **Type**: string  The parcel's track number.  *Example:* `example` |  Information for tracking the parcel.  *Min items:* `1` **Example** ``` [   {     "trackCode": "example",     "deliveryServiceId": 0   } ] ``` | | *transfer* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *courier* | **Type**: object |  |  | | --- | --- | | *fullName* | **Type**: string  Full name.  *Example:* `example` | | *phone* | **Type**: string  Phone number.  *Example:* `example` | | *phoneExtension* | **Type**: string  The extension phone number.  *Example:* `example` | | *vehicleDescription* | **Type**: string  Description of the vehicle. For example, the model and color.  *Example:* `example` | | *vehicleNumber* | **Type**: string  Vehicle number.  *Example:* `example` |  Information about the courier. **Example** ``` {   "fullName": "example",   "phone": "example",   "phoneExtension": "example",   "vehicleNumber": "example",   "vehicleDescription": "example" } ``` | | *eac* | **Type**: object |  |  | | --- | --- | | *eacType* | **Type**: string  The type of the EAPP confirmation code:   - `MERCHANT_TO_COURIER` (temporarily non-refundable) — the seller transmits the code to the courier to receive a non-purchase. - `COURIER_TO_MERCHANT` — The courier transmits the code to the seller to receive the order. - `CHECKING_BY_MERCHANT` — the seller checks the code on his side.   *Enum:* `MERCHANT_TO_COURIER`, `COURIER_TO_MERCHANT`, `CHECKING_BY_MERCHANT` | | *eacCode* | **Type**: string  EAPP confirmation code (for type `MERCHANT_TO_COURIER`).  *Example:* `example` |  Information about the confirmation code. **Example** ``` {   "eacType": "MERCHANT_TO_COURIER",   "eacCode": "example" } ``` |  Information about the courier and the confirmation code. **Example** ``` {   "courier": {     "fullName": "example",     "phone": "example",     "phoneExtension": "example",     "vehicleNumber": "example",     "vehicleDescription": "example"   },   "eac": {     "eacType": "MERCHANT_TO_COURIER",     "eacCode": "example"   } } ``` | | *warehouseId* | **Type**: string  The ID of the warehouse in the store's system that the order was placed for.  *Example:* `example` |  Order delivery information. **Example** ``` {   "type": "DELIVERY",   "serviceName": "example",   "deliveryServiceId": 0,   "warehouseId": "example",   "deliveryPartnerType": "SHOP",   "dispatchType": "UNKNOWN",   "dates": {     "fromDate": "2025-01-01",     "toDate": "2025-01-01",     "fromTime": "12:00:00",     "toTime": "12:00:00",     "realDeliveryDate": "2025-01-01"   },   "shipment": {     "id": 0,     "shipmentDate": "2025-01-01",     "shipmentTime": "12:00:00"   },   "courier": {     "address": {       "country": "example",       "postcode": "example",       "city": "example",       "district": "example",       "subway": "example",       "street": "example",       "house": "example",       "block": "example",       "entrance": "example",       "entryphone": "example",       "floor": "example",       "apartment": "example",       "gps": {         "latitude": 0.5,         "longitude": 0.5       }     },     "region": {       "id": 0,       "name": "example",       "type": "OTHER",       "parent": null     }   },   "pickup": {     "address": {       "country": "example",       "postcode": "example",       "city": "example",       "district": "example",       "subway": "example",       "street": "example",       "house": "example",       "block": "example",       "entrance": "example",       "entryphone": "example",       "floor": "example",       "apartment": "example",       "gps": {         "latitude": 0.5,         "longitude": 0.5       }     },     "region": {       "id": 0,       "name": "example",       "type": "OTHER",       "parent": null     },     "logisticPointId": 1,     "outletCode": "example",     "outletStorageLimitDate": "2025-01-01"   },   "transfer": {     "courier": {       "fullName": "example",       "phone": "example",       "phoneExtension": "example",       "vehicleNumber": "example",       "vehicleDescription": "example"     },     "eac": {       "eacType": "MERCHANT_TO_COURIER",       "eacCode": "example"     }   },   "boxesLayout": [     {       "items": [         {           "id": 0,           "fullCount": 1,           "partialCount": {},           "instances": [             null           ]         }       ],       "boxId": 0,       "barcode": "example"     }   ],   "tracks": [     {       "trackCode": "example",       "deliveryServiceId": 0     }   ],   "estimated": true,   "receiveBarcode": "example",   "receiveCode": "example" } ``` | | *fake* | **Type**: boolean  Order type:   - `false` — the real customer's order. - `true` — [test order](https://yandex.ru/dev/market/partner-api/doc/en/concepts/sandbox) Yandex. Market. | | *items* | **Type**: object[] |  |  | | --- | --- | | *count* | **Type**: integer  The number of product units. | | *id* | **Type**: integer  The product ID in the order.  Allows you to identify the product within the order. | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *offerName* | **Type**: string  Product name.  *Example:* `example` | | *instances* | **Type**: object[] |  |  | | --- | --- | | *cis* | **Type**: string  The unit identification code in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) without a cryptotail or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers of the Yandex Go Market).  *Example:* `example` | | *cisFull* | **Type**: string  The unit identification code in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) with a cryptotail.  *Example:* `example` | | *countryCode* | **Type**: string  The country of manufacture is in the ISO 3166-1 alpha-2 format. [How to get](https://yandex.ru/dev/market/partner-api/doc/en/reference/regions/getRegionsCodes)  *Min length:* `2`  *Max length:* `2`  *Pattern:* `^[A-Z]{2}$`  *Example:* `RU` | | *gtd* | **Type**: string  Cargo customs declaration.  It is a string of three numbers separated by a slash: XXXXXXXXXX/XXXXXXXX/XXXXXXXX.  The first part — the code of the customs office that registered the declaration for imported goods. Further — date and number of the declaration.  *Example:* `example` | | *rnpt* | **Type**: string  The registration number of the product batch.  It is a string of four numbers separated by slashes: XXXXXXXXXX/XXXXXXXX/XXXXXXXX/XXX.  The first part — the code of the customs office that registered the declaration for the shipment. Further — the date, number of the declaration and the number of the marked product in the declaration.  *Example:* `example` | | *uin* | **Type**: string  Jewelry's UIN (16-digit code) The manufacturer receives a WIN when he registers the product in the control system for the turnover of precious metals and stones. — GIIS DMDK.  *Example:* `example` |  Information about the labeling of product units.  The tagging data passed in the request is returned:   - For DBS — [PUT v2/campaigns/{campaignId}/orders/{orderId}/identifiers](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/provideOrderItemIdentifiers) or [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/setOrderBoxLayout). - For FBS and EXPRESS — [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/setOrderBoxLayout).   For FBY The marking codes transmitted during delivery are returned.  If the store has not sent the codes for this order yet, `instances` absent.  *Min items:* `1` **Example** ``` [   {     "cis": "example",     "cisFull": "example",     "uin": "example",     "rnpt": "example",     "gtd": "example",     "countryCode": "RU"   } ] ``` | | *prices* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *cashback* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:   - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum.   *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` | | *payment* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:   - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum.   *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` | | *subsidy* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:   - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum.   *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` | | *vat* | **Type**: string  VAT on the product or delivery:   - `NO_VAT` — VAT is not charged, it is used only for certain types of services. - `VAT_0` — VAT is 0%. For example, it is used when selling goods exported in the customs procedure of export, or when providing services for the international transportation of goods. - `VAT_10` — 10% VAT. For example, it is used in the sale of certain food and medical products. - `VAT_10_110` — VAT 10/110. 10% VAT, applicable only for prepayment. - `VAT_20` — VAT 20%. Basic VAT from 2019 to January 1, 2026. - `VAT_20_120` — VAT 20/120. VAT is 20%, applicable only for prepayment. - `VAT_18` — VAT 18%. Basic VAT until 2019. - `VAT_18_118` — VAT 18/118. VAT was used until January 1, 2019 for prepayment. - `VAT_12` — VAT is 12%. It is used only in Uzbekistan. - `VAT_05` — VAT is 5%. VAT for the simplified taxation system (USN). - `VAT_07` — VAT is 7%. VAT for the simplified taxation system (USN). - `VAT_22` — VAT is 22%. Basic VAT starting from January 1, 2026. - `UNKNOWN_VALUE` — unknown type.   *Enum:* `NO_VAT`, `VAT_0`, `VAT_10`, `VAT_10_110`, `VAT_20`, `VAT_20_120`, `VAT_18`, `VAT_18_118`, `VAT_12`, `VAT_05`, `VAT_07`, `VAT_22`, `UNKNOWN_VALUE` |  Information about payments and rewards.  Как рассчитывается стоимость всех единиц товара и вознаграждение продавцу  - The cost of all units of the product consists of the parameters `payment` and `cashback`. - The total amount of rewards to the seller is returned in the parameter `subsidy`. - Meaning `payment`, `cashback` and `subsidy` it may differ from the price in the catalog, because information about the store's promotions is not returned. - If there are several items in the order, the total value is returned in the parameters. - All amounts are indicated in the store's currency. **Example** ``` {   "payment": {     "value": 0.5,     "currencyId": "RUR"   },   "subsidy": {     "value": 0.5,     "currencyId": "RUR"   },   "cashback": {     "value": 0.5,     "currencyId": "RUR"   },   "vat": "NO_VAT" } ``` | | *requiredInstanceTypes* | **Type**: string[] | null  A list of required product markings.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "CIS" ] ``` | | *tags* | **Type**: string[] | null  Product attributes.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "ULTIMA" ] ``` |  The list of products in the order. **Example** ``` [   {     "id": 0,     "offerId": "example",     "offerName": "example",     "count": 0,     "prices": {       "payment": {         "value": 0.5,         "currencyId": "RUR"       },       "subsidy": {         "value": 0.5,         "currencyId": "RUR"       },       "cashback": {         "value": 0.5,         "currencyId": "RUR"       },       "vat": "NO_VAT"     },     "instances": [       {         "cis": "example",         "cisFull": "example",         "uin": "example",         "rnpt": "example",         "gtd": "example",         "countryCode": "RU"       }     ],     "requiredInstanceTypes": [       "CIS"     ],     "tags": [       "ULTIMA"     ]   } ] ``` | | *orderId* | **Type**: integer  The order ID. | | *paymentMethod* | **Type**: string  Order payment method:   - Values if payment is selected at checkout (`"paymentType": "PREPAID"`):    - `YANDEX` — by bank card.   - `APPLE_PAY` — Apple Pay (not in use).   - `GOOGLE_PAY` — Google Pay (not in use).   - `CREDIT` — on credit.   - `TINKOFF_CREDIT` — on credit from Tinkoff Bank.   - `TINKOFF_INSTALLMENTS` — installments at Tinkoff Bank.   - `EXTERNAL_CERTIFICATE` — with a gift certificate (for example, from the Sberbank Online application).   - `SBP` — through the fast payment system.   - `B2B_ACCOUNT_PREPAYMENT` — The organization pays for the order.   - `MICROCREDIT` - Split based on MCC (Micro-credit company). - Values if payment is selected upon receipt of the order (`"paymentType": "POSTPAID"`):    - `CARD_ON_DELIVERY` — by bank card.   - `BOUND_CARD_ON_DELIVERY` — with a linked bank card upon receipt.   - `BNPL_BANK_ON_DELIVERY` — super Split.   - `BNPL_ON_DELIVERY` — Split.   - `BNPL_TBYB` - Payment after delivery based on Split.   - `CASH_ON_DELIVERY` — in cash.   - `B2B_ACCOUNT_POSTPAYMENT` — the order is paid for by the organization after delivery. - `UNKNOWN` — unknown type.   Default value: `CASH_ON_DELIVERY`.  *Enum:* `CASH_ON_DELIVERY`, `CARD_ON_DELIVERY`, `BOUND_CARD_ON_DELIVERY`, `BNPL_BANK_ON_DELIVERY`, `BNPL_ON_DELIVERY`, `YANDEX`, `APPLE_PAY`, `EXTERNAL_CERTIFICATE`, `CREDIT`, `GOOGLE_PAY`, `TINKOFF_CREDIT`, `SBP`, `TINKOFF_INSTALLMENTS`, `B2B_ACCOUNT_PREPAYMENT`, `B2B_ACCOUNT_POSTPAYMENT`, `MICROCREDIT`, `BNPL_TBYB`, `UNKNOWN` | | *paymentType* | **Type**: string  Order payment type:   - `PREPAID` — payment at checkout. - `POSTPAID` — payment is made upon receipt of the order. - `UNKNOWN` — unknown type.   If this parameter is omitted, the order will be paid upon receipt.  *Enum:* `PREPAID`, `POSTPAID`, `UNKNOWN` | | *status* | **Type**: string  Order status:   - `PLACING` — It is being processed and is being prepared for reservation. - `RESERVED` — reserved, but under-issued (only for LaaS). - `UNPAID` — issued, but not yet paid (if payment is selected at checkout). - `PROCESSING` — it is under processing. - `DELIVERY` — transferred to the delivery service. - `PICKUP` — delivered to the pick-up point. - `DELIVERED` — received by the buyer. - `CANCELLED` — cancelled. - `PENDING` — awaiting processing by the seller. - `PARTIALLY_RETURNED` — partially returned. - `RETURNED` — returned in full. - `UNKNOWN` — unknown status.   Other values may also be returned. You don't need to process them.  *Enum:* `PLACING`, `RESERVED`, `UNPAID`, `PROCESSING`, `DELIVERY`, `PICKUP`, `DELIVERED`, `CANCELLED`, `PENDING`, `PARTIALLY_RETURNED`, `RETURNED`, `UNKNOWN` | | *substatus* | **Type**: string  Order processing stage (status `PROCESSING`) or the reason for the cancellation of the order (status `CANCELLED`).   - Order values in the status `PROCESSING`:    - `STARTED` — The order has been confirmed, and it can be processed.   - `READY_TO_SHIP` — the order is assembled and ready for shipment. - Order values in the status `CANCELLED`:    - `RESERVATION_EXPIRED` — The customer did not complete the reserved order within 10 minutes.   - `USER_NOT_PAID` — the buyer did not pay for the order (for the type of payment `PREPAID`) for 30 minutes.   - `USER_UNREACHABLE` — couldn't contact the buyer. To cancel with this reason, the following conditions must be met:      - at least 3 calls from 8 to 21 in the buyer's time zone;     - the break between the first and third calls is at least 90 minutes;     - the connection is no shorter than 5 seconds. If at least one of these conditions is not met (except when the number is unavailable), you will not be able to cancel the order. A response with the error code 400 will be returned.   - `USER_CHANGED_MIND` — the customer cancelled the order for personal reasons.   - `USER_REFUSED_DELIVERY` — the buyer was not satisfied with the terms of delivery.   - `USER_REFUSED_PRODUCT` — the product did not fit the buyer.   - `SHOP_FAILED` — the store cannot complete the order.   - `USER_REFUSED_QUALITY` — the buyer was not satisfied with the quality of the product.   - `USER_IDENTIFICATION_MISMATCH` — The buyer's identification document does not match the data in the order.   - `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED` — It was canceled because there was no band.   - `REPLACING_ORDER` — the buyer decided to replace the product with another one on his own initiative.   - `PROCESSING_EXPIRED` — the value is no longer used.   - `PICKUP_EXPIRED` — The shelf life of the order at the pick-up point has expired.   - `TOO_MANY_DELIVERY_DATE_CHANGES` — the order has been postponed too many times.   - `TOO_LONG_DELIVERY` — The order is taking too long to be delivered.   - `INCORRECT_PERSONAL_DATA` — For an order from abroad, the recipient's information is incorrect, and the order will not be checked at customs. - `TECHNICAL_ERROR` — a technical error on the Market's side. Contact support.   Other values may also be returned. You don't need to process them.  *Enum:* `RESERVATION_EXPIRED`, `USER_NOT_PAID`, `USER_UNREACHABLE`, `USER_CHANGED_MIND`, `USER_REFUSED_DELIVERY`, `USER_REFUSED_PRODUCT`, `SHOP_FAILED`, `USER_REFUSED_QUALITY`, `REPLACING_ORDER`, `PROCESSING_EXPIRED`, `PENDING_EXPIRED`, `SHOP_PENDING_CANCELLED`, `PENDING_CANCELLED`, `USER_FRAUD`, `RESERVATION_FAILED`, `USER_PLACED_OTHER_ORDER`, `USER_BOUGHT_CHEAPER`, `MISSING_ITEM`, `BROKEN_ITEM`, `WRONG_ITEM`, `PICKUP_EXPIRED`, `DELIVERY_PROBLEMS`, `LATE_CONTACT`, `CUSTOM`, `DELIVERY_SERVICE_FAILED`, `WAREHOUSE_FAILED_TO_SHIP`, `DELIVERY_SERVICE_UNDELIVERED`, `PREORDER`, `AWAIT_CONFIRMATION`, `STARTED`, `PACKAGING`, `READY_TO_SHIP`, `SHIPPED`, `ASYNC_PROCESSING`, `WAITING_USER_INPUT`, `WAITING_BANK_DECISION`, `BANK_REJECT_CREDIT_OFFER`, `CUSTOMER_REJECT_CREDIT_OFFER`, `CREDIT_OFFER_FAILED`, `AWAIT_DELIVERY_DATES_CONFIRMATION`, `SERVICE_FAULT`, `DELIVERY_SERVICE_RECEIVED`, `USER_RECEIVED`, `WAITING_FOR_STOCKS`, `AS_PART_OF_MULTI_ORDER`, `READY_FOR_LAST_MILE`, `LAST_MILE_STARTED`, `ANTIFRAUD`, `DELIVERY_USER_NOT_RECEIVED`, `DELIVERY_SERVICE_DELIVERED`, `DELIVERED_USER_NOT_RECEIVED`, `USER_WANTED_ANOTHER_PAYMENT_METHOD`, `USER_RECEIVED_TECHNICAL_ERROR`, `USER_FORGOT_TO_USE_BONUS`, `DELIVERY_SERVICE_NOT_RECEIVED`, `DELIVERY_SERVICE_LOST`, `SHIPPED_TO_WRONG_DELIVERY_SERVICE`, `DELIVERED_USER_RECEIVED`, `WAITING_TINKOFF_DECISION`, `COURIER_SEARCH`, `COURIER_FOUND`, `COURIER_IN_TRANSIT_TO_SENDER`, `COURIER_ARRIVED_TO_SENDER`, `COURIER_RECEIVED`, `COURIER_NOT_FOUND`, `COURIER_NOT_DELIVER_ORDER`, `COURIER_RETURNS_ORDER`, `COURIER_RETURNED_ORDER`, `WAITING_USER_DELIVERY_INPUT`, `PICKUP_SERVICE_RECEIVED`, `PICKUP_USER_RECEIVED`, `CANCELLED_COURIER_NOT_FOUND`, `COURIER_NOT_COME_FOR_ORDER`, `DELIVERY_NOT_MANAGED_REGION`, `INCOMPLETE_CONTACT_INFORMATION`, `INCOMPLETE_MULTI_ORDER`, `INAPPROPRIATE_WEIGHT_SIZE`, `TECHNICAL_ERROR`, `SORTING_CENTER_LOST`, `COURIER_SEARCH_NOT_STARTED`, `LOST`, `AWAIT_PAYMENT`, `AWAIT_LAVKA_RESERVATION`, `USER_WANTS_TO_CHANGE_ADDRESS`, `FULL_NOT_RANSOM`, `PRESCRIPTION_MISMATCH`, `DROPOFF_LOST`, `DROPOFF_CLOSED`, `DELIVERY_TO_STORE_STARTED`, `USER_WANTS_TO_CHANGE_DELIVERY_DATE`, `WRONG_ITEM_DELIVERED`, `DAMAGED_BOX`, `AWAIT_DELIVERY_DATES`, `LAST_MILE_COURIER_SEARCH`, `PICKUP_POINT_CLOSED`, `LEGAL_INFO_CHANGED`, `USER_HAS_NO_TIME_TO_PICKUP_ORDER`, `DELIVERY_CUSTOMS_ARRIVED`, `DELIVERY_CUSTOMS_CLEARED`, `FIRST_MILE_DELIVERY_SERVICE_RECEIVED`, `AWAIT_AUTO_DELIVERY_DATES`, `AWAIT_USER_PERSONAL_DATA`, `NO_PERSONAL_DATA_EXPIRED`, `CUSTOMS_PROBLEMS`, `AWAIT_CASHIER`, `WAITING_POSTPAID_BUDGET_RESERVATION`, `AWAIT_SERVICEABLE_CONFIRMATION`, `POSTPAID_BUDGET_RESERVATION_FAILED`, `AWAIT_CUSTOM_PRICE_CONFIRMATION`, `READY_FOR_PICKUP`, `TOO_MANY_DELIVERY_DATE_CHANGES`, `TOO_LONG_DELIVERY`, `DEFERRED_PAYMENT`, `POSTPAID_FAILED`, `INCORRECT_PERSONAL_DATA`, `CUSTOMS_FAILED_MARKET`, `CUSTOMS_FAILED_USER_COMMERCIAL_ITEMS`, `CUSTOMS_FAILED_USER_DUTY_NOT_PAID`, `CUSTOMS_FAILED_USER_INVALID_PERSONAL_DATA`, `CUSTOMS_FAILED_USER_ADDITIONAL_DATA_NOT_PROVIDED`, `AWAIT_PAYMENT_AFTER_DELIVERY`, `AWAIT_USER_STEAM_FAST_URL`, `USER_IDENTIFICATION_MISMATCH`, `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED`, `UNKNOWN` | | *buyerType* | **Type**: string  Type of buyer:   - `PERSON` — a natural person. - `BUSINESS` — organization.   *Enum:* `PERSON`, `BUSINESS` | | *cancelRequested* | **Type**: boolean  **For the model only DBS**  Whether a cancellation has been requested. | | *externalOrderId* | **Type**: string  The external ID of the order that you submitted to [POST v2/campaigns/{campaignId}/orders/{orderId}/external-id](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateExternalOrderId).  *Min length:* `1`  *Example:* `example` | | *notes* | **Type**: string  Comment on the order.  *Example:* `example` | | *prices* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *cashback* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:   - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum.   *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` | | *delivery* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *payment* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:   - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum.   *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` | | *subsidy* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:   - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum.   *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` | | *vat* | **Type**: string  VAT on the product or delivery:   - `NO_VAT` — VAT is not charged, it is used only for certain types of services. - `VAT_0` — VAT is 0%. For example, it is used when selling goods exported in the customs procedure of export, or when providing services for the international transportation of goods. - `VAT_10` — 10% VAT. For example, it is used in the sale of certain food and medical products. - `VAT_10_110` — VAT 10/110. 10% VAT, applicable only for prepayment. - `VAT_20` — VAT 20%. Basic VAT from 2019 to January 1, 2026. - `VAT_20_120` — VAT 20/120. VAT is 20%, applicable only for prepayment. - `VAT_18` — VAT 18%. Basic VAT until 2019. - `VAT_18_118` — VAT 18/118. VAT was used until January 1, 2019 for prepayment. - `VAT_12` — VAT is 12%. It is used only in Uzbekistan. - `VAT_05` — VAT is 5%. VAT for the simplified taxation system (USN). - `VAT_07` — VAT is 7%. VAT for the simplified taxation system (USN). - `VAT_22` — VAT is 22%. Basic VAT starting from January 1, 2026. - `UNKNOWN_VALUE` — unknown type.   *Enum:* `NO_VAT`, `VAT_0`, `VAT_10`, `VAT_10_110`, `VAT_20`, `VAT_20_120`, `VAT_18`, `VAT_18_118`, `VAT_12`, `VAT_05`, `VAT_07`, `VAT_22`, `UNKNOWN_VALUE` |  Information about the cost of delivery, including going up to the floor.  Как рассчитывается стоимость доставки  - The cost of delivery consists of the parameters `payment` and `subsidy`. - All amounts are indicated in the store's currency. **Example** ``` {   "payment": {     "value": 0.5,     "currencyId": "RUR"   },   "subsidy": {     "value": 0.5,     "currencyId": "RUR"   },   "vat": "NO_VAT" } ``` | | *payment* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:   - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum.   *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` | | *subsidy* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:   - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum.   *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` |  Information about the cost of the order.  Как рассчитывается стоимость заказа, доставки и вознаграждение продавцу  - The cost of the goods in the order consists of the parameters `payment` and `cashback`. - The total amount of rewards to the seller is returned in the parameter `subsidy`. - Meaning `payment`, `cashback` and `subsidy` it may differ from the price in the catalog, because information about the store's promotions is not returned. - The cost of delivery consists of the parameters `payment` and `subsidy` in `delivery`. - All amounts are indicated in the store's currency. **Example** ``` {   "payment": {     "value": 0.5,     "currencyId": "RUR"   },   "subsidy": {     "value": 0.5,     "currencyId": "RUR"   },   "cashback": {     "value": 0.5,     "currencyId": "RUR"   },   "delivery": {     "payment": {       "value": 0.5,       "currencyId": "RUR"     },     "subsidy": {       "value": 0.5,       "currencyId": "RUR"     },     "vat": "NO_VAT"   } } ``` | | *programType* | **Type**: string  Working model:   - `FBY` — FBY. - `FBS` — FBS. - `DBS` — DBS. - `EXPRESS` — Express. - `LAAS` — LaaS.   *Enum:* `FBY`, `FBS`, `DBS`, `EXPRESS`, `LAAS` | | *services* | **Type**: object |  |  | | --- | --- | | *liftType* | **Type**: string  The type of lifting the order to the floor:   - `NOT_NEEDED` — not required. - `MANUAL` — manual. - `ELEVATOR` — elevator. - `CARGO_ELEVATOR` — freight elevator. - `FREE` — any of the above, if the free lift option is enabled. - `UNKNOWN` — unknown type.   *Enum:* `NOT_NEEDED`, `MANUAL`, `ELEVATOR`, `CARGO_ELEVATOR`, `FREE`, `UNKNOWN` |  Services added to the order. **Example** ``` {   "liftType": "NOT_NEEDED" } ``` | | *sourcePlatform* | **Type**: string  The site is the source of the order:   - `MARKET` — an order placed on the Market. - `OTHER` — LaaS is an order created by the seller.   *Enum:* `MARKET`, `OZON`, `WILDBERRIES`, `OTHER` | | *updateDate* | **Type**: string<date-time>  The date and time of the last order update.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2020-02-02T14:30:30+03:00` |  The list of orders in the cabinet.  *Max items:* `50` **Example** ``` [   {     "orderId": 0,     "campaignId": 1,     "programType": "FBY",     "externalOrderId": "example",     "status": "PLACING",     "substatus": "RESERVATION_EXPIRED",     "creationDate": "2020-02-02T14:30:30+03:00",     "updateDate": "2020-02-02T14:30:30+03:00",     "paymentType": "PREPAID",     "paymentMethod": "CASH_ON_DELIVERY",     "fake": true,     "items": [       {         "id": 0,         "offerId": "example",         "offerName": "example",         "count": 0,         "prices": {           "payment": {},           "subsidy": {},           "cashback": {},           "vat": "NO_VAT"         },         "instances": [           {}         ],         "requiredInstanceTypes": [           "CIS"         ],         "tags": [           "ULTIMA"         ]       }     ],     "prices": {       "payment": {         "value": 0.5,         "currencyId": "RUR"       },       "subsidy": {         "value": 0.5,         "currencyId": "RUR"       },       "cashback": {         "value": 0.5,         "currencyId": "RUR"       },       "delivery": {         "payment": {           "value": 0.5,           "currencyId": "RUR"         },         "subsidy": {           "value": 0.5,           "currencyId": "RUR"         },         "vat": "NO_VAT"       }     },     "delivery": {       "type": "DELIVERY",       "serviceName": "example",       "deliveryServiceId": 0,       "warehouseId": "example",       "deliveryPartnerType": "SHOP",       "dispatchType": "UNKNOWN",       "dates": {         "fromDate": "2025-01-01",         "toDate": "2025-01-01",         "fromTime": "12:00:00",         "toTime": "12:00:00",         "realDeliveryDate": "2025-01-01"       },       "shipment": {         "id": 0,         "shipmentDate": "2025-01-01",         "shipmentTime": "12:00:00"       },       "courier": {         "address": {           "country": "example",           "postcode": "example",           "city": "example",           "district": "example",           "subway": "example",           "street": "example",           "house": "example",           "block": "example",           "entrance": "example",           "entryphone": "example",           "floor": "example",           "apartment": "example",           "gps": {}         },         "region": {           "id": 0,           "name": "example",           "type": "OTHER",           "parent": null         }       },       "pickup": {         "address": {           "country": "example",           "postcode": "example",           "city": "example",           "district": "example",           "subway": "example",           "street": "example",           "house": "example",           "block": "example",           "entrance": "example",           "entryphone": "example",           "floor": "example",           "apartment": "example",           "gps": {}         },         "region": {           "id": 0,           "name": "example",           "type": "OTHER",           "parent": null         },         "logisticPointId": 1,         "outletCode": "example",         "outletStorageLimitDate": "2025-01-01"       },       "transfer": {         "courier": {           "fullName": "example",           "phone": "example",           "phoneExtension": "example",           "vehicleNumber": "example",           "vehicleDescription": "example"         },         "eac": {           "eacType": "MERCHANT_TO_COURIER",           "eacCode": "example"         }       },       "boxesLayout": [         {           "items": [             null           ],           "boxId": 0,           "barcode": "example"         }       ],       "tracks": [         {           "trackCode": "example",           "deliveryServiceId": 0         }       ],       "estimated": true,       "receiveBarcode": "example",       "receiveCode": "example"     },     "services": {       "liftType": "NOT_NEEDED"     },     "buyerType": "PERSON",     "notes": "example",     "cancelRequested": true,     "sourcePlatform": "MARKET"   } ] ``` |
| *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Order preparation

`PUT https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/boxes`

**The method is available for models: [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Подходит и для DBS

The request is designed to work with FBS-orders, but you can use it for processing DBS- orders, if it is convenient.

Allows you to perform three operations:

- send information about the distribution of goods by boxes to the Market;
- send the labeling codes for the products to the Market;
- remove an item from the order if it is not in stock.

If you need to fix something in the transmitted data, just repeat the request. — This can be done as many times as you want before the order status is changed. **Ready for shipment**. ⚠️ If you change the layout after printing and pasting the labels, do not forget to reprint them and paste them again.

Как передать информацию о распределении товаров

In this request, you need to send the Market a list of boxes and specify which products are in each of them. There are two types of boxes:

- **Containing the entire product.** Such a box can contain any number of items of any kind.
- **Containing a part of the product.** Such boxes contain one part of one product. For example, one contains an external air conditioner unit, and the other — the indoor unit.

⚠️ One box cannot contain both the whole goods and parts of the goods.

Как передавать коды маркировки и получать статус их проверки

Маркировка товаров в системе [«Честный ЗНАК»](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) необязательна для заказов от физических лиц

For business orders, you still need to send the labeling codes.

If the order contains products subject to labeling, the corresponding unique codes must be provided in the request. [What is labeling?](https://yandex.ru/support/marketplace/orders/cz.html)

The following types of codes are accepted:

- Codes in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers Market Yandex Go).
- WIN for jewelry.
- RNPT and GTD for imported traceable goods.

For each item in the order that requires labeling, you need to provide a list of codes. — one for each item. For example, if there are two pairs of slippers and one pair of shoes in the order, you will get a list of two codes for the first position and a list of one code for the second.

If the product is traveling in several boxes, the labeling code must be transmitted for each of them.

Если вы работаете по модели FBS, EXPRESS

For orders that contain jewelry or products marked in the system «Честный ЗНАК», conversion to the status `READY_TO_SHIP` becomes available only when:

1. You will transfer it to Yandex.Market УИНы for each piece of jewelry in the order and the codes in the system «Честный ЗНАК» for all products in the order that require this marking.
2. All marking codes will be successfully verified. [How to get verification statuses](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getOrderIdentifiersStatus)

Как удалить товар из заказа

To remove an item from an order:

1. Add to the request `allowRemove: true`.
2. Transfer the distribution to boxes without the item to be removed.

Удаление нельзя отменить

This operation is irreversible: the buyer will immediately receive a notification, and the order composition will change.

To delete an entire position, do not pass the corresponding `OrderBoxLayoutItemDTO`. To reduce the quantity of the product, pass the reduced value in the field `fullCount`.

You cannot delete or reduce the quantity of an item if it:

- added by special offer;
- amounts to 99% of the order value;
- the only product in the order.

If you cannot ship such an item, cancel the order. To do this, send a request using the method [PUT v2/campaigns/{campaignId}/orders/{orderId}/status](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateOrderStatus) and send the order status `CANCELLED` with the reason for cancellation `SHOP_FAILED`.

Увеличить заказ нельзя

You cannot use a query to increase the number of identical items, add new items to an order, or replace one item with another.

### Examples

Товар умещается в коробку

This is what the request will look like if they are traveling in the same box:

- three units of the same product that require labeling;
- one unit of another product that does not require labeling.

```
{
    "boxes": [
        {
            "items": [
                {
                    "id": 123456,
                    "fullCount": 3,
                    "instances": [
                        {
                            "cis": "01030410947874432155Qbag!\u001d93Zjqw"
                        },
                        {
                            "cis": "010304109478gftJ14545762!\u001dhGt264"
                        },
                        {
                            "cis": "010304109478fRs28323ks23!\u001dhet201"
                        }
                    ]
                },
                {
                    "id": 654321,
                    "fullCount": 1
                }
            ]
        }
    ]
}
```

Товар едет в разных коробках

This is what the request will look like if the product comes in two boxes:

```
{
    "boxes": [
        {
            "items": [
                {
                    "id": 123456,
                    "partialCount": {
                        "current": 1,
                        "total": 2
                    },
                    "instances": [
                        {
                            "cis": "01030410947874432155Qbag!\u001d93Zjqw"
                        }
                    ]
                }
            ]
        },
        {
            "items": [
                {
                    "id": 123456,
                    "partialCount": {
                        "current": 2,
                        "total": 2
                    },
                    "instances": [
                        {
                            "cis": "01030410947874432155Qbag!\u001d93Zjqw"
                        }
                    ]
                }
            ]
        }
    ]
}
```

Одинаковые товары, где каждый едет в нескольких коробках

This is what the request will look like if each of the two identical products travels in two boxes:

```
{
    "boxes": [
        {
            "items": [
                {
                    "id": 123456,
                    "partialCount": {
                        "current": 1,
                        "total": 2
                    },
                    "instances": [
                        {
                            "cis": "01030410947874432155Qbag!\u001d93Zjqw"
                        }
                    ]
                }
            ]
        },
        {
            "items": [
                {
                    "id": 123456,
                    "partialCount": {
                        "current": 2,
                        "total": 2
                    },
                    "instances": [
                        {
                            "cis": "01030410947874432155Qbag!\u001d93Zjqw"
                        }
                    ]
                }
            ]
        },
        {
            "items": [
                {
                    "id": 123456,
                    "partialCount": {
                        "current": 1,
                        "total": 2
                    },
                    "instances": [
                        {
                            "cis": "01030410947874432155Qbag!\u001d93Zjqw"
                        }
                    ]
                }
            ]
        },
        {
            "items": [
                {
                    "id": 123456,
                    "partialCount": {
                        "current": 2,
                        "total": 2
                    },
                    "instances": [
                        {
                            "cis": "01030410947874432155Qbag!\u001d93Zjqw"
                        }
                    ]
                }
            ]
        }
    ]
}
```

Разные товары в разных коробках

This is what the request will look like if two different products are placed in different boxes:

```
{
    "boxes": [
        {
            "items": [
                {
                    "id": 123456,
                    "fullCount": 1
                }
            ]
        },
        {
            "items": [
                {
                    "id": 654321,
                    "fullCount": 1
                }
            ]
        }
    ]
}
```

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

PUT

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/boxes
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

#### Body

application/json

```
{
  "boxes": [
    {
      "items": [
        {
          "id": 0,
          "fullCount": 1,
          "partialCount": {},
          "instances": [
            null
          ]
        }
      ]
    }
  ],
  "allowRemove": false
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *boxes* | **Type**: object[] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *items* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: integer  The product ID in the order.  It comes in the response of the method [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders) — parameter `id` in `items`. | | *fullCount* | **Type**: integer  The number of items in a box.  Use this field if there are whole items in the box that are not divided into parts. Do not use this field at the same time as `partialCount`.  *Min value:* `1` | | *instances* | **Type**: object[] |  |  | | --- | --- | | *cis* | **Type**: string  Identification code product units in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers of the Yandex Go Market).  Не экранируйте косую черту в коде символа-разделителя `\u001d`  ✅ `01030410947874432155Qbag!\u001d93Zjqw`  ❌ `01030410947874432155Qbag!\\u001d93Zjqw`  Escape slashes and quotation marks in other places according to the JSON rules.: `\\` and `\"`  *Example:* `example` | | *countryCode* | **Type**: string  The country of manufacture is in the ISO 3166-1 alpha-2 format. [How to get](https://yandex.ru/dev/market/partner-api/doc/en/reference/regions/getRegionsCodes)  *Min length:* `2`  *Max length:* `2`  *Pattern:* `^[A-Z]{2}$`  *Example:* `RU` | | *gtd* | **Type**: string  Cargo customs declaration.  It is a string of three numbers separated by a slash: XXXXXXXXXX/XXXXXXXX/XXXXXXXX.  The first part — the code of the customs office that registered the declaration for imported goods. Further — date and number of the declaration.  *Example:* `example` | | *rnpt* | **Type**: string  The registration number of the product batch.  It is a string of four numbers separated by slashes: XXXXXXXXXX/XXXXXXXX/XXXXXXXX/XXX.  The first part — the code of the customs office that registered the declaration for the shipment. Further — the date, number of the declaration and the number of the marked product in the declaration.  *Example:* `example` | | *uin* | **Type**: string  The unique identification number of the jewelry.  It is a 16-digit number.  *Example:* `example` |  Transmitted marking codes.  *Min items:* `1` **Example** ``` [   {     "cis": "example",     "uin": "example",     "rnpt": "example",     "gtd": "example",     "countryCode": "RU"   } ] ``` | | *partialCount* | **Type**: object |  |  | | --- | --- | | *current* | **Type**: integer  The part number, starting from 1.  *Min value:* `1` | | *total* | **Type**: integer  The total number of parts the product is divided into.  *Min value:* `2` |  Information about the part of the product in the box. **Example** ``` {   "current": 1,   "total": 2 } ``` |  The list of products in the box.  If there is a part of a large product in the box, there can be only one item in the list.  *Min items:* `1` **Example** ``` [   {     "id": 0,     "fullCount": 1,     "partialCount": {       "current": 1,       "total": 2     },     "instances": [       {         "cis": "example",         "uin": "example",         "rnpt": "example",         "gtd": "example",         "countryCode": "RU"       }     ]   } ] ``` |  A list of boxes.  *Min items:* `1` **Example** ``` [   {     "items": [       {         "id": 0,         "fullCount": 1,         "partialCount": {           "current": 1,           "total": 2         },         "instances": [           {}         ]       }     ]   } ] ``` |
| *allowRemove* | **Type**: boolean  Pass it on `true` if you are going to remove some of the items from the order.  *Default:* `false` |

### Responses

### 200 OK

In response, you will receive the transmitted layout with the box IDs. — you will need them to request shortcuts.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "boxes": [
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

  |  |  |  |  |
  | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  | | --- | --- | | *boxes* | **Type**: object[]  A list of boxes. **Example** ``` [   {     "items": [       {         "id": 0,         "fullCount": 1,         "partialCount": {},         "instances": [           null         ]       }     ],     "boxId": 0   } ] ``` |  Distribution of goods by boxes. **Example** ``` {   "boxes": [     {       "items": [         {}       ],       "boxId": 0     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "boxes": [
        {
          "items": [
            null
          ],
          "boxId": 0
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Transmitting an external order ID

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/external-id`

**The method is available for models: [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Transmits the order ID in the store's system to the Market.

It cannot be transmitted to:

- more than once;
- after the order status changes `PROCESSING` with a sub-status `READY_TO_SHIP`.

This identifier is reflected in the shipping documents: the acceptance certificate, the assembly sheet, and the labels.

В штрихкодах могут быть только символы ASCII

If you use other characters in the external identifier, the label in the barcode will display the Market's order ID.

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/external-id
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

#### Body

application/json

```
{
  "externalOrderId": "example"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *externalOrderId* | **Type**: string  The external order ID.  *Min length:* `1`  *Example:* `example` |

### Responses

### 200 OK

The external order ID has been successfully transmitted.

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

## Changing the status of an order

`PUT https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/status`

**The method is available for models: [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express), [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs) and [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Changes the order status. Possible status changes:

- If the store has confirmed and prepared the order for shipment, then the order from the status `"status": "PROCESSING"` and the processing stage `"substatus": "STARTED"` it needs to be converted to the status `"status": "PROCESSING"` and the processing stage `"substatus": "READY_TO_SHIP"`.
- If the store has confirmed the order, but cannot fulfill it (for example, the product is listed in the database, but is not in stock or does not have the desired color), then the order status is `"status": "PROCESSING"` and the processing stage `"substatus": "STARTED"` it needs to be converted to the status `"status": "CANCELLED"` with the reason for the cancellation of the order `"substatus": "SHOP_FAILED"`.
- If the store has prepared an order for shipment, but cannot complete it (for example, the last item was damaged or defective), then the order status is `"status": "PROCESSING"` and the processing stage `"substatus": "READY_TO_SHIP"` it needs to be converted to the status `"status": "CANCELLED"` with the reason for the cancellation of the order `"substatus": "SHOP_FAILED"`.

Full information about the status model DBS-orders: [How order statuses change](https://yandex.ru/dev/market/partner-api/doc/en/concepts/dbs-order-status-model).

**Как подтвердить LaaS-заказ**

To confirm the draft order, send the status `"status": "PROCESSING"` with a sub-status `"substatus": "STARTED"`.

Confirmation of the order created with the parameter `draft` an equal `false`, not required.

**Как отменить LaaS-заказ**

Send the status `"status": "CANCELLED"` with the reason for the cancellation of the order `"substatus": "SHOP_FAILED"`.

If the request is completed successfully, the cancellation will occur after a while. [How to check the operation status](https://yandex.ru/dev/market/partner-api/doc/en/reference/operations/getOperations)

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

PUT

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/status
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

#### Body

application/json

```
{
  "order": {
    "status": "PLACING",
    "substatus": "RESERVATION_EXPIRED",
    "delivery": {
      "dates": {
        "realDeliveryDate": "2025-01-01"
      }
    }
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *order* | **Type**: object |  |  | | --- | --- | | *status* | **Type**: string  Order status:   - `PLACING` — It is being processed and is being prepared for reservation. - `RESERVED` — reserved, but under-issued (only for LaaS). - `UNPAID` — issued, but not yet paid (if payment is selected at checkout). - `PROCESSING` — it is under processing. - `DELIVERY` — transferred to the delivery service. - `PICKUP` — delivered to the pick-up point. - `DELIVERED` — received by the buyer. - `CANCELLED` — cancelled. - `PENDING` — awaiting processing by the seller. - `PARTIALLY_RETURNED` — partially returned. - `RETURNED` — returned in full. - `UNKNOWN` — unknown status.   Other values may also be returned. You don't need to process them.  *Enum:* `PLACING`, `RESERVED`, `UNPAID`, `PROCESSING`, `DELIVERY`, `PICKUP`, `DELIVERED`, `CANCELLED`, `PENDING`, `PARTIALLY_RETURNED`, `RETURNED`, `UNKNOWN` | | *delivery* | **Type**: object |  |  |  |  | | --- | --- | --- | --- | | *dates* | **Type**: object |  |  | | --- | --- | | *realDeliveryDate* | **Type**: string<date>  **For the model only DBS**  The actual delivery date.    When to pass the parameter `realDeliveryDate`:   - Do not pass the parameter if:    - transfer the order to any status except `PICKUP` or `DELIVERED`;   - changing the order status to `PICKUP` or `DELIVERED` on the day of delivery — the request completion date will be indicated. - Transmit the delivery date if you are converting the order to the status `PICKUP` or `DELIVERED` not on the day of delivery. You cannot specify a future delivery date.  Передача статуса после установленного срока снижает индекс качества  Read about the deadlines [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/quality/tech#dbs).  Date format: `YYYY-MM-DD`.   *Example:* `2025-01-01` |  The range of delivery dates. **Example** ``` {   "realDeliveryDate": "2025-01-01" } ``` |  Delivery information. **Example** ``` {   "dates": {     "realDeliveryDate": "2025-01-01"   } } ``` | | *substatus* | **Type**: string  Order processing stage (status `PROCESSING`) or the reason for the cancellation of the order (status `CANCELLED`).   - Order values in the status `PROCESSING`:    - `STARTED` — The order has been confirmed, and it can be processed.   - `READY_TO_SHIP` — the order is assembled and ready for shipment. - Order values in the status `CANCELLED`:    - `RESERVATION_EXPIRED` — The customer did not complete the reserved order within 10 minutes.   - `USER_NOT_PAID` — the buyer did not pay for the order (for the type of payment `PREPAID`) for 30 minutes.   - `USER_UNREACHABLE` — couldn't contact the buyer. To cancel with this reason, the following conditions must be met:      - at least 3 calls from 8 to 21 in the buyer's time zone;     - the break between the first and third calls is at least 90 minutes;     - the connection is no shorter than 5 seconds. If at least one of these conditions is not met (except when the number is unavailable), you will not be able to cancel the order. A response with the error code 400 will be returned.   - `USER_CHANGED_MIND` — the customer cancelled the order for personal reasons.   - `USER_REFUSED_DELIVERY` — the buyer was not satisfied with the terms of delivery.   - `USER_REFUSED_PRODUCT` — the product did not fit the buyer.   - `SHOP_FAILED` — the store cannot complete the order.   - `USER_REFUSED_QUALITY` — the buyer was not satisfied with the quality of the product.   - `USER_IDENTIFICATION_MISMATCH` — The buyer's identification document does not match the data in the order.   - `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED` — It was canceled because there was no band.   - `REPLACING_ORDER` — the buyer decided to replace the product with another one on his own initiative.   - `PROCESSING_EXPIRED` — the value is no longer used.   - `PICKUP_EXPIRED` — The shelf life of the order at the pick-up point has expired.   - `TOO_MANY_DELIVERY_DATE_CHANGES` — the order has been postponed too many times.   - `TOO_LONG_DELIVERY` — The order is taking too long to be delivered.   - `INCORRECT_PERSONAL_DATA` — For an order from abroad, the recipient's information is incorrect, and the order will not be checked at customs. - `TECHNICAL_ERROR` — a technical error on the Market's side. Contact support.   Other values may also be returned. You don't need to process them.  *Enum:* `RESERVATION_EXPIRED`, `USER_NOT_PAID`, `USER_UNREACHABLE`, `USER_CHANGED_MIND`, `USER_REFUSED_DELIVERY`, `USER_REFUSED_PRODUCT`, `SHOP_FAILED`, `USER_REFUSED_QUALITY`, `REPLACING_ORDER`, `PROCESSING_EXPIRED`, `PENDING_EXPIRED`, `SHOP_PENDING_CANCELLED`, `PENDING_CANCELLED`, `USER_FRAUD`, `RESERVATION_FAILED`, `USER_PLACED_OTHER_ORDER`, `USER_BOUGHT_CHEAPER`, `MISSING_ITEM`, `BROKEN_ITEM`, `WRONG_ITEM`, `PICKUP_EXPIRED`, `DELIVERY_PROBLEMS`, `LATE_CONTACT`, `CUSTOM`, `DELIVERY_SERVICE_FAILED`, `WAREHOUSE_FAILED_TO_SHIP`, `DELIVERY_SERVICE_UNDELIVERED`, `PREORDER`, `AWAIT_CONFIRMATION`, `STARTED`, `PACKAGING`, `READY_TO_SHIP`, `SHIPPED`, `ASYNC_PROCESSING`, `WAITING_USER_INPUT`, `WAITING_BANK_DECISION`, `BANK_REJECT_CREDIT_OFFER`, `CUSTOMER_REJECT_CREDIT_OFFER`, `CREDIT_OFFER_FAILED`, `AWAIT_DELIVERY_DATES_CONFIRMATION`, `SERVICE_FAULT`, `DELIVERY_SERVICE_RECEIVED`, `USER_RECEIVED`, `WAITING_FOR_STOCKS`, `AS_PART_OF_MULTI_ORDER`, `READY_FOR_LAST_MILE`, `LAST_MILE_STARTED`, `ANTIFRAUD`, `DELIVERY_USER_NOT_RECEIVED`, `DELIVERY_SERVICE_DELIVERED`, `DELIVERED_USER_NOT_RECEIVED`, `USER_WANTED_ANOTHER_PAYMENT_METHOD`, `USER_RECEIVED_TECHNICAL_ERROR`, `USER_FORGOT_TO_USE_BONUS`, `DELIVERY_SERVICE_NOT_RECEIVED`, `DELIVERY_SERVICE_LOST`, `SHIPPED_TO_WRONG_DELIVERY_SERVICE`, `DELIVERED_USER_RECEIVED`, `WAITING_TINKOFF_DECISION`, `COURIER_SEARCH`, `COURIER_FOUND`, `COURIER_IN_TRANSIT_TO_SENDER`, `COURIER_ARRIVED_TO_SENDER`, `COURIER_RECEIVED`, `COURIER_NOT_FOUND`, `COURIER_NOT_DELIVER_ORDER`, `COURIER_RETURNS_ORDER`, `COURIER_RETURNED_ORDER`, `WAITING_USER_DELIVERY_INPUT`, `PICKUP_SERVICE_RECEIVED`, `PICKUP_USER_RECEIVED`, `CANCELLED_COURIER_NOT_FOUND`, `COURIER_NOT_COME_FOR_ORDER`, `DELIVERY_NOT_MANAGED_REGION`, `INCOMPLETE_CONTACT_INFORMATION`, `INCOMPLETE_MULTI_ORDER`, `INAPPROPRIATE_WEIGHT_SIZE`, `TECHNICAL_ERROR`, `SORTING_CENTER_LOST`, `COURIER_SEARCH_NOT_STARTED`, `LOST`, `AWAIT_PAYMENT`, `AWAIT_LAVKA_RESERVATION`, `USER_WANTS_TO_CHANGE_ADDRESS`, `FULL_NOT_RANSOM`, `PRESCRIPTION_MISMATCH`, `DROPOFF_LOST`, `DROPOFF_CLOSED`, `DELIVERY_TO_STORE_STARTED`, `USER_WANTS_TO_CHANGE_DELIVERY_DATE`, `WRONG_ITEM_DELIVERED`, `DAMAGED_BOX`, `AWAIT_DELIVERY_DATES`, `LAST_MILE_COURIER_SEARCH`, `PICKUP_POINT_CLOSED`, `LEGAL_INFO_CHANGED`, `USER_HAS_NO_TIME_TO_PICKUP_ORDER`, `DELIVERY_CUSTOMS_ARRIVED`, `DELIVERY_CUSTOMS_CLEARED`, `FIRST_MILE_DELIVERY_SERVICE_RECEIVED`, `AWAIT_AUTO_DELIVERY_DATES`, `AWAIT_USER_PERSONAL_DATA`, `NO_PERSONAL_DATA_EXPIRED`, `CUSTOMS_PROBLEMS`, `AWAIT_CASHIER`, `WAITING_POSTPAID_BUDGET_RESERVATION`, `AWAIT_SERVICEABLE_CONFIRMATION`, `POSTPAID_BUDGET_RESERVATION_FAILED`, `AWAIT_CUSTOM_PRICE_CONFIRMATION`, `READY_FOR_PICKUP`, `TOO_MANY_DELIVERY_DATE_CHANGES`, `TOO_LONG_DELIVERY`, `DEFERRED_PAYMENT`, `POSTPAID_FAILED`, `INCORRECT_PERSONAL_DATA`, `CUSTOMS_FAILED_MARKET`, `CUSTOMS_FAILED_USER_COMMERCIAL_ITEMS`, `CUSTOMS_FAILED_USER_DUTY_NOT_PAID`, `CUSTOMS_FAILED_USER_INVALID_PERSONAL_DATA`, `CUSTOMS_FAILED_USER_ADDITIONAL_DATA_NOT_PROVIDED`, `AWAIT_PAYMENT_AFTER_DELIVERY`, `AWAIT_USER_STEAM_FAST_URL`, `USER_IDENTIFICATION_MISMATCH`, `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED`, `UNKNOWN` |  Order. **Example** ``` {   "status": "PLACING",   "substatus": "RESERVATION_EXPIRED",   "delivery": {     "dates": {       "realDeliveryDate": "2025-01-01"     }   } } ``` |

### Responses

### 200 OK

If the order status is successfully changed, the updated order information is returned.

#### Body

application/json

```
{
  "order": {
    "id": 0,
    "externalOrderId": "example",
    "status": "PLACING",
    "substatus": "RESERVATION_EXPIRED",
    "creationDate": "23-09-2022 09:12:41",
    "updatedAt": "23-09-2022 09:12:41",
    "currency": "RUR",
    "itemsTotal": 0.5,
    "deliveryTotal": 0.5,
    "buyerItemsTotal": 0.5,
    "buyerTotal": 0.5,
    "buyerItemsTotalBeforeDiscount": 0.5,
    "buyerTotalBeforeDiscount": 0.5,
    "paymentType": "PREPAID",
    "paymentMethod": "CASH_ON_DELIVERY",
    "fake": true,
    "items": [
      {
        "id": 0,
        "offerId": "example",
        "offerName": "example",
        "price": 0.5,
        "buyerPrice": 0.5,
        "buyerPriceBeforeDiscount": 0.5,
        "priceBeforeDiscount": 0.5,
        "count": 0,
        "vat": "NO_VAT",
        "shopSku": "example",
        "subsidy": 0.5,
        "partnerWarehouseId": "example",
        "promos": [
          {}
        ],
        "instances": [
          {}
        ],
        "details": [
          {}
        ],
        "subsidies": [
          {}
        ],
        "requiredInstanceTypes": [
          "CIS"
        ],
        "tags": [
          "ULTIMA"
        ]
      }
    ],
    "subsidies": [
      {
        "type": "YANDEX_CASHBACK",
        "amount": 0.5
      }
    ],
    "delivery": {
      "id": "example",
      "type": "DELIVERY",
      "serviceName": "example",
      "price": 0.5,
      "deliveryPartnerType": "SHOP",
      "courier": {
        "fullName": "example",
        "phone": "example",
        "phoneExtension": "example",
        "vehicleNumber": "example",
        "vehicleDescription": "example"
      },
      "dates": {
        "fromDate": "23-09-2022",
        "toDate": "23-09-2022",
        "fromTime": "12:00:00",
        "toTime": "12:00:00",
        "realDeliveryDate": "23-09-2022"
      },
      "region": {
        "id": 0,
        "name": "example",
        "type": "OTHER",
        "parent": null
      },
      "address": {
        "country": "example",
        "postcode": "example",
        "city": "example",
        "district": "example",
        "subway": "example",
        "street": "example",
        "house": "example",
        "estate": "example",
        "block": "example",
        "building": "example",
        "entrance": "example",
        "entryphone": "example",
        "floor": "example",
        "apartment": "example",
        "phone": "example",
        "recipient": "example",
        "gps": {
          "latitude": 0.5,
          "longitude": 0.5
        }
      },
      "vat": "NO_VAT",
      "deliveryServiceId": 0,
      "logisticPointId": 1,
      "liftType": "NOT_NEEDED",
      "liftPrice": 0.5,
      "outletCode": "example",
      "outletStorageLimitDate": "23-09-2022",
      "dispatchType": "UNKNOWN",
      "tracks": [
        {
          "trackCode": "example",
          "deliveryServiceId": 0
        }
      ],
      "shipments": [
        {
          "id": 0,
          "shipmentDate": "23-09-2022",
          "shipmentTime": "example",
          "tracks": [
            null
          ],
          "boxes": [
            null
          ]
        }
      ],
      "estimated": true,
      "eacType": "MERCHANT_TO_COURIER",
      "eacCode": "example",
      "receiveCode": "example"
    },
    "buyer": {
      "id": "example",
      "lastName": "example",
      "firstName": "example",
      "middleName": "example",
      "type": "PERSON"
    },
    "notes": "example",
    "taxSystem": "OSN",
    "cancelRequested": true,
    "expiryDate": "23-09-2022 09:12:41",
    "sourcePlatform": "MARKET"
  },
  "operation": {
    "id": "example",
    "type": "ORDER_RECIPIENT_UPDATE"
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *operation* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: string  ID of the operation.  *Min length:* `1`  *Max length:* `1000`  *Example:* `example` | | *type* | **Type**: string  Type of operation:   - `ORDER_RECIPIENT_UPDATE` — changing the recipient's data. - `ORDER_DELIVERY_INTERVAL_UPDATE` — changing the delivery date interval. - `ORDER_STATUS_UPDATE` — updating the order status to cancel it. - `RETURN_CANCELLATION` — cancellation of the refund.   *Enum:* `ORDER_RECIPIENT_UPDATE`, `ORDER_DELIVERY_INTERVAL_UPDATE`, `ORDER_STATUS_UPDATE`, `RETURN_CANCELLATION` |  Information about the operation. **Example** ``` {   "id": "example",   "type": "ORDER_RECIPIENT_UPDATE" } ``` |
| *order* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *buyer* | **Type**: object **All of 2 types** - **Type**: object     |  |  |   | --- | --- |   | *type* | **Type**: string  Type of buyer:  - `PERSON` — a natural person. - `BUSINESS` — organization. *Enum:* `PERSON`, `BUSINESS` |   | *firstName* | **Type**: string  Name.  *Example:* `example` |   | *id* | **Type**: string  The buyer's ID.  *Example:* `example` |   | *lastName* | **Type**: string  Surname.  *Example:* `example` |   | *middleName* | **Type**: string  Middle name.  *Example:* `example` |     Information about the buyer with basic fields. **Example** ```   {     "id": "example",     "lastName": "example",     "firstName": "example",     "middleName": "example",     "type": "PERSON"   }   ``` - **Type**: object       **Example** ```   {}   ```  Information about the buyer.  Parameters `id`, `lastName`, `firstName` and `middleName` They are returned only if you work according to the model. DBS. **Example** ``` {   "id": "example",   "lastName": "example",   "firstName": "example",   "middleName": "example",   "type": "PERSON" } ``` | | *buyerItemsTotalBeforeDiscount* | **Type**: number  The cost of all items in the order in the buyer's currency, excluding shipping costs and before applying discounts on:   - shares; - coupons; - promo codes. | | *creationDate* | **Type**: string<date-dd-MM-yyyy-HH-mm-ss>  *Example:* `23-09-2022 09:12:41` | | *currency* | **Type**: string  Currency codes:   - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum.   *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *delivery* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *dates* | **Type**: object |  |  | | --- | --- | | *fromDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *fromTime* | **Type**: string<time>  The beginning of the delivery time interval.  It is passed only with the parameter `type=DELIVERY`.  Time format: 24-hour, `HH:MM`. Instead of `mm` always specify `00` (exception — `23:59`).  Minimum value: `00:00`.  *Example:* `12:00:00` | | *realDeliveryDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *toDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *toTime* | **Type**: string<time>  The end of the delivery time interval.  It is passed only with the parameter `type=DELIVERY`.  Time format: 24-hour, `HH:MM`. Instead of `mm` always specify `00` (exception — `23:59`).  Maximum value: `23:59`.  *Example:* `12:00:00` |  The range of delivery dates. **Example** ``` {   "fromDate": "23-09-2022",   "toDate": "23-09-2022",   "fromTime": "12:00:00",   "toTime": "12:00:00",   "realDeliveryDate": "23-09-2022" } ``` | | *deliveryPartnerType* | **Type**: string  Type of cooperation with the delivery service within a specific order:   - `SHOP` — The store works with the delivery service directly or delivers orders independently. - `YANDEX_MARKET` — The store works with a delivery service through the Market. - `UNKNOWN` — unknown type.   *Enum:* `SHOP`, `YANDEX_MARKET`, `UNKNOWN` | | *deliveryServiceId* | **Type**: integer  The delivery service ID. | | *serviceName* | **Type**: string  The name of the delivery service.  *Example:* `example` | | *type* | **Type**: string  Order delivery method:   - `DELIVERY` — courier delivery. - `PICKUP` — pickup. - `POST` — mail. - `DIGITAL` — for digital goods. - `UNKNOWN` — unknown type.   *Enum:* `DELIVERY`, `PICKUP`, `POST`, `DIGITAL`, `UNKNOWN` | | *address* | **Type**: object |  |  | | --- | --- | | *apartment* | **Type**: string  Apartment or office number.  *Example:* `example` | | *block* | **Type**: string  Body.  *Example:* `example` | | *building* | **Type**: string  Building.  *Example:* `example` | | *city* | **Type**: string  A city or locality.  *Example:* `example` | | *country* | **Type**: string  A country.  *Example:* `example` | | *district* | **Type**: string  District.  *Example:* `example` | | *entrance* | **Type**: string  Entrance number.  *Example:* `example` | | *entryphone* | **Type**: string  The intercom code.  *Example:* `example` | | *estate* | **Type**: string  Ownership number.  *Example:* `example` | | *floor* | **Type**: string  Floor.  *Example:* `example` | | *gps* | **Type**: object |  |  | | --- | --- | | *latitude* | **Type**: number  Width. | | *longitude* | **Type**: number  Longitude. |  GPS coordinates of latitude and longitude. **Example** ``` {   "latitude": 0.5,   "longitude": 0.5 } ``` | | *house* | **Type**: string  The house number.  *Example:* `example` | | *phone* | **Type**: string  The phone number of the recipient of the order.  *Example:* `example` | | *postcode* | **Type**: string  Postal code.  Indicated if mail delivery is selected (`delivery type=POST`).  *Example:* `example` | | *recipient* | **Type**: string  Last name, first name and patronymic of the recipient of the order.  *Example:* `example` | | *street* | **Type**: string  Street.  *Example:* `example` | | *subway* | **Type**: string  The metro station.  *Example:* `example` |  The delivery address.  Is specified if the parameter `type` takes the value `DELIVERY`, `POST` or `PICKUP` (for the model only DBS). If `type=PICKUP`, the address of the pick-up point is returned. **Example** ``` {   "country": "example",   "postcode": "example",   "city": "example",   "district": "example",   "subway": "example",   "street": "example",   "house": "example",   "estate": "example",   "block": "example",   "building": "example",   "entrance": "example",   "entryphone": "example",   "floor": "example",   "apartment": "example",   "phone": "example",   "recipient": "example",   "gps": {     "latitude": 0.5,     "longitude": 0.5   } } ``` | | *courier* | **Type**: object |  |  | | --- | --- | | *fullName* | **Type**: string  Full name.  *Example:* `example` | | *phone* | **Type**: string  Phone number.  *Example:* `example` | | *phoneExtension* | **Type**: string  The extension phone number.  *Example:* `example` | | *vehicleDescription* | **Type**: string  Description of the vehicle. For example, the model and color.  *Example:* `example` | | *vehicleNumber* | **Type**: string  Vehicle number.  *Example:* `example` |  Information about the courier. **Example** ``` {   "fullName": "example",   "phone": "example",   "phoneExtension": "example",   "vehicleNumber": "example",   "vehicleDescription": "example" } ``` | | *dispatchType* | **Type**: string  Shipping method:   - `BUYER` — courier delivery to the buyer. - `MARKET_BRANDED_OUTLET` — delivery to the pick-up point of the Market. - `SHOP_OUTLET` — delivery to the store's order pick-up point. - `UNKNOWN` — unknown type.   *Enum:* `UNKNOWN`, `BUYER`, `MARKET_BRANDED_OUTLET`, `SHOP_OUTLET` | | *eacCode* | **Type**: string  EAPP confirmation code (for type `MERCHANT_TO_COURIER`).  *Example:* `example` | | *eacType* | **Type**: string  The type of the EAPP confirmation code:   - `MERCHANT_TO_COURIER` (temporarily non-refundable) — the seller transmits the code to the courier to receive a non-purchase. - `COURIER_TO_MERCHANT` — The courier transmits the code to the seller to receive the order. - `CHECKING_BY_MERCHANT` — the seller checks the code on his side.   *Enum:* `MERCHANT_TO_COURIER`, `COURIER_TO_MERCHANT`, `CHECKING_BY_MERCHANT` | | *estimated* | **Type**: boolean  Whether the delivery date is approximate. | | *id* | **Type**: string  The delivery ID assigned by the store.  It is specified only if the store passed this identifier in the response to the request using the method `POST cart`.  *Example:* `example` | | *liftPrice* | **Type**: number  The cost of going up to the floor. | | *liftType* | **Type**: string  The type of lifting the order to the floor:   - `NOT_NEEDED` — not required. - `MANUAL` — manual. - `ELEVATOR` — elevator. - `CARGO_ELEVATOR` — freight elevator. - `FREE` — any of the above, if the free lift option is enabled. - `UNKNOWN` — unknown type.   *Enum:* `NOT_NEEDED`, `MANUAL`, `ELEVATOR`, `CARGO_ELEVATOR`, `FREE`, `UNKNOWN` | | *logisticPointId* | **Type**: integer  ID of the pick-up point.  It can be found using the method [POST v1/businesses/{businessId}/logistics-points](https://yandex.ru/dev/market/partner-api/doc/en/reference/logistic-points/getLogisticPoints).  *Min value:* `1` | | *outletCode* | **Type**: string  The pick-up point ID assigned by the store.  *Example:* `example` | | *outletStorageLimitDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *price* | **Type**: number  Стоимость доставки смотрите в параметре `deliveryTotal`.  The cost of delivery in the currency of the order. | | *receiveCode* | **Type**: string  **Only for the LaaS model**  The order receipt code for the PVZ.  *Example:* `example` | | *region* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  ID of the region. | | *name* | **Type**: string  The name of the region.  *Example:* `example` | | *type* | **Type**: string  The type of region.  Possible values:   - `CITY_DISTRICT` — the area of the city. - `CITY` — a large city. - `CONTINENT` — the continent. - `COUNTRY_DISTRICT` — area. - `COUNTRY` — country. - `REGION` — region. - `REPUBLIC_AREA` — the district of the subject of the federation. - `REPUBLIC` — the subject of the Federation. - `SUBWAY_STATION` — the metro station. - `VILLAGE` — city. - `OTHER` — unknown region.   *Enum:* `OTHER`, `CONTINENT`, `REGION`, `COUNTRY`, `COUNTRY_DISTRICT`, `REPUBLIC`, `CITY`, `VILLAGE`, `CITY_DISTRICT`, `SUBWAY_STATION`, `REPUBLIC_AREA` | | *parent* | **Type**: unknown  Information about the parent region.  Parent regions are specified up to the country level.  *Example:* `null` |  The delivery region. **Example** ``` {   "id": 0,   "name": "example",   "type": "OTHER",   "parent": null } ``` | | *shipments* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *boxes* | **Type**: object[] |  |  | | --- | --- | | *fulfilmentId* | **Type**: string  ID of the cargo space in the store's system.  *Example:* `example` | | *id* | **Type**: integer  ID of the cargo area. |  List of cargo locations.  *Min items:* `1` **Example** ``` [   {     "id": 0,     "fulfilmentId": "example"   } ] ``` | | *id* | **Type**: integer  The parcel ID assigned by Yandex.Market. | | *shipmentDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *shipmentTime* | **Type**: string  **For the model only Express**  The time by which the store must package the order and set it to the status `READY_TO_SHIP`. After the status change, a courier will arrive to pick up the order.  The field may not appear immediately. Request information about the order within 5-10 minutes until it is returned.  Time format: 24-hour, `HH:MM`.  If the order is made by an organization, the parameter is not returned until the delivery date is agreed.  *Example:* `example` | | *tracks* | **Type**: object[] |  |  | | --- | --- | | *deliveryServiceId* | **Type**: integer  The delivery service ID. Information about the delivery service can be obtained by requesting [GET delivery/services](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getDeliveryServices). | | *trackCode* | **Type**: string  The parcel's track number.  *Example:* `example` |  **For the model only DBS**  Information for tracking the parcel.  *Min items:* `1` **Example** ``` [   {     "trackCode": "example",     "deliveryServiceId": 0   } ] ``` |  Information about parcels.  *Min items:* `1` **Example** ``` [   {     "id": 0,     "shipmentDate": "23-09-2022",     "shipmentTime": "example",     "tracks": [       {         "trackCode": "example",         "deliveryServiceId": 0       }     ],     "boxes": [       {         "id": 0,         "fulfilmentId": "example"       }     ]   } ] ``` | | *tracks* | **Type**: object[] |  |  | | --- | --- | | *deliveryServiceId* | **Type**: integer  The delivery service ID. Information about the delivery service can be obtained by requesting [GET delivery/services](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getDeliveryServices). | | *trackCode* | **Type**: string  The parcel's track number.  *Example:* `example` |  Information for tracking the parcel.  *Min items:* `1` **Example** ``` [   {     "trackCode": "example",     "deliveryServiceId": 0   } ] ``` | | *vat* | **Type**: string  VAT on the product or delivery:   - `NO_VAT` — VAT is not charged, it is used only for certain types of services. - `VAT_0` — VAT is 0%. For example, it is used when selling goods exported in the customs procedure of export, or when providing services for the international transportation of goods. - `VAT_10` — 10% VAT. For example, it is used in the sale of certain food and medical products. - `VAT_10_110` — VAT 10/110. 10% VAT, applicable only for prepayment. - `VAT_20` — VAT 20%. Basic VAT from 2019 to January 1, 2026. - `VAT_20_120` — VAT 20/120. VAT is 20%, applicable only for prepayment. - `VAT_18` — VAT 18%. Basic VAT until 2019. - `VAT_18_118` — VAT 18/118. VAT was used until January 1, 2019 for prepayment. - `VAT_12` — VAT is 12%. It is used only in Uzbekistan. - `VAT_05` — VAT is 5%. VAT for the simplified taxation system (USN). - `VAT_07` — VAT is 7%. VAT for the simplified taxation system (USN). - `VAT_22` — VAT is 22%. Basic VAT starting from January 1, 2026. - `UNKNOWN_VALUE` — unknown type.   *Enum:* `NO_VAT`, `VAT_0`, `VAT_10`, `VAT_10_110`, `VAT_20`, `VAT_20_120`, `VAT_18`, `VAT_18_118`, `VAT_12`, `VAT_05`, `VAT_07`, `VAT_22`, `UNKNOWN_VALUE` |  Delivery information. **Example** ``` {   "id": "example",   "type": "DELIVERY",   "serviceName": "example",   "price": 0.5,   "deliveryPartnerType": "SHOP",   "courier": {     "fullName": "example",     "phone": "example",     "phoneExtension": "example",     "vehicleNumber": "example",     "vehicleDescription": "example"   },   "dates": {     "fromDate": "23-09-2022",     "toDate": "23-09-2022",     "fromTime": "12:00:00",     "toTime": "12:00:00",     "realDeliveryDate": "23-09-2022"   },   "region": {     "id": 0,     "name": "example",     "type": "OTHER",     "parent": null   },   "address": {     "country": "example",     "postcode": "example",     "city": "example",     "district": "example",     "subway": "example",     "street": "example",     "house": "example",     "estate": "example",     "block": "example",     "building": "example",     "entrance": "example",     "entryphone": "example",     "floor": "example",     "apartment": "example",     "phone": "example",     "recipient": "example",     "gps": {       "latitude": 0.5,       "longitude": 0.5     }   },   "vat": "NO_VAT",   "deliveryServiceId": 0,   "logisticPointId": 1,   "liftType": "NOT_NEEDED",   "liftPrice": 0.5,   "outletCode": "example",   "outletStorageLimitDate": "23-09-2022",   "dispatchType": "UNKNOWN",   "tracks": [     {       "trackCode": "example",       "deliveryServiceId": 0     }   ],   "shipments": [     {       "id": 0,       "shipmentDate": "23-09-2022",       "shipmentTime": "example",       "tracks": [         {           "trackCode": "example",           "deliveryServiceId": 0         }       ],       "boxes": [         {           "id": 0,           "fulfilmentId": "example"         }       ]     }   ],   "estimated": true,   "eacType": "MERCHANT_TO_COURIER",   "eacCode": "example",   "receiveCode": "example" } ``` | | *deliveryTotal* | **Type**: number  The cost of delivery. | | *fake* | **Type**: boolean  Order type:   - `false` — the real customer's order. - `true` — [test order](https://yandex.ru/dev/market/partner-api/doc/en/concepts/sandbox) Yandex. Market. | | *id* | **Type**: integer  The order ID. | | *items* | **Type**: object[] |  |  | | --- | --- | | *buyerPrice* | **Type**: number  The price of the product in the buyer's currency. The price already includes discounts on:   - shares; - coupons; - promo codes. | | *buyerPriceBeforeDiscount* | **Type**: number  The cost of the product in the buyer's currency before applying discounts on:   - shares; - coupons; - promo codes.   This is a crossed-out price that is displayed to the buyer on the product card before the discounts are applied. | | *count* | **Type**: integer  The number of product units. | | *id* | **Type**: integer  The product ID in the order.  Allows you to identify the product within the order. | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *offerName* | **Type**: string  Product name.  *Example:* `example` | | *price* | **Type**: number  The price of the product in the order currency, excluding remuneration to the seller for discounts on promo codes, coupons and promotions (parameter `subsidies`).  Includes VAT. | | *details* | **Type**: object[] |  |  | | --- | --- | | *itemCount* | **Type**: integer  The number of product units. | | *itemStatus* | **Type**: string  Non-purchased or returned goods:   - `REJECTED` — unbroken. - `RETURNED` — returned.   *Enum:* `REJECTED`, `RETURNED` | | *updateDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` |  Для получения информации о невыкупах и возвратах используйте [GET v2/campaigns/{campaignId}/returns](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getReturns).  Information about non-purchased or returned items in the order.  *Min items:* `1` **Example** ``` [   {     "itemCount": 0,     "itemStatus": "REJECTED",     "updateDate": "23-09-2022"   } ] ``` | | *instances* | **Type**: object[] |  |  | | --- | --- | | *cis* | **Type**: string  The unit identification code in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) without a cryptotail or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers of the Yandex Go Market).  *Example:* `example` | | *cisFull* | **Type**: string  The unit identification code in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) with a cryptotail.  *Example:* `example` | | *countryCode* | **Type**: string  The country of manufacture is in the ISO 3166-1 alpha-2 format. [How to get](https://yandex.ru/dev/market/partner-api/doc/en/reference/regions/getRegionsCodes)  *Min length:* `2`  *Max length:* `2`  *Pattern:* `^[A-Z]{2}$`  *Example:* `RU` | | *gtd* | **Type**: string  Cargo customs declaration.  It is a string of three numbers separated by a slash: XXXXXXXXXX/XXXXXXXX/XXXXXXXX.  The first part — the code of the customs office that registered the declaration for imported goods. Further — date and number of the declaration.  *Example:* `example` | | *rnpt* | **Type**: string  The registration number of the product batch.  It is a string of four numbers separated by slashes: XXXXXXXXXX/XXXXXXXX/XXXXXXXX/XXX.  The first part — the code of the customs office that registered the declaration for the shipment. Further — the date, number of the declaration and the number of the marked product in the declaration.  *Example:* `example` | | *uin* | **Type**: string  Jewelry's UIN (16-digit code) The manufacturer receives a WIN when he registers the product in the control system for the turnover of precious metals and stones. — GIIS DMDK.  *Example:* `example` |  Information about the labeling of product units.  The tagging data passed in the request is returned:   - For DBS — [PUT v2/campaigns/{campaignId}/orders/{orderId}/identifiers](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/provideOrderItemIdentifiers) or [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/setOrderBoxLayout). - For FBS and EXPRESS — [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/setOrderBoxLayout).   For FBY The marking codes transmitted during delivery are returned.  If the store has not sent the codes for this order yet, `instances` absent.  *Min items:* `1` **Example** ``` [   {     "cis": "example",     "cisFull": "example",     "uin": "example",     "rnpt": "example",     "gtd": "example",     "countryCode": "RU"   } ] ``` | | *partnerWarehouseId* | **Type**: string  **For models only FBY and LaaS**  ID of the warehouse that the order was placed for.  *Example:* `example` | | *priceBeforeDiscount* | **Type**: number  The cost of the product in the store's currency before applying the discounts. | | *promos* | **Type**: object[] |  |  | | --- | --- | | *subsidy* | **Type**: number  Remuneration to the seller from the Market for the product sold as part of the promotion. | | *type* | **Type**: string  Discount type:   - `DIRECT_DISCOUNT` — direct discount, which is set by the seller or the Market. - `BLUE_SET` — kits. - `BLUE_FLASH` — a flash promotion. - `MARKET_COUPON` — discount using the Yandex.Market promo code. - `MARKET_PROMOCODE` — discount on the store's promo code. - `MARKET_BLUE` — discount on Yandex. Market. - `CHEAPEST_AS_GIFT` — the cheapest item as a gift. - `CASHBACK` — cashback. - `SPREAD_DISCOUNT_COUNT` — discount for the number of identical items. - `SPREAD_DISCOUNT_RECEIPT` — discount on the receipt amount. - `DISCOUNT_BY_PAYMENT_TYPE` — direct discount when paying with a Plus card. - `PERCENT_DISCOUNT` — direct percentage discount. - `DCO_EXTRA_DISCOUNT` — an additional discount required to calculate the subsidy from the Market. - `UNKNOWN` — unknown type.   Obsolete types:   - `GENERIC_BUNDLE`. - `MARKET_COIN`. - `PRICE_DROP_AS_YOU_SHOP`. - `SECRET_SALE`.   *Enum:* `DIRECT_DISCOUNT`, `BLUE_SET`, `BLUE_FLASH`, `GENERIC_BUNDLE`, `MARKET_COUPON`, `MARKET_PROMOCODE`, `MARKET_BLUE`, `MARKET_COIN`, `PRICE_DROP_AS_YOU_SHOP`, `SECRET_SALE`, `CHEAPEST_AS_GIFT`, `CASHBACK`, `SPREAD_DISCOUNT_COUNT`, `SPREAD_DISCOUNT_RECEIPT`, `DISCOUNT_BY_PAYMENT_TYPE`, `PERCENT_DISCOUNT`, `DCO_EXTRA_DISCOUNT`, `UNKNOWN` | | *discount* | **Type**: number  The amount of the user discount in the buyer's currency. | | *marketPromoId* | **Type**: string  The identifier of the promotion within the framework of the agreement for the provision of services for the promotion of the service between the Market and the seller.  *Example:* `example` | | *shopPromoId* | **Type**: string  The ID of the supplier's promotion.  *Example:* `example` |  Information about the remuneration to the seller for discounts on goods using promo codes, coupons, and promotions.  *Min items:* `1` **Example** ``` [   {     "type": "DIRECT_DISCOUNT",     "discount": 0.5,     "subsidy": 0.5,     "shopPromoId": "example",     "marketPromoId": "example"   } ] ``` | | *requiredInstanceTypes* | **Type**: string[] | null  A list of required product markings.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "CIS" ] ``` | | *shopSku* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *subsidies* | **Type**: object[] |  |  | | --- | --- | | *amount* | **Type**: number  The amount of the subsidy. | | *type* | **Type**: string  Type of subsidy:   - `YANDEX_CASHBACK` — discount on Yandex Plus subscription. - `SUBSIDY` — Yandex. Market discount (for promotions, promo codes, coupons, etc.).   *Enum:* `YANDEX_CASHBACK`, `SUBSIDY` |  List of subsidies by type.  *Min items:* `1` **Example** ``` [   {     "type": "YANDEX_CASHBACK",     "amount": 0.5   } ] ``` | | *subsidy* | **Type**: number  Вместо него используйте `subsidies`.  Total remuneration to the seller for DBS-delivery and all discounts on the product:   - by promo codes; - by coupons; - by Plus points; - on shares. | | *tags* | **Type**: string[] | null  Product attributes.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "ULTIMA" ] ``` | | *vat* | **Type**: string  VAT on the product or delivery:   - `NO_VAT` — VAT is not charged, it is used only for certain types of services. - `VAT_0` — VAT is 0%. For example, it is used when selling goods exported in the customs procedure of export, or when providing services for the international transportation of goods. - `VAT_10` — 10% VAT. For example, it is used in the sale of certain food and medical products. - `VAT_10_110` — VAT 10/110. 10% VAT, applicable only for prepayment. - `VAT_20` — VAT 20%. Basic VAT from 2019 to January 1, 2026. - `VAT_20_120` — VAT 20/120. VAT is 20%, applicable only for prepayment. - `VAT_18` — VAT 18%. Basic VAT until 2019. - `VAT_18_118` — VAT 18/118. VAT was used until January 1, 2019 for prepayment. - `VAT_12` — VAT is 12%. It is used only in Uzbekistan. - `VAT_05` — VAT is 5%. VAT for the simplified taxation system (USN). - `VAT_07` — VAT is 7%. VAT for the simplified taxation system (USN). - `VAT_22` — VAT is 22%. Basic VAT starting from January 1, 2026. - `UNKNOWN_VALUE` — unknown type.   *Enum:* `NO_VAT`, `VAT_0`, `VAT_10`, `VAT_10_110`, `VAT_20`, `VAT_20_120`, `VAT_18`, `VAT_18_118`, `VAT_12`, `VAT_05`, `VAT_07`, `VAT_22`, `UNKNOWN_VALUE` |  The list of products in the order. **Example** ``` [   {     "id": 0,     "offerId": "example",     "offerName": "example",     "price": 0.5,     "buyerPrice": 0.5,     "buyerPriceBeforeDiscount": 0.5,     "priceBeforeDiscount": 0.5,     "count": 0,     "vat": "NO_VAT",     "shopSku": "example",     "subsidy": 0.5,     "partnerWarehouseId": "example",     "promos": [       {         "type": "DIRECT_DISCOUNT",         "discount": 0.5,         "subsidy": 0.5,         "shopPromoId": "example",         "marketPromoId": "example"       }     ],     "instances": [       {         "cis": "example",         "cisFull": "example",         "uin": "example",         "rnpt": "example",         "gtd": "example",         "countryCode": "RU"       }     ],     "details": [       {         "itemCount": 0,         "itemStatus": "REJECTED",         "updateDate": "23-09-2022"       }     ],     "subsidies": [       {         "type": "YANDEX_CASHBACK",         "amount": 0.5       }     ],     "requiredInstanceTypes": [       "CIS"     ],     "tags": [       "ULTIMA"     ]   } ] ``` | | *itemsTotal* | **Type**: number  Buyer's payment. | | *paymentMethod* | **Type**: string  Order payment method:   - Values if payment is selected at checkout (`"paymentType": "PREPAID"`):    - `YANDEX` — by bank card.   - `APPLE_PAY` — Apple Pay (not in use).   - `GOOGLE_PAY` — Google Pay (not in use).   - `CREDIT` — on credit.   - `TINKOFF_CREDIT` — on credit from Tinkoff Bank.   - `TINKOFF_INSTALLMENTS` — installments at Tinkoff Bank.   - `EXTERNAL_CERTIFICATE` — with a gift certificate (for example, from the Sberbank Online application).   - `SBP` — through the fast payment system.   - `B2B_ACCOUNT_PREPAYMENT` — The organization pays for the order.   - `MICROCREDIT` - Split based on MCC (Micro-credit company). - Values if payment is selected upon receipt of the order (`"paymentType": "POSTPAID"`):    - `CARD_ON_DELIVERY` — by bank card.   - `BOUND_CARD_ON_DELIVERY` — with a linked bank card upon receipt.   - `BNPL_BANK_ON_DELIVERY` — super Split.   - `BNPL_ON_DELIVERY` — Split.   - `BNPL_TBYB` - Payment after delivery based on Split.   - `CASH_ON_DELIVERY` — in cash.   - `B2B_ACCOUNT_POSTPAYMENT` — the order is paid for by the organization after delivery. - `UNKNOWN` — unknown type.   Default value: `CASH_ON_DELIVERY`.  *Enum:* `CASH_ON_DELIVERY`, `CARD_ON_DELIVERY`, `BOUND_CARD_ON_DELIVERY`, `BNPL_BANK_ON_DELIVERY`, `BNPL_ON_DELIVERY`, `YANDEX`, `APPLE_PAY`, `EXTERNAL_CERTIFICATE`, `CREDIT`, `GOOGLE_PAY`, `TINKOFF_CREDIT`, `SBP`, `TINKOFF_INSTALLMENTS`, `B2B_ACCOUNT_PREPAYMENT`, `B2B_ACCOUNT_POSTPAYMENT`, `MICROCREDIT`, `BNPL_TBYB`, `UNKNOWN` | | *paymentType* | **Type**: string  Order payment type:   - `PREPAID` — payment at checkout. - `POSTPAID` — payment is made upon receipt of the order. - `UNKNOWN` — unknown type.   If this parameter is omitted, the order will be paid upon receipt.  *Enum:* `PREPAID`, `POSTPAID`, `UNKNOWN` | | *status* | **Type**: string  Order status:   - `PLACING` — It is being processed and is being prepared for reservation. - `RESERVED` — reserved, but under-issued (only for LaaS). - `UNPAID` — issued, but not yet paid (if payment is selected at checkout). - `PROCESSING` — it is under processing. - `DELIVERY` — transferred to the delivery service. - `PICKUP` — delivered to the pick-up point. - `DELIVERED` — received by the buyer. - `CANCELLED` — cancelled. - `PENDING` — awaiting processing by the seller. - `PARTIALLY_RETURNED` — partially returned. - `RETURNED` — returned in full. - `UNKNOWN` — unknown status.   Other values may also be returned. You don't need to process them.  *Enum:* `PLACING`, `RESERVED`, `UNPAID`, `PROCESSING`, `DELIVERY`, `PICKUP`, `DELIVERED`, `CANCELLED`, `PENDING`, `PARTIALLY_RETURNED`, `RETURNED`, `UNKNOWN` | | *substatus* | **Type**: string  Order processing stage (status `PROCESSING`) or the reason for the cancellation of the order (status `CANCELLED`).   - Order values in the status `PROCESSING`:    - `STARTED` — The order has been confirmed, and it can be processed.   - `READY_TO_SHIP` — the order is assembled and ready for shipment. - Order values in the status `CANCELLED`:    - `RESERVATION_EXPIRED` — The customer did not complete the reserved order within 10 minutes.   - `USER_NOT_PAID` — the buyer did not pay for the order (for the type of payment `PREPAID`) for 30 minutes.   - `USER_UNREACHABLE` — couldn't contact the buyer. To cancel with this reason, the following conditions must be met:      - at least 3 calls from 8 to 21 in the buyer's time zone;     - the break between the first and third calls is at least 90 minutes;     - the connection is no shorter than 5 seconds. If at least one of these conditions is not met (except when the number is unavailable), you will not be able to cancel the order. A response with the error code 400 will be returned.   - `USER_CHANGED_MIND` — the customer cancelled the order for personal reasons.   - `USER_REFUSED_DELIVERY` — the buyer was not satisfied with the terms of delivery.   - `USER_REFUSED_PRODUCT` — the product did not fit the buyer.   - `SHOP_FAILED` — the store cannot complete the order.   - `USER_REFUSED_QUALITY` — the buyer was not satisfied with the quality of the product.   - `USER_IDENTIFICATION_MISMATCH` — The buyer's identification document does not match the data in the order.   - `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED` — It was canceled because there was no band.   - `REPLACING_ORDER` — the buyer decided to replace the product with another one on his own initiative.   - `PROCESSING_EXPIRED` — the value is no longer used.   - `PICKUP_EXPIRED` — The shelf life of the order at the pick-up point has expired.   - `TOO_MANY_DELIVERY_DATE_CHANGES` — the order has been postponed too many times.   - `TOO_LONG_DELIVERY` — The order is taking too long to be delivered.   - `INCORRECT_PERSONAL_DATA` — For an order from abroad, the recipient's information is incorrect, and the order will not be checked at customs. - `TECHNICAL_ERROR` — a technical error on the Market's side. Contact support.   Other values may also be returned. You don't need to process them.  *Enum:* `RESERVATION_EXPIRED`, `USER_NOT_PAID`, `USER_UNREACHABLE`, `USER_CHANGED_MIND`, `USER_REFUSED_DELIVERY`, `USER_REFUSED_PRODUCT`, `SHOP_FAILED`, `USER_REFUSED_QUALITY`, `REPLACING_ORDER`, `PROCESSING_EXPIRED`, `PENDING_EXPIRED`, `SHOP_PENDING_CANCELLED`, `PENDING_CANCELLED`, `USER_FRAUD`, `RESERVATION_FAILED`, `USER_PLACED_OTHER_ORDER`, `USER_BOUGHT_CHEAPER`, `MISSING_ITEM`, `BROKEN_ITEM`, `WRONG_ITEM`, `PICKUP_EXPIRED`, `DELIVERY_PROBLEMS`, `LATE_CONTACT`, `CUSTOM`, `DELIVERY_SERVICE_FAILED`, `WAREHOUSE_FAILED_TO_SHIP`, `DELIVERY_SERVICE_UNDELIVERED`, `PREORDER`, `AWAIT_CONFIRMATION`, `STARTED`, `PACKAGING`, `READY_TO_SHIP`, `SHIPPED`, `ASYNC_PROCESSING`, `WAITING_USER_INPUT`, `WAITING_BANK_DECISION`, `BANK_REJECT_CREDIT_OFFER`, `CUSTOMER_REJECT_CREDIT_OFFER`, `CREDIT_OFFER_FAILED`, `AWAIT_DELIVERY_DATES_CONFIRMATION`, `SERVICE_FAULT`, `DELIVERY_SERVICE_RECEIVED`, `USER_RECEIVED`, `WAITING_FOR_STOCKS`, `AS_PART_OF_MULTI_ORDER`, `READY_FOR_LAST_MILE`, `LAST_MILE_STARTED`, `ANTIFRAUD`, `DELIVERY_USER_NOT_RECEIVED`, `DELIVERY_SERVICE_DELIVERED`, `DELIVERED_USER_NOT_RECEIVED`, `USER_WANTED_ANOTHER_PAYMENT_METHOD`, `USER_RECEIVED_TECHNICAL_ERROR`, `USER_FORGOT_TO_USE_BONUS`, `DELIVERY_SERVICE_NOT_RECEIVED`, `DELIVERY_SERVICE_LOST`, `SHIPPED_TO_WRONG_DELIVERY_SERVICE`, `DELIVERED_USER_RECEIVED`, `WAITING_TINKOFF_DECISION`, `COURIER_SEARCH`, `COURIER_FOUND`, `COURIER_IN_TRANSIT_TO_SENDER`, `COURIER_ARRIVED_TO_SENDER`, `COURIER_RECEIVED`, `COURIER_NOT_FOUND`, `COURIER_NOT_DELIVER_ORDER`, `COURIER_RETURNS_ORDER`, `COURIER_RETURNED_ORDER`, `WAITING_USER_DELIVERY_INPUT`, `PICKUP_SERVICE_RECEIVED`, `PICKUP_USER_RECEIVED`, `CANCELLED_COURIER_NOT_FOUND`, `COURIER_NOT_COME_FOR_ORDER`, `DELIVERY_NOT_MANAGED_REGION`, `INCOMPLETE_CONTACT_INFORMATION`, `INCOMPLETE_MULTI_ORDER`, `INAPPROPRIATE_WEIGHT_SIZE`, `TECHNICAL_ERROR`, `SORTING_CENTER_LOST`, `COURIER_SEARCH_NOT_STARTED`, `LOST`, `AWAIT_PAYMENT`, `AWAIT_LAVKA_RESERVATION`, `USER_WANTS_TO_CHANGE_ADDRESS`, `FULL_NOT_RANSOM`, `PRESCRIPTION_MISMATCH`, `DROPOFF_LOST`, `DROPOFF_CLOSED`, `DELIVERY_TO_STORE_STARTED`, `USER_WANTS_TO_CHANGE_DELIVERY_DATE`, `WRONG_ITEM_DELIVERED`, `DAMAGED_BOX`, `AWAIT_DELIVERY_DATES`, `LAST_MILE_COURIER_SEARCH`, `PICKUP_POINT_CLOSED`, `LEGAL_INFO_CHANGED`, `USER_HAS_NO_TIME_TO_PICKUP_ORDER`, `DELIVERY_CUSTOMS_ARRIVED`, `DELIVERY_CUSTOMS_CLEARED`, `FIRST_MILE_DELIVERY_SERVICE_RECEIVED`, `AWAIT_AUTO_DELIVERY_DATES`, `AWAIT_USER_PERSONAL_DATA`, `NO_PERSONAL_DATA_EXPIRED`, `CUSTOMS_PROBLEMS`, `AWAIT_CASHIER`, `WAITING_POSTPAID_BUDGET_RESERVATION`, `AWAIT_SERVICEABLE_CONFIRMATION`, `POSTPAID_BUDGET_RESERVATION_FAILED`, `AWAIT_CUSTOM_PRICE_CONFIRMATION`, `READY_FOR_PICKUP`, `TOO_MANY_DELIVERY_DATE_CHANGES`, `TOO_LONG_DELIVERY`, `DEFERRED_PAYMENT`, `POSTPAID_FAILED`, `INCORRECT_PERSONAL_DATA`, `CUSTOMS_FAILED_MARKET`, `CUSTOMS_FAILED_USER_COMMERCIAL_ITEMS`, `CUSTOMS_FAILED_USER_DUTY_NOT_PAID`, `CUSTOMS_FAILED_USER_INVALID_PERSONAL_DATA`, `CUSTOMS_FAILED_USER_ADDITIONAL_DATA_NOT_PROVIDED`, `AWAIT_PAYMENT_AFTER_DELIVERY`, `AWAIT_USER_STEAM_FAST_URL`, `USER_IDENTIFICATION_MISMATCH`, `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED`, `UNKNOWN` | | *taxSystem* | **Type**: string  The store's taxation system at the time of placing the order:   - `ECHN` — the Unified Agricultural Tax (UST). - `ENVD` — the Unified imputed Income Tax (UTII). - `OSN` — the general taxation system. - `PSN` — patent Taxation System (PSN). - `USN` — simplified Taxation System (STS). - `USN_MINUS_COST` — simplified taxation system, income reduced by the amount of expenses (USN "Income minus expenses"). - `NPD` — the tax on professional income (NAP). - `AUSN` — the Automated Simplified Taxation System (ASN). - `AUSN_MINUS_COST` — an automated simplified taxation system, income reduced by the amount of expenses (ASN "Income minus expenses"). - `UNKNOWN_VALUE` — unknown value.   *Enum:* `OSN`, `USN`, `USN_MINUS_COST`, `ENVD`, `ECHN`, `PSN`, `NPD`, `AUSN`, `AUSN_MINUS_COST`, `UNKNOWN_VALUE` | | *buyerItemsTotal* | **Type**: number  The cost of all items in the order is in the buyer's currency after applying discounts and excluding shipping costs. | | *buyerTotal* | **Type**: number  The cost of all items in the order in the buyer's currency after applying the discounts and taking into account the shipping cost. | | *buyerTotalBeforeDiscount* | **Type**: number  The cost of all items in the order in the buyer's currency before applying discounts and including shipping costs (`buyerItemsTotalBeforeDiscount` + shipping cost). | | *cancelRequested* | **Type**: boolean  **For the model only DBS**  Whether a cancellation has been requested. | | *expiryDate* | **Type**: string<date-dd-MM-yyyy-HH-mm-ss>  *Example:* `23-09-2022 09:12:41` | | *externalOrderId* | **Type**: string  The external ID of the order that you submitted to [POST v2/campaigns/{campaignId}/orders/{orderId}/external-id](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateExternalOrderId).  *Min length:* `1`  *Example:* `example` | | *notes* | **Type**: string  Comment on the order.  *Example:* `example` | | *sourcePlatform* | **Type**: string  The site is the source of the order:   - `MARKET` — an order placed on the Market. - `OTHER` — LaaS is an order created by the seller.   *Enum:* `MARKET`, `OZON`, `WILDBERRIES`, `OTHER` | | *subsidies* | **Type**: object[] |  |  | | --- | --- | | *amount* | **Type**: number  The amount of the subsidy. | | *type* | **Type**: string  Type of subsidy:   - `YANDEX_CASHBACK` — discount on Yandex Plus subscription. - `SUBSIDY` — Yandex. Market discount (for promotions, promo codes, coupons, etc.) - `DELIVERY` — discount for shipping (DBS).   *Enum:* `YANDEX_CASHBACK`, `SUBSIDY`, `DELIVERY` |  List of subsidies by type.  *Min items:* `1` **Example** ``` [   {     "type": "YANDEX_CASHBACK",     "amount": 0.5   } ] ``` | | *updatedAt* | **Type**: string<date-dd-MM-yyyy-HH-mm-ss>  *Example:* `23-09-2022 09:12:41` |  Order. **Example** ``` {   "id": 0,   "externalOrderId": "example",   "status": "PLACING",   "substatus": "RESERVATION_EXPIRED",   "creationDate": "23-09-2022 09:12:41",   "updatedAt": "23-09-2022 09:12:41",   "currency": "RUR",   "itemsTotal": 0.5,   "deliveryTotal": 0.5,   "buyerItemsTotal": 0.5,   "buyerTotal": 0.5,   "buyerItemsTotalBeforeDiscount": 0.5,   "buyerTotalBeforeDiscount": 0.5,   "paymentType": "PREPAID",   "paymentMethod": "CASH_ON_DELIVERY",   "fake": true,   "items": [     {       "id": 0,       "offerId": "example",       "offerName": "example",       "price": 0.5,       "buyerPrice": 0.5,       "buyerPriceBeforeDiscount": 0.5,       "priceBeforeDiscount": 0.5,       "count": 0,       "vat": "NO_VAT",       "shopSku": "example",       "subsidy": 0.5,       "partnerWarehouseId": "example",       "promos": [         {           "type": "DIRECT_DISCOUNT",           "discount": 0.5,           "subsidy": 0.5,           "shopPromoId": "example",           "marketPromoId": "example"         }       ],       "instances": [         {           "cis": "example",           "cisFull": "example",           "uin": "example",           "rnpt": "example",           "gtd": "example",           "countryCode": "RU"         }       ],       "details": [         {           "itemCount": 0,           "itemStatus": "REJECTED",           "updateDate": "23-09-2022"         }       ],       "subsidies": [         {           "type": "YANDEX_CASHBACK",           "amount": 0.5         }       ],       "requiredInstanceTypes": [         "CIS"       ],       "tags": [         "ULTIMA"       ]     }   ],   "subsidies": [     {       "type": "YANDEX_CASHBACK",       "amount": 0.5     }   ],   "delivery": {     "id": "example",     "type": "DELIVERY",     "serviceName": "example",     "price": 0.5,     "deliveryPartnerType": "SHOP",     "courier": {       "fullName": "example",       "phone": "example",       "phoneExtension": "example",       "vehicleNumber": "example",       "vehicleDescription": "example"     },     "dates": {       "fromDate": "23-09-2022",       "toDate": "23-09-2022",       "fromTime": "12:00:00",       "toTime": "12:00:00",       "realDeliveryDate": "23-09-2022"     },     "region": {       "id": 0,       "name": "example",       "type": "OTHER",       "parent": null     },     "address": {       "country": "example",       "postcode": "example",       "city": "example",       "district": "example",       "subway": "example",       "street": "example",       "house": "example",       "estate": "example",       "block": "example",       "building": "example",       "entrance": "example",       "entryphone": "example",       "floor": "example",       "apartment": "example",       "phone": "example",       "recipient": "example",       "gps": {         "latitude": 0.5,         "longitude": 0.5       }     },     "vat": "NO_VAT",     "deliveryServiceId": 0,     "logisticPointId": 1,     "liftType": "NOT_NEEDED",     "liftPrice": 0.5,     "outletCode": "example",     "outletStorageLimitDate": "23-09-2022",     "dispatchType": "UNKNOWN",     "tracks": [       {         "trackCode": "example",         "deliveryServiceId": 0       }     ],     "shipments": [       {         "id": 0,         "shipmentDate": "23-09-2022",         "shipmentTime": "example",         "tracks": [           {}         ],         "boxes": [           {}         ]       }     ],     "estimated": true,     "eacType": "MERCHANT_TO_COURIER",     "eacCode": "example",     "receiveCode": "example"   },   "buyer": {     "id": "example",     "lastName": "example",     "firstName": "example",     "middleName": "example",     "type": "PERSON"   },   "notes": "example",   "taxSystem": "OSN",   "cancelRequested": true,   "expiryDate": "23-09-2022 09:12:41",   "sourcePlatform": "MARKET" } ``` |

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Changing the statuses of multiple orders

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/status-update`

**The method is available for models: [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express), [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs) and [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Changes the statuses of several orders.

Possible status changes:

- If the store has confirmed and prepared the order for shipment, then the order from the status `"status": "PROCESSING"`and the processing stage `"substatus": "STARTED"` it needs to be converted to the status `"status": "PROCESSING"` and the processing stage `"substatus": "READY_TO_SHIP"`.
- If the store has confirmed the order, but cannot fulfill it (for example, the product is listed in the database, but is not in stock or does not have the desired color), then the order status is `"status": "PROCESSING"` and the processing stage `"substatus": "STARTED"` it needs to be converted to the status `"status": "CANCELLED"` with the reason for the cancellation of the order `"substatus": "SHOP_FAILED"`.
- If the store has prepared an order for shipment, but cannot complete it (for example, the last item was damaged or defective), then the order status is `"status": "PROCESSING"` and the processing stage `"substatus": "READY_TO_SHIP"` it needs to be converted to the status `"status": "CANCELLED"` with the reason for the cancellation of the order `"substatus": "SHOP_FAILED"`.

Full information about the status model DBS-orders: [How order statuses change](https://yandex.ru/dev/market/partner-api/doc/en/concepts/dbs-order-status-model).

**Как подтвердить LaaS-заказ**

To confirm the draft order, send the status `"status": "PROCESSING"` with a sub-status `"substatus": "STARTED"`.

Confirmation of the order created with the parameter `draft` an equal `false`, not required.

**Как отменить LaaS-заказ**

Send the status `"status": "CANCELLED"` with the reason for the cancellation of the order `"substatus": "SHOP_FAILED"`.

If the request is completed successfully, the cancellation will occur after a while. [How to check the operation status](https://yandex.ru/dev/market/partner-api/doc/en/reference/operations/getOperations)

| **⚙️ Limit:** 10 000 orders per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/status-update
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
  "orders": [
    {
      "id": 0,
      "status": "PLACING",
      "substatus": "RESERVATION_EXPIRED"
    }
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *orders* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: integer  The order ID. | | *status* | **Type**: string  Order status:   - `PLACING` — It is being processed and is being prepared for reservation. - `RESERVED` — reserved, but under-issued (only for LaaS). - `UNPAID` — issued, but not yet paid (if payment is selected at checkout). - `PROCESSING` — it is under processing. - `DELIVERY` — transferred to the delivery service. - `PICKUP` — delivered to the pick-up point. - `DELIVERED` — received by the buyer. - `CANCELLED` — cancelled. - `PENDING` — awaiting processing by the seller. - `PARTIALLY_RETURNED` — partially returned. - `RETURNED` — returned in full. - `UNKNOWN` — unknown status.   Other values may also be returned. You don't need to process them.  *Enum:* `PLACING`, `RESERVED`, `UNPAID`, `PROCESSING`, `DELIVERY`, `PICKUP`, `DELIVERED`, `CANCELLED`, `PENDING`, `PARTIALLY_RETURNED`, `RETURNED`, `UNKNOWN` | | *substatus* | **Type**: string  Order processing stage (status `PROCESSING`) or the reason for the cancellation of the order (status `CANCELLED`).   - Order values in the status `PROCESSING`:    - `STARTED` — The order has been confirmed, and it can be processed.   - `READY_TO_SHIP` — the order is assembled and ready for shipment. - Order values in the status `CANCELLED`:    - `RESERVATION_EXPIRED` — The customer did not complete the reserved order within 10 minutes.   - `USER_NOT_PAID` — the buyer did not pay for the order (for the type of payment `PREPAID`) for 30 minutes.   - `USER_UNREACHABLE` — couldn't contact the buyer. To cancel with this reason, the following conditions must be met:      - at least 3 calls from 8 to 21 in the buyer's time zone;     - the break between the first and third calls is at least 90 minutes;     - the connection is no shorter than 5 seconds. If at least one of these conditions is not met (except when the number is unavailable), you will not be able to cancel the order. A response with the error code 400 will be returned.   - `USER_CHANGED_MIND` — the customer cancelled the order for personal reasons.   - `USER_REFUSED_DELIVERY` — the buyer was not satisfied with the terms of delivery.   - `USER_REFUSED_PRODUCT` — the product did not fit the buyer.   - `SHOP_FAILED` — the store cannot complete the order.   - `USER_REFUSED_QUALITY` — the buyer was not satisfied with the quality of the product.   - `USER_IDENTIFICATION_MISMATCH` — The buyer's identification document does not match the data in the order.   - `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED` — It was canceled because there was no band.   - `REPLACING_ORDER` — the buyer decided to replace the product with another one on his own initiative.   - `PROCESSING_EXPIRED` — the value is no longer used.   - `PICKUP_EXPIRED` — The shelf life of the order at the pick-up point has expired.   - `TOO_MANY_DELIVERY_DATE_CHANGES` — the order has been postponed too many times.   - `TOO_LONG_DELIVERY` — The order is taking too long to be delivered.   - `INCORRECT_PERSONAL_DATA` — For an order from abroad, the recipient's information is incorrect, and the order will not be checked at customs. - `TECHNICAL_ERROR` — a technical error on the Market's side. Contact support.   Other values may also be returned. You don't need to process them.  *Enum:* `RESERVATION_EXPIRED`, `USER_NOT_PAID`, `USER_UNREACHABLE`, `USER_CHANGED_MIND`, `USER_REFUSED_DELIVERY`, `USER_REFUSED_PRODUCT`, `SHOP_FAILED`, `USER_REFUSED_QUALITY`, `REPLACING_ORDER`, `PROCESSING_EXPIRED`, `PENDING_EXPIRED`, `SHOP_PENDING_CANCELLED`, `PENDING_CANCELLED`, `USER_FRAUD`, `RESERVATION_FAILED`, `USER_PLACED_OTHER_ORDER`, `USER_BOUGHT_CHEAPER`, `MISSING_ITEM`, `BROKEN_ITEM`, `WRONG_ITEM`, `PICKUP_EXPIRED`, `DELIVERY_PROBLEMS`, `LATE_CONTACT`, `CUSTOM`, `DELIVERY_SERVICE_FAILED`, `WAREHOUSE_FAILED_TO_SHIP`, `DELIVERY_SERVICE_UNDELIVERED`, `PREORDER`, `AWAIT_CONFIRMATION`, `STARTED`, `PACKAGING`, `READY_TO_SHIP`, `SHIPPED`, `ASYNC_PROCESSING`, `WAITING_USER_INPUT`, `WAITING_BANK_DECISION`, `BANK_REJECT_CREDIT_OFFER`, `CUSTOMER_REJECT_CREDIT_OFFER`, `CREDIT_OFFER_FAILED`, `AWAIT_DELIVERY_DATES_CONFIRMATION`, `SERVICE_FAULT`, `DELIVERY_SERVICE_RECEIVED`, `USER_RECEIVED`, `WAITING_FOR_STOCKS`, `AS_PART_OF_MULTI_ORDER`, `READY_FOR_LAST_MILE`, `LAST_MILE_STARTED`, `ANTIFRAUD`, `DELIVERY_USER_NOT_RECEIVED`, `DELIVERY_SERVICE_DELIVERED`, `DELIVERED_USER_NOT_RECEIVED`, `USER_WANTED_ANOTHER_PAYMENT_METHOD`, `USER_RECEIVED_TECHNICAL_ERROR`, `USER_FORGOT_TO_USE_BONUS`, `DELIVERY_SERVICE_NOT_RECEIVED`, `DELIVERY_SERVICE_LOST`, `SHIPPED_TO_WRONG_DELIVERY_SERVICE`, `DELIVERED_USER_RECEIVED`, `WAITING_TINKOFF_DECISION`, `COURIER_SEARCH`, `COURIER_FOUND`, `COURIER_IN_TRANSIT_TO_SENDER`, `COURIER_ARRIVED_TO_SENDER`, `COURIER_RECEIVED`, `COURIER_NOT_FOUND`, `COURIER_NOT_DELIVER_ORDER`, `COURIER_RETURNS_ORDER`, `COURIER_RETURNED_ORDER`, `WAITING_USER_DELIVERY_INPUT`, `PICKUP_SERVICE_RECEIVED`, `PICKUP_USER_RECEIVED`, `CANCELLED_COURIER_NOT_FOUND`, `COURIER_NOT_COME_FOR_ORDER`, `DELIVERY_NOT_MANAGED_REGION`, `INCOMPLETE_CONTACT_INFORMATION`, `INCOMPLETE_MULTI_ORDER`, `INAPPROPRIATE_WEIGHT_SIZE`, `TECHNICAL_ERROR`, `SORTING_CENTER_LOST`, `COURIER_SEARCH_NOT_STARTED`, `LOST`, `AWAIT_PAYMENT`, `AWAIT_LAVKA_RESERVATION`, `USER_WANTS_TO_CHANGE_ADDRESS`, `FULL_NOT_RANSOM`, `PRESCRIPTION_MISMATCH`, `DROPOFF_LOST`, `DROPOFF_CLOSED`, `DELIVERY_TO_STORE_STARTED`, `USER_WANTS_TO_CHANGE_DELIVERY_DATE`, `WRONG_ITEM_DELIVERED`, `DAMAGED_BOX`, `AWAIT_DELIVERY_DATES`, `LAST_MILE_COURIER_SEARCH`, `PICKUP_POINT_CLOSED`, `LEGAL_INFO_CHANGED`, `USER_HAS_NO_TIME_TO_PICKUP_ORDER`, `DELIVERY_CUSTOMS_ARRIVED`, `DELIVERY_CUSTOMS_CLEARED`, `FIRST_MILE_DELIVERY_SERVICE_RECEIVED`, `AWAIT_AUTO_DELIVERY_DATES`, `AWAIT_USER_PERSONAL_DATA`, `NO_PERSONAL_DATA_EXPIRED`, `CUSTOMS_PROBLEMS`, `AWAIT_CASHIER`, `WAITING_POSTPAID_BUDGET_RESERVATION`, `AWAIT_SERVICEABLE_CONFIRMATION`, `POSTPAID_BUDGET_RESERVATION_FAILED`, `AWAIT_CUSTOM_PRICE_CONFIRMATION`, `READY_FOR_PICKUP`, `TOO_MANY_DELIVERY_DATE_CHANGES`, `TOO_LONG_DELIVERY`, `DEFERRED_PAYMENT`, `POSTPAID_FAILED`, `INCORRECT_PERSONAL_DATA`, `CUSTOMS_FAILED_MARKET`, `CUSTOMS_FAILED_USER_COMMERCIAL_ITEMS`, `CUSTOMS_FAILED_USER_DUTY_NOT_PAID`, `CUSTOMS_FAILED_USER_INVALID_PERSONAL_DATA`, `CUSTOMS_FAILED_USER_ADDITIONAL_DATA_NOT_PROVIDED`, `AWAIT_PAYMENT_AFTER_DELIVERY`, `AWAIT_USER_STEAM_FAST_URL`, `USER_IDENTIFICATION_MISMATCH`, `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED`, `UNKNOWN` |  The list of orders.  *Min items:* `1`  *Max items:* `30` **Example** ``` [   {     "id": 0,     "status": "PLACING",     "substatus": "RESERVATION_EXPIRED"   } ] ``` |

### Responses

### 200 OK

Information about updated order statuses is returned.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "orders": [
      {
        "id": 0,
        "status": "PLACING",
        "substatus": "RESERVATION_EXPIRED",
        "updateStatus": "OK",
        "errorDetails": "example",
        "operation": {}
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *orders* | **Type**: object[] |  |  | | --- | --- | | *errorDetails* | **Type**: string  Error when changing the order status. It contains a description of the error and the order ID.  Returned if the parameter `updateStatus` takes the value `ERROR`.  *Example:* `example` | | *id* | **Type**: integer  The order ID. | | *operation* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: string  ID of the operation.  *Min length:* `1`  *Max length:* `1000`  *Example:* `example` | | *type* | **Type**: string  Type of operation:  - `ORDER_RECIPIENT_UPDATE` — changing the recipient's data. - `ORDER_DELIVERY_INTERVAL_UPDATE` — changing the delivery date interval. - `ORDER_STATUS_UPDATE` — updating the order status to cancel it. - `RETURN_CANCELLATION` — cancellation of the refund. *Enum:* `ORDER_RECIPIENT_UPDATE`, `ORDER_DELIVERY_INTERVAL_UPDATE`, `ORDER_STATUS_UPDATE`, `RETURN_CANCELLATION` |  Information about the operation. **Example** ``` {   "id": "example",   "type": "ORDER_RECIPIENT_UPDATE" } ``` | | *status* | **Type**: string  Order status:  - `PLACING` — It is being processed and is being prepared for reservation. - `RESERVED` — reserved, but under-issued (only for LaaS). - `UNPAID` — issued, but not yet paid (if payment is selected at checkout). - `PROCESSING` — it is under processing. - `DELIVERY` — transferred to the delivery service. - `PICKUP` — delivered to the pick-up point. - `DELIVERED` — received by the buyer. - `CANCELLED` — cancelled. - `PENDING` — awaiting processing by the seller. - `PARTIALLY_RETURNED` — partially returned. - `RETURNED` — returned in full. - `UNKNOWN` — unknown status. Other values may also be returned. You don't need to process them.  *Enum:* `PLACING`, `RESERVED`, `UNPAID`, `PROCESSING`, `DELIVERY`, `PICKUP`, `DELIVERED`, `CANCELLED`, `PENDING`, `PARTIALLY_RETURNED`, `RETURNED`, `UNKNOWN` | | *substatus* | **Type**: string  Order processing stage (status `PROCESSING`) or the reason for the cancellation of the order (status `CANCELLED`).  - Order values in the status `PROCESSING`:    - `STARTED` — The order has been confirmed, and it can be processed.   - `READY_TO_SHIP` — the order is assembled and ready for shipment. - Order values in the status `CANCELLED`:    - `RESERVATION_EXPIRED` — The customer did not complete the reserved order within 10 minutes.   - `USER_NOT_PAID` — the buyer did not pay for the order (for the type of payment `PREPAID`) for 30 minutes.   - `USER_UNREACHABLE` — couldn't contact the buyer. To cancel with this reason, the following conditions must be met:      - at least 3 calls from 8 to 21 in the buyer's time zone;     - the break between the first and third calls is at least 90 minutes;     - the connection is no shorter than 5 seconds. If at least one of these conditions is not met (except when the number is unavailable), you will not be able to cancel the order. A response with the error code 400 will be returned.   - `USER_CHANGED_MIND` — the customer cancelled the order for personal reasons.   - `USER_REFUSED_DELIVERY` — the buyer was not satisfied with the terms of delivery.   - `USER_REFUSED_PRODUCT` — the product did not fit the buyer.   - `SHOP_FAILED` — the store cannot complete the order.   - `USER_REFUSED_QUALITY` — the buyer was not satisfied with the quality of the product.   - `USER_IDENTIFICATION_MISMATCH` — The buyer's identification document does not match the data in the order.   - `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED` — It was canceled because there was no band.   - `REPLACING_ORDER` — the buyer decided to replace the product with another one on his own initiative.   - `PROCESSING_EXPIRED` — the value is no longer used.   - `PICKUP_EXPIRED` — The shelf life of the order at the pick-up point has expired.   - `TOO_MANY_DELIVERY_DATE_CHANGES` — the order has been postponed too many times.   - `TOO_LONG_DELIVERY` — The order is taking too long to be delivered.   - `INCORRECT_PERSONAL_DATA` — For an order from abroad, the recipient's information is incorrect, and the order will not be checked at customs. - `TECHNICAL_ERROR` — a technical error on the Market's side. Contact support. Other values may also be returned. You don't need to process them.  *Enum:* `RESERVATION_EXPIRED`, `USER_NOT_PAID`, `USER_UNREACHABLE`, `USER_CHANGED_MIND`, `USER_REFUSED_DELIVERY`, `USER_REFUSED_PRODUCT`, `SHOP_FAILED`, `USER_REFUSED_QUALITY`, `REPLACING_ORDER`, `PROCESSING_EXPIRED`, `PENDING_EXPIRED`, `SHOP_PENDING_CANCELLED`, `PENDING_CANCELLED`, `USER_FRAUD`, `RESERVATION_FAILED`, `USER_PLACED_OTHER_ORDER`, `USER_BOUGHT_CHEAPER`, `MISSING_ITEM`, `BROKEN_ITEM`, `WRONG_ITEM`, `PICKUP_EXPIRED`, `DELIVERY_PROBLEMS`, `LATE_CONTACT`, `CUSTOM`, `DELIVERY_SERVICE_FAILED`, `WAREHOUSE_FAILED_TO_SHIP`, `DELIVERY_SERVICE_UNDELIVERED`, `PREORDER`, `AWAIT_CONFIRMATION`, `STARTED`, `PACKAGING`, `READY_TO_SHIP`, `SHIPPED`, `ASYNC_PROCESSING`, `WAITING_USER_INPUT`, `WAITING_BANK_DECISION`, `BANK_REJECT_CREDIT_OFFER`, `CUSTOMER_REJECT_CREDIT_OFFER`, `CREDIT_OFFER_FAILED`, `AWAIT_DELIVERY_DATES_CONFIRMATION`, `SERVICE_FAULT`, `DELIVERY_SERVICE_RECEIVED`, `USER_RECEIVED`, `WAITING_FOR_STOCKS`, `AS_PART_OF_MULTI_ORDER`, `READY_FOR_LAST_MILE`, `LAST_MILE_STARTED`, `ANTIFRAUD`, `DELIVERY_USER_NOT_RECEIVED`, `DELIVERY_SERVICE_DELIVERED`, `DELIVERED_USER_NOT_RECEIVED`, `USER_WANTED_ANOTHER_PAYMENT_METHOD`, `USER_RECEIVED_TECHNICAL_ERROR`, `USER_FORGOT_TO_USE_BONUS`, `DELIVERY_SERVICE_NOT_RECEIVED`, `DELIVERY_SERVICE_LOST`, `SHIPPED_TO_WRONG_DELIVERY_SERVICE`, `DELIVERED_USER_RECEIVED`, `WAITING_TINKOFF_DECISION`, `COURIER_SEARCH`, `COURIER_FOUND`, `COURIER_IN_TRANSIT_TO_SENDER`, `COURIER_ARRIVED_TO_SENDER`, `COURIER_RECEIVED`, `COURIER_NOT_FOUND`, `COURIER_NOT_DELIVER_ORDER`, `COURIER_RETURNS_ORDER`, `COURIER_RETURNED_ORDER`, `WAITING_USER_DELIVERY_INPUT`, `PICKUP_SERVICE_RECEIVED`, `PICKUP_USER_RECEIVED`, `CANCELLED_COURIER_NOT_FOUND`, `COURIER_NOT_COME_FOR_ORDER`, `DELIVERY_NOT_MANAGED_REGION`, `INCOMPLETE_CONTACT_INFORMATION`, `INCOMPLETE_MULTI_ORDER`, `INAPPROPRIATE_WEIGHT_SIZE`, `TECHNICAL_ERROR`, `SORTING_CENTER_LOST`, `COURIER_SEARCH_NOT_STARTED`, `LOST`, `AWAIT_PAYMENT`, `AWAIT_LAVKA_RESERVATION`, `USER_WANTS_TO_CHANGE_ADDRESS`, `FULL_NOT_RANSOM`, `PRESCRIPTION_MISMATCH`, `DROPOFF_LOST`, `DROPOFF_CLOSED`, `DELIVERY_TO_STORE_STARTED`, `USER_WANTS_TO_CHANGE_DELIVERY_DATE`, `WRONG_ITEM_DELIVERED`, `DAMAGED_BOX`, `AWAIT_DELIVERY_DATES`, `LAST_MILE_COURIER_SEARCH`, `PICKUP_POINT_CLOSED`, `LEGAL_INFO_CHANGED`, `USER_HAS_NO_TIME_TO_PICKUP_ORDER`, `DELIVERY_CUSTOMS_ARRIVED`, `DELIVERY_CUSTOMS_CLEARED`, `FIRST_MILE_DELIVERY_SERVICE_RECEIVED`, `AWAIT_AUTO_DELIVERY_DATES`, `AWAIT_USER_PERSONAL_DATA`, `NO_PERSONAL_DATA_EXPIRED`, `CUSTOMS_PROBLEMS`, `AWAIT_CASHIER`, `WAITING_POSTPAID_BUDGET_RESERVATION`, `AWAIT_SERVICEABLE_CONFIRMATION`, `POSTPAID_BUDGET_RESERVATION_FAILED`, `AWAIT_CUSTOM_PRICE_CONFIRMATION`, `READY_FOR_PICKUP`, `TOO_MANY_DELIVERY_DATE_CHANGES`, `TOO_LONG_DELIVERY`, `DEFERRED_PAYMENT`, `POSTPAID_FAILED`, `INCORRECT_PERSONAL_DATA`, `CUSTOMS_FAILED_MARKET`, `CUSTOMS_FAILED_USER_COMMERCIAL_ITEMS`, `CUSTOMS_FAILED_USER_DUTY_NOT_PAID`, `CUSTOMS_FAILED_USER_INVALID_PERSONAL_DATA`, `CUSTOMS_FAILED_USER_ADDITIONAL_DATA_NOT_PROVIDED`, `AWAIT_PAYMENT_AFTER_DELIVERY`, `AWAIT_USER_STEAM_FAST_URL`, `USER_IDENTIFICATION_MISMATCH`, `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED`, `UNKNOWN` | | *updateStatus* | **Type**: string  Has the order status changed:  - `OK` — the status has been changed. - `ERROR` — the status has not been changed. In this case, an error message will appear in the parameter `errorDetails`. *Enum:* `OK`, `ERROR` |  A list with updated orders. **Example** ``` [   {     "id": 0,     "status": "PLACING",     "substatus": "RESERVATION_EXPIRED",     "updateStatus": "OK",     "errorDetails": "example",     "operation": {       "id": "example",       "type": "ORDER_RECIPIENT_UPDATE"     }   } ] ``` |  The list of orders whose status has been updated. **Example** ``` {   "orders": [     {       "id": 0,       "status": "PLACING",       "substatus": "RESERVATION_EXPIRED",       "updateStatus": "OK",       "errorDetails": "example",       "operation": {         "id": "example",         "type": "ORDER_RECIPIENT_UPDATE"       }     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "orders": [
        {
          "id": 0,
          "status": "PLACING",
          "substatus": "RESERVATION_EXPIRED",
          "updateStatus": "OK",
          "errorDetails": "example",
          "operation": {
            "id": "example",
            "type": "ORDER_RECIPIENT_UPDATE"
          }
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Transfer of unit marking codes

`PUT https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/identifiers`

**The method is available for the [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Если вы работаете по модели FBS

Use the method [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/setOrderBoxLayout).

Transmits the labeling codes for the product units in the specified order to the Market. For more information about working with labeled products, see [Seller's information on the Market](https://yandex.ru/support/marketplace/orders/cz.html).

Labeling of goods in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) **optional** for orders from individuals, but **required** for business orders.

For the model DBS marking codes in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) are not checked in GIS MT — verification is performed only for models FBS and Express.

The following types of codes are accepted:

- Codes in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers Market Yandex Go).
- WIN for jewelry.
- RNPT and GTD for imported traceable goods.

For each item in the order that requires labeling, you need to provide a list of codes. — one for each item. For example, if there are two pairs of slippers and one pair of shoes in the order, you will get a list of two codes for the first position and a list of one code for the second.

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

PUT

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/identifiers
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

#### Body

application/json

```
{
  "items": [
    {
      "id": 0,
      "instances": [
        {
          "cis": "example",
          "uin": "example",
          "rnpt": "example",
          "gtd": "example",
          "countryCode": "RU"
        }
      ]
    }
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *items* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: integer  The product ID in the order.  It comes in the response of the method [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders) — parameter `id` in `items`. | | *instances* | **Type**: object[] |  |  | | --- | --- | | *cis* | **Type**: string  Identification code product units in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers of the Yandex Go Market).  Не экранируйте косую черту в коде символа-разделителя `\u001d`  ✅ `01030410947874432155Qbag!\u001d93Zjqw`  ❌ `01030410947874432155Qbag!\\u001d93Zjqw`  Escape slashes and quotation marks in other places according to the JSON rules.: `\\` and `\"`  *Example:* `example` | | *countryCode* | **Type**: string  The country of manufacture is in the ISO 3166-1 alpha-2 format. [How to get](https://yandex.ru/dev/market/partner-api/doc/en/reference/regions/getRegionsCodes)  *Min length:* `2`  *Max length:* `2`  *Pattern:* `^[A-Z]{2}$`  *Example:* `RU` | | *gtd* | **Type**: string  Cargo customs declaration.  It is a string of three numbers separated by a slash: XXXXXXXXXX/XXXXXXXX/XXXXXXXX.  The first part — the code of the customs office that registered the declaration for imported goods. Further — date and number of the declaration.  *Example:* `example` | | *rnpt* | **Type**: string  The registration number of the product batch.  It is a string of four numbers separated by slashes: XXXXXXXXXX/XXXXXXXX/XXXXXXXX/XXX.  The first part — the code of the customs office that registered the declaration for the shipment. Further — the date, number of the declaration and the number of the marked product in the declaration.  *Example:* `example` | | *uin* | **Type**: string  The unique identification number of the jewelry.  It is a 16-digit number.  *Example:* `example` |  A list of item labeling codes. **Example** ``` [   {     "cis": "example",     "uin": "example",     "rnpt": "example",     "gtd": "example",     "countryCode": "RU"   } ] ``` |  A list of items that require labeling. **Example** ``` [   {     "id": 0,     "instances": [       {         "cis": "example",         "uin": "example",         "rnpt": "example",         "gtd": "example",         "countryCode": "RU"       }     ]   } ] ``` |

### Responses

### 200 OK

Answer `200` indicates that the codes were successfully recorded. The response contains brief information about the marked products.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "items": [
      {
        "id": 0,
        "vat": "NO_VAT",
        "count": 0,
        "price": 0.5,
        "offerName": "example",
        "offerId": "example",
        "instances": [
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *items* | **Type**: object[] |  |  | | --- | --- | | *count* | **Type**: integer  The number of product units. | | *id* | **Type**: integer  The product ID in the order.  Allows you to identify the product within the order. | | *instances* | **Type**: object[] |  |  | | --- | --- | | *cis* | **Type**: string  The unit identification code in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) without a cryptotail or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers of the Yandex Go Market).  *Example:* `example` | | *cisFull* | **Type**: string  The unit identification code in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) with a cryptotail.  *Example:* `example` | | *countryCode* | **Type**: string  The country of manufacture is in the ISO 3166-1 alpha-2 format. [How to get](https://yandex.ru/dev/market/partner-api/doc/en/reference/regions/getRegionsCodes)  *Min length:* `2`  *Max length:* `2`  *Pattern:* `^[A-Z]{2}$`  *Example:* `RU` | | *gtd* | **Type**: string  Cargo customs declaration.  It is a string of three numbers separated by a slash: XXXXXXXXXX/XXXXXXXX/XXXXXXXX.  The first part — the code of the customs office that registered the declaration for imported goods. Further — date and number of the declaration.  *Example:* `example` | | *rnpt* | **Type**: string  The registration number of the product batch.  It is a string of four numbers separated by slashes: XXXXXXXXXX/XXXXXXXX/XXXXXXXX/XXX.  The first part — the code of the customs office that registered the declaration for the shipment. Further — the date, number of the declaration and the number of the marked product in the declaration.  *Example:* `example` | | *uin* | **Type**: string  Jewelry's UIN (16-digit code) The manufacturer receives a WIN when he registers the product in the control system for the turnover of precious metals and stones. — GIIS DMDK.  *Example:* `example` |  Transmitted marking codes.  *Min items:* `1` **Example** ``` [   {     "cis": "example",     "cisFull": "example",     "uin": "example",     "rnpt": "example",     "gtd": "example",     "countryCode": "RU"   } ] ``` | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *offerName* | **Type**: string  Product name.  *Example:* `example` | | *price* | **Type**: number  The price of the product. It is specified in the currency that was specified in the catalog. Separator of whole and fractional parts — point. | | *vat* | **Type**: string  VAT on the product or delivery:  - `NO_VAT` — VAT is not charged, it is used only for certain types of services. - `VAT_0` — VAT is 0%. For example, it is used when selling goods exported in the customs procedure of export, or when providing services for the international transportation of goods. - `VAT_10` — 10% VAT. For example, it is used in the sale of certain food and medical products. - `VAT_10_110` — VAT 10/110. 10% VAT, applicable only for prepayment. - `VAT_20` — VAT 20%. Basic VAT from 2019 to January 1, 2026. - `VAT_20_120` — VAT 20/120. VAT is 20%, applicable only for prepayment. - `VAT_18` — VAT 18%. Basic VAT until 2019. - `VAT_18_118` — VAT 18/118. VAT was used until January 1, 2019 for prepayment. - `VAT_12` — VAT is 12%. It is used only in Uzbekistan. - `VAT_05` — VAT is 5%. VAT for the simplified taxation system (USN). - `VAT_07` — VAT is 7%. VAT for the simplified taxation system (USN). - `VAT_22` — VAT is 22%. Basic VAT starting from January 1, 2026. - `UNKNOWN_VALUE` — unknown type. *Enum:* `NO_VAT`, `VAT_0`, `VAT_10`, `VAT_10_110`, `VAT_20`, `VAT_20_120`, `VAT_18`, `VAT_18_118`, `VAT_12`, `VAT_05`, `VAT_07`, `VAT_22`, `UNKNOWN_VALUE` |  The list of items in the order to be marked. **Example** ``` [   {     "id": 0,     "vat": "NO_VAT",     "count": 0,     "price": 0.5,     "offerName": "example",     "offerId": "example",     "instances": [       {         "cis": "example",         "cisFull": "example",         "uin": "example",         "rnpt": "example",         "gtd": "example",         "countryCode": "RU"       }     ]   } ] ``` |  Brief information about the marked goods. The parameter is returned if the response is `OK`. **Example** ``` {   "items": [     {       "id": 0,       "vat": "NO_VAT",       "count": 0,       "price": 0.5,       "offerName": "example",       "offerId": "example",       "instances": [         {           "cis": "example",           "cisFull": "example",           "uin": "example",           "rnpt": "example",           "gtd": "example",           "countryCode": "RU"         }       ]     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "items": [
        {
          "id": 0,
          "vat": "NO_VAT",
          "count": 0,
          "price": 0.5,
          "offerName": "example",
          "offerId": "example",
          "instances": [
            {}
          ]
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Marking code verification statuses

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/identifiers/status`

**The method is available for models: [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns the verification statuses of the marking codes in the order.

An order that contains jewelry or products with mandatory labeling in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/), can be converted to the status `READY_TO_SHIP`, only when:

1. In the method [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/setOrderBoxLayout) You will send the following information to Yandex.Market:

   - Win for each piece of jewelry in the order;
   - marking codes in the system «Честный ЗНАК» for all products in the order for which it is required.
2. All marking codes will be successfully verified.

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/identifiers/status
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

### Responses

### 200 OK

Information on checking the marking codes.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "items": [
      {
        "id": 0,
        "uin": [
          null
        ],
        "cis": [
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *items* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: integer  The product ID in the order. | | *cis* | **Type**: object[] |  |  | | --- | --- | | *status* | **Type**: string  The status of checking the marking code in the system «Честный ЗНАК»:  - `FAILED` — couldn't verify the code.  Please try again later or delete the marking code. - `IN_PROGRESS` — during the verification process. - `NOT_ON_VALIDATION` — the marking code has not been sent for verification. - `OK` — the check was successfully completed. - `INVALID` — verification failed. The sale of goods with this code is prohibited. *Enum:* `OK`, `FAILED`, `IN_PROGRESS`, `INVALID`, `NOT_ON_VALIDATION` | | *value* | **Type**: string  The marking code in the system «Честный ЗНАК».  *Example:* `example` | | *crptRequestDateTime* | **Type**: string<date-time>  **Only for the LaaS model**  The time of checking the marking code in [CRPT](https://crpt.ru/), on the basis of which a decision was made to sell the product.  *Example:* `2025-01-01T00:00:00Z` | | *crptRequestId* | **Type**: string  **Only for the LaaS model**  ID of the tag code verification request in [CRPT](https://crpt.ru/), on the basis of which a decision was made to sell the product.  *Example:* `example` | | *substatus* | **Type**: string  Detailing the error when checking the marking code in the system «Честный ЗНАК»:  - `WRONG_OWNER_INN` — verification failed. The INN of the code owner differs from the INN of the seller. - `CIS_VALIDATION_ERROR` — verification failed. - `CIS_GTIN_NOT_FOUND` — The marking code does not contain GTIN. - `CIS_SERIAL_NUMBER_NOT_FOUND` — The marking code does not contain a serial number. - `INVALID_SYMBOLS_FOUND` — The marking code contains invalid characters. - `CRYPTO_TAIL_FORMAT_MISMATCH_CIS_TYPE` — The format of the cryptographic signature does not correspond to the type of marking code. - `INVALID_CRYPTO_TAIL` — the cryptographic signature is not valid. - `INVALID_CRYPTO_KEY` — the cryptographic key is not valid. - `VERIFICATION_FAILED_IN_EMITTER_COUNTRY` — The marking code has not been verified in the country of the issuer. - `UNSUPPORTED_AI_FOUND` — The AI markings found in the code are not supported. - `CIS_NOT_FOUND_IN_GIS_MT` — the marking code was not found in ГИС МТ. - `NOT_PLACED_ON_MARKET` — The marking code has not been put into circulation. - `NOT_PRINTED_ON_PACKAGE` — The marking code is not printed on the package. - `EXPIRED_ITEM` — the marked product has expired. - `SALE_BLOCKED_BY_OGB` — The retail sale of products is blocked by the decision of the OGV. - `ITEM_SOLD` — the marked product has been sold. Returned only for the status `INVALID`.  *Enum:* `WRONG_OWNER_INN`, `CIS_VALIDATION_ERROR`, `CIS_GTIN_NOT_FOUND`, `CIS_SERIAL_NUMBER_NOT_FOUND`, `INVALID_SYMBOLS_FOUND`, `CRYPTO_TAIL_FORMAT_MISMATCH_CIS_TYPE`, `INVALID_CRYPTO_TAIL`, `INVALID_CRYPTO_KEY`, `VERIFICATION_FAILED_IN_EMITTER_COUNTRY`, `UNSUPPORTED_AI_FOUND`, `CIS_NOT_FOUND_IN_GIS_MT`, `NOT_PLACED_ON_MARKET`, `NOT_PRINTED_ON_PACKAGE`, `EXPIRED_ITEM`, `SALE_BLOCKED_BY_OGB`, `ITEM_SOLD` |  Information on checking the marking codes in the system «Честный ЗНАК».  *Min items:* `1` **Example** ``` [   {     "value": "example",     "status": "OK",     "substatus": "WRONG_OWNER_INN",     "crptRequestId": "example",     "crptRequestDateTime": "2025-01-01T00:00:00Z"   } ] ``` | | *uin* | **Type**: object[] |  |  | | --- | --- | | *status* | **Type**: string  LOGIN verification status:  - `FAILED` — failed verification. - `IN_PROGRESS` — during the verification process. - `NOT_ON_VALIDATION` — The WIN has not been sent for verification or not all the WINs in the order have been transferred. - `OK` — the check was successfully completed. *Enum:* `OK`, `IN_PROGRESS`, `FAILED`, `NOT_ON_VALIDATION` | | *value* | **Type**: string  WIN the product.  *Example:* `example` | | *substatus* | **Type**: string  Error details during verification УИНа.  - `UIN_MERCHANT_MISMATCH` — УИН does not belong to your store. - `UIN_MERCHANT_UNREGISTERED` — the store is not connected to the system ГИИС ДМДК. - `UIN_NO_DATA` — УИН not found or blocked. Returned only for the status `FAILED`.  *Enum:* `UIN_MERCHANT_MISMATCH`, `UIN_MERCHANT_UNREGISTERED`, `UIN_NO_DATA` |  Verification Information УИНов.  *Min items:* `1` **Example** ``` [   {     "value": "example",     "status": "OK",     "substatus": "UIN_MERCHANT_MISMATCH"   } ] ``` |  A list of product identifiers and information on checking codes. **Example** ``` [   {     "id": 0,     "uin": [       {         "value": "example",         "status": "OK",         "substatus": "UIN_MERCHANT_MISMATCH"       }     ],     "cis": [       {         "value": "example",         "status": "OK",         "substatus": "WRONG_OWNER_INN",         "crptRequestId": "example",         "crptRequestDateTime": "2025-01-01T00:00:00Z"       }     ]   } ] ``` |  Information on checking the marking codes. **Example** ``` {   "items": [     {       "id": 0,       "uin": [         {           "value": "example",           "status": "OK",           "substatus": "UIN_MERCHANT_MISMATCH"         }       ],       "cis": [         {           "value": "example",           "status": "OK",           "substatus": "WRONG_OWNER_INN",           "crptRequestId": "example",           "crptRequestDateTime": "2025-01-01T00:00:00Z"         }       ]     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "items": [
        {
          "id": 0,
          "uin": [
            {}
          ],
          "cis": [
            {}
          ]
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Sending the confirmation code

`PUT https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/verifyEac`

**The method is available for the [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Sends the confirmation code to the Market to verify it.

**If the store is configured to work with confirmation codes:**

In the parameter `delivery`, embedded in `order`, the parameter is returned `eacType` with the type `Enum` (type of confirmation code for order transfer) in the methods:

- [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders);
- [PUT v2/campaigns/{campaignId}/orders/{orderId}/status](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateOrderStatus).

Possible values:

- `MERCHANT_TO_COURIER` (temporarily non-refundable) — the seller transmits the code to the courier to receive a non-purchase;
- `COURIER_TO_MERCHANT` — The courier transmits the code to the seller to receive the order.

Parameter `eacType` returned for order statuses `COURIER_FOUND`, `COURIER_ARRIVED_TO_SENDER` and `DELIVERY_SERVICE_UNDELIVERED`. If the order has other statuses, the parameter may be omitted.

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

PUT

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/verifyEac
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

#### Body

application/json

```
{
  "code": "example"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *code* | **Type**: string  The code for confirming the EAPP.  *Example:* `example` |

### Responses

### 200 OK

The code verification was completed successfully.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "verificationResult": "ACCEPTED",
    "attemptsLeft": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *attemptsLeft* | **Type**: integer  The number of remaining code verification attempts.  It is refunded if the store has sent an incorrect code.  When all attempts are exhausted, the code will be updated. | | *verificationResult* | **Type**: string  Verification status of the confirmation code:  - `ACCEPTED` — the code is correct. - `REJECTED` — the code is incorrect. - `NEED_UPDATE` — Yandex.Market will send you a new code. The value is returned if the number of attempts to send the code is exceeded. *Enum:* `ACCEPTED`, `REJECTED`, `NEED_UPDATE` |  The result of the request execution. **Example** ``` {   "verificationResult": "ACCEPTED",   "attemptsLeft": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "verificationResult": "ACCEPTED",
      "attemptsLeft": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Removing items from an order or reducing their number

`PUT https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/items`

**The method is available for the [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Если вы работаете по модели FBS

Use the method [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/setOrderBoxLayout).

Deletes one or more items from the order if the store cannot deliver them all.

The order must have the status `"status": "PROCESSING"` the processing stage `"substatus": "STARTED"`. The composition cannot be changed after the transfer of the status. `"substatus": "READY_TO_SHIP"`.

Уменьшить количество одинаковых товаров

Pass the updated value in the parameter `count`.

Удалить товар из заказа

Pass the value `0` in the parameter `count` or don't pass it on `item`.

You cannot delete or reduce the quantity of an item if it:

- added by special offer;
- amounts to 99% of the order value;
- the only product in the order.

In this case, cancel the order. — in the method [PUT v2/campaigns/{campaignId}/orders/{orderId}/status](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateOrderStatus) send the order status `CANCELLED` with the reason for cancellation `SHOP_FAILED`.

#### How will the money be refunded

If the customer paid for the product at checkout, the Market will refund the money for the items removed from the order within two days:

- when paying with a bank card — from the moment when the store transfers the order to the status `SHIPPED`;
- when paying via Apple Pay or Google Pay — from the moment when the store removes the product from the order.

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

PUT

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/items
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

#### Body

application/json

```
{
  "items": [
    {
      "id": 0,
      "count": 0,
      "instances": [
        {
          "cis": "example",
          "uin": "example",
          "rnpt": "example",
          "gtd": "example",
          "countryCode": "RU"
        }
      ]
    }
  ],
  "reason": "PARTNER_REQUESTED_REMOVE"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *items* | **Type**: object[] |  |  | | --- | --- | | *count* | **Type**: integer  The new quantity of the product.  *Min value:* `0` | | *id* | **Type**: integer  The identifier of the product within the order.  You can get the ID using the method:   - [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders).   Required parameter. | | *instances* | **Type**: object[] |  |  | | --- | --- | | *cis* | **Type**: string  Identification code product units in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers of the Yandex Go Market).  Не экранируйте косую черту в коде символа-разделителя `\u001d`  ✅ `01030410947874432155Qbag!\u001d93Zjqw`  ❌ `01030410947874432155Qbag!\\u001d93Zjqw`  Escape slashes and quotation marks in other places according to the JSON rules.: `\\` and `\"`  *Example:* `example` | | *countryCode* | **Type**: string  The country of manufacture is in the ISO 3166-1 alpha-2 format. [How to get](https://yandex.ru/dev/market/partner-api/doc/en/reference/regions/getRegionsCodes)  *Min length:* `2`  *Max length:* `2`  *Pattern:* `^[A-Z]{2}$`  *Example:* `RU` | | *gtd* | **Type**: string  Cargo customs declaration.  It is a string of three numbers separated by a slash: XXXXXXXXXX/XXXXXXXX/XXXXXXXX.  The first part — the code of the customs office that registered the declaration for imported goods. Further — date and number of the declaration.  *Example:* `example` | | *rnpt* | **Type**: string  The registration number of the product batch.  It is a string of four numbers separated by slashes: XXXXXXXXXX/XXXXXXXX/XXXXXXXX/XXX.  The first part — the code of the customs office that registered the declaration for the shipment. Further — the date, number of the declaration and the number of the marked product in the declaration.  *Example:* `example` | | *uin* | **Type**: string  The unique identification number of the jewelry.  It is a 16-digit number.  *Example:* `example` |  Information about the labeling of product units.  In the request, specify all the items to be labeled.  A required parameter if the order from the business contains products that are subject to labeling in the system. ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers Market Yandex Go).  *Min items:* `1` **Example** ``` [   {     "cis": "example",     "uin": "example",     "rnpt": "example",     "gtd": "example",     "countryCode": "RU"   } ] ``` |  The list of products in the order.  If the store has not provided information about the product in the input data, it will be removed from the order.  Required parameter.  *Min items:* `1` **Example** ``` [   {     "id": 0,     "count": 0,     "instances": [       {         "cis": "example",         "uin": "example",         "rnpt": "example",         "gtd": "example",         "countryCode": "RU"       }     ]   } ] ``` |
| *reason* | **Type**: string  The reason why the order composition has been updated:   - `PARTNER_REQUESTED_REMOVE` — the store has deleted the product. - `USER_REQUESTED_REMOVE` — the buyer asked to delete the product.   *Enum:* `PARTNER_REQUESTED_REMOVE`, `USER_REQUESTED_REMOVE` |

### Responses

### 200 OK

Yandex. Market has successfully processed your request. No output is expected.

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Sending the parcel's track number

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/track`

**The method is available for the [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Transmits the tracking number to the Market, by which the buyer can track the parcel with his order through the delivery service. If customers can find out what stage of delivery their orders are at, customer confidence in your store can increase.

You can transfer the track number only if the order is in the status `PROCESSING`, `DELIVERY` or `PICKUP`.

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/track
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

#### Body

application/json

```
{
  "trackCode": "example",
  "deliveryServiceId": 0
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *deliveryServiceId* | **Type**: integer  The delivery service ID. Information about the delivery service can be obtained by requesting [GET delivery/services](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getDeliveryServices). |
| *trackCode* | **Type**: string  The parcel's track number.  *Example:* `example` |

### Responses

### 200 OK

The parcel's track number and the delivery service ID were successfully transmitted.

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

## Changing the order delivery date

`PUT https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/date`

**The method is available for the [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

The method changes the order delivery date in the status `PROCESSING` or `DELIVERY`. For orders with other statuses, the delivery date cannot be changed.

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

PUT

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/date
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

#### Body

application/json

```
{
  "dates": {
    "toDate": "2025-01-01"
  },
  "reason": "USER_MOVED_DELIVERY_DATES"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *dates* | **Type**: object |  |  | | --- | --- | | *toDate* | **Type**: string<date>  New order delivery date.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` |  Information about the new order delivery date. **Example** ``` {   "toDate": "2025-01-01" } ``` |
| *reason* | **Type**: string  The reason for postponing the delivery of the order. Possible reasons for the date change:   - `USER_MOVED_DELIVERY_DATES` — the customer asked to change the date, or you agreed to deliver the order earlier than the original date. In addition, it is indicated to confirm the delivery date of the goods on the order with a long (31-60 days) delivery. - `PARTNER_MOVED_DELIVERY_DATES` — the store cannot deliver the order on time.   *Enum:* `USER_MOVED_DELIVERY_DATES`, `PARTNER_MOVED_DELIVERY_DATES` |

### Responses

### 200 OK

Successful change of the delivery date.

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

## Order retention period extension

`PUT https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/storage-limit`

**The method is available for the [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Extends the shelf life of the order at the seller's pick-up point.

The order must have the following status `PICKUP`. The deadline can be extended only once, for no more than 30 days.

The new storage period can be obtained in the parameter `outletStorageLimitDate` in the method's response [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders).

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

PUT

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/storage-limit
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

#### Body

application/json

```
{
  "newDate": "2025-01-01"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *newDate* | **Type**: string<date>  The new date until which the order will be stored at the pick-up point.  The shelf life can be extended by no more than 30 days.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` |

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

## Information about the buyer — an individual

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/buyer`

**The method is available for the [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns information about the customer by the order ID.

Как получить информацию о покупателе, который является юридическим лицом

Use the request [POST v2/campaigns/{campaignId}/orders/{orderId}/business-buyer](https://yandex.ru/dev/market/partner-api/doc/en/reference/order-business-information/getOrderBusinessBuyerInfo).

You can receive the data only if the order is in the status `PROCESSING`, `DELIVERY` or `PICKUP`.

| **⚙️ Limit:** 3 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/buyer
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

### Responses

### 200 OK

Information about the buyer.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "id": "example",
    "lastName": "example",
    "firstName": "example",
    "middleName": "example",
    "type": "PERSON",
    "phone": "example",
    "trusted": true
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object **All of 2 types** - **Type**: object     |  |  |   | --- | --- |   | *type* | **Type**: string  Type of buyer:  - `PERSON` — a natural person. - `BUSINESS` — organization. *Enum:* `PERSON`, `BUSINESS` |   | *firstName* | **Type**: string  Name.  *Example:* `example` |   | *id* | **Type**: string  The buyer's ID.  *Example:* `example` |   | *lastName* | **Type**: string  Surname.  *Example:* `example` |   | *middleName* | **Type**: string  Middle name.  *Example:* `example` |     Information about the buyer with basic fields. **Example** ```   {     "id": "example",     "lastName": "example",     "firstName": "example",     "middleName": "example",     "type": "PERSON"   }   ``` - **Type**: object     |  |  |   | --- | --- |   | *phone* | **Type**: string  The buyer's fake phone number. Read more about these numbers. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/orders/dbs/call#fake-number).  Number format: `+<country code><region_code><phone number>`.  *Example:* `example` |   | *trusted* | **Type**: boolean  A trusted customer.  If the parameter `trusted` returned with the value `true`, The market has already verified the buyer — Don't call him. Process the order as usual and hand it over to the courier or take it to the PVZ.  If necessary, contact the buyer in the chat. [How to do it](https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/chats)  Read more about customer calls. [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/orders/dbs/call). |    **Example** ```   {     "phone": "example",     "trusted": true   }   ```  Information about the buyer and his phone number. **Example** ``` {   "id": "example",   "lastName": "example",   "firstName": "example",   "middleName": "example",   "type": "PERSON",   "phone": "example",   "trusted": true } ``` |

  **Example**

  ```
  {
    "result": {
      "id": "example",
      "lastName": "example",
      "firstName": "example",
      "middleName": "example",
      "type": "PERSON",
      "phone": "example",
      "trusted": true
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Cancellation of the order by the buyer

`PUT https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/cancellation/accept`

**The method is available for the [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Confirms or rejects the buyer's request to cancel the order, which has been sent to the delivery service.

The buyer can cancel the order during its processing or delivery. If the order is still being processed (status `PROCESSING`), you do not need to confirm the cancellation of the order — it will be canceled automatically.

If the order has already been sent to the delivery service (status `DELIVERY` or `PICKUP`) and the user cancelled it, you can notify the cancellation service within 48 hours.

- The delivery service found out about the cancellation before handing over the order to the buyer — confirm the cancellation with a request [PUT v2/campaigns/{campaignId}/orders/{orderId}/cancellation/accept](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/acceptOrderCancellation).
- The order has already been delivered — reject the cancellation using the same request. Then the customer will still have the order, and the money for it will not be refunded.

**How to find out about cancelled orders:**

- Pass the parameter `onlyWaitingForCancellationApprove` in the request [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders).
- In the office or via email — A cancellation notification will be sent to it.
- Enable API notifications. Yandex.Market will send you a request. [POST notification](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/reference/sendNotification) when there is a new request to cancel the order. [How to work with notifications](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/)

If you do not confirm or reject the cancellation within 48 hours, the order will be cancelled automatically.

| **⚙️ Limit:** 500 requests per hour |
| --- |

### Request

PUT

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/cancellation/accept
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

#### Body

application/json

```
{
  "accepted": true,
  "reason": "ORDER_DELIVERED"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *accepted* | **Type**: boolean  The decision to cancel the order:   - `true` — The order is cancelled, and the delivery service found out about the cancellation before handing the order over to the buyer. - `false` — The order is not canceled, as it has already been delivered to the buyer by courier or transferred to the order pick-up point. |
| *reason* | **Type**: string  Possible reasons why the order cannot be cancelled.   - `ORDER_DELIVERED` — the order has already been delivered. - `ORDER_IN_DELIVERY` — the order is already with the courier.   *Enum:* `ORDER_DELIVERED`, `ORDER_IN_DELIVERY` |

### Responses

### 200 OK

The response to the order cancellation was successfully transmitted.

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

## Transfer of digital goods keys

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/deliverDigitalGoods`

**The method is available for the [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs) model.**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Transfers the keys of the digital goods that the buyer ordered and paid for. After completing the request, yandex.Market will send him an email with the keys and activation instructions. If the email is delivered, yandex.Market will transfer the order to the final status. `DELIVERED`.

После передачи кода покупателю статус заказа изменится не сразу

Enable API notifications — Yandex.Market will send you a request. [POST notification](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/reference/sendNotification) When the order status changes to `DELIVERED`.

[How to work with notifications](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/)

The key must be transferred within 30 minutes after the order status changes. `PROCESSING`.

If one order includes several keys, send them all in one request.

Each product has a unique `id` pass it as a separate element in the array. `items`, and the product keys — in the array `codes`.

Пример

```
{
  "items": [
    {
      "id": 1,
      "codes": [
        "code1", "code2", "code3"
      ],
      "slip": "slip",
      "activate_till": "2025-02-18"
    },
    {
      "id": 2,
      "codes": [
        "code4", "code5", "code6"
      ],
      "slip": "slip",
      "activate_till": "2025-02-18"
    }
  ]
}
```

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/deliverDigitalGoods
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

#### Body

application/json

```
{
  "items": [
    {
      "id": 0,
      "codes": [
        "example"
      ],
      "slip": "example",
      "activate_till": "2025-01-01"
    }
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *items* | **Type**: object[] |  |  | | --- | --- | | *activate\_till* | **Type**: string<date>  The date before which you need to activate the keys. If the keys are valid indefinitely, specify any date in the distant future.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *id* | **Type**: integer  The product ID in the order.  It comes in the response of the method [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders) — parameter `id` in `items`. | | *slip* | **Type**: string  Activation instructions.  You can use HTML tags to format the text:   - <h>, <h1>, <h2> and so on — for headlines; - <br> and <p> — for line breaks; - <ol> — for a numbered list; - <ul> — for a bulleted list. - <li> — to create list items (must be inside <ol> or <ul>); - <div> — It is supported, but it does not affect the text display.   *Max length:* `10000`  *Example:* `example` | | *codes* | **Type**: string[] | null  Keys related to the product.  The field must be filled in.  *Min items:* `1`  *Max items:* `5000`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |  A list of products sold.  For a product with the same `id` pass a single element and an array `codes` by the number of keys.  *Min items:* `1`  *Max items:* `100` **Example** ``` [   {     "id": 0,     "codes": [       "example"     ],     "slip": "example",     "activate_till": "2025-01-01"   } ] ``` |

### Responses

### 200 OK

An empty answer.

Ответ `200` сам по себе не значит, что ключи переданы покупателю

If the email with the keys was delivered, yandex.Market will transfer the order to the final status. `DELIVERED`.

The order status can be found using the method [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders).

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

## Information about the buyer — a legal entity

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/business-buyer`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns information about the customer by the order ID.

Как получить информацию о покупателе, который является физическим лицом

Use the request [GET v2/campaigns/{campaignId}/orders/{orderId}/buyer](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getOrderBuyerInfo).

You can receive the data only if the order is in the status `PROCESSING`, `DELIVERY`, `PICKUP` or `DELIVERED`.

| **⚙️ Limit:** 3 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/business-buyer
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

### Responses

### 200 OK

Information about the buyer.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "inn": "example",
    "kpp": "example",
    "organizationName": "example",
    "organizationJurAddress": "example"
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
  | *result* | **Type**: object |  |  | | --- | --- | | *inn* | **Type**: string  INN.  *Example:* `example` | | *kpp* | **Type**: string  Checkpoint.  *Example:* `example` | | *organizationJurAddress* | **Type**: string  Legal address.  *Example:* `example` | | *organizationName* | **Type**: string  Name of the legal entity.  *Example:* `example` |  Information about the buyer. **Example** ``` {   "inn": "example",   "kpp": "example",   "organizationName": "example",   "organizationJurAddress": "example" } ``` |

  **Example**

  ```
  {
    "result": {
      "inn": "example",
      "kpp": "example",
      "organizationName": "example",
      "organizationJurAddress": "example"
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Information about documents

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/documents`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns information about documents by order ID.

You can receive the data after the order status changes. `DELIVERED`.

| **⚙️ Limit:** 3 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/documents
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

### Responses

### 200 OK

Information about the documents.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "upd": {
      "status": "READY",
      "number": "example",
      "date": "2025-01-01"
    },
    "ukd": {
      "status": "READY",
      "number": "example",
      "date": "2025-01-01"
    },
    "torgTwelve": {
      "status": "READY",
      "number": "example",
      "date": "2025-01-01"
    },
    "sf": {
      "status": "READY",
      "number": "example",
      "date": "2025-01-01"
    },
    "ksf": {
      "status": "READY",
      "number": "example",
      "date": "2025-01-01"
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | | *ksf* | **Type**: object |  |  | | --- | --- | | *date* | **Type**: string<date>  The date the document was created.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *number* | **Type**: string  Document number.  *Example:* `example` | | *status* | **Type**: string  Document status:  - `READY` — ready. - `NOT_READY` — I'm not ready. *Enum:* `READY`, `NOT_READY` |  Information about the document. **Example** ``` {   "status": "READY",   "number": "example",   "date": "2025-01-01" } ``` | | *sf* | **Type**: object |  |  | | --- | --- | | *date* | **Type**: string<date>  The date the document was created.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *number* | **Type**: string  Document number.  *Example:* `example` | | *status* | **Type**: string  Document status:  - `READY` — ready. - `NOT_READY` — I'm not ready. *Enum:* `READY`, `NOT_READY` |  Information about the document. **Example** ``` {   "status": "READY",   "number": "example",   "date": "2025-01-01" } ``` | | *torgTwelve* | **Type**: object |  |  | | --- | --- | | *date* | **Type**: string<date>  The date the document was created.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *number* | **Type**: string  Document number.  *Example:* `example` | | *status* | **Type**: string  Document status:  - `READY` — ready. - `NOT_READY` — I'm not ready. *Enum:* `READY`, `NOT_READY` |  Information about the document. **Example** ``` {   "status": "READY",   "number": "example",   "date": "2025-01-01" } ``` | | *ukd* | **Type**: object |  |  | | --- | --- | | *date* | **Type**: string<date>  The date the document was created.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *number* | **Type**: string  Document number.  *Example:* `example` | | *status* | **Type**: string  Document status:  - `READY` — ready. - `NOT_READY` — I'm not ready. *Enum:* `READY`, `NOT_READY` |  Information about the document. **Example** ``` {   "status": "READY",   "number": "example",   "date": "2025-01-01" } ``` | | *upd* | **Type**: object |  |  | | --- | --- | | *date* | **Type**: string<date>  The date the document was created.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *number* | **Type**: string  Document number.  *Example:* `example` | | *status* | **Type**: string  Document status:  - `READY` — ready. - `NOT_READY` — I'm not ready. *Enum:* `READY`, `NOT_READY` |  Information about the document. **Example** ``` {   "status": "READY",   "number": "example",   "date": "2025-01-01" } ``` |  Information about the documents. **Example** ``` {   "upd": {     "status": "READY",     "number": "example",     "date": "2025-01-01"   },   "ukd": {     "status": "READY",     "number": "example",     "date": "2025-01-01"   },   "torgTwelve": {     "status": "READY",     "number": "example",     "date": "2025-01-01"   },   "sf": {     "status": "READY",     "number": "example",     "date": "2025-01-01"   },   "ksf": {     "status": "READY",     "number": "example",     "date": "2025-01-01"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "upd": {
        "status": "READY",
        "number": "example",
        "date": "2025-01-01"
      },
      "ukd": {
        "status": "READY",
        "number": "example",
        "date": "2025-01-01"
      },
      "torgTwelve": {
        "status": "READY",
        "number": "example",
        "date": "2025-01-01"
      },
      "sf": {
        "status": "READY",
        "number": "example",
        "date": "2025-01-01"
      },
      "ksf": {
        "status": "READY",
        "number": "example",
        "date": "2025-01-01"
      }
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Creating an order

`POST https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/orders/create`

**The method is available for the [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas) model.**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Creates a new order if the required quantity of goods is in the Market warehouse.

Specify `courierDelivery` for courier delivery or `pickupDelivery` for delivery to the pick-up point. Do not pass both parameters at the same time.

Parameter value `draft`:

- `true` — Yandex.Market will create an order with the status `RESERVED` and it will wait for confirmation from the store. When you are ready, send the status `PROCESSING` with a sub-status `STARTED` in the method [PUT v2/campaigns/{campaignId}/orders/{orderId}/status](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateOrderStatus). If you do not do this within an hour after creating the order, yandex.Market will cancel it.
- `false` — Yandex.Market will create an order with the status `PROCESSING` with a sub-status `STARTED` confirmation is not required.

Parameter Value `fake`:

- `true` — test order. Allows you to check the operation of the store and its API on [test orders](https://yandex.ru/dev/market/partner-api/doc/en/concepts/sandbox). Such an order will not be shipped and does not affect the remaining balance.
- `false` — the real order.

Перед вызовом метода

Get available shipping options — [POST v2/campaigns/{campaignId}/delivery-options](https://yandex.ru/dev/market/partner-api/doc/en/reference/delivery-options/getDeliveryOptions).

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/orders/create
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
  "order": {
    "externalOrderId": "example",
    "itemsDelivery": [
      {
        "warehouseId": 1,
        "items": [
          {}
        ],
        "deliveryDateInterval": {
          "fromDate": "2025-01-01",
          "toDate": "2025-01-01"
        },
        "deliveryTimeInterval": {
          "fromTime": "example",
          "toTime": "example"
        }
      }
    ],
    "destination": {
      "pickupDelivery": {
        "logisticPointId": 1
      },
      "courierDelivery": {
        "address": {},
        "notes": "example"
      }
    },
    "customer": {
      "firstName": "example",
      "lastName": "example",
      "middleName": "example",
      "phone": "example"
    },
    "packaging": {
      "packageType": "WHITELABEL"
    },
    "paymentType": "PREPAID",
    "draft": false,
    "fake": false
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *order* | **Type**: object |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *customer* | **Type**: object |  |  | | --- | --- | | *firstName* | **Type**: string  Name.  *Min length:* `1`  *Max length:* `512`  *Example:* `example` | | *lastName* | **Type**: string  Surname.  *Min length:* `1`  *Max length:* `512`  *Example:* `example` | | *phone* | **Type**: string  Phone number.  Format: `+<country code><region_code><phone number>`.  *Min length:* `5`  *Max length:* `16`  *Pattern:* `^\+[0-9]+$`  *Example:* `example` | | *middleName* | **Type**: string  Middle name.  *Min length:* `1`  *Max length:* `512`  *Example:* `example` |  Details of the recipient of the order or the sender of the refund. **Example** ``` {   "firstName": "example",   "lastName": "example",   "middleName": "example",   "phone": "example" } ``` | | *destination* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *courierDelivery* | **Type**: object |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *address* | **Type**: object **All of 2 types** - **Type**: object     |  |  |   | --- | --- |   | *fullAddress* | **Type**: string  The full address, down to the house number.  *Min length:* `1`  *Max length:* `512`  *Example:* `example` |     The delivery address. **Example** ```   {     "fullAddress": "example"   }   ``` - **Type**: object     |  |  |   | --- | --- |   | *apartment* | **Type**: string  Apartment or office number.  *Min length:* `1`  *Max length:* `16`  *Example:* `example` |   | *entrance* | **Type**: string  Entrance number.  *Min length:* `1`  *Max length:* `16`  *Example:* `example` |   | *floor* | **Type**: integer  Floor. |    **Example** ```   {     "entrance": "example",     "floor": 0,     "apartment": "example"   }   ```  The delivery address. **Example** ``` {   "fullAddress": "example",   "entrance": "example",   "floor": 0,   "apartment": "example" } ``` | | *notes* | **Type**: string  Comment on the order.  *Min length:* `1`  *Max length:* `3000`  *Example:* `example` |  Information about courier delivery.  Do not transmit together with `pickupDelivery`. **Example** ``` {   "address": {     "fullAddress": "example",     "entrance": "example",     "floor": 0,     "apartment": "example"   },   "notes": "example" } ``` | | *pickupDelivery* | **Type**: object |  |  | | --- | --- | | *logisticPointId* | **Type**: integer  ID of the pick-up point.  It can be found using the method [POST v1/businesses/{businessId}/logistics-points](https://yandex.ru/dev/market/partner-api/doc/en/reference/logistic-points/getLogisticPoints).  *Min value:* `1` |  Information about delivery to the pick-up point.  Do not transmit together with `courierDelivery`. **Example** ``` {   "logisticPointId": 1 } ``` |  Delivery information.  Do not transmit at the same time `courierDelivery` and `pickupDelivery`. **Example** ``` {   "pickupDelivery": {     "logisticPointId": 1   },   "courierDelivery": {     "address": {       "fullAddress": "example",       "entrance": "example",       "floor": 0,       "apartment": "example"     },     "notes": "example"   } } ``` | | *externalOrderId* | **Type**: string  The external order ID in the store's system.  *Min length:* `1`  *Example:* `example` | | *itemsDelivery* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *deliveryDateInterval* | **Type**: object |  |  | | --- | --- | | *fromDate* | **Type**: string<date>  The beginning of the interval.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *toDate* | **Type**: string<date>  End of the interval.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` |  The range of delivery dates. **Example** ``` {   "fromDate": "2025-01-01",   "toDate": "2025-01-01" } ``` | | *items* | **Type**: object[]  The list of products in the order.  Within a single query, all values are `offerId` they must be unique. It is not allowed to transfer two objects with the same name. `offerId`.  *Min items:* `1`  *Max items:* `1000` **Example** ``` [   {     "offerId": "example",     "count": 1,     "price": {       "value": 0,       "currencyId": "RUR"     }   } ] ``` | | *warehouseId* | **Type**: integer  ID of the fulfillment warehouse of the Market.  Get it using the method [POST v2/campaigns/{campaignId}/delivery-options](https://yandex.ru/dev/market/partner-api/doc/en/reference/delivery-options/getDeliveryOptions).  *Min value:* `1` | | *deliveryTimeInterval* | **Type**: object |  |  | | --- | --- | | *fromTime* | **Type**: string  The beginning of the interval.  Format: `HH:MM`.  *Pattern:* `^([0-1][0-9]&#124;2[0-3]):[0-5][0-9]$`  *Example:* `example` | | *toTime* | **Type**: string  End of the interval.  Format: `HH:MM`.  *Pattern:* `^([0-1][0-9]&#124;2[0-3]):[0-5][0-9]$`  *Example:* `example` |  The delivery time interval. **Example** ``` {   "fromTime": "example",   "toTime": "example" } ``` |  The list of products in the order.  *Min items:* `1`  *Max items:* `1000` **Example** ``` [   {     "warehouseId": 1,     "items": [       {         "offerId": "example",         "count": 1,         "price": {}       }     ],     "deliveryDateInterval": {       "fromDate": "2025-01-01",       "toDate": "2025-01-01"     },     "deliveryTimeInterval": {       "fromTime": "example",       "toTime": "example"     }   } ] ``` | | *packaging* | **Type**: object |  |  | | --- | --- | | *packageType* | **Type**: string  Packaging requirements:   - `WHITELABEL` — box. - `BRAND` — branded packaging the store.   If you don't pass it `packageType`, the order will arrive in a box or without packaging.  *Enum:* `WHITELABEL`, `BRAND` |  Rules for packing goods in an order. **Example** ``` {   "packageType": "WHITELABEL" } ``` | | *paymentType* | **Type**: string  Order payment type:   - `PREPAID` — payment at checkout.   *Const:* `PREPAID`  *Example:* `example` | | *draft* | **Type**: boolean  Indicates whether an order draft has been created.   - `true` — Yandex.Market will create an order with the status `RESERVED` and it will wait for confirmation from the store. - `false` — Yandex.Market will create an order with the status `PROCESSING` with a sub-status `STARTED` and it will start processing it, no additional confirmations are required.   *Default:* `false` | | *fake* | **Type**: boolean  Indicates a test order.   - `true` — allows you to check the operation of the store and its API on [test orders](https://yandex.ru/dev/market/partner-api/doc/en/concepts/sandbox). Such an order will not be shipped and does not affect the remaining balance. - `false` — the real order.   *Default:* `false` |  Order information.  Transmit the selected delivery option from the method response [POST v1/campaigns/{campaignId}/delivery-options](https://yandex.ru/dev/market/partner-api/doc/en/reference/delivery-options/getDeliveryOptions). **Example** ``` {   "externalOrderId": "example",   "itemsDelivery": [     {       "warehouseId": 1,       "items": [         {}       ],       "deliveryDateInterval": {         "fromDate": "2025-01-01",         "toDate": "2025-01-01"       },       "deliveryTimeInterval": {         "fromTime": "example",         "toTime": "example"       }     }   ],   "destination": {     "pickupDelivery": {       "logisticPointId": 1     },     "courierDelivery": {       "address": {         "fullAddress": "example",         "entrance": "example",         "floor": 0,         "apartment": "example"       },       "notes": "example"     }   },   "customer": {     "firstName": "example",     "lastName": "example",     "middleName": "example",     "phone": "example"   },   "packaging": {     "packageType": "WHITELABEL"   },   "paymentType": "PREPAID",   "draft": false,   "fake": false } ``` |

### Responses

### 200 OK

Information about created orders.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "orders": [
      {
        "id": 0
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

  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  | | --- | --- | --- | --- | | *orders* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: integer  The order ID. |  Orders created.  *Min items:* `1` **Example** ``` [   {     "id": 0   } ] ``` |  Information about created orders.  One order for each warehouse. **Example** ``` {   "orders": [     {       "id": 0     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "orders": [
        {
          "id": 0
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Changing the order

`POST https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/orders/update`

**The method is available for the [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas) model.**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Changes in the order:

- recipient's details;
- the courier delivery date interval.

Transmit only the information that you want to change. If necessary, you can edit both the recipient's details and the delivery interval at the same time.

The order can be changed in any status before delivery to the buyer or cancellation (`DELIVERED` or `CANCELLED`).

Данные заказа обновляются не мгновенно

The changes are applied within a few minutes and only if the operation is completed successfully. [How to check the operation status](https://yandex.ru/dev/market/partner-api/doc/en/reference/operations/getOperations)

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/orders/update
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
  "order": {
    "id": 0,
    "deliveryInterval": {
      "deliveryDateInterval": {
        "fromDate": "2025-01-01",
        "toDate": "2025-01-01"
      },
      "deliveryTimeInterval": {
        "fromTime": "example",
        "toTime": "example"
      }
    },
    "customer": {
      "firstName": "example",
      "lastName": "example",
      "middleName": "example",
      "phone": "example"
    }
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *order* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  The ID of the order that needs changes. | | *customer* | **Type**: object |  |  | | --- | --- | | *firstName* | **Type**: string  Name.  *Min length:* `1`  *Max length:* `512`  *Example:* `example` | | *lastName* | **Type**: string  Surname.  *Min length:* `1`  *Max length:* `512`  *Example:* `example` | | *phone* | **Type**: string  Phone number.  Format: `+<country code><region_code><phone number>`.  *Min length:* `5`  *Max length:* `16`  *Pattern:* `^\+[0-9]+$`  *Example:* `example` | | *middleName* | **Type**: string  Middle name.  *Min length:* `1`  *Max length:* `512`  *Example:* `example` |  Details of the recipient of the order or the sender of the refund. **Example** ``` {   "firstName": "example",   "lastName": "example",   "middleName": "example",   "phone": "example" } ``` | | *deliveryInterval* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *deliveryDateInterval* | **Type**: object |  |  | | --- | --- | | *fromDate* | **Type**: string<date>  The beginning of the interval.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *toDate* | **Type**: string<date>  End of the interval.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` |  The range of delivery dates. **Example** ``` {   "fromDate": "2025-01-01",   "toDate": "2025-01-01" } ``` | | *deliveryTimeInterval* | **Type**: object |  |  | | --- | --- | | *fromTime* | **Type**: string  The beginning of the interval.  Format: `HH:MM`.  *Pattern:* `^([0-1][0-9]&#124;2[0-3]):[0-5][0-9]$`  *Example:* `example` | | *toTime* | **Type**: string  End of the interval.  Format: `HH:MM`.  *Pattern:* `^([0-1][0-9]&#124;2[0-3]):[0-5][0-9]$`  *Example:* `example` |  The delivery time interval. **Example** ``` {   "fromTime": "example",   "toTime": "example" } ``` |  Date and time intervals. **Example** ``` {   "deliveryDateInterval": {     "fromDate": "2025-01-01",     "toDate": "2025-01-01"   },   "deliveryTimeInterval": {     "fromTime": "example",     "toTime": "example"   } } ``` |  Information that needs to be changed. **Example** ``` {   "id": 0,   "deliveryInterval": {     "deliveryDateInterval": {       "fromDate": "2025-01-01",       "toDate": "2025-01-01"     },     "deliveryTimeInterval": {       "fromTime": "example",       "toTime": "example"     }   },   "customer": {     "firstName": "example",     "lastName": "example",     "middleName": "example",     "phone": "example"   } } ``` |

### Responses

### 200 OK

Information about the order modification operation.

Ответ `200` не значит, что данные изменены

If the request is successful, it will happen after a while. [How to check the operation status](https://yandex.ru/dev/market/partner-api/doc/en/reference/operations/getOperations)

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "operations": [
      {
        "id": "example",
        "type": "ORDER_RECIPIENT_UPDATE"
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
  | *result* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *operations* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: string  ID of the operation.  *Min length:* `1`  *Max length:* `1000`  *Example:* `example` | | *type* | **Type**: string  Type of operation:  - `ORDER_RECIPIENT_UPDATE` — changing the recipient's data. - `ORDER_DELIVERY_INTERVAL_UPDATE` — changing the delivery date interval. - `ORDER_STATUS_UPDATE` — updating the order status to cancel it. - `RETURN_CANCELLATION` — cancellation of the refund. *Enum:* `ORDER_RECIPIENT_UPDATE`, `ORDER_DELIVERY_INTERVAL_UPDATE`, `ORDER_STATUS_UPDATE`, `RETURN_CANCELLATION` |  Information about running order modification operations.  *Min items:* `1` **Example** ``` [   {     "id": "example",     "type": "ORDER_RECIPIENT_UPDATE"   } ] ``` |  Information about the order modification operation. **Example** ``` {   "operations": [     {       "id": "example",       "type": "ORDER_RECIPIENT_UPDATE"     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "operations": [
        {
          "id": "example",
          "type": "ORDER_RECIPIENT_UPDATE"
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Getting time intervals for order changes

`POST https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/orders/update-options`

**The method is available for the [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas) model.**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Retrieves the list of available intervals for changing the date and time of courier delivery.

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/orders/update-options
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
  "id": 0,
  "orderUpdateOption": "UPDATE_DELIVERY_INTERVAL"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *id* | **Type**: integer  The order ID. |
| *orderUpdateOption* | **Type**: string  Type of order change:   - `UPDATE_DELIVERY_INTERVAL` — changing the courier delivery interval.   *Default:* `UPDATE_DELIVERY_INTERVAL`  *Const:* `UPDATE_DELIVERY_INTERVAL` |

### Responses

### 200 OK

A list of available intervals.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "deliveryIntervals": {
      "availableDeliveryIntervals": [
        {}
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *deliveryIntervals* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *availableDeliveryIntervals* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *deliveryDateInterval* | **Type**: object |  |  | | --- | --- | | *fromDate* | **Type**: string<date>  The beginning of the interval.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *toDate* | **Type**: string<date>  End of the interval.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` |  The range of delivery dates. **Example** ``` {   "fromDate": "2025-01-01",   "toDate": "2025-01-01" } ``` | | *deliveryTimeInterval* | **Type**: object |  |  | | --- | --- | | *fromTime* | **Type**: string  The beginning of the interval.  Format: `HH:MM`.  *Pattern:* `^([0-1][0-9]&#124;2[0-3]):[0-5][0-9]$`  *Example:* `example` | | *toTime* | **Type**: string  End of the interval.  Format: `HH:MM`.  *Pattern:* `^([0-1][0-9]&#124;2[0-3]):[0-5][0-9]$`  *Example:* `example` |  The delivery time interval. **Example** ``` {   "fromTime": "example",   "toTime": "example" } ``` |  Date and time intervals.  If there are no available intervals, an empty array is returned.  *Min items:* `0` **Example** ``` [   {     "deliveryDateInterval": {       "fromDate": "2025-01-01",       "toDate": "2025-01-01"     },     "deliveryTimeInterval": {       "fromTime": "example",       "toTime": "example"     }   } ] ``` |  Available intervals for courier delivery.  Returned only for the type of change `UPDATE_DELIVERY_INTERVAL`. **Example** ``` {   "availableDeliveryIntervals": [     {       "deliveryDateInterval": {         "fromDate": "2025-01-01",         "toDate": "2025-01-01"       },       "deliveryTimeInterval": {         "fromTime": "example",         "toTime": "example"       }     }   ] } ``` |  A list of available intervals. **Example** ``` {   "deliveryIntervals": {     "availableDeliveryIntervals": [       {         "deliveryDateInterval": {           "fromDate": "2025-01-01",           "toDate": "2025-01-01"         },         "deliveryTimeInterval": {           "fromTime": "example",           "toTime": "example"         }       }     ]   } } ``` |

  **Example**

  ```
  {
    "result": {
      "deliveryIntervals": {
        "availableDeliveryIntervals": [
          {
            "deliveryDateInterval": {},
            "deliveryTimeInterval": {}
          }
        ]
      }
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Transferring orders to the next shipment

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/orders/transfer`

**The method is available for the [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Transfers the specified orders from the specified shipment to the next shipment. [What is a shipment?](https://yandex.ru/support/marketplace/orders/fbs/process.html#ship)

Use this request if you don't have time to collect and pack your orders on time.

Такие переносы снижают индекс качества магазина

This request is intended for exceptional cases. If you reschedule orders too often, the store will face restrictions. [What are the limitations?](https://yandex.ru/support/marketplace/quality/score/fbs.html)

You can transfer orders if there is more than half an hour left before the shipment is formed.

The transfer does not happen instantly, but takes several minutes.

| **⚙️ Limit:** 200 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/orders/transfer
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *shipmentId* | **Type**: integer  Shipment ID.  *Min value:* `1` |

#### Body

application/json

```
{
  "orderIds": [
    0
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *orderIds* | **Type**: integer[]  A list of orders that you don't have time to prepare.  *Min items:* `1`  *Max items:* `500`  *Unique items:* `true` **Example** ``` [   0 ] ``` |

### Responses

### 200 OK

The request to reschedule orders has been verified and accepted, and they will be rescheduled in a few minutes.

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

## Ready‑made label-sticker for the box in the order

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/shipments/{shipmentId}/boxes/{boxId}/label`

**The method is available for models: [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Generates a label sticker for the box in the order and returns the label to PDF‑ the file.

To display the external order ID on the label, pass it in the method [POST v2/campaigns/{campaignId}/orders/{orderId}/external-id](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateExternalOrderId).

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/shipments/{shipmentId}/boxes/{boxId}/label
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *boxId* | **Type**: integer  The ID of the box. |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |
| *shipmentId* | **Type**: integer    Pass any number to get the correct one. URL.    ID of the cargo area. |

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  Setting up the placement of shortcuts on the page. If there is no parameter, it is returned PDF with format labels A7. Placing labels on a page PDF-file:   - `A9_HORIZONTALLY` — the label is 58 × 40 mm in size, without margins, close to the format A9. Пример ярлыка для продавцов Маркета Image of a horizontal format label A9 for Market sellers Пример ярлыка для продавцов Market Yandex Go An image of a horizontal label in A9 format for Market Yandex Go sellers - `A9` — the label is 40x58 mm in size without margins, close to the A9 format. Пример ярлыка для продавцов Маркета Image of the vertical label format A9 for Market sellers Пример ярлыка для продавцов Market Yandex Go Image of the vertical label format A9 for sellers of the Yandex Go Market - `A7` — the label is 75 × 120 mm (80.4 × 125.6 mm including margins), close to the format A7. Пример ярлыка для продавцов Маркета An image of an A7 format label for Market sellers Пример ярлыка для продавцов Market Yandex Go Image of the format label A7 for sellers of the Yandex Go Market - `A4` — on the A4 sheet there is a label of the format that is selected in the seller's office on the Market. — go to the page **Orders** → **Orders and shipments** → on the tab of the desired work model, click **Label format**.   *Enum:* `A9_HORIZONTALLY`, `A9`, `A7`, `A4` |

### Responses

### 200 OK

PDF‑a file with labels for the box. The file contains one page with a shortcut.

#### Body

application/pdf

**Type:** string

**Format:** binary

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Ready‑made labels-stickers for all boxes in one order

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/labels`

**The method is available for models: [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Returns PDF-a file with labels that need to be pasted on the boxes before shipment. Details about why they are needed and what they look like are described [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/orders/fbs/packaging/marking.html).

You need to pass the order ID and one optional parameter that controls the layout to the input. PDF- the file.

To display the external order ID on the label, pass it in the method [POST v2/campaigns/{campaignId}/orders/{orderId}/external-id](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateExternalOrderId).

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/labels
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  Setting up the placement of shortcuts on the page. If there is no parameter, it is returned PDF with format labels A7. Placing labels on a page PDF-file:   - `A9_HORIZONTALLY` — the label is 58 × 40 mm in size, without margins, close to the format A9. Пример ярлыка для продавцов Маркета Image of a horizontal format label A9 for Market sellers Пример ярлыка для продавцов Market Yandex Go An image of a horizontal label in A9 format for Market Yandex Go sellers - `A9` — the label is 40x58 mm in size without margins, close to the A9 format. Пример ярлыка для продавцов Маркета Image of the vertical label format A9 for Market sellers Пример ярлыка для продавцов Market Yandex Go Image of the vertical label format A9 for sellers of the Yandex Go Market - `A7` — the label is 75 × 120 mm (80.4 × 125.6 mm including margins), close to the format A7. Пример ярлыка для продавцов Маркета An image of an A7 format label for Market sellers Пример ярлыка для продавцов Market Yandex Go Image of the format label A7 for sellers of the Yandex Go Market - `A4` — on the A4 sheet there is a label of the format that is selected in the seller's office on the Market. — go to the page **Orders** → **Orders and shipments** → on the tab of the desired work model, click **Label format**.   *Enum:* `A9_HORIZONTALLY`, `A9`, `A7`, `A4` |

### Responses

### 200 OK

PDF‑a file with labels for all the boxes.

#### Body

application/pdf

**Type:** string

**Format:** binary

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Data for self-label production

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/labels/data`

**The method is available for models: [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns information on labels that are glued to boxes in the order.

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/labels/data
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

### Responses

### 200 OK

Information for printing labels.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "orderId": 0,
    "placesNumber": 0,
    "url": "example",
    "parcelBoxLabels": [
      {
        "url": "example",
        "supplierName": "example",
        "deliveryServiceName": "example",
        "orderId": 0,
        "orderNum": "example",
        "recipientName": "example",
        "boxId": 0,
        "fulfilmentId": "example",
        "place": "example",
        "weight": "example",
        "deliveryServiceId": "example",
        "deliveryAddress": "example",
        "shipmentDate": "example"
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  | | --- | --- | | *orderId* | **Type**: integer  The order ID. | | *parcelBoxLabels* | **Type**: object[] |  |  | | --- | --- | | *boxId* | **Type**: integer  The ID of the box. | | *deliveryServiceId* | **Type**: string  The delivery service ID. Information about the delivery service can be obtained by requesting [GET delivery/services](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getDeliveryServices).  *Example:* `example` | | *deliveryServiceName* | **Type**: string  The legal name of the delivery service.  *Example:* `example` | | *fulfilmentId* | **Type**: string  The ID of the box in the store's information system.  Returned in the format: `The order number on the Market is the box number.`. For example, `7206821‑1`, `7206821‑2` and so on .  *Example:* `example` | | *orderId* | **Type**: integer  The order ID in the Market system. | | *orderNum* | **Type**: string  The order ID in the store's information system.  Matches with `orderId` if the Market does not know the order number in the store's system.  *Example:* `example` | | *place* | **Type**: string  The box number in the order. Returned in the format: `seat number/total number of seats`.  *Example:* `example` | | *recipientName* | **Type**: string  Last name and initials of the recipient of the order.  *Example:* `example` | | *supplierName* | **Type**: string  The legal name of the store.  *Example:* `example` | | *url* | **Type**: string  *Min length:* `1`  *Max length:* `2000`  *Example:* `example` | | *weight* | **Type**: string  The total weight of all items in the order.  Returned in the format `weight kg`.  *Example:* `example` | | *deliveryAddress* | **Type**: string  Recipient's address.  *Example:* `example` | | *shipmentDate* | **Type**: string  Date of shipment in the format `dd.MM.yyyy`.  *Example:* `example` |  Information on the label. **Example** ``` [   {     "url": "example",     "supplierName": "example",     "deliveryServiceName": "example",     "orderId": 0,     "orderNum": "example",     "recipientName": "example",     "boxId": 0,     "fulfilmentId": "example",     "place": "example",     "weight": "example",     "deliveryServiceId": "example",     "deliveryAddress": "example",     "shipmentDate": "example"   } ] ``` | | *placesNumber* | **Type**: integer  The number of boxes in the order. | | *url* | **Type**: string  *Min length:* `1`  *Max length:* `2000`  *Example:* `example` |  Data for printing the label. **Example** ``` {   "orderId": 0,   "placesNumber": 0,   "url": "example",   "parcelBoxLabels": [     {       "url": "example",       "supplierName": "example",       "deliveryServiceName": "example",       "orderId": 0,       "orderNum": "example",       "recipientName": "example",       "boxId": 0,       "fulfilmentId": "example",       "place": "example",       "weight": "example",       "deliveryServiceId": "example",       "deliveryAddress": "example",       "shipmentDate": "example"     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "orderId": 0,
      "placesNumber": 0,
      "url": "example",
      "parcelBoxLabels": [
        {
          "url": "example",
          "supplierName": "example",
          "deliveryServiceName": "example",
          "orderId": 0,
          "orderNum": "example",
          "recipientName": "example",
          "boxId": 0,
          "fulfilmentId": "example",
          "place": "example",
          "weight": "example",
          "deliveryServiceId": "example",
          "deliveryAddress": "example",
          "shipmentDate": "example"
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Getting information about the ability to print labels

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/orders/info`

**The method is available for the [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns information about the ability to print labels for orders in a shipment.

| **⚙️ Limit:** 200 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/orders/info
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *shipmentId* | **Type**: integer  Shipment ID.  *Min value:* `1` |

### Responses

### 200 OK

Information on orders that are suitable/unsuitable for printing labels in the shipment.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "orderIdsWithLabels": [
      0
    ],
    "orderIdsWithoutLabels": [
      0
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

  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  | | --- | --- | | *orderIdsWithLabels* | **Type**: integer[]  The IDs of the orders in the shipment for which labels can be printed.  *Unique items:* `true` **Example** ``` [   0 ] ``` | | *orderIdsWithoutLabels* | **Type**: integer[]  The IDs of the orders in the shipment for which labels cannot be printed.  *Unique items:* `true` **Example** ``` [   0 ] ``` |  Valid/invalid labels for orders in the shipment. **Example** ``` {   "orderIdsWithLabels": [     0   ],   "orderIdsWithoutLabels": [     0   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "orderIdsWithLabels": [
        0
      ],
      "orderIdsWithoutLabels": [
        0
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Information about non-purchase or refund

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/returns/{returnId}`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/comparison).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Receives information on one non-purchase or refund.

Подключите API-уведомления

Yandex.Market will send you a request. [POST notification](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/reference/sendNotification) when there is a new non-purchase or refund.

[How to work with notifications](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/)

| **⚙️ Limit:** 7 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/returns/{returnId}
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |
| *returnId* | **Type**: integer  ID of a non-purchase or refund. |

### Responses

### 200 OK

Non-purchase or refund details.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "id": 0,
    "orderId": 0,
    "creationDate": "2020-02-02T14:30:30+03:00",
    "updateDate": "2020-02-02T14:30:30+03:00",
    "refundStatus": "STARTED_BY_USER",
    "logisticPickupPoint": {
      "id": 0,
      "name": "example",
      "address": {
        "country": "Россия",
        "city": "Москва",
        "street": "Стрелецкая улица",
        "house": "9к2",
        "postcode": "123518"
      },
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
      {
        "marketSku": 1,
        "shopSku": "example",
        "count": 0,
        "decisions": [
          null
        ],
        "instances": [
          null
        ],
        "tracks": [
          null
        ]
      }
    ],
    "returnType": "UNREDEEMED",
    "fastReturn": true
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  ID of a non-purchase or refund. | | *items* | **Type**: object[] |  |  | | --- | --- | | *count* | **Type**: integer  The number of product units. | | *shopSku* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *decisions* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *amount* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` | | *comment* | **Type**: string  Comment.  *Example:* `example` | | *count* | **Type**: integer  The number of product units. | | *decisionType* | **Type**: string  Refund decision:  - `FAST_REFUND_MONEY` — return the money to the buyer without returning the product. - `REFUND_MONEY` — refund the money for the product to the buyer. - `REFUND_MONEY_INCLUDING_SHIPMENT` — refund the buyer the money for the product and the return shipment. - `REPAIR` — repair the product. - `REPLACE` — replace the product. - `SEND_TO_EXAMINATION` — take the product for examination. - `DECLINE_REFUND` — refuse a refund. - `PARTIAL_MONEY_REFUND` — partial refund. - `OTHER_DECISION` — another solution. - `UNKNOWN` — not specified. *Enum:* `FAST_REFUND_MONEY`, `REFUND_MONEY`, `REFUND_MONEY_INCLUDING_SHIPMENT`, `REPAIR`, `REPLACE`, `SEND_TO_EXAMINATION`, `DECLINE_REFUND`, `PARTIAL_MONEY_REFUND`, `OTHER_DECISION`, `UNKNOWN` | | *images* | **Type**: string[] | null  A list of hash codes of product photos from the buyer.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` | | *partnerCompensation* | **Type**: integer  Вместо него используйте `partnerCompensationAmount`.  Compensation for return shipping in pennies. | | *partnerCompensationAmount* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` | | *reasonType* | **Type**: string  Reasons for the refund:  - `BAD_QUALITY` — defective product (there are disadvantages). - `DOES_NOT_FIT` — the product did not fit. - `WRONG_ITEM` — The wrong product was delivered. - `DAMAGE_DELIVERY` — the product is damaged during delivery. - `LOYALTY_FAIL` — it is impossible to identify the perpetrator of the marriage/re-abortion. - `CONTENT_FAIL` — an erroneous product description is the fault of Yandex.Market. - `DELIVERY_FAIL` — the product was not delivered. - `UNKNOWN` — the reason is not known. *Enum:* `BAD_QUALITY`, `DOES_NOT_FIT`, `WRONG_ITEM`, `DAMAGE_DELIVERY`, `LOYALTY_FAIL`, `CONTENT_FAIL`, `DELIVERY_FAIL`, `UNKNOWN` | | *refundAmount* | **Type**: integer  Вместо него используйте `amount`.  The refund amount is in kopecks. | | *returnItemId* | **Type**: integer  The product ID in the refund. | | *subreasonType* | **Type**: string  Details of the reasons for the refund:  - `DOES_NOT_FIT`:    - `USER_DID_NOT_LIKE` — I didn't like the product.   - `USER_CHANGED_MIND` — changed my mind about buying.   - `DELIVERED_TOO_LONG` — I changed my mind about buying because of the long delivery time. - `BAD_QUALITY`:    - `BAD_PACKAGE` — the factory packaging is damaged.   - `DAMAGED` — scratches, chips.   - `NOT_WORKING` — won't turn on, won't work.   - `INCOMPLETENESS` — incomplete (there are not enough parts in the set for the product).   - `WRAPPING_DAMAGED` — The shipping package is damaged.   - `ITEM_WAS_USED` — traces of use on the product.   - `BROKEN` — the product is broken.   - `BAD_FLOWERS` — low-quality flowers. - `WRONG_ITEM`:    - `WRONG_ITEM` — the wrong product.   - `WRONG_COLOR` — the color does not match the declared one.   - `DID_NOT_MATCH_DESCRIPTION` — the description or characteristics do not match the stated ones.   - `WRONG_ORDER` — someone else's order was delivered.   - `WRONG_AMOUNT_DELIVERED` — incorrect quantity of the product.   - `PARCEL_MISSING` — part of the order is missing.   - `INCOMPLETE` — the order was not delivered in full. - `UNKNOWN` — the details of the reason are not specified. *Enum:* `USER_DID_NOT_LIKE`, `USER_CHANGED_MIND`, `DELIVERED_TOO_LONG`, `BAD_PACKAGE`, `DAMAGED`, `NOT_WORKING`, `INCOMPLETENESS`, `WRONG_ITEM`, `WRONG_COLOR`, `DID_NOT_MATCH_DESCRIPTION`, `WRONG_ORDER`, `WRONG_AMOUNT_DELIVERED`, `WRAPPING_DAMAGED`, `ITEM_WAS_USED`, `BROKEN`, `BAD_FLOWERS`, `PARCEL_MISSING`, `INCOMPLETE`, `UNKNOWN` |  A list of refund solutions.  *Min items:* `1` **Example** ``` [   {     "returnItemId": 0,     "count": 0,     "comment": "example",     "reasonType": "BAD_QUALITY",     "subreasonType": "USER_DID_NOT_LIKE",     "decisionType": "FAST_REFUND_MONEY",     "refundAmount": 0,     "amount": {       "value": 0.5,       "currencyId": "RUR"     },     "partnerCompensation": 0,     "partnerCompensationAmount": {       "value": 0.5,       "currencyId": "RUR"     },     "images": [       "example"     ]   } ] ``` | | *instances* | **Type**: object[] |  |  | | --- | --- | | *cis* | **Type**: string  The unit identification code in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers Market Yandex Go).  *Example:* `example` | | *imei* | **Type**: string  The international identifier of the mobile equipment.  *Example:* `example` | | *status* | **Type**: string  The logistical status of a specific product:  - `CREATED` — refund has been created. - `RECEIVED` — The refund was accepted from the sender. - `IN_TRANSIT` — the return is on the way. - `READY_FOR_PICKUP` — The refund is ready to be issued to the store. - `PICKED` — The refund was issued to the store. - `RECEIVED_ON_FULFILLMENT` — The refund is accepted at the Market warehouse. - `CANCELLED` — The refund has been canceled. - `LOST` — the refund is lost. - `UTILIZED` — the refund has been disposed of. - `PREPARED_FOR_UTILIZATION` — the return is ready for disposal. - `EXPROPRIATED` — The items in the return are sent for resale. - `NOT_IN_DEMAND` — The refund was not picked up from the mail. *Enum:* `CREATED`, `RECEIVED`, `IN_TRANSIT`, `READY_FOR_PICKUP`, `PICKED`, `RECEIVED_ON_FULFILLMENT`, `CANCELLED`, `LOST`, `UTILIZED`, `PREPARED_FOR_UTILIZATION`, `EXPROPRIATED`, `NOT_IN_DEMAND` | | *stockType* | **Type**: string  Type of stock remaining:  - `FIT` — good enough. - `DEFECT` — defective. - `ANOMALY` — an anomaly. - `SURPLUS` — excess. - `EXPIRED` — overdue. - `MISGRADING` — re-sorting. - `UNDEFINED` — with an unknown status. - `INCORRECT_IMEI` — an item with an incorrect [IMEI](https://ru.wikipedia.org/wiki/IMEI). - `INCORRECT_SERIAL_NUMBER` — an item with an incorrect serial number. - `INCORRECT_CIS` — an item with an incorrect unit identification code in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers Market Yandex Go). - `PART_MISSING` — the shortage. - `NON_COMPLIENT` — a product with multiple inconsistencies. - `NOT_ACCEPTABLE` — a product that the Market does not accept. - `SERVICE` — service drain. - `MARKDOWN` — markdown. - `DEMO` — the demo. - `REPAIR` — repair. - `FIRMWARE` — the firmware. - `UNKNOWN` — unknown type of product. *Enum:* `FIT`, `DEFECT`, `ANOMALY`, `SURPLUS`, `EXPIRED`, `MISGRADING`, `UNDEFINED`, `INCORRECT_IMEI`, `INCORRECT_SERIAL_NUMBER`, `INCORRECT_CIS`, `PART_MISSING`, `NON_COMPLIENT`, `NOT_ACCEPTABLE`, `SERVICE`, `MARKDOWN`, `DEMO`, `REPAIR`, `FIRMWARE`, `UNKNOWN` |  A list of logistics return items.  *Min items:* `1` **Example** ``` [   {     "stockType": "FIT",     "status": "CREATED",     "cis": "example",     "imei": "example"   } ] ``` | | *marketSku* | **Type**: integer  The ID of the product card on the Market.  *Min value:* `1` | | *tracks* | **Type**: object[] |  |  | | --- | --- | | *trackCode* | **Type**: string  The track code of the mail item.  *Example:* `example` |  A list of track codes for mail items.  *Min items:* `1` **Example** ``` [   {     "trackCode": "example"   } ] ``` |  The list of items in non-purchase or return. **Example** ``` [   {     "marketSku": 1,     "shopSku": "example",     "count": 0,     "decisions": [       {         "returnItemId": 0,         "count": 0,         "comment": "example",         "reasonType": "BAD_QUALITY",         "subreasonType": "USER_DID_NOT_LIKE",         "decisionType": "FAST_REFUND_MONEY",         "refundAmount": 0,         "amount": {           "value": 0.5,           "currencyId": "RUR"         },         "partnerCompensation": 0,         "partnerCompensationAmount": {           "value": 0.5,           "currencyId": "RUR"         },         "images": [           "example"         ]       }     ],     "instances": [       {         "stockType": "FIT",         "status": "CREATED",         "cis": "example",         "imei": "example"       }     ],     "tracks": [       {         "trackCode": "example"       }     ]   } ] ``` | | *orderId* | **Type**: integer  The order number. | | *returnType* | **Type**: string  Type of filtration:  - `UNREDEEMED` — non-purchases. - `RETURN` — refunds. If you do not specify it, the response will include both non-purchases and refunds.  *Enum:* `UNREDEEMED`, `RETURN` | | *amount* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` | | *creationDate* | **Type**: string<date-time>  The date when the non-purchase or refund was created.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2020-02-02T14:30:30+03:00` | | *fastReturn* | **Type**: boolean  Is the option used? **A quick refund for a cheap marriage**.  Relevant only for `returnType=RETURN`. | | *logisticPickupPoint* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *address* | **Type**: object |  |  | | --- | --- | | *city* | **Type**: string  City.  *Example:* `Москва` | | *country* | **Type**: string  A country.  *Example:* `Россия` | | *house* | **Type**: string  The house number.  *Example:* `9к2` | | *postcode* | **Type**: string  Postal code.  *Example:* `123518` | | *street* | **Type**: string  Street.  *Example:* `Стрелецкая улица` |  The delivery address. **Example** ``` {   "country": "Россия",   "city": "Москва",   "street": "Стрелецкая улица",   "house": "9к2",   "postcode": "123518" } ``` | | *id* | **Type**: integer  ID of the pickup point. | | *instruction* | **Type**: string  Additional instructions for export.  *Example:* `example` | | *logisticPartnerId* | **Type**: integer  ID of the logistics partner that the logistics point belongs to. | | *name* | **Type**: string  The name of the pick-up point.  *Example:* `example` | | *type* | **Type**: string  Type of logistics point:  - `WAREHOUSE` — warehouse. - `PICKUP_POINT` — the usual point of issue of orders (PVZ). - `PICKUP_TERMINAL` — parcel automat. - `PICKUP_POST_OFFICE` — post office (OPS). - `PICKUP_MIXED` — trading floor and order pick-up point. - `PICKUP_RETAIL` — trading floor. *Enum:* `WAREHOUSE`, `PICKUP_POINT`, `PICKUP_TERMINAL`, `PICKUP_POST_OFFICE`, `PICKUP_MIXED`, `PICKUP_RETAIL` |  Description of the pick-up point for the return. **Example** ``` {   "id": 0,   "name": "example",   "address": {     "country": "Россия",     "city": "Москва",     "street": "Стрелецкая улица",     "house": "9к2",     "postcode": "123518"   },   "instruction": "example",   "type": "WAREHOUSE",   "logisticPartnerId": 0 } ``` | | *pickupTillDate* | **Type**: string<date-time>  The date before which you can pick up the product.  Only for non-purchases and refunds in the logistical status `READY_FOR_PICKUP`.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2020-02-02T14:30:30+03:00` | | *refundAmount* | **Type**: integer  Вместо него используйте `amount`.  The refund amount is in kopecks. | | *refundStatus* | **Type**: string  Refund status:  - `STARTED_BY_USER` — created by the buyer from his personal account. - `REFUND_IN_PROGRESS` — awaiting a decision on a refund (pending). - `REFUNDED` — The money has been refunded. - `FAILED` — It is not possible to make a refund to the buyer. - `WAITING_FOR_DECISION` — awaiting a decision (DBS). - `DECISION_MADE` — A decision has been made on the refund (DBS). - `REFUNDED_WITH_BONUSES` — The refund is made with Plus points or a promo code. - `REFUNDED_BY_SHOP` — The store made a refund on its own. - `COMPLETE_WITHOUT_REFUND` — No refund is required. - `CANCELLED` — The refund has been canceled. - `REJECTED` — The refund was rejected by moderation or by the PVZ. - `PREMODERATION_DISPUTE` — There is a dispute over the refund (FBY, FBS and Express). - `PREMODERATION_DECISION_WAITING` — awaiting a decision (FBY, FBS and Express). - `PREMODERATION_DECISION_MADE` — A decision has been made on the refund (FBY, FBS and Express). - `PREMODERATION_SELECT_DELIVERY` — the user chooses the delivery method (FBY, FBS and Express). - `UNKNOWN` — unknown status, please contact support. *Enum:* `STARTED_BY_USER`, `REFUND_IN_PROGRESS`, `REFUNDED`, `FAILED`, `WAITING_FOR_DECISION`, `DECISION_MADE`, `REFUNDED_WITH_BONUSES`, `REFUNDED_BY_SHOP`, `CANCELLED`, `REJECTED`, `COMPLETE_WITHOUT_REFUND`, `PREMODERATION_DISPUTE`, `PREMODERATION_DECISION_WAITING`, `PREMODERATION_DECISION_MADE`, `PREMODERATION_SELECT_DELIVERY`, `UNKNOWN` | | *shipmentRecipientType* | **Type**: string  The buyer's return method:  - `SHOP` — to the store's point of return. - `DELIVERY_SERVICE` — send it by courier. - `POST` — mail. *Enum:* `SHOP`, `DELIVERY_SERVICE`, `POST` | | *shipmentStatus* | **Type**: string  Refund or non-purchase transfer status:  - `CREATED` — The refund or non-purchase was created by the buyer (issued). - `RECEIVED` — The refund is ready for shipment (accepted from the buyer). - `IN_TRANSIT` — refund or non-purchase on the way (shipped). - `READY_FOR_PICKUP` — The refund or non-purchase is ready for delivery to the store. - `PICKED` — refund or non-purchase has been issued to the store. - `LOST` — refund or non-purchase is lost (during transportation). - `EXPIRED` — The buyer did not bring the product for return on time (the refund was canceled). - `CANCELLED` — The refund or non-purchase has been canceled. - `FULFILMENT_RECEIVED` — refund or non-purchase is accepted at the Market warehouse. - `PREPARED_FOR_UTILIZATION` — The refund or non-purchase has been placed in the disposal queue. - `NOT_IN_DEMAND` — The refund or non-purchase was not picked up from the post office. - `UTILIZED` — refund or non-purchase is disposed of. - `READY_FOR_EXPROPRIATION` — returned or non-repurchased goods are sent for resale (checking before sale). - `RECEIVED_FOR_EXPROPRIATION` — returned or non-repurchased goods are accepted for resale (sale). - `UNKNOWN` — unknown status, please contact support. *Enum:* `CREATED`, `RECEIVED`, `IN_TRANSIT`, `READY_FOR_PICKUP`, `PICKED`, `LOST`, `EXPIRED`, `CANCELLED`, `FULFILMENT_RECEIVED`, `PREPARED_FOR_UTILIZATION`, `NOT_IN_DEMAND`, `UTILIZED`, `READY_FOR_EXPROPRIATION`, `RECEIVED_FOR_EXPROPRIATION`, `UNKNOWN` | | *updateDate* | **Type**: string<date-time>  The date of the non-purchase or refund update.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2020-02-02T14:30:30+03:00` |  Non-purchase or refund in the order.  Parameters `logisticPickupPoint`, `shipmentRecipientType` and `shipmentStatus` it may not be in case of a refund:  - With the option **A quick refund for a cheap marriage** when the product remains with the buyer (`fastReturn=true`). - By order from a business, if:   - refund status `STARTED_BY_USER` or `WAITING_FOR_DECISION`;   - The refund was cancelled before the transfer of the product. Refund status `refundStatus` relevant only for `returnType=RETURN`. **Example** ``` {   "id": 0,   "orderId": 0,   "creationDate": "2020-02-02T14:30:30+03:00",   "updateDate": "2020-02-02T14:30:30+03:00",   "refundStatus": "STARTED_BY_USER",   "logisticPickupPoint": {     "id": 0,     "name": "example",     "address": {       "country": "Россия",       "city": "Москва",       "street": "Стрелецкая улица",       "house": "9к2",       "postcode": "123518"     },     "instruction": "example",     "type": "WAREHOUSE",     "logisticPartnerId": 0   },   "pickupTillDate": "2020-02-02T14:30:30+03:00",   "shipmentRecipientType": "SHOP",   "shipmentStatus": "CREATED",   "refundAmount": 0,   "amount": {     "value": 0.5,     "currencyId": "RUR"   },   "items": [     {       "marketSku": 1,       "shopSku": "example",       "count": 0,       "decisions": [         {           "returnItemId": 0,           "count": 0,           "comment": "example",           "reasonType": "BAD_QUALITY",           "subreasonType": "USER_DID_NOT_LIKE",           "decisionType": "FAST_REFUND_MONEY",           "refundAmount": 0,           "amount": {},           "partnerCompensation": 0,           "partnerCompensationAmount": {},           "images": [             null           ]         }       ],       "instances": [         {           "stockType": "FIT",           "status": "CREATED",           "cis": "example",           "imei": "example"         }       ],       "tracks": [         {           "trackCode": "example"         }       ]     }   ],   "returnType": "UNREDEEMED",   "fastReturn": true } ``` |

  **Example**

  ```
  {
    "result": {
      "id": 0,
      "orderId": 0,
      "creationDate": "2020-02-02T14:30:30+03:00",
      "updateDate": "2020-02-02T14:30:30+03:00",
      "refundStatus": "STARTED_BY_USER",
      "logisticPickupPoint": {
        "id": 0,
        "name": "example",
        "address": {
          "country": "Россия",
          "city": "Москва",
          "street": "Стрелецкая улица",
          "house": "9к2",
          "postcode": "123518"
        },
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
        {
          "marketSku": 1,
          "shopSku": "example",
          "count": 0,
          "decisions": [
            {}
          ],
          "instances": [
            {}
          ],
          "tracks": [
            {}
          ]
        }
      ],
      "returnType": "UNREDEEMED",
      "fastReturn": true
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Receiving a refund request

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/returns/{returnId}/application`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Uploads the buyer's return request.

| **⚙️ Limit:** 5 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/returns/{returnId}/application
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |
| *returnId* | **Type**: integer  ID of a non-purchase or refund. |

### Responses

### 200 OK

Request for a refund.

#### Body

application/pdf

**Type:** string

**Format:** binary

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Receiving photos of items in a refund

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/returns/{returnId}/decision/{itemId}/image/{imageHash}`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Receives photos of the goods that the buyer has attached to the return request.

Hash of the image (`imageHash`) can be obtained from the responses of the methods [GET v2/campaigns/{campaignId}/orders/{orderId}/returns/{returnId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getReturn) and [GET v2/campaigns/{campaignId}/returns](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getReturns) — in the field `images` product decisions.

Maximum image size — 50 MB.

The image type can be determined by the title. `Content-Type` in the response.

| **⚙️ Limit:** 5 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/returns/{returnId}/decision/{itemId}/image/{imageHash}
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *imageHash* | **Type**: string  Hash of the image link to download.  *Example:* `` |
| *itemId* | **Type**: integer  The product ID in the refund. |
| *orderId* | **Type**: integer  The order ID. |
| *returnId* | **Type**: integer  ID of a non-purchase or refund. |

### Responses

### 200 OK

A photo of the goods.

#### Body

image/jpeg

**Type:** string

**Format:** binary

#### Body

image/png

**Type:** string

**Format:** binary

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Transfer of the refund decision

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/returns/{returnId}/decision/submit`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Allows you to send a list of refund solutions.

Перед вызовом метода

Get a list of available solutions — [POST v1/businesses/{businessId}/returns/decisions](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getReturnAvailableDecisions).

| **⚙️ Limit:** 5 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/returns/{returnId}/decision/submit
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |
| *returnId* | **Type**: integer  ID of a non-purchase or refund. |

#### Body

application/json

```
{
  "returnItemDecisions": [
    {
      "returnItemId": 0,
      "decisionType": "FAST_REFUND_MONEY",
      "decisionReasonType": "ISSUE_WITH_THE_PRODUCT_WAS_NOT_CONFIRMED",
      "comment": "example",
      "compensation": {
        "value": 0,
        "currencyId": "RUR"
      }
    }
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *returnItemDecisions* | **Type**: object[] |  |  | | --- | --- | | *decisionType* | **Type**: string  Refund decision:   - `FAST_REFUND_MONEY` — return the money to the buyer without returning the product. - `REFUND_MONEY` — refund the money for the product to the buyer. - `REFUND_MONEY_INCLUDING_SHIPMENT` — refund the buyer the money for the product and the return shipment. - `REPAIR` — repair the product. - `REPLACE` — replace the product. - `SEND_TO_EXAMINATION` — take the product for examination. - `DECLINE_REFUND` — refuse a refund. - `PARTIAL_MONEY_REFUND` — partial refund. - `OTHER_DECISION` — another solution.   *Enum:* `FAST_REFUND_MONEY`, `REFUND_MONEY`, `REFUND_MONEY_INCLUDING_SHIPMENT`, `REPAIR`, `REPLACE`, `SEND_TO_EXAMINATION`, `DECLINE_REFUND`, `PARTIAL_MONEY_REFUND`, `OTHER_DECISION` | | *returnItemId* | **Type**: integer  The product ID in the refund. | | *comment* | **Type**: string  Comment on the solution. Specify:   - for `REFUND_MONEY_INCLUDING_SHIPMENT`— the cost of the return shipment. - for `REPAIR` — when you eliminate the defects of the product. - for `DECLINE_REFUND` — the reason for the refusal. - for `OTHER_DECISION` — what kind of solution do you propose.   *Example:* `example` | | *compensation* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:   - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum.   *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |  The price of the product. **Example** ``` {   "value": 0,   "currencyId": "RUR" } ``` | | *decisionReasonType* | **Type**: string  Reason for refusal:   - `ISSUE_WITH_THE_PRODUCT_WAS_NOT_CONFIRMED` — the problem with the product has not been confirmed. - `MECHANICAL_DAMAGE` — there is mechanical damage to the product. - `WARRANTY_PERIOD_HAS_EXPIRED` — the warranty period has expired. - `CONFIGURATION_OR_PACKAGING_COMPROMISED` — the package or packaging is broken. - `PRODUCT_APPEARANCE_COMPROMISED` — the presentation has been violated. - `WARRANTY_TERMS_VIOLATED` — the warranty conditions have been violated. - `DEVICE_ACTIVATED` — the device is activated.   *Enum:* `ISSUE_WITH_THE_PRODUCT_WAS_NOT_CONFIRMED`, `MECHANICAL_DAMAGE`, `WARRANTY_PERIOD_HAS_EXPIRED`, `CONFIGURATION_OR_PACKAGING_COMPROMISED`, `PRODUCT_APPEARANCE_COMPROMISED`, `WARRANTY_TERMS_VIOLATED`, `DEVICE_ACTIVATED` |  Decisions on goods in return.  *Min items:* `1` **Example** ``` [   {     "returnItemId": 0,     "decisionType": "FAST_REFUND_MONEY",     "decisionReasonType": "ISSUE_WITH_THE_PRODUCT_WAS_NOT_CONFIRMED",     "comment": "example",     "compensation": {       "value": 0,       "currencyId": "RUR"     }   } ] ``` |

### Responses

### 200 OK

The status of the operation.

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

## Detailed information on orders

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/stats/orders`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns information about orders on the Market that contain your products.

You can use it to collect statistics on your orders and find out, for example, which of the products are most often returned by customers, which, on the contrary, are in high demand, etc.

Информация по созданным или обновленным заказам может появиться с задержкой до 40 минут

To get the data without delay, use the method [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders).

You can get information on up to 200 orders in one request.

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/stats/orders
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
  "dateFrom": "2025-01-01",
  "dateTo": "2025-01-01",
  "updateFrom": "2025-01-01",
  "updateTo": "2025-01-01",
  "orders": [
    0
  ],
  "statuses": [
    "CANCELLED_BEFORE_PROCESSING"
  ],
  "hasCis": true
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *dateFrom* | **Type**: string<date>  The initial date when the order was generated.  Date format: `YYYY‑MM‑DD`.  Cannot be used together with parameters `updateFrom` and `updateTo`.  *Example:* `2025-01-01` |
| *dateTo* | **Type**: string<date>  The end date when the order was generated.  Date format: `YYYY‑MM‑DD`.  Cannot be used together with parameters `updateFrom` and `updateTo`.  *Example:* `2025-01-01` |
| *hasCis* | **Type**: boolean  A filter for receiving orders that contain at least one product with an identification code in the system. ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers Market Yandex Go):   - `true` — Yes. - `false` — No.   Such codes are assigned to products that are subject to labeling and belong to certain categories. |
| *orders* | **Type**: integer[] | null  List of order IDs.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *statuses* | **Type**: string[] | null  List of order statuses.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "CANCELLED_BEFORE_PROCESSING" ] ``` |
| *updateFrom* | **Type**: string<date>  The start date of the period for which changes were made to the order (for example, status or payment information).  Date format: `YYYY‑MM‑DD`.  Cannot be used together with parameters `dateFrom` and `dateTo`.  *Example:* `2025-01-01` |
| *updateTo* | **Type**: string<date>  The end date of the period for which the order was changed (for example, the status or payment information).  Date format: `YYYY‑MM‑DD`.  Cannot be used together with parameters `dateFrom` and `dateTo`.  *Example:* `2025-01-01` |

### Responses

### 200 OK

Information about orders.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "orders": [
      {
        "id": 0,
        "creationDate": "2025-01-01",
        "statusUpdateDate": "2025-01-01T00:00:00Z",
        "status": "CANCELLED_BEFORE_PROCESSING",
        "partnerOrderId": "example",
        "paymentType": "POSTPAID",
        "fake": true,
        "deliveryRegion": {},
        "items": [
          null
        ],
        "initialItems": [
          null
        ],
        "payments": [
          null
        ],
        "commissions": [
          null
        ],
        "subsidies": [
          null
        ],
        "buyerType": "PERSON",
        "currency": "RUR"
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *orders* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *commissions* | **Type**: object[] |  |  | | --- | --- | | *actual* | **Type**: number  The amount that was billed at the time the order was created and that needs to be paid. Accuracy — two decimal places. | | *type* | **Type**: string  Service:  - `FEE` — product placement on the Market. - `FULFILLMENT` — warehouse handling. Non-refundable since January 1, 2024. - `LOYALTY_PARTICIPATION_FEE` — participation in the loyalty program and feedback for points. - `AUCTION_PROMOTION` — boost sales with pay-per-sales. - `INSTALLMENT` — installment plan. It has not been returned since February 24, 2022. - `DELIVERY_TO_CUSTOMER` — delivery to the buyer (FBY, FBS). For DBS and Express — if the order is returned through Yandex. Market logistics. - `EXPRESS_DELIVERY_TO_CUSTOMER` — express delivery to the buyer (Express). - `AGENCY` — accepting the buyer's payment. - `PAYMENT_TRANSFER` — transfer of the buyer's payment. - `RETURNED_ORDERS_STORAGE` — storage of non-purchases and refunds (FBS). For DBS and Express — if the order is returned through Yandex. Market logistics. - `SORTING` — order processing (FBS). - `INTAKE_SORTING` — organization of picking up orders from the seller's warehouse (FBS). - `RETURN_PROCESSING` — order processing in the warehouse (FBS). For DBS and Express — if the order is returned through Yandex. Market logistics. - `ILLIQUID_GOODS_SALE` — remuneration for the sale of non-exported goods. - `CROSSREGIONAL_DELIVERY` - average mile delivery. - `FULFILLMENT_WITHDRAW` - removal from the warehouse. - `ITEM_BOOKING` - booking of goods (only for sellers of Market Yandex Go). *Enum:* `FEE`, `FULFILLMENT`, `LOYALTY_PARTICIPATION_FEE`, `AUCTION_PROMOTION`, `INSTALLMENT`, `DELIVERY_TO_CUSTOMER`, `EXPRESS_DELIVERY_TO_CUSTOMER`, `AGENCY`, `PAYMENT_TRANSFER`, `RETURNED_ORDERS_STORAGE`, `SORTING`, `INTAKE_SORTING`, `RETURN_PROCESSING`, `ILLIQUID_GOODS_SALE`, `CROSSREGIONAL_DELIVERY`, `FULFILLMENT_WITHDRAW`, `ITEM_BOOKING` |  Information about the cost of services. **Example** ``` [   {     "type": "FEE",     "actual": 0.5   } ] ``` | | *currency* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *items* | **Type**: object[] |  |  | | --- | --- | | *bidFee* | **Type**: integer  The deducted bid of the nearest competitor.  It is indicated as a percentage of the cost of the product and multiplied by 100. For example, the 5% rate is indicated as 500.  *Min value:* `0`  *Max value:* `10000` | | *cisList* | **Type**: string[] | null  List of product identification codes in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers Market Yandex Go).  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` | | *cofinanceThreshold* | **Type**: number  The threshold for discounts with Yandex.Market at the time of placing the order. [What is it?](https://yandex.ru/support/marketplace/marketing/smart-pricing.html#sponsored-discounts)  Accuracy — two decimal places. | | *cofinanceValue* | **Type**: number  Discount with Yandex. Market. [What is it?](https://yandex.ru/support/marketplace/marketing/smart-pricing.html#sponsored-discounts)  Accuracy — two decimal places. | | *count* | **Type**: integer  The number of product units, including deleted units.  If all items are removed from the order, it will only be included in the list. `initialItems`. | | *details* | **Type**: object[] |  |  | | --- | --- | | *itemCount* | **Type**: integer  The quantity of the product with the status specified in the parameter `itemStatus`. | | *itemStatus* | **Type**: string  Product status:  - `REJECTED` — the product was added to the created order, but was not paid for. - `RETURNED` — the product was returned. *Enum:* `REJECTED`, `RETURNED` | | *stockType* | **Type**: string  Product Type:  - `FIT` — the product is of good quality. - `DEFECT` — the product is defective. - `EXPIRED` — an expired product. *Enum:* `FIT`, `DEFECT`, `EXPIRED` | | *updateDate* | **Type**: string<date>  **For the model only FBY**  The date when the refund was processed at the Market warehouse.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` |  Information about the removal of the product from the order.  *Min items:* `1` **Example** ``` [   {     "itemStatus": "REJECTED",     "itemCount": 0,     "updateDate": "2025-01-01",     "stockType": "FIT"   } ] ``` | | *initialCount* | **Type**: integer  The initial number of product units. | | *marketSku* | **Type**: integer  The ID of the product card on the Market.  *Min value:* `1` | | *offerName* | **Type**: string  Product name.  *Example:* `example` | | *prices* | **Type**: object[] |  |  | | --- | --- | | *costPerItem* | **Type**: number  The price or discount per unit in the order.  Accuracy — two decimal places.  Includes VAT. | | *total* | **Type**: number  The total price or discount for all items in the order.  Accuracy — two decimal places.  Includes VAT. | | *type* | **Type**: string  Discount type or product price:  - `BUYER` — the price of the product includes discounts, including coupons. - `CASHBACK` — Plus points. - `MARKETPLACE` — coupons. *Enum:* `BUYER`, `CASHBACK`, `MARKETPLACE` |  The price or discounts on the product.  *Min items:* `1` **Example** ``` [   {     "type": "BUYER",     "costPerItem": 0.5,     "total": 0.5   } ] ``` | | *shopSku* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *warehouse* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  The warehouse ID. | | *name* | **Type**: string  The name of the warehouse.  *Example:* `example` |  Information about the warehouse where the product is stored. **Example** ``` {   "id": 0,   "name": "example" } ``` |  The list of products in the order after possible changes.  The order delivery information is added as a separate element in the array `items`— parameter `offerName` with the value `Delivery`. **Example** ``` [   {     "offerName": "example",     "marketSku": 1,     "shopSku": "example",     "count": 0,     "prices": [       {         "type": "BUYER",         "costPerItem": 0.5,         "total": 0.5       }     ],     "warehouse": {       "id": 0,       "name": "example"     },     "details": [       {         "itemStatus": "REJECTED",         "itemCount": 0,         "updateDate": "2025-01-01",         "stockType": "FIT"       }     ],     "cisList": [       "example"     ],     "initialCount": 0,     "bidFee": 570,     "cofinanceThreshold": 0.5,     "cofinanceValue": 0.5   } ] ``` | | *payments* | **Type**: object[] |  |  | | --- | --- | | *date* | **Type**: string<date>  Date of the money transfer.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *id* | **Type**: string  The money transfer ID.  *Example:* `example` | | *paymentOrder* | **Type**: object |  |  | | --- | --- | | *date* | **Type**: string<date>  The date of the payment order.  Date format: `YYYY‑MM‑DD`.  *Example:* `2025-01-01` | | *id* | **Type**: string  The number of the payment order.  *Example:* `example` |  Information about the payment order. **Example** ``` {   "id": "example",   "date": "2025-01-01" } ``` | | *source* | **Type**: string  Money transfer method:  - `BUYER` — payment or refund in cash. - `MARKET_CESSION` — assignment of the buyer's debt. Outdated methods:  - `CASHBACK`. - `MARKETPLACE`. - `SPLIT`. *Enum:* `BUYER`, `CASHBACK`, `MARKETPLACE`, `MARKET_CESSION`, `SPLIT` | | *total* | **Type**: number  The amount of the money transfer.  Accuracy — two decimal places. | | *type* | **Type**: string  Type of money transfer:  - `PAYMENT` — payment. - `REFUND` — refund. *Enum:* `PAYMENT`, `REFUND` |  Information about the calculations for the order.  It is returned empty if the order:  - they just started processing it (even if it's been paid for). - cancelled until the time of delivery. The final information about the calculations for the order will be returned after its final processing (for example, after switching to the status `DELIVERED`). **Example** ``` [   {     "id": "example",     "date": "2025-01-01",     "type": "PAYMENT",     "source": "BUYER",     "total": 0.5,     "paymentOrder": {       "id": "example",       "date": "2025-01-01"     }   } ] ``` | | *buyerType* | **Type**: string  Type of buyer:  - `PERSON` — a natural person. - `BUSINESS` — organization. *Enum:* `PERSON`, `BUSINESS` | | *creationDate* | **Type**: string<date>  The date the order was created.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` | | *deliveryRegion* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  The identifier of the delivery region. | | *name* | **Type**: string  The name of the delivery region.  *Example:* `example` |  Information about the delivery region. **Example** ``` {   "id": 0,   "name": "example" } ``` | | *fake* | **Type**: boolean  Order type:  - `false` — the real customer's order. - `true` — [test order](https://yandex.ru/dev/market/partner-api/doc/en/concepts/sandbox) Yandex. Market. | | *id* | **Type**: integer  The order ID. | | *initialItems* | **Type**: object[] |  |  | | --- | --- | | *bidFee* | **Type**: integer  The deducted bid of the nearest competitor.  It is indicated as a percentage of the cost of the product and multiplied by 100. For example, the 5% rate is indicated as 500.  *Min value:* `0`  *Max value:* `10000` | | *cisList* | **Type**: string[] | null  List of product identification codes in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers Market Yandex Go).  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` | | *cofinanceThreshold* | **Type**: number  The threshold for discounts with Yandex.Market at the time of placing the order. [What is it?](https://yandex.ru/support/marketplace/marketing/smart-pricing.html#sponsored-discounts)  Accuracy — two decimal places. | | *cofinanceValue* | **Type**: number  Discount with Yandex. Market. [What is it?](https://yandex.ru/support/marketplace/marketing/smart-pricing.html#sponsored-discounts)  Accuracy — two decimal places. | | *count* | **Type**: integer  The number of product units, including deleted units.  If all items are removed from the order, it will only be included in the list. `initialItems`. | | *details* | **Type**: object[] |  |  | | --- | --- | | *itemCount* | **Type**: integer  The quantity of the product with the status specified in the parameter `itemStatus`. | | *itemStatus* | **Type**: string  Product status:  - `REJECTED` — the product was added to the created order, but was not paid for. - `RETURNED` — the product was returned. *Enum:* `REJECTED`, `RETURNED` | | *stockType* | **Type**: string  Product Type:  - `FIT` — the product is of good quality. - `DEFECT` — the product is defective. - `EXPIRED` — an expired product. *Enum:* `FIT`, `DEFECT`, `EXPIRED` | | *updateDate* | **Type**: string<date>  **For the model only FBY**  The date when the refund was processed at the Market warehouse.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` |  Information about the removal of the product from the order.  *Min items:* `1` **Example** ``` [   {     "itemStatus": "REJECTED",     "itemCount": 0,     "updateDate": "2025-01-01",     "stockType": "FIT"   } ] ``` | | *initialCount* | **Type**: integer  The initial number of product units. | | *marketSku* | **Type**: integer  The ID of the product card on the Market.  *Min value:* `1` | | *offerName* | **Type**: string  Product name.  *Example:* `example` | | *prices* | **Type**: object[] |  |  | | --- | --- | | *costPerItem* | **Type**: number  The price or discount per unit in the order.  Accuracy — two decimal places.  Includes VAT. | | *total* | **Type**: number  The total price or discount for all items in the order.  Accuracy — two decimal places.  Includes VAT. | | *type* | **Type**: string  Discount type or product price:  - `BUYER` — the price of the product includes discounts, including coupons. - `CASHBACK` — Plus points. - `MARKETPLACE` — coupons. *Enum:* `BUYER`, `CASHBACK`, `MARKETPLACE` |  The price or discounts on the product.  *Min items:* `1` **Example** ``` [   {     "type": "BUYER",     "costPerItem": 0.5,     "total": 0.5   } ] ``` | | *shopSku* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *warehouse* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  The warehouse ID. | | *name* | **Type**: string  The name of the warehouse.  *Example:* `example` |  Information about the warehouse where the product is stored. **Example** ``` {   "id": 0,   "name": "example" } ``` |  The list of products in the order.  It is returned only if there was a change in the number of items.  *Min items:* `1` **Example** ``` [   {     "offerName": "example",     "marketSku": 1,     "shopSku": "example",     "count": 0,     "prices": [       {         "type": "BUYER",         "costPerItem": 0.5,         "total": 0.5       }     ],     "warehouse": {       "id": 0,       "name": "example"     },     "details": [       {         "itemStatus": "REJECTED",         "itemCount": 0,         "updateDate": "2025-01-01",         "stockType": "FIT"       }     ],     "cisList": [       "example"     ],     "initialCount": 0,     "bidFee": 570,     "cofinanceThreshold": 0.5,     "cofinanceValue": 0.5   } ] ``` | | *partnerOrderId* | **Type**: string  The order ID in the store's information system.  *Example:* `example` | | *paymentType* | **Type**: string  Order payment type:  - `POSTPAID` — The order is paid for after it has been received. - `PREPAID` — the order was paid for before it was received. - `UNKNOWN` — unknown payment type. Most likely, the buyer canceled or returned the order, or there was no payment for it. *Enum:* `POSTPAID`, `PREPAID`, `UNKNOWN` | | *status* | **Type**: string  Current order status:  - `CANCELLED_BEFORE_PROCESSING` — the order was cancelled before it was processed. - `CANCELLED_IN_DELIVERY` — the order is cancelled during its delivery. - `CANCELLED_IN_PROCESSING` — the order was cancelled during its processing. - `DELIVERY` — the order has been transferred to the delivery service. - `DELIVERED` — the order has been delivered. - `PARTIALLY_DELIVERED` — the order is partially delivered.  Статус заказа может перейти в `PARTIALLY_DELIVERED` не сразу  If there was a non-purchase in the delivered order, the status will change only after the order is received at the Market warehouse. - `PARTIALLY_RETURNED` — the order was partially refunded by the buyer. - `PENDING` — the order is awaiting confirmation. - `PICKUP` — The order has been delivered to the pick-up point. - `PROCESSING` — the order is in processing. - `RESERVED` — the product is reserved in the warehouse. - `RETURNED` — The order has been fully refunded by the buyer. - `UNKNOWN` — unknown order status. - `UNPAID` — An order from a legal entity is awaiting payment. - `LOST` — the order is lost. *Enum:* `CANCELLED_BEFORE_PROCESSING`, `CANCELLED_IN_DELIVERY`, `CANCELLED_IN_PROCESSING`, `DELIVERY`, `DELIVERED`, `PARTIALLY_DELIVERED`, `PARTIALLY_RETURNED`, `PENDING`, `PICKUP`, `PROCESSING`, `RESERVED`, `RETURNED`, `UNKNOWN`, `UNPAID`, `LOST` | | *statusUpdateDate* | **Type**: string<date-time>  The date and time when the order status was last changed.  Date and time format: ISO 8601. For example, `2017-11-21T00:00:00`. Time zone — UTC+03:00 (Moscow).  *Example:* `2025-01-01T00:00:00Z` | | *subsidies* | **Type**: object[] |  |  | | --- | --- | | *amount* | **Type**: number  The number of points that are used to reduce the cost of placement, accurate to two decimal places. | | *operationType* | **Type**: string  The type of operation with points that are used to reduce the cost of placement:  - `ACCRUAL` — scoring points. - `DEDUCTION` — deduction of points. *Enum:* `ACCRUAL`, `DEDUCTION` | | *type* | **Type**: string  The source of the points that are used to reduce the cost of placement:  - `YANDEX_CASHBACK` — discount on Yandex Plus subscription. - `SUBSIDY` — Yandex. Market discount (for promotions, promo codes, coupons, etc.) - `DELIVERY` — discount for shipping (DBS). *Enum:* `YANDEX_CASHBACK`, `SUBSIDY`, `DELIVERY` |  Accrual of points that are used to reduce the cost of placement, and their deduction in case of non-purchase or refund.  *Min items:* `1` **Example** ``` [   {     "operationType": "ACCRUAL",     "type": "YANDEX_CASHBACK",     "amount": 0.5   } ] ``` |  The list of orders. **Example** ``` [   {     "id": 0,     "creationDate": "2025-01-01",     "statusUpdateDate": "2025-01-01T00:00:00Z",     "status": "CANCELLED_BEFORE_PROCESSING",     "partnerOrderId": "example",     "paymentType": "POSTPAID",     "fake": true,     "deliveryRegion": {       "id": 0,       "name": "example"     },     "items": [       {         "offerName": "example",         "marketSku": 1,         "shopSku": "example",         "count": 0,         "prices": [           {}         ],         "warehouse": {           "id": 0,           "name": "example"         },         "details": [           {}         ],         "cisList": [           "example"         ],         "initialCount": 0,         "bidFee": 570,         "cofinanceThreshold": 0.5,         "cofinanceValue": 0.5       }     ],     "initialItems": [       {         "offerName": "example",         "marketSku": 1,         "shopSku": "example",         "count": 0,         "prices": [           {}         ],         "warehouse": {           "id": 0,           "name": "example"         },         "details": [           {}         ],         "cisList": [           "example"         ],         "initialCount": 0,         "bidFee": 570,         "cofinanceThreshold": 0.5,         "cofinanceValue": 0.5       }     ],     "payments": [       {         "id": "example",         "date": "2025-01-01",         "type": "PAYMENT",         "source": "BUYER",         "total": 0.5,         "paymentOrder": {           "id": "example",           "date": "2025-01-01"         }       }     ],     "commissions": [       {         "type": "FEE",         "actual": 0.5       }     ],     "subsidies": [       {         "operationType": "ACCRUAL",         "type": "YANDEX_CASHBACK",         "amount": 0.5       }     ],     "buyerType": "PERSON",     "currency": "RUR"   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  Information about orders. **Example** ``` {   "orders": [     {       "id": 0,       "creationDate": "2025-01-01",       "statusUpdateDate": "2025-01-01T00:00:00Z",       "status": "CANCELLED_BEFORE_PROCESSING",       "partnerOrderId": "example",       "paymentType": "POSTPAID",       "fake": true,       "deliveryRegion": {         "id": 0,         "name": "example"       },       "items": [         {           "offerName": "example",           "marketSku": 1,           "shopSku": "example",           "count": 0,           "prices": [             null           ],           "warehouse": {},           "details": [             null           ],           "cisList": [             null           ],           "initialCount": 0,           "bidFee": 570,           "cofinanceThreshold": 0.5,           "cofinanceValue": 0.5         }       ],       "initialItems": [         {           "offerName": "example",           "marketSku": 1,           "shopSku": "example",           "count": 0,           "prices": [             null           ],           "warehouse": {},           "details": [             null           ],           "cisList": [             null           ],           "initialCount": 0,           "bidFee": 570,           "cofinanceThreshold": 0.5,           "cofinanceValue": 0.5         }       ],       "payments": [         {           "id": "example",           "date": "2025-01-01",           "type": "PAYMENT",           "source": "BUYER",           "total": 0.5,           "paymentOrder": {}         }       ],       "commissions": [         {           "type": "FEE",           "actual": 0.5         }       ],       "subsidies": [         {           "operationType": "ACCRUAL",           "type": "YANDEX_CASHBACK",           "amount": 0.5         }       ],       "buyerType": "PERSON",       "currency": "RUR"     }   ],   "paging": {     "nextPageToken": "example"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "orders": [
        {
          "id": 0,
          "creationDate": "2025-01-01",
          "statusUpdateDate": "2025-01-01T00:00:00Z",
          "status": "CANCELLED_BEFORE_PROCESSING",
          "partnerOrderId": "example",
          "paymentType": "POSTPAID",
          "fake": true,
          "deliveryRegion": {
            "id": 0,
            "name": "example"
          },
          "items": [
            {}
          ],
          "initialItems": [
            {}
          ],
          "payments": [
            {}
          ],
          "commissions": [
            {}
          ],
          "subsidies": [
            {}
          ],
          "buyerType": "PERSON",
          "currency": "RUR"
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

## Information about a single order in the store

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}`

Deprecated

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/comparison).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management
- all-methods:read-only — View all data

The method is deprecated, will work unstably from January 18, 2027, and will be disabled on April 12, 2027.

Use [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders) instead.

Returns information about the order in the store.

Вы также можете настроить API-уведомления

Yandex.Market will send you [request](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/reference/sendNotification) when a new order appears or its status changes. And full information can be obtained using the method [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders).

[How to work with notifications](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/)

You can get more detailed information about the buyer and his phone number by requesting [GET v2/campaigns/{campaignId}/orders/{orderId}/buyer](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getOrderBuyerInfo).

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |

### Responses

### 200 OK

Order information.

#### Body

application/json

```
{
  "order": {
    "id": 0,
    "externalOrderId": "example",
    "status": "PLACING",
    "substatus": "RESERVATION_EXPIRED",
    "creationDate": "23-09-2022 09:12:41",
    "updatedAt": "23-09-2022 09:12:41",
    "currency": "RUR",
    "itemsTotal": 0.5,
    "deliveryTotal": 0.5,
    "buyerItemsTotal": 0.5,
    "buyerTotal": 0.5,
    "buyerItemsTotalBeforeDiscount": 0.5,
    "buyerTotalBeforeDiscount": 0.5,
    "paymentType": "PREPAID",
    "paymentMethod": "CASH_ON_DELIVERY",
    "fake": true,
    "items": [
      {
        "id": 0,
        "offerId": "example",
        "offerName": "example",
        "price": 0.5,
        "buyerPrice": 0.5,
        "buyerPriceBeforeDiscount": 0.5,
        "priceBeforeDiscount": 0.5,
        "count": 0,
        "vat": "NO_VAT",
        "shopSku": "example",
        "subsidy": 0.5,
        "partnerWarehouseId": "example",
        "promos": [
          {}
        ],
        "instances": [
          {}
        ],
        "details": [
          {}
        ],
        "subsidies": [
          {}
        ],
        "requiredInstanceTypes": [
          "CIS"
        ],
        "tags": [
          "ULTIMA"
        ]
      }
    ],
    "subsidies": [
      {
        "type": "YANDEX_CASHBACK",
        "amount": 0.5
      }
    ],
    "delivery": {
      "id": "example",
      "type": "DELIVERY",
      "serviceName": "example",
      "price": 0.5,
      "deliveryPartnerType": "SHOP",
      "courier": {
        "fullName": "example",
        "phone": "example",
        "phoneExtension": "example",
        "vehicleNumber": "example",
        "vehicleDescription": "example"
      },
      "dates": {
        "fromDate": "23-09-2022",
        "toDate": "23-09-2022",
        "fromTime": "12:00:00",
        "toTime": "12:00:00",
        "realDeliveryDate": "23-09-2022"
      },
      "region": {
        "id": 0,
        "name": "example",
        "type": "OTHER",
        "parent": null
      },
      "address": {
        "country": "example",
        "postcode": "example",
        "city": "example",
        "district": "example",
        "subway": "example",
        "street": "example",
        "house": "example",
        "estate": "example",
        "block": "example",
        "building": "example",
        "entrance": "example",
        "entryphone": "example",
        "floor": "example",
        "apartment": "example",
        "phone": "example",
        "recipient": "example",
        "gps": {
          "latitude": 0.5,
          "longitude": 0.5
        }
      },
      "vat": "NO_VAT",
      "deliveryServiceId": 0,
      "logisticPointId": 1,
      "liftType": "NOT_NEEDED",
      "liftPrice": 0.5,
      "outletCode": "example",
      "outletStorageLimitDate": "23-09-2022",
      "dispatchType": "UNKNOWN",
      "tracks": [
        {
          "trackCode": "example",
          "deliveryServiceId": 0
        }
      ],
      "shipments": [
        {
          "id": 0,
          "shipmentDate": "23-09-2022",
          "shipmentTime": "example",
          "tracks": [
            null
          ],
          "boxes": [
            null
          ]
        }
      ],
      "estimated": true,
      "eacType": "MERCHANT_TO_COURIER",
      "eacCode": "example",
      "receiveCode": "example"
    },
    "buyer": {
      "id": "example",
      "lastName": "example",
      "firstName": "example",
      "middleName": "example",
      "type": "PERSON"
    },
    "notes": "example",
    "taxSystem": "OSN",
    "cancelRequested": true,
    "expiryDate": "23-09-2022 09:12:41",
    "sourcePlatform": "MARKET"
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *order* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *buyer* | **Type**: object **All of 2 types** - **Type**: object     |  |  |   | --- | --- |   | *type* | **Type**: string  Type of buyer:  - `PERSON` — a natural person. - `BUSINESS` — organization. *Enum:* `PERSON`, `BUSINESS` |   | *firstName* | **Type**: string  Name.  *Example:* `example` |   | *id* | **Type**: string  The buyer's ID.  *Example:* `example` |   | *lastName* | **Type**: string  Surname.  *Example:* `example` |   | *middleName* | **Type**: string  Middle name.  *Example:* `example` |     Information about the buyer with basic fields. **Example** ```   {     "id": "example",     "lastName": "example",     "firstName": "example",     "middleName": "example",     "type": "PERSON"   }   ``` - **Type**: object       **Example** ```   {}   ```  Information about the buyer.  Parameters `id`, `lastName`, `firstName` and `middleName` They are returned only if you work according to the model. DBS. **Example** ``` {   "id": "example",   "lastName": "example",   "firstName": "example",   "middleName": "example",   "type": "PERSON" } ``` | | *buyerItemsTotalBeforeDiscount* | **Type**: number  The cost of all items in the order in the buyer's currency, excluding shipping costs and before applying discounts on:   - shares; - coupons; - promo codes. | | *creationDate* | **Type**: string<date-dd-MM-yyyy-HH-mm-ss>  *Example:* `23-09-2022 09:12:41` | | *currency* | **Type**: string  Currency codes:   - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum.   *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *delivery* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *dates* | **Type**: object |  |  | | --- | --- | | *fromDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *fromTime* | **Type**: string<time>  The beginning of the delivery time interval.  It is passed only with the parameter `type=DELIVERY`.  Time format: 24-hour, `HH:MM`. Instead of `mm` always specify `00` (exception — `23:59`).  Minimum value: `00:00`.  *Example:* `12:00:00` | | *realDeliveryDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *toDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *toTime* | **Type**: string<time>  The end of the delivery time interval.  It is passed only with the parameter `type=DELIVERY`.  Time format: 24-hour, `HH:MM`. Instead of `mm` always specify `00` (exception — `23:59`).  Maximum value: `23:59`.  *Example:* `12:00:00` |  The range of delivery dates. **Example** ``` {   "fromDate": "23-09-2022",   "toDate": "23-09-2022",   "fromTime": "12:00:00",   "toTime": "12:00:00",   "realDeliveryDate": "23-09-2022" } ``` | | *deliveryPartnerType* | **Type**: string  Type of cooperation with the delivery service within a specific order:   - `SHOP` — The store works with the delivery service directly or delivers orders independently. - `YANDEX_MARKET` — The store works with a delivery service through the Market. - `UNKNOWN` — unknown type.   *Enum:* `SHOP`, `YANDEX_MARKET`, `UNKNOWN` | | *deliveryServiceId* | **Type**: integer  The delivery service ID. | | *serviceName* | **Type**: string  The name of the delivery service.  *Example:* `example` | | *type* | **Type**: string  Order delivery method:   - `DELIVERY` — courier delivery. - `PICKUP` — pickup. - `POST` — mail. - `DIGITAL` — for digital goods. - `UNKNOWN` — unknown type.   *Enum:* `DELIVERY`, `PICKUP`, `POST`, `DIGITAL`, `UNKNOWN` | | *address* | **Type**: object |  |  | | --- | --- | | *apartment* | **Type**: string  Apartment or office number.  *Example:* `example` | | *block* | **Type**: string  Body.  *Example:* `example` | | *building* | **Type**: string  Building.  *Example:* `example` | | *city* | **Type**: string  A city or locality.  *Example:* `example` | | *country* | **Type**: string  A country.  *Example:* `example` | | *district* | **Type**: string  District.  *Example:* `example` | | *entrance* | **Type**: string  Entrance number.  *Example:* `example` | | *entryphone* | **Type**: string  The intercom code.  *Example:* `example` | | *estate* | **Type**: string  Ownership number.  *Example:* `example` | | *floor* | **Type**: string  Floor.  *Example:* `example` | | *gps* | **Type**: object |  |  | | --- | --- | | *latitude* | **Type**: number  Width. | | *longitude* | **Type**: number  Longitude. |  GPS coordinates of latitude and longitude. **Example** ``` {   "latitude": 0.5,   "longitude": 0.5 } ``` | | *house* | **Type**: string  The house number.  *Example:* `example` | | *phone* | **Type**: string  The phone number of the recipient of the order.  *Example:* `example` | | *postcode* | **Type**: string  Postal code.  Indicated if mail delivery is selected (`delivery type=POST`).  *Example:* `example` | | *recipient* | **Type**: string  Last name, first name and patronymic of the recipient of the order.  *Example:* `example` | | *street* | **Type**: string  Street.  *Example:* `example` | | *subway* | **Type**: string  The metro station.  *Example:* `example` |  The delivery address.  Is specified if the parameter `type` takes the value `DELIVERY`, `POST` or `PICKUP` (for the model only DBS). If `type=PICKUP`, the address of the pick-up point is returned. **Example** ``` {   "country": "example",   "postcode": "example",   "city": "example",   "district": "example",   "subway": "example",   "street": "example",   "house": "example",   "estate": "example",   "block": "example",   "building": "example",   "entrance": "example",   "entryphone": "example",   "floor": "example",   "apartment": "example",   "phone": "example",   "recipient": "example",   "gps": {     "latitude": 0.5,     "longitude": 0.5   } } ``` | | *courier* | **Type**: object |  |  | | --- | --- | | *fullName* | **Type**: string  Full name.  *Example:* `example` | | *phone* | **Type**: string  Phone number.  *Example:* `example` | | *phoneExtension* | **Type**: string  The extension phone number.  *Example:* `example` | | *vehicleDescription* | **Type**: string  Description of the vehicle. For example, the model and color.  *Example:* `example` | | *vehicleNumber* | **Type**: string  Vehicle number.  *Example:* `example` |  Information about the courier. **Example** ``` {   "fullName": "example",   "phone": "example",   "phoneExtension": "example",   "vehicleNumber": "example",   "vehicleDescription": "example" } ``` | | *dispatchType* | **Type**: string  Shipping method:   - `BUYER` — courier delivery to the buyer. - `MARKET_BRANDED_OUTLET` — delivery to the pick-up point of the Market. - `SHOP_OUTLET` — delivery to the store's order pick-up point. - `UNKNOWN` — unknown type.   *Enum:* `UNKNOWN`, `BUYER`, `MARKET_BRANDED_OUTLET`, `SHOP_OUTLET` | | *eacCode* | **Type**: string  EAPP confirmation code (for type `MERCHANT_TO_COURIER`).  *Example:* `example` | | *eacType* | **Type**: string  The type of the EAPP confirmation code:   - `MERCHANT_TO_COURIER` (temporarily non-refundable) — the seller transmits the code to the courier to receive a non-purchase. - `COURIER_TO_MERCHANT` — The courier transmits the code to the seller to receive the order. - `CHECKING_BY_MERCHANT` — the seller checks the code on his side.   *Enum:* `MERCHANT_TO_COURIER`, `COURIER_TO_MERCHANT`, `CHECKING_BY_MERCHANT` | | *estimated* | **Type**: boolean  Whether the delivery date is approximate. | | *id* | **Type**: string  The delivery ID assigned by the store.  It is specified only if the store passed this identifier in the response to the request using the method `POST cart`.  *Example:* `example` | | *liftPrice* | **Type**: number  The cost of going up to the floor. | | *liftType* | **Type**: string  The type of lifting the order to the floor:   - `NOT_NEEDED` — not required. - `MANUAL` — manual. - `ELEVATOR` — elevator. - `CARGO_ELEVATOR` — freight elevator. - `FREE` — any of the above, if the free lift option is enabled. - `UNKNOWN` — unknown type.   *Enum:* `NOT_NEEDED`, `MANUAL`, `ELEVATOR`, `CARGO_ELEVATOR`, `FREE`, `UNKNOWN` | | *logisticPointId* | **Type**: integer  ID of the pick-up point.  It can be found using the method [POST v1/businesses/{businessId}/logistics-points](https://yandex.ru/dev/market/partner-api/doc/en/reference/logistic-points/getLogisticPoints).  *Min value:* `1` | | *outletCode* | **Type**: string  The pick-up point ID assigned by the store.  *Example:* `example` | | *outletStorageLimitDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *price* | **Type**: number  Стоимость доставки смотрите в параметре `deliveryTotal`.  The cost of delivery in the currency of the order. | | *receiveCode* | **Type**: string  **Only for the LaaS model**  The order receipt code for the PVZ.  *Example:* `example` | | *region* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  ID of the region. | | *name* | **Type**: string  The name of the region.  *Example:* `example` | | *type* | **Type**: string  The type of region.  Possible values:   - `CITY_DISTRICT` — the area of the city. - `CITY` — a large city. - `CONTINENT` — the continent. - `COUNTRY_DISTRICT` — area. - `COUNTRY` — country. - `REGION` — region. - `REPUBLIC_AREA` — the district of the subject of the federation. - `REPUBLIC` — the subject of the Federation. - `SUBWAY_STATION` — the metro station. - `VILLAGE` — city. - `OTHER` — unknown region.   *Enum:* `OTHER`, `CONTINENT`, `REGION`, `COUNTRY`, `COUNTRY_DISTRICT`, `REPUBLIC`, `CITY`, `VILLAGE`, `CITY_DISTRICT`, `SUBWAY_STATION`, `REPUBLIC_AREA` | | *parent* | **Type**: unknown  Information about the parent region.  Parent regions are specified up to the country level.  *Example:* `null` |  The delivery region. **Example** ``` {   "id": 0,   "name": "example",   "type": "OTHER",   "parent": null } ``` | | *shipments* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *boxes* | **Type**: object[] |  |  | | --- | --- | | *fulfilmentId* | **Type**: string  ID of the cargo space in the store's system.  *Example:* `example` | | *id* | **Type**: integer  ID of the cargo area. |  List of cargo locations.  *Min items:* `1` **Example** ``` [   {     "id": 0,     "fulfilmentId": "example"   } ] ``` | | *id* | **Type**: integer  The parcel ID assigned by Yandex.Market. | | *shipmentDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *shipmentTime* | **Type**: string  **For the model only Express**  The time by which the store must package the order and set it to the status `READY_TO_SHIP`. After the status change, a courier will arrive to pick up the order.  The field may not appear immediately. Request information about the order within 5-10 minutes until it is returned.  Time format: 24-hour, `HH:MM`.  If the order is made by an organization, the parameter is not returned until the delivery date is agreed.  *Example:* `example` | | *tracks* | **Type**: object[] |  |  | | --- | --- | | *deliveryServiceId* | **Type**: integer  The delivery service ID. Information about the delivery service can be obtained by requesting [GET delivery/services](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getDeliveryServices). | | *trackCode* | **Type**: string  The parcel's track number.  *Example:* `example` |  **For the model only DBS**  Information for tracking the parcel.  *Min items:* `1` **Example** ``` [   {     "trackCode": "example",     "deliveryServiceId": 0   } ] ``` |  Information about parcels.  *Min items:* `1` **Example** ``` [   {     "id": 0,     "shipmentDate": "23-09-2022",     "shipmentTime": "example",     "tracks": [       {         "trackCode": "example",         "deliveryServiceId": 0       }     ],     "boxes": [       {         "id": 0,         "fulfilmentId": "example"       }     ]   } ] ``` | | *tracks* | **Type**: object[] |  |  | | --- | --- | | *deliveryServiceId* | **Type**: integer  The delivery service ID. Information about the delivery service can be obtained by requesting [GET delivery/services](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getDeliveryServices). | | *trackCode* | **Type**: string  The parcel's track number.  *Example:* `example` |  Information for tracking the parcel.  *Min items:* `1` **Example** ``` [   {     "trackCode": "example",     "deliveryServiceId": 0   } ] ``` | | *vat* | **Type**: string  VAT on the product or delivery:   - `NO_VAT` — VAT is not charged, it is used only for certain types of services. - `VAT_0` — VAT is 0%. For example, it is used when selling goods exported in the customs procedure of export, or when providing services for the international transportation of goods. - `VAT_10` — 10% VAT. For example, it is used in the sale of certain food and medical products. - `VAT_10_110` — VAT 10/110. 10% VAT, applicable only for prepayment. - `VAT_20` — VAT 20%. Basic VAT from 2019 to January 1, 2026. - `VAT_20_120` — VAT 20/120. VAT is 20%, applicable only for prepayment. - `VAT_18` — VAT 18%. Basic VAT until 2019. - `VAT_18_118` — VAT 18/118. VAT was used until January 1, 2019 for prepayment. - `VAT_12` — VAT is 12%. It is used only in Uzbekistan. - `VAT_05` — VAT is 5%. VAT for the simplified taxation system (USN). - `VAT_07` — VAT is 7%. VAT for the simplified taxation system (USN). - `VAT_22` — VAT is 22%. Basic VAT starting from January 1, 2026. - `UNKNOWN_VALUE` — unknown type.   *Enum:* `NO_VAT`, `VAT_0`, `VAT_10`, `VAT_10_110`, `VAT_20`, `VAT_20_120`, `VAT_18`, `VAT_18_118`, `VAT_12`, `VAT_05`, `VAT_07`, `VAT_22`, `UNKNOWN_VALUE` |  Delivery information. **Example** ``` {   "id": "example",   "type": "DELIVERY",   "serviceName": "example",   "price": 0.5,   "deliveryPartnerType": "SHOP",   "courier": {     "fullName": "example",     "phone": "example",     "phoneExtension": "example",     "vehicleNumber": "example",     "vehicleDescription": "example"   },   "dates": {     "fromDate": "23-09-2022",     "toDate": "23-09-2022",     "fromTime": "12:00:00",     "toTime": "12:00:00",     "realDeliveryDate": "23-09-2022"   },   "region": {     "id": 0,     "name": "example",     "type": "OTHER",     "parent": null   },   "address": {     "country": "example",     "postcode": "example",     "city": "example",     "district": "example",     "subway": "example",     "street": "example",     "house": "example",     "estate": "example",     "block": "example",     "building": "example",     "entrance": "example",     "entryphone": "example",     "floor": "example",     "apartment": "example",     "phone": "example",     "recipient": "example",     "gps": {       "latitude": 0.5,       "longitude": 0.5     }   },   "vat": "NO_VAT",   "deliveryServiceId": 0,   "logisticPointId": 1,   "liftType": "NOT_NEEDED",   "liftPrice": 0.5,   "outletCode": "example",   "outletStorageLimitDate": "23-09-2022",   "dispatchType": "UNKNOWN",   "tracks": [     {       "trackCode": "example",       "deliveryServiceId": 0     }   ],   "shipments": [     {       "id": 0,       "shipmentDate": "23-09-2022",       "shipmentTime": "example",       "tracks": [         {           "trackCode": "example",           "deliveryServiceId": 0         }       ],       "boxes": [         {           "id": 0,           "fulfilmentId": "example"         }       ]     }   ],   "estimated": true,   "eacType": "MERCHANT_TO_COURIER",   "eacCode": "example",   "receiveCode": "example" } ``` | | *deliveryTotal* | **Type**: number  The cost of delivery. | | *fake* | **Type**: boolean  Order type:   - `false` — the real customer's order. - `true` — [test order](https://yandex.ru/dev/market/partner-api/doc/en/concepts/sandbox) Yandex. Market. | | *id* | **Type**: integer  The order ID. | | *items* | **Type**: object[] |  |  | | --- | --- | | *buyerPrice* | **Type**: number  The price of the product in the buyer's currency. The price already includes discounts on:   - shares; - coupons; - promo codes. | | *buyerPriceBeforeDiscount* | **Type**: number  The cost of the product in the buyer's currency before applying discounts on:   - shares; - coupons; - promo codes.   This is a crossed-out price that is displayed to the buyer on the product card before the discounts are applied. | | *count* | **Type**: integer  The number of product units. | | *id* | **Type**: integer  The product ID in the order.  Allows you to identify the product within the order. | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *offerName* | **Type**: string  Product name.  *Example:* `example` | | *price* | **Type**: number  The price of the product in the order currency, excluding remuneration to the seller for discounts on promo codes, coupons and promotions (parameter `subsidies`).  Includes VAT. | | *details* | **Type**: object[] |  |  | | --- | --- | | *itemCount* | **Type**: integer  The number of product units. | | *itemStatus* | **Type**: string  Non-purchased or returned goods:   - `REJECTED` — unbroken. - `RETURNED` — returned.   *Enum:* `REJECTED`, `RETURNED` | | *updateDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` |  Для получения информации о невыкупах и возвратах используйте [GET v2/campaigns/{campaignId}/returns](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getReturns).  Information about non-purchased or returned items in the order.  *Min items:* `1` **Example** ``` [   {     "itemCount": 0,     "itemStatus": "REJECTED",     "updateDate": "23-09-2022"   } ] ``` | | *instances* | **Type**: object[] |  |  | | --- | --- | | *cis* | **Type**: string  The unit identification code in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) without a cryptotail or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers of the Yandex Go Market).  *Example:* `example` | | *cisFull* | **Type**: string  The unit identification code in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) with a cryptotail.  *Example:* `example` | | *countryCode* | **Type**: string  The country of manufacture is in the ISO 3166-1 alpha-2 format. [How to get](https://yandex.ru/dev/market/partner-api/doc/en/reference/regions/getRegionsCodes)  *Min length:* `2`  *Max length:* `2`  *Pattern:* `^[A-Z]{2}$`  *Example:* `RU` | | *gtd* | **Type**: string  Cargo customs declaration.  It is a string of three numbers separated by a slash: XXXXXXXXXX/XXXXXXXX/XXXXXXXX.  The first part — the code of the customs office that registered the declaration for imported goods. Further — date and number of the declaration.  *Example:* `example` | | *rnpt* | **Type**: string  The registration number of the product batch.  It is a string of four numbers separated by slashes: XXXXXXXXXX/XXXXXXXX/XXXXXXXX/XXX.  The first part — the code of the customs office that registered the declaration for the shipment. Further — the date, number of the declaration and the number of the marked product in the declaration.  *Example:* `example` | | *uin* | **Type**: string  Jewelry's UIN (16-digit code) The manufacturer receives a WIN when he registers the product in the control system for the turnover of precious metals and stones. — GIIS DMDK.  *Example:* `example` |  Information about the labeling of product units.  The tagging data passed in the request is returned:   - For DBS — [PUT v2/campaigns/{campaignId}/orders/{orderId}/identifiers](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/provideOrderItemIdentifiers) or [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/setOrderBoxLayout). - For FBS and EXPRESS — [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/setOrderBoxLayout).   For FBY The marking codes transmitted during delivery are returned.  If the store has not sent the codes for this order yet, `instances` absent.  *Min items:* `1` **Example** ``` [   {     "cis": "example",     "cisFull": "example",     "uin": "example",     "rnpt": "example",     "gtd": "example",     "countryCode": "RU"   } ] ``` | | *partnerWarehouseId* | **Type**: string  **For models only FBY and LaaS**  ID of the warehouse that the order was placed for.  *Example:* `example` | | *priceBeforeDiscount* | **Type**: number  The cost of the product in the store's currency before applying the discounts. | | *promos* | **Type**: object[] |  |  | | --- | --- | | *subsidy* | **Type**: number  Remuneration to the seller from the Market for the product sold as part of the promotion. | | *type* | **Type**: string  Discount type:   - `DIRECT_DISCOUNT` — direct discount, which is set by the seller or the Market. - `BLUE_SET` — kits. - `BLUE_FLASH` — a flash promotion. - `MARKET_COUPON` — discount using the Yandex.Market promo code. - `MARKET_PROMOCODE` — discount on the store's promo code. - `MARKET_BLUE` — discount on Yandex. Market. - `CHEAPEST_AS_GIFT` — the cheapest item as a gift. - `CASHBACK` — cashback. - `SPREAD_DISCOUNT_COUNT` — discount for the number of identical items. - `SPREAD_DISCOUNT_RECEIPT` — discount on the receipt amount. - `DISCOUNT_BY_PAYMENT_TYPE` — direct discount when paying with a Plus card. - `PERCENT_DISCOUNT` — direct percentage discount. - `DCO_EXTRA_DISCOUNT` — an additional discount required to calculate the subsidy from the Market. - `UNKNOWN` — unknown type.   Obsolete types:   - `GENERIC_BUNDLE`. - `MARKET_COIN`. - `PRICE_DROP_AS_YOU_SHOP`. - `SECRET_SALE`.   *Enum:* `DIRECT_DISCOUNT`, `BLUE_SET`, `BLUE_FLASH`, `GENERIC_BUNDLE`, `MARKET_COUPON`, `MARKET_PROMOCODE`, `MARKET_BLUE`, `MARKET_COIN`, `PRICE_DROP_AS_YOU_SHOP`, `SECRET_SALE`, `CHEAPEST_AS_GIFT`, `CASHBACK`, `SPREAD_DISCOUNT_COUNT`, `SPREAD_DISCOUNT_RECEIPT`, `DISCOUNT_BY_PAYMENT_TYPE`, `PERCENT_DISCOUNT`, `DCO_EXTRA_DISCOUNT`, `UNKNOWN` | | *discount* | **Type**: number  The amount of the user discount in the buyer's currency. | | *marketPromoId* | **Type**: string  The identifier of the promotion within the framework of the agreement for the provision of services for the promotion of the service between the Market and the seller.  *Example:* `example` | | *shopPromoId* | **Type**: string  The ID of the supplier's promotion.  *Example:* `example` |  Information about the remuneration to the seller for discounts on goods using promo codes, coupons, and promotions.  *Min items:* `1` **Example** ``` [   {     "type": "DIRECT_DISCOUNT",     "discount": 0.5,     "subsidy": 0.5,     "shopPromoId": "example",     "marketPromoId": "example"   } ] ``` | | *requiredInstanceTypes* | **Type**: string[] | null  A list of required product markings.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "CIS" ] ``` | | *shopSku* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *subsidies* | **Type**: object[] |  |  | | --- | --- | | *amount* | **Type**: number  The amount of the subsidy. | | *type* | **Type**: string  Type of subsidy:   - `YANDEX_CASHBACK` — discount on Yandex Plus subscription. - `SUBSIDY` — Yandex. Market discount (for promotions, promo codes, coupons, etc.).   *Enum:* `YANDEX_CASHBACK`, `SUBSIDY` |  List of subsidies by type.  *Min items:* `1` **Example** ``` [   {     "type": "YANDEX_CASHBACK",     "amount": 0.5   } ] ``` | | *subsidy* | **Type**: number  Вместо него используйте `subsidies`.  Total remuneration to the seller for DBS-delivery and all discounts on the product:   - by promo codes; - by coupons; - by Plus points; - on shares. | | *tags* | **Type**: string[] | null  Product attributes.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "ULTIMA" ] ``` | | *vat* | **Type**: string  VAT on the product or delivery:   - `NO_VAT` — VAT is not charged, it is used only for certain types of services. - `VAT_0` — VAT is 0%. For example, it is used when selling goods exported in the customs procedure of export, or when providing services for the international transportation of goods. - `VAT_10` — 10% VAT. For example, it is used in the sale of certain food and medical products. - `VAT_10_110` — VAT 10/110. 10% VAT, applicable only for prepayment. - `VAT_20` — VAT 20%. Basic VAT from 2019 to January 1, 2026. - `VAT_20_120` — VAT 20/120. VAT is 20%, applicable only for prepayment. - `VAT_18` — VAT 18%. Basic VAT until 2019. - `VAT_18_118` — VAT 18/118. VAT was used until January 1, 2019 for prepayment. - `VAT_12` — VAT is 12%. It is used only in Uzbekistan. - `VAT_05` — VAT is 5%. VAT for the simplified taxation system (USN). - `VAT_07` — VAT is 7%. VAT for the simplified taxation system (USN). - `VAT_22` — VAT is 22%. Basic VAT starting from January 1, 2026. - `UNKNOWN_VALUE` — unknown type.   *Enum:* `NO_VAT`, `VAT_0`, `VAT_10`, `VAT_10_110`, `VAT_20`, `VAT_20_120`, `VAT_18`, `VAT_18_118`, `VAT_12`, `VAT_05`, `VAT_07`, `VAT_22`, `UNKNOWN_VALUE` |  The list of products in the order. **Example** ``` [   {     "id": 0,     "offerId": "example",     "offerName": "example",     "price": 0.5,     "buyerPrice": 0.5,     "buyerPriceBeforeDiscount": 0.5,     "priceBeforeDiscount": 0.5,     "count": 0,     "vat": "NO_VAT",     "shopSku": "example",     "subsidy": 0.5,     "partnerWarehouseId": "example",     "promos": [       {         "type": "DIRECT_DISCOUNT",         "discount": 0.5,         "subsidy": 0.5,         "shopPromoId": "example",         "marketPromoId": "example"       }     ],     "instances": [       {         "cis": "example",         "cisFull": "example",         "uin": "example",         "rnpt": "example",         "gtd": "example",         "countryCode": "RU"       }     ],     "details": [       {         "itemCount": 0,         "itemStatus": "REJECTED",         "updateDate": "23-09-2022"       }     ],     "subsidies": [       {         "type": "YANDEX_CASHBACK",         "amount": 0.5       }     ],     "requiredInstanceTypes": [       "CIS"     ],     "tags": [       "ULTIMA"     ]   } ] ``` | | *itemsTotal* | **Type**: number  Buyer's payment. | | *paymentMethod* | **Type**: string  Order payment method:   - Values if payment is selected at checkout (`"paymentType": "PREPAID"`):    - `YANDEX` — by bank card.   - `APPLE_PAY` — Apple Pay (not in use).   - `GOOGLE_PAY` — Google Pay (not in use).   - `CREDIT` — on credit.   - `TINKOFF_CREDIT` — on credit from Tinkoff Bank.   - `TINKOFF_INSTALLMENTS` — installments at Tinkoff Bank.   - `EXTERNAL_CERTIFICATE` — with a gift certificate (for example, from the Sberbank Online application).   - `SBP` — through the fast payment system.   - `B2B_ACCOUNT_PREPAYMENT` — The organization pays for the order.   - `MICROCREDIT` - Split based on MCC (Micro-credit company). - Values if payment is selected upon receipt of the order (`"paymentType": "POSTPAID"`):    - `CARD_ON_DELIVERY` — by bank card.   - `BOUND_CARD_ON_DELIVERY` — with a linked bank card upon receipt.   - `BNPL_BANK_ON_DELIVERY` — super Split.   - `BNPL_ON_DELIVERY` — Split.   - `BNPL_TBYB` - Payment after delivery based on Split.   - `CASH_ON_DELIVERY` — in cash.   - `B2B_ACCOUNT_POSTPAYMENT` — the order is paid for by the organization after delivery. - `UNKNOWN` — unknown type.   Default value: `CASH_ON_DELIVERY`.  *Enum:* `CASH_ON_DELIVERY`, `CARD_ON_DELIVERY`, `BOUND_CARD_ON_DELIVERY`, `BNPL_BANK_ON_DELIVERY`, `BNPL_ON_DELIVERY`, `YANDEX`, `APPLE_PAY`, `EXTERNAL_CERTIFICATE`, `CREDIT`, `GOOGLE_PAY`, `TINKOFF_CREDIT`, `SBP`, `TINKOFF_INSTALLMENTS`, `B2B_ACCOUNT_PREPAYMENT`, `B2B_ACCOUNT_POSTPAYMENT`, `MICROCREDIT`, `BNPL_TBYB`, `UNKNOWN` | | *paymentType* | **Type**: string  Order payment type:   - `PREPAID` — payment at checkout. - `POSTPAID` — payment is made upon receipt of the order. - `UNKNOWN` — unknown type.   If this parameter is omitted, the order will be paid upon receipt.  *Enum:* `PREPAID`, `POSTPAID`, `UNKNOWN` | | *status* | **Type**: string  Order status:   - `PLACING` — It is being processed and is being prepared for reservation. - `RESERVED` — reserved, but under-issued (only for LaaS). - `UNPAID` — issued, but not yet paid (if payment is selected at checkout). - `PROCESSING` — it is under processing. - `DELIVERY` — transferred to the delivery service. - `PICKUP` — delivered to the pick-up point. - `DELIVERED` — received by the buyer. - `CANCELLED` — cancelled. - `PENDING` — awaiting processing by the seller. - `PARTIALLY_RETURNED` — partially returned. - `RETURNED` — returned in full. - `UNKNOWN` — unknown status.   Other values may also be returned. You don't need to process them.  *Enum:* `PLACING`, `RESERVED`, `UNPAID`, `PROCESSING`, `DELIVERY`, `PICKUP`, `DELIVERED`, `CANCELLED`, `PENDING`, `PARTIALLY_RETURNED`, `RETURNED`, `UNKNOWN` | | *substatus* | **Type**: string  Order processing stage (status `PROCESSING`) or the reason for the cancellation of the order (status `CANCELLED`).   - Order values in the status `PROCESSING`:    - `STARTED` — The order has been confirmed, and it can be processed.   - `READY_TO_SHIP` — the order is assembled and ready for shipment. - Order values in the status `CANCELLED`:    - `RESERVATION_EXPIRED` — The customer did not complete the reserved order within 10 minutes.   - `USER_NOT_PAID` — the buyer did not pay for the order (for the type of payment `PREPAID`) for 30 minutes.   - `USER_UNREACHABLE` — couldn't contact the buyer. To cancel with this reason, the following conditions must be met:      - at least 3 calls from 8 to 21 in the buyer's time zone;     - the break between the first and third calls is at least 90 minutes;     - the connection is no shorter than 5 seconds. If at least one of these conditions is not met (except when the number is unavailable), you will not be able to cancel the order. A response with the error code 400 will be returned.   - `USER_CHANGED_MIND` — the customer cancelled the order for personal reasons.   - `USER_REFUSED_DELIVERY` — the buyer was not satisfied with the terms of delivery.   - `USER_REFUSED_PRODUCT` — the product did not fit the buyer.   - `SHOP_FAILED` — the store cannot complete the order.   - `USER_REFUSED_QUALITY` — the buyer was not satisfied with the quality of the product.   - `USER_IDENTIFICATION_MISMATCH` — The buyer's identification document does not match the data in the order.   - `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED` — It was canceled because there was no band.   - `REPLACING_ORDER` — the buyer decided to replace the product with another one on his own initiative.   - `PROCESSING_EXPIRED` — the value is no longer used.   - `PICKUP_EXPIRED` — The shelf life of the order at the pick-up point has expired.   - `TOO_MANY_DELIVERY_DATE_CHANGES` — the order has been postponed too many times.   - `TOO_LONG_DELIVERY` — The order is taking too long to be delivered.   - `INCORRECT_PERSONAL_DATA` — For an order from abroad, the recipient's information is incorrect, and the order will not be checked at customs. - `TECHNICAL_ERROR` — a technical error on the Market's side. Contact support.   Other values may also be returned. You don't need to process them.  *Enum:* `RESERVATION_EXPIRED`, `USER_NOT_PAID`, `USER_UNREACHABLE`, `USER_CHANGED_MIND`, `USER_REFUSED_DELIVERY`, `USER_REFUSED_PRODUCT`, `SHOP_FAILED`, `USER_REFUSED_QUALITY`, `REPLACING_ORDER`, `PROCESSING_EXPIRED`, `PENDING_EXPIRED`, `SHOP_PENDING_CANCELLED`, `PENDING_CANCELLED`, `USER_FRAUD`, `RESERVATION_FAILED`, `USER_PLACED_OTHER_ORDER`, `USER_BOUGHT_CHEAPER`, `MISSING_ITEM`, `BROKEN_ITEM`, `WRONG_ITEM`, `PICKUP_EXPIRED`, `DELIVERY_PROBLEMS`, `LATE_CONTACT`, `CUSTOM`, `DELIVERY_SERVICE_FAILED`, `WAREHOUSE_FAILED_TO_SHIP`, `DELIVERY_SERVICE_UNDELIVERED`, `PREORDER`, `AWAIT_CONFIRMATION`, `STARTED`, `PACKAGING`, `READY_TO_SHIP`, `SHIPPED`, `ASYNC_PROCESSING`, `WAITING_USER_INPUT`, `WAITING_BANK_DECISION`, `BANK_REJECT_CREDIT_OFFER`, `CUSTOMER_REJECT_CREDIT_OFFER`, `CREDIT_OFFER_FAILED`, `AWAIT_DELIVERY_DATES_CONFIRMATION`, `SERVICE_FAULT`, `DELIVERY_SERVICE_RECEIVED`, `USER_RECEIVED`, `WAITING_FOR_STOCKS`, `AS_PART_OF_MULTI_ORDER`, `READY_FOR_LAST_MILE`, `LAST_MILE_STARTED`, `ANTIFRAUD`, `DELIVERY_USER_NOT_RECEIVED`, `DELIVERY_SERVICE_DELIVERED`, `DELIVERED_USER_NOT_RECEIVED`, `USER_WANTED_ANOTHER_PAYMENT_METHOD`, `USER_RECEIVED_TECHNICAL_ERROR`, `USER_FORGOT_TO_USE_BONUS`, `DELIVERY_SERVICE_NOT_RECEIVED`, `DELIVERY_SERVICE_LOST`, `SHIPPED_TO_WRONG_DELIVERY_SERVICE`, `DELIVERED_USER_RECEIVED`, `WAITING_TINKOFF_DECISION`, `COURIER_SEARCH`, `COURIER_FOUND`, `COURIER_IN_TRANSIT_TO_SENDER`, `COURIER_ARRIVED_TO_SENDER`, `COURIER_RECEIVED`, `COURIER_NOT_FOUND`, `COURIER_NOT_DELIVER_ORDER`, `COURIER_RETURNS_ORDER`, `COURIER_RETURNED_ORDER`, `WAITING_USER_DELIVERY_INPUT`, `PICKUP_SERVICE_RECEIVED`, `PICKUP_USER_RECEIVED`, `CANCELLED_COURIER_NOT_FOUND`, `COURIER_NOT_COME_FOR_ORDER`, `DELIVERY_NOT_MANAGED_REGION`, `INCOMPLETE_CONTACT_INFORMATION`, `INCOMPLETE_MULTI_ORDER`, `INAPPROPRIATE_WEIGHT_SIZE`, `TECHNICAL_ERROR`, `SORTING_CENTER_LOST`, `COURIER_SEARCH_NOT_STARTED`, `LOST`, `AWAIT_PAYMENT`, `AWAIT_LAVKA_RESERVATION`, `USER_WANTS_TO_CHANGE_ADDRESS`, `FULL_NOT_RANSOM`, `PRESCRIPTION_MISMATCH`, `DROPOFF_LOST`, `DROPOFF_CLOSED`, `DELIVERY_TO_STORE_STARTED`, `USER_WANTS_TO_CHANGE_DELIVERY_DATE`, `WRONG_ITEM_DELIVERED`, `DAMAGED_BOX`, `AWAIT_DELIVERY_DATES`, `LAST_MILE_COURIER_SEARCH`, `PICKUP_POINT_CLOSED`, `LEGAL_INFO_CHANGED`, `USER_HAS_NO_TIME_TO_PICKUP_ORDER`, `DELIVERY_CUSTOMS_ARRIVED`, `DELIVERY_CUSTOMS_CLEARED`, `FIRST_MILE_DELIVERY_SERVICE_RECEIVED`, `AWAIT_AUTO_DELIVERY_DATES`, `AWAIT_USER_PERSONAL_DATA`, `NO_PERSONAL_DATA_EXPIRED`, `CUSTOMS_PROBLEMS`, `AWAIT_CASHIER`, `WAITING_POSTPAID_BUDGET_RESERVATION`, `AWAIT_SERVICEABLE_CONFIRMATION`, `POSTPAID_BUDGET_RESERVATION_FAILED`, `AWAIT_CUSTOM_PRICE_CONFIRMATION`, `READY_FOR_PICKUP`, `TOO_MANY_DELIVERY_DATE_CHANGES`, `TOO_LONG_DELIVERY`, `DEFERRED_PAYMENT`, `POSTPAID_FAILED`, `INCORRECT_PERSONAL_DATA`, `CUSTOMS_FAILED_MARKET`, `CUSTOMS_FAILED_USER_COMMERCIAL_ITEMS`, `CUSTOMS_FAILED_USER_DUTY_NOT_PAID`, `CUSTOMS_FAILED_USER_INVALID_PERSONAL_DATA`, `CUSTOMS_FAILED_USER_ADDITIONAL_DATA_NOT_PROVIDED`, `AWAIT_PAYMENT_AFTER_DELIVERY`, `AWAIT_USER_STEAM_FAST_URL`, `USER_IDENTIFICATION_MISMATCH`, `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED`, `UNKNOWN` | | *taxSystem* | **Type**: string  The store's taxation system at the time of placing the order:   - `ECHN` — the Unified Agricultural Tax (UST). - `ENVD` — the Unified imputed Income Tax (UTII). - `OSN` — the general taxation system. - `PSN` — patent Taxation System (PSN). - `USN` — simplified Taxation System (STS). - `USN_MINUS_COST` — simplified taxation system, income reduced by the amount of expenses (USN "Income minus expenses"). - `NPD` — the tax on professional income (NAP). - `AUSN` — the Automated Simplified Taxation System (ASN). - `AUSN_MINUS_COST` — an automated simplified taxation system, income reduced by the amount of expenses (ASN "Income minus expenses"). - `UNKNOWN_VALUE` — unknown value.   *Enum:* `OSN`, `USN`, `USN_MINUS_COST`, `ENVD`, `ECHN`, `PSN`, `NPD`, `AUSN`, `AUSN_MINUS_COST`, `UNKNOWN_VALUE` | | *buyerItemsTotal* | **Type**: number  The cost of all items in the order is in the buyer's currency after applying discounts and excluding shipping costs. | | *buyerTotal* | **Type**: number  The cost of all items in the order in the buyer's currency after applying the discounts and taking into account the shipping cost. | | *buyerTotalBeforeDiscount* | **Type**: number  The cost of all items in the order in the buyer's currency before applying discounts and including shipping costs (`buyerItemsTotalBeforeDiscount` + shipping cost). | | *cancelRequested* | **Type**: boolean  **For the model only DBS**  Whether a cancellation has been requested. | | *expiryDate* | **Type**: string<date-dd-MM-yyyy-HH-mm-ss>  *Example:* `23-09-2022 09:12:41` | | *externalOrderId* | **Type**: string  The external ID of the order that you submitted to [POST v2/campaigns/{campaignId}/orders/{orderId}/external-id](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateExternalOrderId).  *Min length:* `1`  *Example:* `example` | | *notes* | **Type**: string  Comment on the order.  *Example:* `example` | | *sourcePlatform* | **Type**: string  The site is the source of the order:   - `MARKET` — an order placed on the Market. - `OTHER` — LaaS is an order created by the seller.   *Enum:* `MARKET`, `OZON`, `WILDBERRIES`, `OTHER` | | *subsidies* | **Type**: object[] |  |  | | --- | --- | | *amount* | **Type**: number  The amount of the subsidy. | | *type* | **Type**: string  Type of subsidy:   - `YANDEX_CASHBACK` — discount on Yandex Plus subscription. - `SUBSIDY` — Yandex. Market discount (for promotions, promo codes, coupons, etc.) - `DELIVERY` — discount for shipping (DBS).   *Enum:* `YANDEX_CASHBACK`, `SUBSIDY`, `DELIVERY` |  List of subsidies by type.  *Min items:* `1` **Example** ``` [   {     "type": "YANDEX_CASHBACK",     "amount": 0.5   } ] ``` | | *updatedAt* | **Type**: string<date-dd-MM-yyyy-HH-mm-ss>  *Example:* `23-09-2022 09:12:41` |  Order. **Example** ``` {   "id": 0,   "externalOrderId": "example",   "status": "PLACING",   "substatus": "RESERVATION_EXPIRED",   "creationDate": "23-09-2022 09:12:41",   "updatedAt": "23-09-2022 09:12:41",   "currency": "RUR",   "itemsTotal": 0.5,   "deliveryTotal": 0.5,   "buyerItemsTotal": 0.5,   "buyerTotal": 0.5,   "buyerItemsTotalBeforeDiscount": 0.5,   "buyerTotalBeforeDiscount": 0.5,   "paymentType": "PREPAID",   "paymentMethod": "CASH_ON_DELIVERY",   "fake": true,   "items": [     {       "id": 0,       "offerId": "example",       "offerName": "example",       "price": 0.5,       "buyerPrice": 0.5,       "buyerPriceBeforeDiscount": 0.5,       "priceBeforeDiscount": 0.5,       "count": 0,       "vat": "NO_VAT",       "shopSku": "example",       "subsidy": 0.5,       "partnerWarehouseId": "example",       "promos": [         {           "type": "DIRECT_DISCOUNT",           "discount": 0.5,           "subsidy": 0.5,           "shopPromoId": "example",           "marketPromoId": "example"         }       ],       "instances": [         {           "cis": "example",           "cisFull": "example",           "uin": "example",           "rnpt": "example",           "gtd": "example",           "countryCode": "RU"         }       ],       "details": [         {           "itemCount": 0,           "itemStatus": "REJECTED",           "updateDate": "23-09-2022"         }       ],       "subsidies": [         {           "type": "YANDEX_CASHBACK",           "amount": 0.5         }       ],       "requiredInstanceTypes": [         "CIS"       ],       "tags": [         "ULTIMA"       ]     }   ],   "subsidies": [     {       "type": "YANDEX_CASHBACK",       "amount": 0.5     }   ],   "delivery": {     "id": "example",     "type": "DELIVERY",     "serviceName": "example",     "price": 0.5,     "deliveryPartnerType": "SHOP",     "courier": {       "fullName": "example",       "phone": "example",       "phoneExtension": "example",       "vehicleNumber": "example",       "vehicleDescription": "example"     },     "dates": {       "fromDate": "23-09-2022",       "toDate": "23-09-2022",       "fromTime": "12:00:00",       "toTime": "12:00:00",       "realDeliveryDate": "23-09-2022"     },     "region": {       "id": 0,       "name": "example",       "type": "OTHER",       "parent": null     },     "address": {       "country": "example",       "postcode": "example",       "city": "example",       "district": "example",       "subway": "example",       "street": "example",       "house": "example",       "estate": "example",       "block": "example",       "building": "example",       "entrance": "example",       "entryphone": "example",       "floor": "example",       "apartment": "example",       "phone": "example",       "recipient": "example",       "gps": {         "latitude": 0.5,         "longitude": 0.5       }     },     "vat": "NO_VAT",     "deliveryServiceId": 0,     "logisticPointId": 1,     "liftType": "NOT_NEEDED",     "liftPrice": 0.5,     "outletCode": "example",     "outletStorageLimitDate": "23-09-2022",     "dispatchType": "UNKNOWN",     "tracks": [       {         "trackCode": "example",         "deliveryServiceId": 0       }     ],     "shipments": [       {         "id": 0,         "shipmentDate": "23-09-2022",         "shipmentTime": "example",         "tracks": [           {}         ],         "boxes": [           {}         ]       }     ],     "estimated": true,     "eacType": "MERCHANT_TO_COURIER",     "eacCode": "example",     "receiveCode": "example"   },   "buyer": {     "id": "example",     "lastName": "example",     "firstName": "example",     "middleName": "example",     "type": "PERSON"   },   "notes": "example",   "taxSystem": "OSN",   "cancelRequested": true,   "expiryDate": "23-09-2022 09:12:41",   "sourcePlatform": "MARKET" } ``` |

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Information about orders in the store

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders`

Deprecated

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/comparison).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management
- all-methods:read-only — View all data

The method is deprecated, will work unstably from January 18, 2027, and will be disabled on April 12, 2027.

Use [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders) instead.

Returns information about orders in the store. The query can be used to track orders and their statuses.

By default, data about test orders is not received. To get them, pass the value `true` in the parameter `fake`.

Вы также можете настроить API-уведомления

Yandex.Market will send you [request](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/reference/sendNotification) when a new order appears or its status changes. And full information can be obtained using the method [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders).

[How to work with notifications](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/)

Filtering by parameters is available:

- the date of the order.
- date and time of the order update;
- date of shipment;
- order statuses (`statuses`);
- stages of processing or reasons for cancellation (`substatuses`);
- order IDs;
- the type of order (real or test).

Information about orders that were delivered or cancelled more than 30 days ago is not returned. How to get it:

- [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders);
- [POST v2/campaigns/{campaignId}/stats/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/stats/getOrdersStats).

Maximum date range per request — 30 days (passed in the parameters `fromDate` and `toDate`). If they are not transmitted, the information for the last 30 days is returned.

The results are returned page by page. To navigate, use the parameters `pageToken` and `limit`.

You can get more detailed information about the buyer and his phone number by requesting [GET v2/campaigns/{campaignId}/orders/{orderId}/buyer](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getOrderBuyerInfo).

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders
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
| *buyerType* | **Type**: string  Filtering orders by customer type.  Type of buyer:   - `PERSON` — a natural person. - `BUSINESS` — organization.   *Enum:* `PERSON`, `BUSINESS` |
| *dispatchType* | **Type**: string  Shipping method Shipping method:   - `BUYER` — courier delivery to the buyer. - `MARKET_BRANDED_OUTLET` — delivery to the pick-up point of the Market. - `SHOP_OUTLET` — delivery to the store's order pick-up point. - `UNKNOWN` — unknown type.   *Enum:* `UNKNOWN`, `BUYER`, `MARKET_BRANDED_OUTLET`, `SHOP_OUTLET` |
| *fake* | **Type**: boolean  Filtering orders by type:   - `false` — the real customer's order. - `true` — [test order](https://yandex.ru/dev/market/partner-api/doc/en/concepts/sandbox) Yandex. Market.   *Default:* `false` |
| *fromDate* | **Type**: string<date>  The starting date for filtering orders by checkout date.  Date format: `DD-MM-YYYY`.  Between the start and end date (parameter `toDate`) should be no more than 30 days old.  Default value: 30 days ago from the current date.  *Example:* `` |
| *hasCis* | **Type**: boolean  A filter for receiving orders that contain at least one product with an identification code in the system. ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers Market Yandex Go):   - `true` — Yes. - `false` — No.   Such codes are assigned to products that are subject to labeling and belong to certain categories.  *Default:* `false` |
| *limit* | **Type**: integer  The number of values per page.    If the parameter value exceeds the maximum allowed value, it will be reduced to the maximum.  Warning  This limit does not have a default value.  *Min value:* `1`  *Max value:* `50` |
| *onlyEstimatedDelivery* | **Type**: boolean  Filtering orders with long delivery (31-60 days) by confirmed delivery date:   - `true` — Only orders with an unconfirmed delivery date are returned. - `false` — filtering is not applied.   *Default:* `false` |
| *onlyWaitingForCancellationApprove* | **Type**: boolean  **For the model only DBS**  A filter for receiving orders for which there was a cancellation request.  With the value `true` only orders with the following status are returned `DELIVERY` or `PICKUP` and which the users decided to cancel.  To confirm or reject the cancellation, send a request [PUT v2/campaigns/{campaignId}/orders/{orderId}/cancellation/accept](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/acceptOrderCancellation).  *Default:* `false` |
| *orderIds* | **Type**: integer[]  Filtering orders by IDs.    ⚠️ Do not use this field at the same time as other filters. If you want to use them, leave the field empty.  *Min items:* `1`  *Max items:* `50`  *Example:* `` |
| *page* | **Type**: integer  Устаревший параметр  Instead of `page` and `pageSize` use pagination by `pageToken` and `limit`.  [Learn more about the types of pagination and their use](https://yandex.ru/dev/market/partner-api/doc/en/concepts/pagination)  The number of the results page.  Used together with the parameter `pageSize`.  *Default:* `1`  *Max value:* `10000` |
| *pageSize* | **Type**: integer  Устаревший параметр  Instead of `page` and `pageSize` use pagination by `pageToken` and `limit`.  [Learn more about the types of pagination and their use](https://yandex.ru/dev/market/partner-api/doc/en/concepts/pagination)  Page size.  Used together with the parameter `page`. |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |
| *status* | **Type**: string[]  Order status:   - `CANCELLED` — The order has been cancelled. - `DELIVERED` — the order was received by the buyer. - `DELIVERY` — The order has been sent to the delivery service. - `PICKUP` — The order has been delivered to the pick-up point. - `PROCESSING` — the order is being processed. - `UNPAID` — the order has been placed, but not yet paid (if payment is selected at checkout). - `RESERVED` — The order has been placed, but it is awaiting confirmation from the store (LaaS).   *Unique items:* `true`  *Example:* `` |
| *substatus* | **Type**: string[]  Order processing stage (status `PROCESSING`) or the reason for the cancellation of the order (status `CANCELLED`).  Possible values for the order in the status `PROCESSING`:   - `STARTED` — The order has been confirmed, and it can be processed. - `READY_TO_SHIP` — the order is assembled and ready for shipment. - `SHIPPED` — the order has been transferred to the delivery service.   Possible values for the order in the status `CANCELLED`:   - `RESERVATION_EXPIRED` — The customer did not complete the reserved order within 10 minutes. - `USER_NOT_PAID` — the buyer did not pay for the order (for the payment type `PREPAID`) for 30 minutes. - `USER_UNREACHABLE` — couldn't contact the buyer. To cancel with this reason, the following conditions must be met:    - at least 3 calls from 8 to 21 in the buyer's time zone;   - the break between the first and third calls is at least 90 minutes;   - the connection is no shorter than 5 seconds. If at least one of these conditions is not met (except when the number is unavailable), you will not be able to cancel the order. A response with error code 400 will be returned. - `USER_CHANGED_MIND` — the customer cancelled the order for personal reasons. - `USER_REFUSED_DELIVERY` — the buyer was not satisfied with the terms of delivery. - `USER_REFUSED_PRODUCT` — the product did not fit the buyer. - `SHOP_FAILED` — the store cannot complete the order. - `USER_REFUSED_QUALITY` — the buyer was not satisfied with the quality of the product. - `REPLACING_ORDER` — the buyer decided to replace the product with another one on his own initiative. - `PROCESSING_EXPIRED` — the value is no longer used. - `PICKUP_EXPIRED` — the storage period of the order in the PVZ has expired. - `DELIVERY_SERVICE_UNDELIVERED` — The delivery service was unable to deliver the order. - `CANCELLED_COURIER_NOT_FOUND` — couldn't find the courier. - `USER_WANTS_TO_CHANGE_DELIVERY_DATE` — the customer wants to receive the order on another day. - `RESERVATION_FAILED` — The Market cannot continue further processing of the order.   *Unique items:* `true`  *Example:* `` |
| *supplierShipmentDateFrom* | **Type**: string<date>  The starting date for filtering orders by the date of shipment to the delivery service (parameter `shipmentDate`).  Date format: `DD-MM-YYYY`.  Between the start and end date (parameter `supplierShipmentDateTo`) should be no more than 30 days old.  The start date is included in the interval for filtering.  *Example:* `` |
| *supplierShipmentDateTo* | **Type**: string<date>  The end date for filtering orders by the date of shipment to the delivery service (parameter `shipmentDate`).  Date format: `DD-MM-YYYY`.  Between the initial (parameter `supplierShipmentDateFrom`) and the end date should be no more than 30 days.  The end date is not included in the filtering interval.  If the time interval between `supplierShipmentDateTo` and `supplierShipmentDateFrom` less than a day, then `supplierShipmentDateTo` equal to `supplierShipmentDateFrom` + a day.  *Example:* `` |
| *toDate* | **Type**: string<date>  The end date for filtering orders by checkout date.  Orders created before 00:00 on the specified day are shown.  Date format: `DD-MM-YYYY`.  Between the initial (parameter `fromDate`) and the end date should be no more than 30 days.  Default value: current date.  If the time interval between `toDate` and `fromDate` less than a day, then `toDate` equal to `fromDate` + a day.  *Example:* `` |
| *updatedAtFrom* | **Type**: string<date-time>  The starting date for filtering orders by date and time of the update (parameter `updatedAt`).  Date format: ISO 8601 with an offset relative to UTC. For example, `2017-11-21T00:42:42+03:00`.  Between the start and end date (parameter `updatedAtTo`) should be no more than 30 days old.  The start date is included in the interval for filtering.  *Example:* `` |
| *updatedAtTo* | **Type**: string<date-time>  The end date for filtering orders by date and time of the update (parameter `updatedAt`).  Date format: ISO 8601 with an offset relative to UTC. For example, `2017-11-21T00:42:42+03:00`.  Between the initial (parameter `updatedAtFrom`) and the end date should be no more than 30 days.  The end date is not included in the filtering interval.  *Example:* `` |

### Responses

### 200 OK

Information about orders.

#### Body

application/json

```
{
  "pager": {
    "total": 0,
    "from": 0,
    "to": 0,
    "currentPage": 0,
    "pagesCount": 0,
    "pageSize": 0
  },
  "orders": [
    {
      "id": 0,
      "externalOrderId": "example",
      "status": "PLACING",
      "substatus": "RESERVATION_EXPIRED",
      "creationDate": "23-09-2022 09:12:41",
      "updatedAt": "23-09-2022 09:12:41",
      "currency": "RUR",
      "itemsTotal": 0.5,
      "deliveryTotal": 0.5,
      "buyerItemsTotal": 0.5,
      "buyerTotal": 0.5,
      "buyerItemsTotalBeforeDiscount": 0.5,
      "buyerTotalBeforeDiscount": 0.5,
      "paymentType": "PREPAID",
      "paymentMethod": "CASH_ON_DELIVERY",
      "fake": true,
      "items": [
        {
          "id": 0,
          "offerId": "example",
          "offerName": "example",
          "price": 0.5,
          "buyerPrice": 0.5,
          "buyerPriceBeforeDiscount": 0.5,
          "priceBeforeDiscount": 0.5,
          "count": 0,
          "vat": "NO_VAT",
          "shopSku": "example",
          "subsidy": 0.5,
          "partnerWarehouseId": "example",
          "promos": [
            null
          ],
          "instances": [
            null
          ],
          "details": [
            null
          ],
          "subsidies": [
            null
          ],
          "requiredInstanceTypes": [
            null
          ],
          "tags": [
            null
          ]
        }
      ],
      "subsidies": [
        {
          "type": "YANDEX_CASHBACK",
          "amount": 0.5
        }
      ],
      "delivery": {
        "id": "example",
        "type": "DELIVERY",
        "serviceName": "example",
        "price": 0.5,
        "deliveryPartnerType": "SHOP",
        "courier": {
          "fullName": "example",
          "phone": "example",
          "phoneExtension": "example",
          "vehicleNumber": "example",
          "vehicleDescription": "example"
        },
        "dates": {
          "fromDate": "23-09-2022",
          "toDate": "23-09-2022",
          "fromTime": "12:00:00",
          "toTime": "12:00:00",
          "realDeliveryDate": "23-09-2022"
        },
        "region": {
          "id": 0,
          "name": "example",
          "type": "OTHER",
          "parent": null
        },
        "address": {
          "country": "example",
          "postcode": "example",
          "city": "example",
          "district": "example",
          "subway": "example",
          "street": "example",
          "house": "example",
          "estate": "example",
          "block": "example",
          "building": "example",
          "entrance": "example",
          "entryphone": "example",
          "floor": "example",
          "apartment": "example",
          "phone": "example",
          "recipient": "example",
          "gps": {}
        },
        "vat": "NO_VAT",
        "deliveryServiceId": 0,
        "logisticPointId": 1,
        "liftType": "NOT_NEEDED",
        "liftPrice": 0.5,
        "outletCode": "example",
        "outletStorageLimitDate": "23-09-2022",
        "dispatchType": "UNKNOWN",
        "tracks": [
          {}
        ],
        "shipments": [
          {}
        ],
        "estimated": true,
        "eacType": "MERCHANT_TO_COURIER",
        "eacCode": "example",
        "receiveCode": "example"
      },
      "buyer": {
        "id": "example",
        "lastName": "example",
        "firstName": "example",
        "middleName": "example",
        "type": "PERSON"
      },
      "notes": "example",
      "taxSystem": "OSN",
      "cancelRequested": true,
      "expiryDate": "23-09-2022 09:12:41",
      "sourcePlatform": "MARKET"
    }
  ],
  "paging": {
    "nextPageToken": "example"
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *orders* | **Type**: object[] |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *buyer* | **Type**: object **All of 2 types** - **Type**: object     |  |  |   | --- | --- |   | *type* | **Type**: string  Type of buyer:  - `PERSON` — a natural person. - `BUSINESS` — organization. *Enum:* `PERSON`, `BUSINESS` |   | *firstName* | **Type**: string  Name.  *Example:* `example` |   | *id* | **Type**: string  The buyer's ID.  *Example:* `example` |   | *lastName* | **Type**: string  Surname.  *Example:* `example` |   | *middleName* | **Type**: string  Middle name.  *Example:* `example` |     Information about the buyer with basic fields. **Example** ```   {     "id": "example",     "lastName": "example",     "firstName": "example",     "middleName": "example",     "type": "PERSON"   }   ``` - **Type**: object       **Example** ```   {}   ```  Information about the buyer.  Parameters `id`, `lastName`, `firstName` and `middleName` They are returned only if you work according to the model. DBS. **Example** ``` {   "id": "example",   "lastName": "example",   "firstName": "example",   "middleName": "example",   "type": "PERSON" } ``` | | *buyerItemsTotalBeforeDiscount* | **Type**: number  The cost of all items in the order in the buyer's currency, excluding shipping costs and before applying discounts on:   - shares; - coupons; - promo codes. | | *creationDate* | **Type**: string<date-dd-MM-yyyy-HH-mm-ss>  *Example:* `23-09-2022 09:12:41` | | *currency* | **Type**: string  Currency codes:   - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum.   *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *delivery* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *dates* | **Type**: object |  |  | | --- | --- | | *fromDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *fromTime* | **Type**: string<time>  The beginning of the delivery time interval.  It is passed only with the parameter `type=DELIVERY`.  Time format: 24-hour, `HH:MM`. Instead of `mm` always specify `00` (exception — `23:59`).  Minimum value: `00:00`.  *Example:* `12:00:00` | | *realDeliveryDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *toDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *toTime* | **Type**: string<time>  The end of the delivery time interval.  It is passed only with the parameter `type=DELIVERY`.  Time format: 24-hour, `HH:MM`. Instead of `mm` always specify `00` (exception — `23:59`).  Maximum value: `23:59`.  *Example:* `12:00:00` |  The range of delivery dates. **Example** ``` {   "fromDate": "23-09-2022",   "toDate": "23-09-2022",   "fromTime": "12:00:00",   "toTime": "12:00:00",   "realDeliveryDate": "23-09-2022" } ``` | | *deliveryPartnerType* | **Type**: string  Type of cooperation with the delivery service within a specific order:   - `SHOP` — The store works with the delivery service directly or delivers orders independently. - `YANDEX_MARKET` — The store works with a delivery service through the Market. - `UNKNOWN` — unknown type.   *Enum:* `SHOP`, `YANDEX_MARKET`, `UNKNOWN` | | *deliveryServiceId* | **Type**: integer  The delivery service ID. | | *serviceName* | **Type**: string  The name of the delivery service.  *Example:* `example` | | *type* | **Type**: string  Order delivery method:   - `DELIVERY` — courier delivery. - `PICKUP` — pickup. - `POST` — mail. - `DIGITAL` — for digital goods. - `UNKNOWN` — unknown type.   *Enum:* `DELIVERY`, `PICKUP`, `POST`, `DIGITAL`, `UNKNOWN` | | *address* | **Type**: object |  |  | | --- | --- | | *apartment* | **Type**: string  Apartment or office number.  *Example:* `example` | | *block* | **Type**: string  Body.  *Example:* `example` | | *building* | **Type**: string  Building.  *Example:* `example` | | *city* | **Type**: string  A city or locality.  *Example:* `example` | | *country* | **Type**: string  A country.  *Example:* `example` | | *district* | **Type**: string  District.  *Example:* `example` | | *entrance* | **Type**: string  Entrance number.  *Example:* `example` | | *entryphone* | **Type**: string  The intercom code.  *Example:* `example` | | *estate* | **Type**: string  Ownership number.  *Example:* `example` | | *floor* | **Type**: string  Floor.  *Example:* `example` | | *gps* | **Type**: object |  |  | | --- | --- | | *latitude* | **Type**: number  Width. | | *longitude* | **Type**: number  Longitude. |  GPS coordinates of latitude and longitude. **Example** ``` {   "latitude": 0.5,   "longitude": 0.5 } ``` | | *house* | **Type**: string  The house number.  *Example:* `example` | | *phone* | **Type**: string  The phone number of the recipient of the order.  *Example:* `example` | | *postcode* | **Type**: string  Postal code.  Indicated if mail delivery is selected (`delivery type=POST`).  *Example:* `example` | | *recipient* | **Type**: string  Last name, first name and patronymic of the recipient of the order.  *Example:* `example` | | *street* | **Type**: string  Street.  *Example:* `example` | | *subway* | **Type**: string  The metro station.  *Example:* `example` |  The delivery address.  Is specified if the parameter `type` takes the value `DELIVERY`, `POST` or `PICKUP` (for the model only DBS). If `type=PICKUP`, the address of the pick-up point is returned. **Example** ``` {   "country": "example",   "postcode": "example",   "city": "example",   "district": "example",   "subway": "example",   "street": "example",   "house": "example",   "estate": "example",   "block": "example",   "building": "example",   "entrance": "example",   "entryphone": "example",   "floor": "example",   "apartment": "example",   "phone": "example",   "recipient": "example",   "gps": {     "latitude": 0.5,     "longitude": 0.5   } } ``` | | *courier* | **Type**: object |  |  | | --- | --- | | *fullName* | **Type**: string  Full name.  *Example:* `example` | | *phone* | **Type**: string  Phone number.  *Example:* `example` | | *phoneExtension* | **Type**: string  The extension phone number.  *Example:* `example` | | *vehicleDescription* | **Type**: string  Description of the vehicle. For example, the model and color.  *Example:* `example` | | *vehicleNumber* | **Type**: string  Vehicle number.  *Example:* `example` |  Information about the courier. **Example** ``` {   "fullName": "example",   "phone": "example",   "phoneExtension": "example",   "vehicleNumber": "example",   "vehicleDescription": "example" } ``` | | *dispatchType* | **Type**: string  Shipping method:   - `BUYER` — courier delivery to the buyer. - `MARKET_BRANDED_OUTLET` — delivery to the pick-up point of the Market. - `SHOP_OUTLET` — delivery to the store's order pick-up point. - `UNKNOWN` — unknown type.   *Enum:* `UNKNOWN`, `BUYER`, `MARKET_BRANDED_OUTLET`, `SHOP_OUTLET` | | *eacCode* | **Type**: string  EAPP confirmation code (for type `MERCHANT_TO_COURIER`).  *Example:* `example` | | *eacType* | **Type**: string  The type of the EAPP confirmation code:   - `MERCHANT_TO_COURIER` (temporarily non-refundable) — the seller transmits the code to the courier to receive a non-purchase. - `COURIER_TO_MERCHANT` — The courier transmits the code to the seller to receive the order. - `CHECKING_BY_MERCHANT` — the seller checks the code on his side.   *Enum:* `MERCHANT_TO_COURIER`, `COURIER_TO_MERCHANT`, `CHECKING_BY_MERCHANT` | | *estimated* | **Type**: boolean  Whether the delivery date is approximate. | | *id* | **Type**: string  The delivery ID assigned by the store.  It is specified only if the store passed this identifier in the response to the request using the method `POST cart`.  *Example:* `example` | | *liftPrice* | **Type**: number  The cost of going up to the floor. | | *liftType* | **Type**: string  The type of lifting the order to the floor:   - `NOT_NEEDED` — not required. - `MANUAL` — manual. - `ELEVATOR` — elevator. - `CARGO_ELEVATOR` — freight elevator. - `FREE` — any of the above, if the free lift option is enabled. - `UNKNOWN` — unknown type.   *Enum:* `NOT_NEEDED`, `MANUAL`, `ELEVATOR`, `CARGO_ELEVATOR`, `FREE`, `UNKNOWN` | | *logisticPointId* | **Type**: integer  ID of the pick-up point.  It can be found using the method [POST v1/businesses/{businessId}/logistics-points](https://yandex.ru/dev/market/partner-api/doc/en/reference/logistic-points/getLogisticPoints).  *Min value:* `1` | | *outletCode* | **Type**: string  The pick-up point ID assigned by the store.  *Example:* `example` | | *outletStorageLimitDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *price* | **Type**: number  Стоимость доставки смотрите в параметре `deliveryTotal`.  The cost of delivery in the currency of the order. | | *receiveCode* | **Type**: string  **Only for the LaaS model**  The order receipt code for the PVZ.  *Example:* `example` | | *region* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  ID of the region. | | *name* | **Type**: string  The name of the region.  *Example:* `example` | | *type* | **Type**: string  The type of region.  Possible values:   - `CITY_DISTRICT` — the area of the city. - `CITY` — a large city. - `CONTINENT` — the continent. - `COUNTRY_DISTRICT` — area. - `COUNTRY` — country. - `REGION` — region. - `REPUBLIC_AREA` — the district of the subject of the federation. - `REPUBLIC` — the subject of the Federation. - `SUBWAY_STATION` — the metro station. - `VILLAGE` — city. - `OTHER` — unknown region.   *Enum:* `OTHER`, `CONTINENT`, `REGION`, `COUNTRY`, `COUNTRY_DISTRICT`, `REPUBLIC`, `CITY`, `VILLAGE`, `CITY_DISTRICT`, `SUBWAY_STATION`, `REPUBLIC_AREA` | | *parent* | **Type**: unknown  Information about the parent region.  Parent regions are specified up to the country level.  *Example:* `null` |  The delivery region. **Example** ``` {   "id": 0,   "name": "example",   "type": "OTHER",   "parent": null } ``` | | *shipments* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *boxes* | **Type**: object[] |  |  | | --- | --- | | *fulfilmentId* | **Type**: string  ID of the cargo space in the store's system.  *Example:* `example` | | *id* | **Type**: integer  ID of the cargo area. |  List of cargo locations.  *Min items:* `1` **Example** ``` [   {     "id": 0,     "fulfilmentId": "example"   } ] ``` | | *id* | **Type**: integer  The parcel ID assigned by Yandex.Market. | | *shipmentDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` | | *shipmentTime* | **Type**: string  **For the model only Express**  The time by which the store must package the order and set it to the status `READY_TO_SHIP`. After the status change, a courier will arrive to pick up the order.  The field may not appear immediately. Request information about the order within 5-10 minutes until it is returned.  Time format: 24-hour, `HH:MM`.  If the order is made by an organization, the parameter is not returned until the delivery date is agreed.  *Example:* `example` | | *tracks* | **Type**: object[] |  |  | | --- | --- | | *deliveryServiceId* | **Type**: integer  The delivery service ID. Information about the delivery service can be obtained by requesting [GET delivery/services](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getDeliveryServices). | | *trackCode* | **Type**: string  The parcel's track number.  *Example:* `example` |  **For the model only DBS**  Information for tracking the parcel.  *Min items:* `1` **Example** ``` [   {     "trackCode": "example",     "deliveryServiceId": 0   } ] ``` |  Information about parcels.  *Min items:* `1` **Example** ``` [   {     "id": 0,     "shipmentDate": "23-09-2022",     "shipmentTime": "example",     "tracks": [       {         "trackCode": "example",         "deliveryServiceId": 0       }     ],     "boxes": [       {         "id": 0,         "fulfilmentId": "example"       }     ]   } ] ``` | | *tracks* | **Type**: object[] |  |  | | --- | --- | | *deliveryServiceId* | **Type**: integer  The delivery service ID. Information about the delivery service can be obtained by requesting [GET delivery/services](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getDeliveryServices). | | *trackCode* | **Type**: string  The parcel's track number.  *Example:* `example` |  Information for tracking the parcel.  *Min items:* `1` **Example** ``` [   {     "trackCode": "example",     "deliveryServiceId": 0   } ] ``` | | *vat* | **Type**: string  VAT on the product or delivery:   - `NO_VAT` — VAT is not charged, it is used only for certain types of services. - `VAT_0` — VAT is 0%. For example, it is used when selling goods exported in the customs procedure of export, or when providing services for the international transportation of goods. - `VAT_10` — 10% VAT. For example, it is used in the sale of certain food and medical products. - `VAT_10_110` — VAT 10/110. 10% VAT, applicable only for prepayment. - `VAT_20` — VAT 20%. Basic VAT from 2019 to January 1, 2026. - `VAT_20_120` — VAT 20/120. VAT is 20%, applicable only for prepayment. - `VAT_18` — VAT 18%. Basic VAT until 2019. - `VAT_18_118` — VAT 18/118. VAT was used until January 1, 2019 for prepayment. - `VAT_12` — VAT is 12%. It is used only in Uzbekistan. - `VAT_05` — VAT is 5%. VAT for the simplified taxation system (USN). - `VAT_07` — VAT is 7%. VAT for the simplified taxation system (USN). - `VAT_22` — VAT is 22%. Basic VAT starting from January 1, 2026. - `UNKNOWN_VALUE` — unknown type.   *Enum:* `NO_VAT`, `VAT_0`, `VAT_10`, `VAT_10_110`, `VAT_20`, `VAT_20_120`, `VAT_18`, `VAT_18_118`, `VAT_12`, `VAT_05`, `VAT_07`, `VAT_22`, `UNKNOWN_VALUE` |  Delivery information. **Example** ``` {   "id": "example",   "type": "DELIVERY",   "serviceName": "example",   "price": 0.5,   "deliveryPartnerType": "SHOP",   "courier": {     "fullName": "example",     "phone": "example",     "phoneExtension": "example",     "vehicleNumber": "example",     "vehicleDescription": "example"   },   "dates": {     "fromDate": "23-09-2022",     "toDate": "23-09-2022",     "fromTime": "12:00:00",     "toTime": "12:00:00",     "realDeliveryDate": "23-09-2022"   },   "region": {     "id": 0,     "name": "example",     "type": "OTHER",     "parent": null   },   "address": {     "country": "example",     "postcode": "example",     "city": "example",     "district": "example",     "subway": "example",     "street": "example",     "house": "example",     "estate": "example",     "block": "example",     "building": "example",     "entrance": "example",     "entryphone": "example",     "floor": "example",     "apartment": "example",     "phone": "example",     "recipient": "example",     "gps": {       "latitude": 0.5,       "longitude": 0.5     }   },   "vat": "NO_VAT",   "deliveryServiceId": 0,   "logisticPointId": 1,   "liftType": "NOT_NEEDED",   "liftPrice": 0.5,   "outletCode": "example",   "outletStorageLimitDate": "23-09-2022",   "dispatchType": "UNKNOWN",   "tracks": [     {       "trackCode": "example",       "deliveryServiceId": 0     }   ],   "shipments": [     {       "id": 0,       "shipmentDate": "23-09-2022",       "shipmentTime": "example",       "tracks": [         {           "trackCode": "example",           "deliveryServiceId": 0         }       ],       "boxes": [         {           "id": 0,           "fulfilmentId": "example"         }       ]     }   ],   "estimated": true,   "eacType": "MERCHANT_TO_COURIER",   "eacCode": "example",   "receiveCode": "example" } ``` | | *deliveryTotal* | **Type**: number  The cost of delivery. | | *fake* | **Type**: boolean  Order type:   - `false` — the real customer's order. - `true` — [test order](https://yandex.ru/dev/market/partner-api/doc/en/concepts/sandbox) Yandex. Market. | | *id* | **Type**: integer  The order ID. | | *items* | **Type**: object[] |  |  | | --- | --- | | *buyerPrice* | **Type**: number  The price of the product in the buyer's currency. The price already includes discounts on:   - shares; - coupons; - promo codes. | | *buyerPriceBeforeDiscount* | **Type**: number  The cost of the product in the buyer's currency before applying discounts on:   - shares; - coupons; - promo codes.   This is a crossed-out price that is displayed to the buyer on the product card before the discounts are applied. | | *count* | **Type**: integer  The number of product units. | | *id* | **Type**: integer  The product ID in the order.  Allows you to identify the product within the order. | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *offerName* | **Type**: string  Product name.  *Example:* `example` | | *price* | **Type**: number  The price of the product in the order currency, excluding remuneration to the seller for discounts on promo codes, coupons and promotions (parameter `subsidies`).  Includes VAT. | | *details* | **Type**: object[] |  |  | | --- | --- | | *itemCount* | **Type**: integer  The number of product units. | | *itemStatus* | **Type**: string  Non-purchased or returned goods:   - `REJECTED` — unbroken. - `RETURNED` — returned.   *Enum:* `REJECTED`, `RETURNED` | | *updateDate* | **Type**: string<date-dd-MM-yyyy>  Date format: `DD-MM-YYYY`.  *Example:* `23-09-2022` |  Для получения информации о невыкупах и возвратах используйте [GET v2/campaigns/{campaignId}/returns](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getReturns).  Information about non-purchased or returned items in the order.  *Min items:* `1` **Example** ``` [   {     "itemCount": 0,     "itemStatus": "REJECTED",     "updateDate": "23-09-2022"   } ] ``` | | *instances* | **Type**: object[] |  |  | | --- | --- | | *cis* | **Type**: string  The unit identification code in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) without a cryptotail or [«ASL BELGISI»](https://aslbelgisi.uz) (for sellers of the Yandex Go Market).  *Example:* `example` | | *cisFull* | **Type**: string  The unit identification code in the system ["An honest SIGN"](https://xn--80ajghhoc2aj1c8b.xn--p1ai/) with a cryptotail.  *Example:* `example` | | *countryCode* | **Type**: string  The country of manufacture is in the ISO 3166-1 alpha-2 format. [How to get](https://yandex.ru/dev/market/partner-api/doc/en/reference/regions/getRegionsCodes)  *Min length:* `2`  *Max length:* `2`  *Pattern:* `^[A-Z]{2}$`  *Example:* `RU` | | *gtd* | **Type**: string  Cargo customs declaration.  It is a string of three numbers separated by a slash: XXXXXXXXXX/XXXXXXXX/XXXXXXXX.  The first part — the code of the customs office that registered the declaration for imported goods. Further — date and number of the declaration.  *Example:* `example` | | *rnpt* | **Type**: string  The registration number of the product batch.  It is a string of four numbers separated by slashes: XXXXXXXXXX/XXXXXXXX/XXXXXXXX/XXX.  The first part — the code of the customs office that registered the declaration for the shipment. Further — the date, number of the declaration and the number of the marked product in the declaration.  *Example:* `example` | | *uin* | **Type**: string  Jewelry's UIN (16-digit code) The manufacturer receives a WIN when he registers the product in the control system for the turnover of precious metals and stones. — GIIS DMDK.  *Example:* `example` |  Information about the labeling of product units.  The tagging data passed in the request is returned:   - For DBS — [PUT v2/campaigns/{campaignId}/orders/{orderId}/identifiers](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/provideOrderItemIdentifiers) or [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/setOrderBoxLayout). - For FBS and EXPRESS — [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/setOrderBoxLayout).   For FBY The marking codes transmitted during delivery are returned.  If the store has not sent the codes for this order yet, `instances` absent.  *Min items:* `1` **Example** ``` [   {     "cis": "example",     "cisFull": "example",     "uin": "example",     "rnpt": "example",     "gtd": "example",     "countryCode": "RU"   } ] ``` | | *partnerWarehouseId* | **Type**: string  **For models only FBY and LaaS**  ID of the warehouse that the order was placed for.  *Example:* `example` | | *priceBeforeDiscount* | **Type**: number  The cost of the product in the store's currency before applying the discounts. | | *promos* | **Type**: object[] |  |  | | --- | --- | | *subsidy* | **Type**: number  Remuneration to the seller from the Market for the product sold as part of the promotion. | | *type* | **Type**: string  Discount type:   - `DIRECT_DISCOUNT` — direct discount, which is set by the seller or the Market. - `BLUE_SET` — kits. - `BLUE_FLASH` — a flash promotion. - `MARKET_COUPON` — discount using the Yandex.Market promo code. - `MARKET_PROMOCODE` — discount on the store's promo code. - `MARKET_BLUE` — discount on Yandex. Market. - `CHEAPEST_AS_GIFT` — the cheapest item as a gift. - `CASHBACK` — cashback. - `SPREAD_DISCOUNT_COUNT` — discount for the number of identical items. - `SPREAD_DISCOUNT_RECEIPT` — discount on the receipt amount. - `DISCOUNT_BY_PAYMENT_TYPE` — direct discount when paying with a Plus card. - `PERCENT_DISCOUNT` — direct percentage discount. - `DCO_EXTRA_DISCOUNT` — an additional discount required to calculate the subsidy from the Market. - `UNKNOWN` — unknown type.   Obsolete types:   - `GENERIC_BUNDLE`. - `MARKET_COIN`. - `PRICE_DROP_AS_YOU_SHOP`. - `SECRET_SALE`.   *Enum:* `DIRECT_DISCOUNT`, `BLUE_SET`, `BLUE_FLASH`, `GENERIC_BUNDLE`, `MARKET_COUPON`, `MARKET_PROMOCODE`, `MARKET_BLUE`, `MARKET_COIN`, `PRICE_DROP_AS_YOU_SHOP`, `SECRET_SALE`, `CHEAPEST_AS_GIFT`, `CASHBACK`, `SPREAD_DISCOUNT_COUNT`, `SPREAD_DISCOUNT_RECEIPT`, `DISCOUNT_BY_PAYMENT_TYPE`, `PERCENT_DISCOUNT`, `DCO_EXTRA_DISCOUNT`, `UNKNOWN` | | *discount* | **Type**: number  The amount of the user discount in the buyer's currency. | | *marketPromoId* | **Type**: string  The identifier of the promotion within the framework of the agreement for the provision of services for the promotion of the service between the Market and the seller.  *Example:* `example` | | *shopPromoId* | **Type**: string  The ID of the supplier's promotion.  *Example:* `example` |  Information about the remuneration to the seller for discounts on goods using promo codes, coupons, and promotions.  *Min items:* `1` **Example** ``` [   {     "type": "DIRECT_DISCOUNT",     "discount": 0.5,     "subsidy": 0.5,     "shopPromoId": "example",     "marketPromoId": "example"   } ] ``` | | *requiredInstanceTypes* | **Type**: string[] | null  A list of required product markings.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "CIS" ] ``` | | *shopSku* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *subsidies* | **Type**: object[] |  |  | | --- | --- | | *amount* | **Type**: number  The amount of the subsidy. | | *type* | **Type**: string  Type of subsidy:   - `YANDEX_CASHBACK` — discount on Yandex Plus subscription. - `SUBSIDY` — Yandex. Market discount (for promotions, promo codes, coupons, etc.).   *Enum:* `YANDEX_CASHBACK`, `SUBSIDY` |  List of subsidies by type.  *Min items:* `1` **Example** ``` [   {     "type": "YANDEX_CASHBACK",     "amount": 0.5   } ] ``` | | *subsidy* | **Type**: number  Вместо него используйте `subsidies`.  Total remuneration to the seller for DBS-delivery and all discounts on the product:   - by promo codes; - by coupons; - by Plus points; - on shares. | | *tags* | **Type**: string[] | null  Product attributes.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "ULTIMA" ] ``` | | *vat* | **Type**: string  VAT on the product or delivery:   - `NO_VAT` — VAT is not charged, it is used only for certain types of services. - `VAT_0` — VAT is 0%. For example, it is used when selling goods exported in the customs procedure of export, or when providing services for the international transportation of goods. - `VAT_10` — 10% VAT. For example, it is used in the sale of certain food and medical products. - `VAT_10_110` — VAT 10/110. 10% VAT, applicable only for prepayment. - `VAT_20` — VAT 20%. Basic VAT from 2019 to January 1, 2026. - `VAT_20_120` — VAT 20/120. VAT is 20%, applicable only for prepayment. - `VAT_18` — VAT 18%. Basic VAT until 2019. - `VAT_18_118` — VAT 18/118. VAT was used until January 1, 2019 for prepayment. - `VAT_12` — VAT is 12%. It is used only in Uzbekistan. - `VAT_05` — VAT is 5%. VAT for the simplified taxation system (USN). - `VAT_07` — VAT is 7%. VAT for the simplified taxation system (USN). - `VAT_22` — VAT is 22%. Basic VAT starting from January 1, 2026. - `UNKNOWN_VALUE` — unknown type.   *Enum:* `NO_VAT`, `VAT_0`, `VAT_10`, `VAT_10_110`, `VAT_20`, `VAT_20_120`, `VAT_18`, `VAT_18_118`, `VAT_12`, `VAT_05`, `VAT_07`, `VAT_22`, `UNKNOWN_VALUE` |  The list of products in the order. **Example** ``` [   {     "id": 0,     "offerId": "example",     "offerName": "example",     "price": 0.5,     "buyerPrice": 0.5,     "buyerPriceBeforeDiscount": 0.5,     "priceBeforeDiscount": 0.5,     "count": 0,     "vat": "NO_VAT",     "shopSku": "example",     "subsidy": 0.5,     "partnerWarehouseId": "example",     "promos": [       {         "type": "DIRECT_DISCOUNT",         "discount": 0.5,         "subsidy": 0.5,         "shopPromoId": "example",         "marketPromoId": "example"       }     ],     "instances": [       {         "cis": "example",         "cisFull": "example",         "uin": "example",         "rnpt": "example",         "gtd": "example",         "countryCode": "RU"       }     ],     "details": [       {         "itemCount": 0,         "itemStatus": "REJECTED",         "updateDate": "23-09-2022"       }     ],     "subsidies": [       {         "type": "YANDEX_CASHBACK",         "amount": 0.5       }     ],     "requiredInstanceTypes": [       "CIS"     ],     "tags": [       "ULTIMA"     ]   } ] ``` | | *itemsTotal* | **Type**: number  Buyer's payment. | | *paymentMethod* | **Type**: string  Order payment method:   - Values if payment is selected at checkout (`"paymentType": "PREPAID"`):    - `YANDEX` — by bank card.   - `APPLE_PAY` — Apple Pay (not in use).   - `GOOGLE_PAY` — Google Pay (not in use).   - `CREDIT` — on credit.   - `TINKOFF_CREDIT` — on credit from Tinkoff Bank.   - `TINKOFF_INSTALLMENTS` — installments at Tinkoff Bank.   - `EXTERNAL_CERTIFICATE` — with a gift certificate (for example, from the Sberbank Online application).   - `SBP` — through the fast payment system.   - `B2B_ACCOUNT_PREPAYMENT` — The organization pays for the order.   - `MICROCREDIT` - Split based on MCC (Micro-credit company). - Values if payment is selected upon receipt of the order (`"paymentType": "POSTPAID"`):    - `CARD_ON_DELIVERY` — by bank card.   - `BOUND_CARD_ON_DELIVERY` — with a linked bank card upon receipt.   - `BNPL_BANK_ON_DELIVERY` — super Split.   - `BNPL_ON_DELIVERY` — Split.   - `BNPL_TBYB` - Payment after delivery based on Split.   - `CASH_ON_DELIVERY` — in cash.   - `B2B_ACCOUNT_POSTPAYMENT` — the order is paid for by the organization after delivery. - `UNKNOWN` — unknown type.   Default value: `CASH_ON_DELIVERY`.  *Enum:* `CASH_ON_DELIVERY`, `CARD_ON_DELIVERY`, `BOUND_CARD_ON_DELIVERY`, `BNPL_BANK_ON_DELIVERY`, `BNPL_ON_DELIVERY`, `YANDEX`, `APPLE_PAY`, `EXTERNAL_CERTIFICATE`, `CREDIT`, `GOOGLE_PAY`, `TINKOFF_CREDIT`, `SBP`, `TINKOFF_INSTALLMENTS`, `B2B_ACCOUNT_PREPAYMENT`, `B2B_ACCOUNT_POSTPAYMENT`, `MICROCREDIT`, `BNPL_TBYB`, `UNKNOWN` | | *paymentType* | **Type**: string  Order payment type:   - `PREPAID` — payment at checkout. - `POSTPAID` — payment is made upon receipt of the order. - `UNKNOWN` — unknown type.   If this parameter is omitted, the order will be paid upon receipt.  *Enum:* `PREPAID`, `POSTPAID`, `UNKNOWN` | | *status* | **Type**: string  Order status:   - `PLACING` — It is being processed and is being prepared for reservation. - `RESERVED` — reserved, but under-issued (only for LaaS). - `UNPAID` — issued, but not yet paid (if payment is selected at checkout). - `PROCESSING` — it is under processing. - `DELIVERY` — transferred to the delivery service. - `PICKUP` — delivered to the pick-up point. - `DELIVERED` — received by the buyer. - `CANCELLED` — cancelled. - `PENDING` — awaiting processing by the seller. - `PARTIALLY_RETURNED` — partially returned. - `RETURNED` — returned in full. - `UNKNOWN` — unknown status.   Other values may also be returned. You don't need to process them.  *Enum:* `PLACING`, `RESERVED`, `UNPAID`, `PROCESSING`, `DELIVERY`, `PICKUP`, `DELIVERED`, `CANCELLED`, `PENDING`, `PARTIALLY_RETURNED`, `RETURNED`, `UNKNOWN` | | *substatus* | **Type**: string  Order processing stage (status `PROCESSING`) or the reason for the cancellation of the order (status `CANCELLED`).   - Order values in the status `PROCESSING`:    - `STARTED` — The order has been confirmed, and it can be processed.   - `READY_TO_SHIP` — the order is assembled and ready for shipment. - Order values in the status `CANCELLED`:    - `RESERVATION_EXPIRED` — The customer did not complete the reserved order within 10 minutes.   - `USER_NOT_PAID` — the buyer did not pay for the order (for the type of payment `PREPAID`) for 30 minutes.   - `USER_UNREACHABLE` — couldn't contact the buyer. To cancel with this reason, the following conditions must be met:      - at least 3 calls from 8 to 21 in the buyer's time zone;     - the break between the first and third calls is at least 90 minutes;     - the connection is no shorter than 5 seconds. If at least one of these conditions is not met (except when the number is unavailable), you will not be able to cancel the order. A response with the error code 400 will be returned.   - `USER_CHANGED_MIND` — the customer cancelled the order for personal reasons.   - `USER_REFUSED_DELIVERY` — the buyer was not satisfied with the terms of delivery.   - `USER_REFUSED_PRODUCT` — the product did not fit the buyer.   - `SHOP_FAILED` — the store cannot complete the order.   - `USER_REFUSED_QUALITY` — the buyer was not satisfied with the quality of the product.   - `USER_IDENTIFICATION_MISMATCH` — The buyer's identification document does not match the data in the order.   - `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED` — It was canceled because there was no band.   - `REPLACING_ORDER` — the buyer decided to replace the product with another one on his own initiative.   - `PROCESSING_EXPIRED` — the value is no longer used.   - `PICKUP_EXPIRED` — The shelf life of the order at the pick-up point has expired.   - `TOO_MANY_DELIVERY_DATE_CHANGES` — the order has been postponed too many times.   - `TOO_LONG_DELIVERY` — The order is taking too long to be delivered.   - `INCORRECT_PERSONAL_DATA` — For an order from abroad, the recipient's information is incorrect, and the order will not be checked at customs. - `TECHNICAL_ERROR` — a technical error on the Market's side. Contact support.   Other values may also be returned. You don't need to process them.  *Enum:* `RESERVATION_EXPIRED`, `USER_NOT_PAID`, `USER_UNREACHABLE`, `USER_CHANGED_MIND`, `USER_REFUSED_DELIVERY`, `USER_REFUSED_PRODUCT`, `SHOP_FAILED`, `USER_REFUSED_QUALITY`, `REPLACING_ORDER`, `PROCESSING_EXPIRED`, `PENDING_EXPIRED`, `SHOP_PENDING_CANCELLED`, `PENDING_CANCELLED`, `USER_FRAUD`, `RESERVATION_FAILED`, `USER_PLACED_OTHER_ORDER`, `USER_BOUGHT_CHEAPER`, `MISSING_ITEM`, `BROKEN_ITEM`, `WRONG_ITEM`, `PICKUP_EXPIRED`, `DELIVERY_PROBLEMS`, `LATE_CONTACT`, `CUSTOM`, `DELIVERY_SERVICE_FAILED`, `WAREHOUSE_FAILED_TO_SHIP`, `DELIVERY_SERVICE_UNDELIVERED`, `PREORDER`, `AWAIT_CONFIRMATION`, `STARTED`, `PACKAGING`, `READY_TO_SHIP`, `SHIPPED`, `ASYNC_PROCESSING`, `WAITING_USER_INPUT`, `WAITING_BANK_DECISION`, `BANK_REJECT_CREDIT_OFFER`, `CUSTOMER_REJECT_CREDIT_OFFER`, `CREDIT_OFFER_FAILED`, `AWAIT_DELIVERY_DATES_CONFIRMATION`, `SERVICE_FAULT`, `DELIVERY_SERVICE_RECEIVED`, `USER_RECEIVED`, `WAITING_FOR_STOCKS`, `AS_PART_OF_MULTI_ORDER`, `READY_FOR_LAST_MILE`, `LAST_MILE_STARTED`, `ANTIFRAUD`, `DELIVERY_USER_NOT_RECEIVED`, `DELIVERY_SERVICE_DELIVERED`, `DELIVERED_USER_NOT_RECEIVED`, `USER_WANTED_ANOTHER_PAYMENT_METHOD`, `USER_RECEIVED_TECHNICAL_ERROR`, `USER_FORGOT_TO_USE_BONUS`, `DELIVERY_SERVICE_NOT_RECEIVED`, `DELIVERY_SERVICE_LOST`, `SHIPPED_TO_WRONG_DELIVERY_SERVICE`, `DELIVERED_USER_RECEIVED`, `WAITING_TINKOFF_DECISION`, `COURIER_SEARCH`, `COURIER_FOUND`, `COURIER_IN_TRANSIT_TO_SENDER`, `COURIER_ARRIVED_TO_SENDER`, `COURIER_RECEIVED`, `COURIER_NOT_FOUND`, `COURIER_NOT_DELIVER_ORDER`, `COURIER_RETURNS_ORDER`, `COURIER_RETURNED_ORDER`, `WAITING_USER_DELIVERY_INPUT`, `PICKUP_SERVICE_RECEIVED`, `PICKUP_USER_RECEIVED`, `CANCELLED_COURIER_NOT_FOUND`, `COURIER_NOT_COME_FOR_ORDER`, `DELIVERY_NOT_MANAGED_REGION`, `INCOMPLETE_CONTACT_INFORMATION`, `INCOMPLETE_MULTI_ORDER`, `INAPPROPRIATE_WEIGHT_SIZE`, `TECHNICAL_ERROR`, `SORTING_CENTER_LOST`, `COURIER_SEARCH_NOT_STARTED`, `LOST`, `AWAIT_PAYMENT`, `AWAIT_LAVKA_RESERVATION`, `USER_WANTS_TO_CHANGE_ADDRESS`, `FULL_NOT_RANSOM`, `PRESCRIPTION_MISMATCH`, `DROPOFF_LOST`, `DROPOFF_CLOSED`, `DELIVERY_TO_STORE_STARTED`, `USER_WANTS_TO_CHANGE_DELIVERY_DATE`, `WRONG_ITEM_DELIVERED`, `DAMAGED_BOX`, `AWAIT_DELIVERY_DATES`, `LAST_MILE_COURIER_SEARCH`, `PICKUP_POINT_CLOSED`, `LEGAL_INFO_CHANGED`, `USER_HAS_NO_TIME_TO_PICKUP_ORDER`, `DELIVERY_CUSTOMS_ARRIVED`, `DELIVERY_CUSTOMS_CLEARED`, `FIRST_MILE_DELIVERY_SERVICE_RECEIVED`, `AWAIT_AUTO_DELIVERY_DATES`, `AWAIT_USER_PERSONAL_DATA`, `NO_PERSONAL_DATA_EXPIRED`, `CUSTOMS_PROBLEMS`, `AWAIT_CASHIER`, `WAITING_POSTPAID_BUDGET_RESERVATION`, `AWAIT_SERVICEABLE_CONFIRMATION`, `POSTPAID_BUDGET_RESERVATION_FAILED`, `AWAIT_CUSTOM_PRICE_CONFIRMATION`, `READY_FOR_PICKUP`, `TOO_MANY_DELIVERY_DATE_CHANGES`, `TOO_LONG_DELIVERY`, `DEFERRED_PAYMENT`, `POSTPAID_FAILED`, `INCORRECT_PERSONAL_DATA`, `CUSTOMS_FAILED_MARKET`, `CUSTOMS_FAILED_USER_COMMERCIAL_ITEMS`, `CUSTOMS_FAILED_USER_DUTY_NOT_PAID`, `CUSTOMS_FAILED_USER_INVALID_PERSONAL_DATA`, `CUSTOMS_FAILED_USER_ADDITIONAL_DATA_NOT_PROVIDED`, `AWAIT_PAYMENT_AFTER_DELIVERY`, `AWAIT_USER_STEAM_FAST_URL`, `USER_IDENTIFICATION_MISMATCH`, `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED`, `UNKNOWN` | | *taxSystem* | **Type**: string  The store's taxation system at the time of placing the order:   - `ECHN` — the Unified Agricultural Tax (UST). - `ENVD` — the Unified imputed Income Tax (UTII). - `OSN` — the general taxation system. - `PSN` — patent Taxation System (PSN). - `USN` — simplified Taxation System (STS). - `USN_MINUS_COST` — simplified taxation system, income reduced by the amount of expenses (USN "Income minus expenses"). - `NPD` — the tax on professional income (NAP). - `AUSN` — the Automated Simplified Taxation System (ASN). - `AUSN_MINUS_COST` — an automated simplified taxation system, income reduced by the amount of expenses (ASN "Income minus expenses"). - `UNKNOWN_VALUE` — unknown value.   *Enum:* `OSN`, `USN`, `USN_MINUS_COST`, `ENVD`, `ECHN`, `PSN`, `NPD`, `AUSN`, `AUSN_MINUS_COST`, `UNKNOWN_VALUE` | | *buyerItemsTotal* | **Type**: number  The cost of all items in the order is in the buyer's currency after applying discounts and excluding shipping costs. | | *buyerTotal* | **Type**: number  The cost of all items in the order in the buyer's currency after applying the discounts and taking into account the shipping cost. | | *buyerTotalBeforeDiscount* | **Type**: number  The cost of all items in the order in the buyer's currency before applying discounts and including shipping costs (`buyerItemsTotalBeforeDiscount` + shipping cost). | | *cancelRequested* | **Type**: boolean  **For the model only DBS**  Whether a cancellation has been requested. | | *expiryDate* | **Type**: string<date-dd-MM-yyyy-HH-mm-ss>  *Example:* `23-09-2022 09:12:41` | | *externalOrderId* | **Type**: string  The external ID of the order that you submitted to [POST v2/campaigns/{campaignId}/orders/{orderId}/external-id](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateExternalOrderId).  *Min length:* `1`  *Example:* `example` | | *notes* | **Type**: string  Comment on the order.  *Example:* `example` | | *sourcePlatform* | **Type**: string  The site is the source of the order:   - `MARKET` — an order placed on the Market. - `OTHER` — LaaS is an order created by the seller.   *Enum:* `MARKET`, `OZON`, `WILDBERRIES`, `OTHER` | | *subsidies* | **Type**: object[] |  |  | | --- | --- | | *amount* | **Type**: number  The amount of the subsidy. | | *type* | **Type**: string  Type of subsidy:   - `YANDEX_CASHBACK` — discount on Yandex Plus subscription. - `SUBSIDY` — Yandex. Market discount (for promotions, promo codes, coupons, etc.) - `DELIVERY` — discount for shipping (DBS).   *Enum:* `YANDEX_CASHBACK`, `SUBSIDY`, `DELIVERY` |  List of subsidies by type.  *Min items:* `1` **Example** ``` [   {     "type": "YANDEX_CASHBACK",     "amount": 0.5   } ] ``` | | *updatedAt* | **Type**: string<date-dd-MM-yyyy-HH-mm-ss>  *Example:* `23-09-2022 09:12:41` |  The order model.  *Max items:* `50` **Example** ``` [   {     "id": 0,     "externalOrderId": "example",     "status": "PLACING",     "substatus": "RESERVATION_EXPIRED",     "creationDate": "23-09-2022 09:12:41",     "updatedAt": "23-09-2022 09:12:41",     "currency": "RUR",     "itemsTotal": 0.5,     "deliveryTotal": 0.5,     "buyerItemsTotal": 0.5,     "buyerTotal": 0.5,     "buyerItemsTotalBeforeDiscount": 0.5,     "buyerTotalBeforeDiscount": 0.5,     "paymentType": "PREPAID",     "paymentMethod": "CASH_ON_DELIVERY",     "fake": true,     "items": [       {         "id": 0,         "offerId": "example",         "offerName": "example",         "price": 0.5,         "buyerPrice": 0.5,         "buyerPriceBeforeDiscount": 0.5,         "priceBeforeDiscount": 0.5,         "count": 0,         "vat": "NO_VAT",         "shopSku": "example",         "subsidy": 0.5,         "partnerWarehouseId": "example",         "promos": [           {}         ],         "instances": [           {}         ],         "details": [           {}         ],         "subsidies": [           {}         ],         "requiredInstanceTypes": [           "CIS"         ],         "tags": [           "ULTIMA"         ]       }     ],     "subsidies": [       {         "type": "YANDEX_CASHBACK",         "amount": 0.5       }     ],     "delivery": {       "id": "example",       "type": "DELIVERY",       "serviceName": "example",       "price": 0.5,       "deliveryPartnerType": "SHOP",       "courier": {         "fullName": "example",         "phone": "example",         "phoneExtension": "example",         "vehicleNumber": "example",         "vehicleDescription": "example"       },       "dates": {         "fromDate": "23-09-2022",         "toDate": "23-09-2022",         "fromTime": "12:00:00",         "toTime": "12:00:00",         "realDeliveryDate": "23-09-2022"       },       "region": {         "id": 0,         "name": "example",         "type": "OTHER",         "parent": null       },       "address": {         "country": "example",         "postcode": "example",         "city": "example",         "district": "example",         "subway": "example",         "street": "example",         "house": "example",         "estate": "example",         "block": "example",         "building": "example",         "entrance": "example",         "entryphone": "example",         "floor": "example",         "apartment": "example",         "phone": "example",         "recipient": "example",         "gps": {           "latitude": 0.5,           "longitude": 0.5         }       },       "vat": "NO_VAT",       "deliveryServiceId": 0,       "logisticPointId": 1,       "liftType": "NOT_NEEDED",       "liftPrice": 0.5,       "outletCode": "example",       "outletStorageLimitDate": "23-09-2022",       "dispatchType": "UNKNOWN",       "tracks": [         {           "trackCode": "example",           "deliveryServiceId": 0         }       ],       "shipments": [         {           "id": 0,           "shipmentDate": "23-09-2022",           "shipmentTime": "example",           "tracks": [             null           ],           "boxes": [             null           ]         }       ],       "estimated": true,       "eacType": "MERCHANT_TO_COURIER",       "eacCode": "example",       "receiveCode": "example"     },     "buyer": {       "id": "example",       "lastName": "example",       "firstName": "example",       "middleName": "example",       "type": "PERSON"     },     "notes": "example",     "taxSystem": "OSN",     "cancelRequested": true,     "expiryDate": "23-09-2022 09:12:41",     "sourcePlatform": "MARKET"   } ] ``` |
| *pager* | **Type**: object |  |  | | --- | --- | | *currentPage* | **Type**: integer  The current page. | | *from* | **Type**: integer  The initial number of the found element on the page. | | *pagesCount* | **Type**: integer  The total number of pages. | | *pageSize* | **Type**: integer  Page size. | | *to* | **Type**: integer  The final number of the found element on the page. | | *total* | **Type**: integer  How many items were found in total. |  A model for pagination. **Example** ``` {   "total": 0,   "from": 0,   "to": 0,   "currentPage": 0,   "pagesCount": 0,   "pageSize": 0 } ``` |
| *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Transfer of the number of cargo places in the order

`PUT https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/shipments/{shipmentId}/boxes`

Deprecated

**The method is available for the [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

The method is deprecated, will work unstably from January 18, 2027, and will be disabled on April 5, 2027.

Use [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/setOrderBoxLayout) instead.

An order shipped to the Market may not fit into one box or package. — in this case, it turns out that it takes up several cargo spaces.

The number of cargo spaces must be transferred to the Market if it is not equal to 1. This is done before transferring it to the status **Ready for shipment**. For more information about what needs to be transmitted at what point, see [step-by-step instructions](https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/fbs).

The method is slightly non-standard: the number is set by the length of the array of empty objects.

Previously, the method required transmitting more data. Queries based on the old pattern work, but it's better to do it in a new way.

Как было раньше

Body structure PUT-request:

```
{
  "boxes":
  [
    {
      "fulfilmentId": "{string}",
      "weight": {int64},
      "width": {int64},
      "height": {int64},
      "depth": {int64},
      "items":
      [
        {
          "id": {int64},
          "count": {int32}
        },
        ...
      ]
    },
    ...
  ]
}
```

| **Parameter** | **Type** | **Meaning** |
| --- | --- | --- |
| `boxes` |  | List of cargo locations. |

**Parameters nested in `boxes`**

| **Parameter** | **Type** | **Meaning** |
| --- | --- | --- |
| `fulfilmentId` | String | ID of the cargo space in the store's system. Create an identifier based on the template: `The order number on the Market is the number of the cargo place.`. For example, `7206821‑1, 7206821‑2` and so on . |
| `weight` | Int64 | The gross weight of the cargo area (the total weight of the package and contents) in grams. |
| `width` | Int64 | The width of the cargo area in centimeters. |
| `height` | Int64 | The height of the cargo area in centimeters. |
| `depth` | Int64 | The depth of the cargo area in centimeters. |
| `items` | Int64 | The list of goods in the cargo area. |

**Parameters nested in `items`**

| **Parameter** | **Type** | **Meaning** |
| --- | --- | --- |
| `id` | Int64 | The identifier of the product within the order. |
| `count` | Int32 | The number of items in the cargo area. |

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

PUT

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/orders/{orderId}/delivery/shipments/{shipmentId}/boxes
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderId* | **Type**: integer  The order ID. |
| *shipmentId* | **Type**: integer    Pass any number to get the correct one. URL.    ID of the cargo area. |

#### Body

application/json

```
{
  "boxes": [
    {
      "fulfilmentId": "example"
    }
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *boxes* | **Type**: object[] |  |  | | --- | --- | | *fulfilmentId* | **Type**: string  Не используйте этот параметр.  *Pattern:* `^[[a-zA-Z0-9]- ]*$`  *Example:* `example` |  List of cargo locations. The Market determines the number of places based on its length.  *Min items:* `1` **Example** ``` [   {     "fulfilmentId": "example"   } ] ``` |

### Responses

### 200 OK

Only the type of response matters. If the answer is `ok`, the amount of cargo is not recorded.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "boxes": [
      {
        "id": 0,
        "fulfilmentId": "example"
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
  | *result* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *boxes* | **Type**: object[] |  |  | | --- | --- | | *fulfilmentId* | **Type**: string  Не используйте этот параметр.  *Pattern:* `^[[a-zA-Z0-9]- ]*$`  *Example:* `example` | | *id* | **Type**: integer  The ID of the box in the order. |  List of cargo locations. The Market determined the number of seats based on its length. **Example** ``` [   {     "id": 0,     "fulfilmentId": "example"   } ] ``` |  In the response, the Market returns the list of cargo locations you provided. Don't pay any attention to this field. **Example** ``` {   "boxes": [     {       "id": 0,       "fulfilmentId": "example"     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "boxes": [
        {
          "id": 0,
          "fulfilmentId": "example"
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

