# Shipments (first mile)

Yandex Market Partner API — Shipments (first mile). 10 method(s).

- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}` — Getting information about a single shipment
- PUT `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments` — Getting information about multiple shipments
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/confirm` — Shipment confirmation
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/shipments/reception-transfer-act` — Confirmation of the nearest shipment and receipt of the acceptance certificate for it
- PUT `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/pallets` — Transfer of the number of packages for confidential acceptance
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/act` — Receipt of the acceptance certificate
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/discrepancy-act` — Receiving a certificate of discrepancies
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/transportation-waybill` — Receipt of the bill of lading
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/inbound-act` — Receiving the actual acceptance and transfer certificate
- GET `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/pallet/labels` — Labels for trust acceptance

---

## Getting information about a single shipment

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}`

**The method is available for the [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns information about the shipment by its identifier.

| **⚙️ Limit:** 200 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *shipmentId* | **Type**: integer  Shipment ID.  *Min value:* `1` |

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *cancelledOrders* | **Type**: boolean  Whether to refund cancelled orders.  Default value: `true`. If you do not need to refund cancelled orders, pass the value `false`.  *Default:* `true` |

### Responses

### 200 OK

The found shipment.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "id": 1,
    "planIntervalFrom": "2017-11-21T00:00:00+03:00",
    "planIntervalTo": "2017-11-21T00:00:00+03:00",
    "shipmentType": "IMPORT",
    "warehouse": {
      "id": 1,
      "name": "example",
      "address": "example"
    },
    "warehouseTo": {
      "id": 1,
      "name": "example",
      "address": "example"
    },
    "externalId": "example",
    "deliveryService": {
      "id": 0,
      "name": "example"
    },
    "palletsCount": {
      "planned": 0,
      "fact": 0
    },
    "orderIds": [
      1
    ],
    "draftCount": 0,
    "plannedCount": 0,
    "factCount": 0,
    "signature": {
      "signed": true
    },
    "currentStatus": {
      "status": "OUTBOUND_CREATED",
      "description": "example",
      "updateTime": "2017-11-21T00:00:00+03:00"
    },
    "availableActions": [
      "CONFIRM"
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object **All of 2 types** - **Type**: object     |  |  |   | --- | --- |   | *draftCount* | **Type**: integer  The number of orders that the Market has scheduled for shipment.  *Min value:* `0` |   | *factCount* | **Type**: integer  The number of orders accepted at the sorting center or reception point.  *Min value:* `0` |   | *id* | **Type**: integer  Shipment ID.  *Min value:* `1` |   | *orderIds* | **Type**: integer[]  The IDs of the orders in the shipment.  *Unique items:* `true` **Example** ``` [   1 ] ``` |   | *planIntervalFrom* | **Type**: string<date-time>  The beginning of the scheduled shipping interval.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2017-11-21T00:00:00+03:00` |   | *planIntervalTo* | **Type**: string<date-time>  The end of the planned shipping interval.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2017-11-21T00:00:00+03:00` |   | *plannedCount* | **Type**: integer  The number of orders that the Market has confirmed for shipment.  *Min value:* `0` |   | *signature* | **Type**: object |  |  | | --- | --- | | *signed* | **Type**: boolean  Has the acceptance certificate been signed? |  Information about the signature of the acceptance certificate. **Example** ``` {   "signed": true } ``` |   | *deliveryService* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  The delivery service ID. | | *name* | **Type**: string  The name of the delivery service.  *Example:* `example` |  The delivery service. **Example** ``` {   "id": 0,   "name": "example" } ``` |   | *externalId* | **Type**: string  The shipment ID in your system. If you haven't passed the ID yet, the ID from the parameter will be returned. `id`.  *Example:* `example` |   | *palletsCount* | **Type**: object |  |  | | --- | --- | | *fact* | **Type**: integer  The number of pallets accepted at the sorting center.  *Min value:* `0` | | *planned* | **Type**: integer  The number of pallets specified by the seller.  *Min value:* `0` |  The number of pallets in the shipment. **Example** ``` {   "planned": 0,   "fact": 0 } ``` |   | *shipmentType* | **Type**: string  Shipping method of orders:  - `IMPORT` — You bring your orders to the selected sorting center or order acceptance point on your own. - `WITHDRAW` — you ship orders from your warehouse to Yandex Market couriers. *Enum:* `IMPORT`, `WITHDRAW` |   | *warehouse* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  The ID of the shipping warehouse.  *Min value:* `1` | | *address* | **Type**: string  The address of the shipping warehouse.  *Example:* `example` | | *name* | **Type**: string  The name of the shipping warehouse.  *Example:* `example` |  Information about the shipping warehouse. **Example** ``` {   "id": 1,   "name": "example",   "address": "example" } ``` |   | *warehouseTo* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  The ID of the shipping warehouse.  *Min value:* `1` | | *address* | **Type**: string  The address of the shipping warehouse.  *Example:* `example` | | *name* | **Type**: string  The name of the shipping warehouse.  *Example:* `example` |  Information about the shipping warehouse. **Example** ``` {   "id": 1,   "name": "example",   "address": "example" } ``` |     Shipping information. **Example** ```   {     "id": 1,     "planIntervalFrom": "2017-11-21T00:00:00+03:00",     "planIntervalTo": "2017-11-21T00:00:00+03:00",     "shipmentType": "IMPORT",     "warehouse": {       "id": 1,       "name": "example",       "address": "example"     },     "warehouseTo": {       "id": 1,       "name": "example",       "address": "example"     },     "externalId": "example",     "deliveryService": {       "id": 0,       "name": "example"     },     "palletsCount": {       "planned": 0,       "fact": 0     },     "orderIds": [       1     ],     "draftCount": 0,     "plannedCount": 0,     "factCount": 0,     "signature": {       "signed": true     }   }   ``` - **Type**: object     |  |  |   | --- | --- |   | *availableActions* | **Type**: string[]  Available actions on the shipment.  *Unique items:* `true` **Example** ``` [   "CONFIRM" ] ``` |   | *currentStatus* | **Type**: object |  |  | | --- | --- | | *description* | **Type**: string  Description of the shipment status.  *Example:* `example` | | *status* | **Type**: string  Shipment status:  - `OUTBOUND_CREATED` — It is being formed. - `OUTBOUND_READY_FOR_CONFIRMATION` — it can be processed. - `OUTBOUND_CONFIRMED` — confirmed and ready to ship. - `OUTBOUND_SIGNED` — An electronic acceptance certificate has been signed for it. - `ACCEPTED` — accepted at the sorting center or reception point. - `ACCEPTED_WITH_DISCREPANCIES` — accepted with discrepancies. - `FINISHED` — completed. - `ERROR` — cancelled due to an error. *Enum:* `OUTBOUND_CREATED`, `OUTBOUND_READY_FOR_CONFIRMATION`, `OUTBOUND_CONFIRMED`, `OUTBOUND_SIGNED`, `FINISHED`, `ACCEPTED`, `ACCEPTED_WITH_DISCREPANCIES`, `ERROR` | | *updateTime* | **Type**: string<date-time>  The time of the last change in the shipment status.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2017-11-21T00:00:00+03:00` |  Shipment status. **Example** ``` {   "status": "OUTBOUND_CREATED",   "description": "example",   "updateTime": "2017-11-21T00:00:00+03:00" } ``` |     Shipping information. **Example** ```   {     "currentStatus": {       "status": "OUTBOUND_CREATED",       "description": "example",       "updateTime": "2017-11-21T00:00:00+03:00"     },     "availableActions": [       "CONFIRM"     ]   }   ```  Shipping information. **Example** ``` {   "id": 1,   "planIntervalFrom": "2017-11-21T00:00:00+03:00",   "planIntervalTo": "2017-11-21T00:00:00+03:00",   "shipmentType": "IMPORT",   "warehouse": {     "id": 1,     "name": "example",     "address": "example"   },   "warehouseTo": {     "id": 1,     "name": "example",     "address": "example"   },   "externalId": "example",   "deliveryService": {     "id": 0,     "name": "example"   },   "palletsCount": {     "planned": 0,     "fact": 0   },   "orderIds": [     1   ],   "draftCount": 0,   "plannedCount": 0,   "factCount": 0,   "signature": {     "signed": true   },   "currentStatus": {     "status": "OUTBOUND_CREATED",     "description": "example",     "updateTime": "2017-11-21T00:00:00+03:00"   },   "availableActions": [     "CONFIRM"   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "id": 1,
      "planIntervalFrom": "2017-11-21T00:00:00+03:00",
      "planIntervalTo": "2017-11-21T00:00:00+03:00",
      "shipmentType": "IMPORT",
      "warehouse": {
        "id": 1,
        "name": "example",
        "address": "example"
      },
      "warehouseTo": {
        "id": 1,
        "name": "example",
        "address": "example"
      },
      "externalId": "example",
      "deliveryService": {
        "id": 0,
        "name": "example"
      },
      "palletsCount": {
        "planned": 0,
        "fact": 0
      },
      "orderIds": [
        1
      ],
      "draftCount": 0,
      "plannedCount": 0,
      "factCount": 0,
      "signature": {
        "signed": true
      },
      "currentStatus": {
        "status": "OUTBOUND_CREATED",
        "description": "example",
        "updateTime": "2017-11-21T00:00:00+03:00"
      },
      "availableActions": [
        "CONFIRM"
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Getting information about multiple shipments

`PUT https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments`

**The method is available for the [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns information about shipments based on the specified parameters:

- date.
- status;
- order IDs.

The results are returned page by page.

| **⚙️ Limit:** 200 requests per hour |
| --- |

### Request

PUT

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments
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
| *limit* | **Type**: integer  The number of values per page.  *Default:* `15`  *Min value:* `1`  *Max value:* `30` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "dateFrom": "2025-01-01",
  "dateTo": "2025-01-01",
  "statuses": [
    "OUTBOUND_CREATED"
  ],
  "orderIds": [
    0
  ],
  "cancelledOrders": true
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *dateFrom* | **Type**: string<date>  The starting date for filtering by shipment date (inclusive).  Date format: `DD-MM-YYYY`.  *Example:* `2025-01-01` |
| *dateTo* | **Type**: string<date>  The end date for filtering by shipment date (inclusive).  Date format: `DD-MM-YYYY`.  *Example:* `2025-01-01` |
| *cancelledOrders* | **Type**: boolean  Whether to refund cancelled orders.  Default value: `true`. If you do not need to refund cancelled orders, pass the value `false`.  *Default:* `true` |
| *orderIds* | **Type**: integer[] | null  A list of order IDs from shipments.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *statuses* | **Type**: string[] | null  List of shipment statuses.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "OUTBOUND_CREATED" ] ``` |

### Responses

### 200 OK

Shipments found.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "shipments": [
      {}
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

  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  | | --- | --- | | *shipments* | **Type**: object[]  A list with information about shipments. **Example** ``` [   {     "id": 1,     "planIntervalFrom": "2017-11-21T00:00:00+03:00",     "planIntervalTo": "2017-11-21T00:00:00+03:00",     "shipmentType": "IMPORT",     "warehouse": {       "id": 1,       "name": "example",       "address": "example"     },     "warehouseTo": {       "id": 1,       "name": "example",       "address": "example"     },     "externalId": "example",     "deliveryService": {       "id": 0,       "name": "example"     },     "palletsCount": {       "planned": 0,       "fact": 0     },     "orderIds": [       1     ],     "draftCount": 0,     "plannedCount": 0,     "factCount": 0,     "signature": {       "signed": true     },     "status": "OUTBOUND_CREATED",     "statusDescription": "example",     "statusUpdateTime": "2017-11-21T00:00:00+03:00"   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  Information about shipments. **Example** ``` {   "shipments": [     {       "id": 1,       "planIntervalFrom": "2017-11-21T00:00:00+03:00",       "planIntervalTo": "2017-11-21T00:00:00+03:00",       "shipmentType": "IMPORT",       "warehouse": {         "id": 1,         "name": "example",         "address": "example"       },       "warehouseTo": {         "id": 1,         "name": "example",         "address": "example"       },       "externalId": "example",       "deliveryService": {         "id": 0,         "name": "example"       },       "palletsCount": {         "planned": 0,         "fact": 0       },       "orderIds": [         1       ],       "draftCount": 0,       "plannedCount": 0,       "factCount": 0,       "signature": {         "signed": true       },       "status": "OUTBOUND_CREATED",       "statusDescription": "example",       "statusUpdateTime": "2017-11-21T00:00:00+03:00"     }   ],   "paging": {     "nextPageToken": "example"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "shipments": [
        {
          "id": 1,
          "planIntervalFrom": "2017-11-21T00:00:00+03:00",
          "planIntervalTo": "2017-11-21T00:00:00+03:00",
          "shipmentType": "IMPORT",
          "warehouse": {},
          "warehouseTo": {},
          "externalId": "example",
          "deliveryService": {},
          "palletsCount": {},
          "orderIds": [
            null
          ],
          "draftCount": 0,
          "plannedCount": 0,
          "factCount": 0,
          "signature": {},
          "status": "OUTBOUND_CREATED",
          "statusDescription": "example",
          "statusUpdateTime": "2017-11-21T00:00:00+03:00"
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

## Shipment confirmation

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/confirm`

**The method is available for the [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Confirms the shipment of goods to a sorting center or an order acceptance point. The action is available only after the shipment has been generated.

The shipment schedule is configured separately for each warehouse in your merchant profile and is not available via the API.
You can check the shipment confirmation using the method [GET v2/campaigns/{campaignId}/shipments/{shipmentId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/shipments/getShipment): among the available actions `availableActions` There must be an action `CONFIRM`.
Before the confirmation time, the method returns the code `400` and the error "Cutoff time for shipments has not been reached yet".

Read more about accepting orders and shipping schedules. [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/orders/fbs/settings/shipment#schedule).

| **⚙️ Limit:** 200 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/confirm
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
  "externalShipmentId": "example",
  "signatory": "example"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *externalShipmentId* | **Type**: string  The shipment ID in the supplier's system.  *Example:* `example` |
| *signatory* | **Type**: string  The username of the user in Yandex ID, on whose behalf the electronic acceptance certificate will be signed.  Specified without `@yandex.ru`.  Where to find it:   - on the page [Yandex ID](https://id.yandex.ru); - in [the seller's account on the Market](https://partner.market.yandex.ru/):    - in the upper right corner under the user icon;   - on the page **Settings** → **Employees and access rights**.   *Example:* `example` |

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

## Confirmation of the nearest shipment and receipt of the acceptance certificate for it

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/shipments/reception-transfer-act`

**The method is available for the [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

The request confirms the next shipment and returns the acceptance certificate in the format PDF.

The shipment confirmation is available only after it is generated, otherwise the method will return the code `400` and the error "Closest shipment for reception transfer act generation not found.".

Read more about accepting orders and shipping schedules. [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/orders/fbs/settings/shipment#schedule).

Экспресс‑доставка

If your store is connected to express delivery and you ship orders to couriers [Yandex Go](https://go.yandex/), it is not necessary to prepare the acceptance certificate.

The act includes collected and ready-to-ship orders, which are shipped to a sorting center or pick-up point or transferred to Market couriers.

When forming an act, the Market automatically finds and inserts the following data into the template:

Данные, из которых Маркет формирует акт

|  |  |
| --- | --- |
| **Data in the report** | **Description** |
| Sender | The name of your legal entity indicated in the seller's account on the Market. |
| Executor | The name of the legal entity of the sorting center or delivery service. |
| Shipment number in the customer's system | The external identifier of the seller's order, which can be sent by request [POST v2/campaigns/{campaignId}/orders/{orderId}/external-id](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateExternalOrderId). |
| Shipment number in the contractor's (subcontractor's) system | The order ID on the Market, as in the request output:   - [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders). |
| Declared value | The total amount of the order, excluding the shipping cost, as shown in the request output:   - [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders). |
| The cost of all the items in the order | The cost of all ordered items. |
| Weight | The gross weight of the cargo area (the total weight of the package and contents), as in the query output:   - [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders). |
| Number of seats | The number of cargo spaces in the order, as shown in the request output:   - [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders). |

Электронная подпись акта

If you specify the parameter `signatory` the acceptance and transfer certificate is signed with an electronic signature and becomes an electronic document. In this case, you do not need to manually print and sign the act. — it is already legally binding in electronic form.

If the parameter `signatory` not specified, the report needs to be printed. In the printed statement, specify the sender and the contractor. They must sign the act and indicate their last name and initials next to the signature. If necessary, also fill in the details of the power of attorney.

Read more about working with acceptance certificates. [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/orders/fbs/process#act).

| **⚙️ Limit:** 200 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/shipments/reception-transfer-act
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
| *signatory* | **Type**: string  The username of the user in Yandex ID, on whose behalf the electronic acceptance certificate will be signed.  Specified without `@yandex.ru`.  Электронная подпись  If you specify the parameter `signatory` the acceptance and transfer certificate is signed with an electronic signature and becomes an electronic document. In this case, you do not need to manually print and sign the act. — it is already legally binding in electronic form.  Read more about working with acceptance certificates. [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/orders/fbs/process#act).  Where to find the login:   - on the page [Yandex ID](https://id.yandex.ru); - in [the seller's account on the Market](https://partner.market.yandex.ru/): - in the upper-right corner under the user icon;    - on the page **Settings** → **Employees and access rights**.   *Example:* `` |
| *warehouse\_id* | **Type**: integer  The warehouse ID.  *Min value:* `1` |

### Responses

### 200 OK

Acceptance and transfer certificate in the format PDF.

#### Body

application/pdf

**Type:** string

**Format:** binary

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Transfer of the number of packages for confidential acceptance

`PUT https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/pallets`

**The method is available for the [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Transmits to the Market the number of packages in the shipment for confidential acceptance. Read more about this type of acceptance in [Yandex.Market Help for sellers](https://yandex.ru/support/marketplace/orders/fbs/process.html#acceptance).

Как передавать упаковки

Please indicate the number of packages that you are shipping, not the amount of cargo on orders.

**Example:** there are 2 orders in the shipment, each with 5 cargo spaces. If you carry them in 2 pallets — send in the request `2` rather than `10`.

Receive PDF-a file with labels for packages can be used using the method [GET v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/pallet/labels](https://yandex.ru/dev/market/partner-api/doc/en/reference/shipments/downloadShipmentPalletLabels).

| **⚙️ Limit:** 200 requests per hour |
| --- |

### Request

PUT

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/pallets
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
  "placesCount": 0
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *placesCount* | **Type**: integer  The number of packages in the shipment.  *Min value:* `0` |

### Responses

### 200 OK

Only the type of response matters. If the answer is `ok`, the number of packages is recorded.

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

## Receipt of the acceptance certificate

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/act`

**The method is available for the [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Экспресс‑доставка

If your store is connected to express delivery and you ship orders to couriers [Yandex Go](https://go.yandex/), it is not necessary to prepare the acceptance certificate.

The request generates an act of acceptance and transfer of orders included in the shipment, and returns the act in the format PDF. The report contains orders that have been collected and are ready for shipment.

The method is only available for a confirmed shipment. First, confirm the shipment with a request [POST v2/campaigns/{campaignId}/shipments/{shipmentId}/confirm](https://yandex.ru/dev/market/partner-api/doc/en/reference/shipments/confirmShipment) then call this method.

When forming an act, the Market automatically finds and inserts the following data into the template:

Данные, из которых Маркет формирует акт

|  |  |
| --- | --- |
| **Data in the report** | **Description** |
| Date | The date of the request. |
| Sender | The name of your legal entity indicated in the seller's account on the Market. |
| Executor | The name of the legal entity of the sorting center or delivery service. |
| Shipment number in the customer's system | The external identifier of the seller's order, which can be sent by request [POST v2/campaigns/{campaignId}/orders/{orderId}/external-id](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateExternalOrderId). |
| Shipment number in the contractor's (subcontractor's) system | The order ID on the Market, as in the request output:   - [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders). |
| Declared value | The total amount of the order, excluding the shipping cost, as shown in the request output:   - [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders). |
| Weight | The gross weight of the cargo area (the total weight of the package and contents), as in the query output:   - [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders). |
| Number of seats | The number of cargo spaces in the order, as shown in the request output:   - [POST v1/businesses/{businessId}/orders](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/getBusinessOrders). |

In the printed statement, specify the sender and the contractor. They must sign the act and indicate their last name and initials next to the signature. If necessary, also fill in the details of the power of attorney.

| **⚙️ Limit:** 200 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/act
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *shipmentId* | **Type**: integer  Shipment ID.  *Min value:* `1` |

### Responses

### 200 OK

Acceptance and transfer certificate for shipment in the format PDF.

#### Body

application/pdf

**Type:** string

**Format:** binary

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Receiving a certificate of discrepancies

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/discrepancy-act`

**The method is available for the [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Returns the discrepancy report for the specified shipment.

| **⚙️ Limit:** 200 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/discrepancy-act
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *shipmentId* | **Type**: integer  Shipment ID.  *Min value:* `1` |

### Responses

### 200 OK

The act of discrepancies in the format XLSX.

#### Body

application/vnd.ms-excel

**Type:** string

**Format:** binary

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Receipt of the bill of lading

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/transportation-waybill`

**The method is available for the [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Returns the bill of lading for the specified shipment if the Market picks up the goods from your warehouse. Read more about this shipping method. [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/orders/fbs/settings/shipment#at-your-warehouse).

The invoice will not be refunded if you bring the goods to the warehouse or sorting center.

| **⚙️ Limit:** 200 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/transportation-waybill
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *shipmentId* | **Type**: integer  Shipment ID.  *Min value:* `1` |

### Responses

### 200 OK

Bill of lading in the format XLSX.

#### Body

application/vnd.ms-excel

**Type:** string

**Format:** binary

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Receiving the actual acceptance and transfer certificate

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/inbound-act`

**The method is available for the [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

Returns the actual acceptance and transfer certificate for the specified shipment.

Such an act becomes available a few hours after the shipment is completed. You may need it if there are discrepancies after shipment.

| **⚙️ Limit:** 200 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/inbound-act
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *shipmentId* | **Type**: integer  Shipment ID.  *Min value:* `1` |

### Responses

### 200 OK

The act in the format PDF.

#### Body

application/pdf

**Type:** string

**Format:** binary

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Labels for trust acceptance

`GET https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/pallet/labels`

**The method is available for the [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- all-methods — Full account management

PDF-a file with labels for each package in the shipment for confidential acceptance. Read more about this type of acceptance in [Yandex.Market Help for sellers](https://yandex.ru/support/marketplace/orders/fbs/process.html#acceptance).

Print out several copies of each label: you need to paste at least 2 labels from different sides on one package.

The number of packages in the shipment is passed in the method [PUT v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/pallets](https://yandex.ru/dev/market/partner-api/doc/en/reference/shipments/setShipmentPalletsCount).

| **⚙️ Limit:** 200 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/pallet/labels
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *shipmentId* | **Type**: integer  Shipment ID.  *Min value:* `1` |

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  Page Format PDF-a file with shortcuts:   - `A4` — There are 16 labels per page. - `A8` — one label per page.   Page format:   - `A4` — page format A4. - `A8` — page format A8.   *Default:* `A8`  *Enum:* `A4`, `A8` |

### Responses

### 200 OK

PDF‑a file with labels for all packages in the shipment.

#### Body

application/pdf

**Type:** string

**Format:** binary

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

