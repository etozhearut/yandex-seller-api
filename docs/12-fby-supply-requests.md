# FBY supply requests

Yandex Market Partner API — FBY supply requests. 3 method(s).

- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/supply-requests` — Receiving information about orders for delivery, removal and disposal
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/supply-requests/items` — Receipt of goods in an application for delivery, export or disposal
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/supply-requests/documents` — Receipt of documents on the application for delivery, export or disposal

---

## Receiving information about orders for delivery, removal and disposal

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/supply-requests`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby) and [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- supplies-management:read-only — [View FBY requests](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/supplies-management_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns requests for delivery, export, and disposal, as well as information on them, using the specified filters.

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/supply-requests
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
| *limit* | **Type**: integer  The number of values per page.  *Default:* `50`  *Min value:* `1`  *Max value:* `100` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "requestIds": [
    1
  ],
  "requestDateFrom": "2025-01-01T00:00:00Z",
  "requestDateTo": "2025-01-01T00:00:00Z",
  "requestTypes": [
    "SUPPLY"
  ],
  "requestSubtypes": [
    "DEFAULT"
  ],
  "requestStatuses": [
    "CREATED"
  ],
  "sorting": {
    "direction": "ASC",
    "attribute": "ID"
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *requestDateFrom* | **Type**: string<date-time> | null  The start date of the request filtering period.  *Example:* `2025-01-01T00:00:00Z` |
| *requestDateTo* | **Type**: string<date-time> | null  The end date of the request filtering period.  *Example:* `2025-01-01T00:00:00Z` |
| *requestIds* | **Type**: integer[] | null  Request IDs.  *Min items:* `1`  *Max items:* `100`  *Unique items:* `true` **Example** ``` [   1 ] ``` |
| *requestStatuses* | **Type**: string[] | null  Request statuses for filtering.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "CREATED" ] ``` |
| *requestSubtypes* | **Type**: string[] | null  Subtypes of requests for filtering.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "DEFAULT" ] ``` |
| *requestTypes* | **Type**: string[] | null  Types of requests to filter.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "SUPPLY" ] ``` |
| *sorting* | **Type**: object |  |  | | --- | --- | | *attribute* | **Type**: string  Which parameter to sort applications by:   - `ID` — the application ID. - `REQUESTED_DATE` — date of delivery to the storage warehouse.  If the goods passed through a transit warehouse, it sorts them by delivery dates to both warehouses. - `UPDATED_AT` — the time of the application update. - `STATUS` — the status of the application.   *Enum:* `ID`, `REQUESTED_DATE`, `UPDATED_AT`, `STATUS` | | *direction* | **Type**: string  Sorting direction:   - `ASC` — sort in ascending order. - `DESC` — sort in descending order.   *Enum:* `ASC`, `DESC` |  Sorting parameters. **Example** ``` {   "direction": "ASC",   "attribute": "ID" } ``` |

### Responses

### 200 OK

A list of applications and information on them.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "requests": [
      {
        "id": {},
        "type": "SUPPLY",
        "subtype": "DEFAULT",
        "status": "CREATED",
        "updatedAt": "2025-01-01T00:00:00Z",
        "counters": {},
        "parentLink": {},
        "childrenLinks": [
          null
        ],
        "targetLocation": {},
        "transitLocation": {}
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *requests* | **Type**: object[] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *counters* | **Type**: object |  |  | | --- | --- | | *acceptableCount* | **Type**: integer  The number of items that can be brought additionally.  *Min value:* `0` | | *actualBoxCount* | **Type**: integer  The number of boxes that are accepted in the warehouse.  *Min value:* `0` | | *actualPalletsCount* | **Type**: integer  The number of pallets that are accepted in the warehouse.  *Min value:* `0` | | *defectCount* | **Type**: integer  The number of defective products.  *Min value:* `0` | | *factCount* | **Type**: integer  The number of items that are accepted in the warehouse.  *Min value:* `0` | | *planCount* | **Type**: integer  The number of items in the delivery request.  *Min value:* `0` | | *shortageCount* | **Type**: integer  The number of defective products.  *Min value:* `0` | | *surplusCount* | **Type**: integer  The number of extra items.  *Min value:* `0` | | *unacceptableCount* | **Type**: integer  The number of items that cannot be delivered additionally.  *Min value:* `0` | | *undefinedCount* | **Type**: integer  The number of rejected products.  *Min value:* `0` |  The number of goods, boxes and pallets in the application. **Example** ``` {   "planCount": 0,   "factCount": 0,   "undefinedCount": 0,   "surplusCount": 0,   "shortageCount": 0,   "defectCount": 0,   "acceptableCount": 0,   "unacceptableCount": 0,   "actualPalletsCount": 0,   "actualBoxCount": 0 } ``` | | *id* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  The application ID.  Используется только в API  It will not be possible to find applications in the seller's account on the Market. To do this, use `marketplaceRequestId` or `warehouseRequestId`.  *Min value:* `1` | | *marketplaceRequestId* | **Type**: string  The application number on the marketplace.  It is also indicated in the seller's account on the Market.  *Example:* `example` | | *warehouseRequestId* | **Type**: string  The order number in the warehouse.  It is also indicated in the seller's account on the Market.  *Example:* `example` |  The application ID and numbers. **Example** ``` {   "id": 1,   "marketplaceRequestId": "example",   "warehouseRequestId": "example" } ``` | | *status* | **Type**: string  Delivery request status:  - `CREATED` — The application has been created. - `FINISHED` — The application is completed, the goods are:   - accepted at the warehouse;   - transferred to another warehouse during the transfer;   - transferred to the seller during export;   - disposed of. - `CANCELLED` — the application has been cancelled. - `INVALID` — processing error. - `VALIDATED` — the application is being processed. - `PUBLISHED` — The application has been submitted for approval. - `ARRIVED_TO_SERVICE` — the delivery has been shipped. - `ARRIVED_TO_XDOC_SERVICE` — The delivery is waiting to be sent to the final warehouse. - `SHIPPED_TO_SERVICE` — The delivery was sent from the transit warehouse to the storage warehouse. - `CANCELLATION_REQUESTED` — cancellation of the request has been requested. - `CANCELLATION_REJECTED` — The application will not be cancelled. - `REGISTERED_IN_ELECTRONIC_QUEUE` — the delivery is registered in the electronic queue. - `READY_FOR_UTILIZATION` — the goods are ready for disposal. - `TRANSIT_MOVING` — moving goods to the export warehouse. - `WAREHOUSE_HANDLING` — secondary acceptance of goods or their assembly for export or disposal (commodity acceptance). - `ACCEPTED_BY_WAREHOUSE_SYSTEM` — The application has been approved. - `READY_TO_WITHDRAW` — the goods are ready for delivery. - `NEED_PREPARATION` — information is expected from the seller. - `WAREHOUSE_SIGNED_ACT` — The EAPP is signed by the warehouse. *Enum:* `CREATED`, `FINISHED`, `CANCELLED`, `INVALID`, `VALIDATED`, `PUBLISHED`, `ARRIVED_TO_SERVICE`, `ARRIVED_TO_XDOC_SERVICE`, `SHIPPED_TO_SERVICE`, `CANCELLATION_REQUESTED`, `CANCELLATION_REJECTED`, `REGISTERED_IN_ELECTRONIC_QUEUE`, `READY_FOR_UTILIZATION`, `TRANSIT_MOVING`, `WAREHOUSE_HANDLING`, `ACCEPTED_BY_WAREHOUSE_SYSTEM`, `READY_TO_WITHDRAW`, `NEED_PREPARATION`, `WAREHOUSE_SIGNED_ACT` | | *subtype* | **Type**: string  Application subtype:  - `DEFAULT` — delivery of goods to or from a storage warehouse. - `XDOC` — delivery of goods through a transit warehouse or export from it. - `INVENTORYING_SUPPLY` — inventory in the warehouse at the request of the store. - `INVENTORYING_SUPPLY_WAREHOUSE_BASED_PER_SUPPLIER` — inventory in the warehouse at the request of the warehouse. - `MOVEMENT_SUPPLY` — incoming movement between warehouses.  When moving between warehouses, 2 orders are created — `MOVEMENT_SUPPLY` and `MOVEMENT_WITHDRAW`. - `ADDITIONAL_SUPPLY` — additional delivery of rejected goods. - `VIRTUAL_DISTRIBUTION_CENTER` — parent application for delivery of goods to a storage warehouse or multi-delivery. - `VIRTUAL_DISTRIBUTION_CENTER_CHILD` — a subsidiary application for the delivery of goods to a storage warehouse or multi-delivery.  It doesn't come back for her `transitLocation`. - `FORCE_PLAN` — automatic disposal at the request of the warehouse. - `FORCE_PLAN_ANOMALY_PER_SUPPLY` — disposal of rejected goods. - `PLAN_BY_SUPPLIER` — disposal at the request of the store. - `ANOMALY_WITHDRAW` — export of rejected goods. - `FIX_LOST_INVENTORYING` — items that were not found after the second inventory. - `OPER_LOST_INVENTORYING` — items that were not found after the first inventory. - `MOVEMENT_WITHDRAW` — outbound movement between warehouses.  When moving between warehouses, 2 orders are created — `MOVEMENT_SUPPLY` and `MOVEMENT_WITHDRAW`. - `MISGRADING_SUPPLY` — re-sorting for the better. - `MISGRADING_WITHDRAW` — re-sorting in a smaller direction. - `MAN_UTIL` — manual disposal at the request of the warehouse. - `WITHDRAW_AUTO_UTILIZATION` — automatic disposal of goods in the export order when their storage period has expired. - `EXTERNAL_WITHDRAW_INT_OZON` — export of goods to the Ozon marketplace. The request for delivery is made in the Personal account of Ozon. - `EXTERNAL_WITHDRAW_INT_WB` — export of goods to the Wildberries marketplace. The request for delivery is made in the Wildberries Personal Account. *Enum:* `DEFAULT`, `XDOC`, `INVENTORYING_SUPPLY`, `INVENTORYING_SUPPLY_WAREHOUSE_BASED_PER_SUPPLIER`, `MOVEMENT_SUPPLY`, `ADDITIONAL_SUPPLY`, `VIRTUAL_DISTRIBUTION_CENTER`, `VIRTUAL_DISTRIBUTION_CENTER_CHILD`, `FORCE_PLAN`, `FORCE_PLAN_ANOMALY_PER_SUPPLY`, `PLAN_BY_SUPPLIER`, `ANOMALY_WITHDRAW`, `FIX_LOST_INVENTORYING`, `OPER_LOST_INVENTORYING`, `MOVEMENT_WITHDRAW`, `MISGRADING_SUPPLY`, `MISGRADING_WITHDRAW`, `MAN_UTIL`, `WITHDRAW_AUTO_UTILIZATION`, `EXTERNAL_WITHDRAW_INT_OZON`, `EXTERNAL_WITHDRAW_INT_WB` | | *targetLocation* | **Type**: object |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *address* | **Type**: object |  |  | | --- | --- | | *fullAddress* | **Type**: string  The full address of the warehouse or PVZ.  *Example:* `example` | | *gps* | **Type**: object |  |  | | --- | --- | | *latitude* | **Type**: number  Width. | | *longitude* | **Type**: number  Longitude. |  GPS coordinates of latitude and longitude. **Example** ``` {   "latitude": 0.5,   "longitude": 0.5 } ``` |  The address of the warehouse or PVZ. **Example** ``` {   "fullAddress": "example",   "gps": {     "latitude": 0.5,     "longitude": 0.5   } } ``` | | *name* | **Type**: string  The name of the warehouse or PVZ.  *Example:* `example` | | *serviceId* | **Type**: integer  ID of the warehouse or logistics partner of the PVZ. | | *type* | **Type**: string  Type of warehouse or PVZ:  - `FULFILLMENT` — storage warehouse. - `XDOC` — transit warehouse. - `PICKUP_POINT` — PVZ. *Enum:* `FULFILLMENT`, `XDOC`, `PICKUP_POINT` | | *requestedDate* | **Type**: string<date-time>  Date and time of delivery to the warehouse or to the PVZ.  *Example:* `2025-01-01T00:00:00Z` |  Information about the warehouse or PVZ in the application. **Example** ``` {   "requestedDate": "2025-01-01T00:00:00Z",   "serviceId": 0,   "name": "example",   "address": {     "fullAddress": "example",     "gps": {       "latitude": 0.5,       "longitude": 0.5     }   },   "type": "FULFILLMENT" } ``` | | *type* | **Type**: string  Application type:  - `SUPPLY` — delivery of goods. - `WITHDRAW` — export of goods. - `UTILIZATION` — disposal of goods. *Enum:* `SUPPLY`, `WITHDRAW`, `UTILIZATION` | | *updatedAt* | **Type**: string<date-time>  The date and time of the last application update.  *Example:* `2025-01-01T00:00:00Z` | | *childrenLinks* | **Type**: object[] |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | | *id* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  The application ID.  Используется только в API  It will not be possible to find applications in the seller's account on the Market. To do this, use `marketplaceRequestId` or `warehouseRequestId`.  *Min value:* `1` | | *marketplaceRequestId* | **Type**: string  The application number on the marketplace.  It is also indicated in the seller's account on the Market.  *Example:* `example` | | *warehouseRequestId* | **Type**: string  The order number in the warehouse.  It is also indicated in the seller's account on the Market.  *Example:* `example` |  The application ID and numbers. **Example** ``` {   "id": 1,   "marketplaceRequestId": "example",   "warehouseRequestId": "example" } ``` | | *type* | **Type**: string  The type of connection between the two applications:  - `VIRTUAL_DISTRIBUTION` — multi-delivery. - `WITHDRAW` — export of rejected goods.  Subtypes of the application: `DEFAULT`, `XDOC`, `VIRTUAL_DISTRIBUTION_CENTER_CHILD` and `ANOMALY_WITHDRAW`. - `UTILIZATION` — disposal of rejected goods.  Subtypes of the application: `DEFAULT`, `XDOC`, `VIRTUAL_DISTRIBUTION_CENTER_CHILD` and `FORCE_PLAN_ANOMALY_PER_SUPPLY`. - `ADDITIONAL_SUPPLY` — additional delivery.  Subtypes of the application: `DEFAULT`, `XDOC`, `VIRTUAL_DISTRIBUTION_CENTER_CHILD` and `ADDITIONAL_SUPPLY`. *Enum:* `VIRTUAL_DISTRIBUTION`, `WITHDRAW`, `UTILIZATION`, `ADDITIONAL_SUPPLY` |  Links to child applications.  *Min items:* `1` **Example** ``` [   {     "id": {       "id": 1,       "marketplaceRequestId": "example",       "warehouseRequestId": "example"     },     "type": "VIRTUAL_DISTRIBUTION"   } ] ``` | | *parentLink* | **Type**: object |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | | *id* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  The application ID.  Используется только в API  It will not be possible to find applications in the seller's account on the Market. To do this, use `marketplaceRequestId` or `warehouseRequestId`.  *Min value:* `1` | | *marketplaceRequestId* | **Type**: string  The application number on the marketplace.  It is also indicated in the seller's account on the Market.  *Example:* `example` | | *warehouseRequestId* | **Type**: string  The order number in the warehouse.  It is also indicated in the seller's account on the Market.  *Example:* `example` |  The application ID and numbers. **Example** ``` {   "id": 1,   "marketplaceRequestId": "example",   "warehouseRequestId": "example" } ``` | | *type* | **Type**: string  The type of connection between the two applications:  - `VIRTUAL_DISTRIBUTION` — multi-delivery. - `WITHDRAW` — export of rejected goods.  Subtypes of the application: `DEFAULT`, `XDOC`, `VIRTUAL_DISTRIBUTION_CENTER_CHILD` and `ANOMALY_WITHDRAW`. - `UTILIZATION` — disposal of rejected goods.  Subtypes of the application: `DEFAULT`, `XDOC`, `VIRTUAL_DISTRIBUTION_CENTER_CHILD` and `FORCE_PLAN_ANOMALY_PER_SUPPLY`. - `ADDITIONAL_SUPPLY` — additional delivery.  Subtypes of the application: `DEFAULT`, `XDOC`, `VIRTUAL_DISTRIBUTION_CENTER_CHILD` and `ADDITIONAL_SUPPLY`. *Enum:* `VIRTUAL_DISTRIBUTION`, `WITHDRAW`, `UTILIZATION`, `ADDITIONAL_SUPPLY` |  Information about related applications. **Example** ``` {   "id": {     "id": 1,     "marketplaceRequestId": "example",     "warehouseRequestId": "example"   },   "type": "VIRTUAL_DISTRIBUTION" } ``` | | *transitLocation* | **Type**: object |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *address* | **Type**: object |  |  | | --- | --- | | *fullAddress* | **Type**: string  The full address of the warehouse or PVZ.  *Example:* `example` | | *gps* | **Type**: object |  |  | | --- | --- | | *latitude* | **Type**: number  Width. | | *longitude* | **Type**: number  Longitude. |  GPS coordinates of latitude and longitude. **Example** ``` {   "latitude": 0.5,   "longitude": 0.5 } ``` |  The address of the warehouse or PVZ. **Example** ``` {   "fullAddress": "example",   "gps": {     "latitude": 0.5,     "longitude": 0.5   } } ``` | | *name* | **Type**: string  The name of the warehouse or PVZ.  *Example:* `example` | | *serviceId* | **Type**: integer  ID of the warehouse or logistics partner of the PVZ. | | *type* | **Type**: string  Type of warehouse or PVZ:  - `FULFILLMENT` — storage warehouse. - `XDOC` — transit warehouse. - `PICKUP_POINT` — PVZ. *Enum:* `FULFILLMENT`, `XDOC`, `PICKUP_POINT` | | *requestedDate* | **Type**: string<date-time>  Date and time of delivery to the warehouse or to the PVZ.  *Example:* `2025-01-01T00:00:00Z` |  Information about the warehouse or PVZ in the application. **Example** ``` {   "requestedDate": "2025-01-01T00:00:00Z",   "serviceId": 0,   "name": "example",   "address": {     "fullAddress": "example",     "gps": {       "latitude": 0.5,       "longitude": 0.5     }   },   "type": "FULFILLMENT" } ``` |  The list of applications.  *Min items:* `0`  *Max items:* `100` **Example** ``` [   {     "id": {       "id": 1,       "marketplaceRequestId": "example",       "warehouseRequestId": "example"     },     "type": "SUPPLY",     "subtype": "DEFAULT",     "status": "CREATED",     "updatedAt": "2025-01-01T00:00:00Z",     "counters": {       "planCount": 0,       "factCount": 0,       "undefinedCount": 0,       "surplusCount": 0,       "shortageCount": 0,       "defectCount": 0,       "acceptableCount": 0,       "unacceptableCount": 0,       "actualPalletsCount": 0,       "actualBoxCount": 0     },     "parentLink": {       "id": {         "id": 1,         "marketplaceRequestId": "example",         "warehouseRequestId": "example"       },       "type": "VIRTUAL_DISTRIBUTION"     },     "childrenLinks": [       {         "id": {           "id": 1,           "marketplaceRequestId": "example",           "warehouseRequestId": "example"         },         "type": "VIRTUAL_DISTRIBUTION"       }     ],     "targetLocation": {       "requestedDate": "2025-01-01T00:00:00Z",       "serviceId": 0,       "name": "example",       "address": {         "fullAddress": "example",         "gps": {           "latitude": 0.5,           "longitude": 0.5         }       },       "type": "FULFILLMENT"     },     "transitLocation": {       "requestedDate": "2025-01-01T00:00:00Z",       "serviceId": 0,       "name": "example",       "address": {         "fullAddress": "example",         "gps": {           "latitude": 0.5,           "longitude": 0.5         }       },       "type": "FULFILLMENT"     }   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  A list of applications and information on them. **Example** ``` {   "requests": [     {       "id": {         "id": 1,         "marketplaceRequestId": "example",         "warehouseRequestId": "example"       },       "type": "SUPPLY",       "subtype": "DEFAULT",       "status": "CREATED",       "updatedAt": "2025-01-01T00:00:00Z",       "counters": {         "planCount": 0,         "factCount": 0,         "undefinedCount": 0,         "surplusCount": 0,         "shortageCount": 0,         "defectCount": 0,         "acceptableCount": 0,         "unacceptableCount": 0,         "actualPalletsCount": 0,         "actualBoxCount": 0       },       "parentLink": {         "id": {           "id": 1,           "marketplaceRequestId": "example",           "warehouseRequestId": "example"         },         "type": "VIRTUAL_DISTRIBUTION"       },       "childrenLinks": [         {           "id": {},           "type": "VIRTUAL_DISTRIBUTION"         }       ],       "targetLocation": {         "requestedDate": "2025-01-01T00:00:00Z",         "serviceId": 0,         "name": "example",         "address": {           "fullAddress": "example",           "gps": {}         },         "type": "FULFILLMENT"       },       "transitLocation": {         "requestedDate": "2025-01-01T00:00:00Z",         "serviceId": 0,         "name": "example",         "address": {           "fullAddress": "example",           "gps": {}         },         "type": "FULFILLMENT"       }     }   ],   "paging": {     "nextPageToken": "example"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "requests": [
        {
          "id": {
            "id": 1,
            "marketplaceRequestId": "example",
            "warehouseRequestId": "example"
          },
          "type": "SUPPLY",
          "subtype": "DEFAULT",
          "status": "CREATED",
          "updatedAt": "2025-01-01T00:00:00Z",
          "counters": {
            "planCount": 0,
            "factCount": 0,
            "undefinedCount": 0,
            "surplusCount": 0,
            "shortageCount": 0,
            "defectCount": 0,
            "acceptableCount": 0,
            "unacceptableCount": 0,
            "actualPalletsCount": 0,
            "actualBoxCount": 0
          },
          "parentLink": {
            "id": {},
            "type": "VIRTUAL_DISTRIBUTION"
          },
          "childrenLinks": [
            {}
          ],
          "targetLocation": {
            "requestedDate": "2025-01-01T00:00:00Z",
            "serviceId": 0,
            "name": "example",
            "address": {},
            "type": "FULFILLMENT"
          },
          "transitLocation": {
            "requestedDate": "2025-01-01T00:00:00Z",
            "serviceId": 0,
            "name": "example",
            "address": {},
            "type": "FULFILLMENT"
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

## Receipt of goods in an application for delivery, export or disposal

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/supply-requests/items`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby) and [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- supplies-management:read-only — [View FBY requests](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/supplies-management_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns the list of products in the application and information about them.

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/supply-requests/items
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
| *limit* | **Type**: integer  The number of values per page.  *Default:* `250`  *Min value:* `1`  *Max value:* `500` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "requestId": 1
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *requestId* | **Type**: integer  The application ID.  Используется только в API  It will not be possible to find applications in the seller's account on the Market. To do this, use `marketplaceRequestId` or `warehouseRequestId`.  *Min value:* `1` |

### Responses

### 200 OK

The list of products in the application and information about them.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "items": [
      {
        "offerId": "example",
        "name": "example",
        "price": {},
        "counters": {}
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *items* | **Type**: object[] |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *counters* | **Type**: object |  |  | | --- | --- | | *defectCount* | **Type**: integer  The number of defective products.  *Min value:* `0` | | *factCount* | **Type**: integer  The number of items that are accepted in the warehouse.  *Min value:* `0` | | *planCount* | **Type**: integer  The number of items in the delivery request.  *Min value:* `0` | | *shortageCount* | **Type**: integer  The number of defective products.  *Min value:* `0` | | *surplusCount* | **Type**: integer  The number of extra items.  *Min value:* `0` |  The number of products in the application. **Example** ``` {   "planCount": 0,   "factCount": 0,   "surplusCount": 0,   "shortageCount": 0,   "defectCount": 0 } ``` | | *name* | **Type**: string  Product name.  *Example:* `example` | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *price* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  Meaning. |  Currency and its value. **Example** ``` {   "value": 0.5,   "currencyId": "RUR" } ``` |  The list of products.  *Min items:* `0`  *Max items:* `100` **Example** ``` [   {     "offerId": "example",     "name": "example",     "price": {       "value": 0.5,       "currencyId": "RUR"     },     "counters": {       "planCount": 0,       "factCount": 0,       "surplusCount": 0,       "shortageCount": 0,       "defectCount": 0     }   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  Information about the products in the application. **Example** ``` {   "items": [     {       "offerId": "example",       "name": "example",       "price": {         "value": 0.5,         "currencyId": "RUR"       },       "counters": {         "planCount": 0,         "factCount": 0,         "surplusCount": 0,         "shortageCount": 0,         "defectCount": 0       }     }   ],   "paging": {     "nextPageToken": "example"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "items": [
        {
          "offerId": "example",
          "name": "example",
          "price": {
            "value": 0.5,
            "currencyId": "RUR"
          },
          "counters": {
            "planCount": 0,
            "factCount": 0,
            "surplusCount": 0,
            "shortageCount": 0,
            "defectCount": 0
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

## Receipt of documents on the application for delivery, export or disposal

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/supply-requests/documents`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby) and [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- supplies-management:read-only — [View FBY requests](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/supplies-management_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns the application documents.

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/supply-requests/documents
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
  "requestId": 1
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *requestId* | **Type**: integer  The application ID.  Используется только в API  It will not be possible to find applications in the seller's account on the Market. To do this, use `marketplaceRequestId` or `warehouseRequestId`.  *Min value:* `1` |

### Responses

### 200 OK

A list of documents and links to them.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "documents": [
      {
        "type": "SUPPLY",
        "url": "example",
        "createdAt": "2025-01-01T00:00:00Z"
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
  | *result* | **Type**: object |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | | *documents* | **Type**: object[] |  |  | | --- | --- | | *createdAt* | **Type**: string<date-time>  The date and time when the document was created.  *Example:* `2025-01-01T00:00:00Z` | | *type* | **Type**: string  Document type:  - **Documents that the store uploads**    - `SUPPLY` — the list of products.   - `ADDITIONAL_SUPPLY` — the list of products in the additional delivery.   - `VIRTUAL_DISTRIBUTION_CENTER_SUPPLY` — list of products in multi-delivery.   - `TRANSFER` — a list of items for recycling.   - `WITHDRAW` — the list of goods for export. - **Delivery of goods**    - `VALIDATION_ERRORS` — errors in the delivery of goods.   - `CARGO_UNITS` — labels for cargo locations. - **Additional delivery and rejected goods**    - `ADDITIONAL_SUPPLY_ACCEPTABLE_GOODS` — products that are suitable for additional delivery.   - `ADDITIONAL_SUPPLY_UNACCEPTABLE_GOODS` — export of rejected goods. - **Labeling of goods**    - `INBOUND_UTD` — incoming UPDATE.   - `OUTBOUND_UTD` — outgoing UPD.   - `IDENTIFIERS` — product labeling codes.   - `CIS_FACT` — accepted products with labeling codes.   - `ITEMS_WITH_CISES` — products that need labeling.   - `REPORT_OF_WITHDRAW_WITH_CISES` — marked goods for export from the warehouse.   - `SECONDARY_ACCEPTANCE_CISES` — marked goods that are accepted after secondary acceptance.   - `RNPT_FACT` — accepted goods with the batch registration number (RNPT). - **Acts**    - `ACT_OF_WITHDRAW` — the return certificate.   - `ANOMALY_CONTAINERS_WITHDRAW_ACT` — the act of withdrawal of the rejected goods.   - `ACT_OF_WITHDRAW_FROM_STORAGE` — the act of debiting from responsible storage.   - `ACT_OF_RECEPTION_TRANSFER` — acceptance and transfer certificate.   - `ACT_OF_DISCREPANCY` — the act of discrepancies.   - `SECONDARY_RECEPTION_ACT` — the act of secondary acceptance. *Enum:* `SUPPLY`, `ADDITIONAL_SUPPLY`, `VIRTUAL_DISTRIBUTION_CENTER_SUPPLY`, `TRANSFER`, `INBOUND_UTD`, `OUTBOUND_UTD`, `ADDITIONAL_SUPPLY_ACCEPTABLE_GOODS`, `ADDITIONAL_SUPPLY_UNACCEPTABLE_GOODS`, `VALIDATION_ERRORS`, `WITHDRAW`, `ACT_OF_WITHDRAW`, `ANOMALY_CONTAINERS_WITHDRAW_ACT`, `ACT_OF_WITHDRAW_FROM_STORAGE`, `ACT_OF_RECEPTION_TRANSFER`, `ACT_OF_DISCREPANCY`, `SECONDARY_RECEPTION_ACT`, `CARGO_UNITS`, `IDENTIFIERS`, `CIS_FACT`, `ITEMS_WITH_CISES`, `REPORT_OF_WITHDRAW_WITH_CISES`, `SECONDARY_ACCEPTANCE_CISES`, `RNPT_FACT` | | *url* | **Type**: string  *Min length:* `1`  *Max length:* `2000`  *Example:* `example` |  A list of documents.  *Min items:* `0` **Example** ``` [   {     "type": "SUPPLY",     "url": "example",     "createdAt": "2025-01-01T00:00:00Z"   } ] ``` |  Information about the application documents. **Example** ``` {   "documents": [     {       "type": "SUPPLY",       "url": "example",       "createdAt": "2025-01-01T00:00:00Z"     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "documents": [
        {
          "type": "SUPPLY",
          "url": "example",
          "createdAt": "2025-01-01T00:00:00Z"
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

