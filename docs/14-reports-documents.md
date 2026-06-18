# Reports & documents

Yandex Market Partner API — Reports & documents. 26 method(s).

- POST `https://api.partner.market.yandex.ru/v1/reports/documents/barcodes/generate` — Getting a barcode file
- POST `https://api.partner.market.yandex.ru/v2/reports/documents/shipment-list/generate` — Getting the Assembly sheet
- POST `https://api.partner.market.yandex.ru/v2/reports/documents/labels/generate` — Ready‑made labels-stickers for all boxes in several orders
- POST `https://api.partner.market.yandex.ru/v2/reports/shows-sales/generate` — Sales Analytics Report
- POST `https://api.partner.market.yandex.ru/v2/reports/sales-geography/generate` — Sales Geography Report
- POST `https://api.partner.market.yandex.ru/v2/reports/key-indicators/generate` — Report on key indicators
- POST `https://api.partner.market.yandex.ru/v2/reports/competitors-position/generate` — Competitive Position Report
- POST `https://api.partner.market.yandex.ru/v2/reports/united-orders/generate` — Order Report
- POST `https://api.partner.market.yandex.ru/v2/reports/united-returns/generate` — Report on non-purchases and refunds
- POST `https://api.partner.market.yandex.ru/v2/reports/stocks-on-warehouses/generate` — Warehouse balance report
- POST `https://api.partner.market.yandex.ru/v2/reports/goods-prices/generate` — The Prices Report
- POST `https://api.partner.market.yandex.ru/v2/reports/goods-feedback/generate` — Product Reviews Report
- POST `https://api.partner.market.yandex.ru/v2/reports/goods-turnover/generate` — Turnover Report
- POST `https://api.partner.market.yandex.ru/v2/reports/goods-movement/generate` — Report on the movement of goods
- POST `https://api.partner.market.yandex.ru/v2/reports/jewelry-fiscal/generate` — Jewelry Order Report
- POST `https://api.partner.market.yandex.ru/v2/reports/goods-realization/generate` — Implementation Report
- POST `https://api.partner.market.yandex.ru/v2/reports/united-netting/generate` — Payment Report
- POST `https://api.partner.market.yandex.ru/v2/reports/united-marketplace-services/generate` — Report on the cost of services
- POST `https://api.partner.market.yandex.ru/v2/reports/closure-documents/generate` — Closing documents
- POST `https://api.partner.market.yandex.ru/v2/reports/closure-documents/detalization/generate` — Report on convergence with closing documents
- POST `https://api.partner.market.yandex.ru/v1/businesses/{businessId}/reports/marketing-detalization/generate` — Marketing Account Report
- POST `https://api.partner.market.yandex.ru/v2/reports/shows-boost/generate` — Impression Boost Report
- POST `https://api.partner.market.yandex.ru/v2/reports/boost-consolidated/generate` — Sales Boost Report
- POST `https://api.partner.market.yandex.ru/v2/reports/shelf-statistics/generate` — Shelf Report
- POST `https://api.partner.market.yandex.ru/v2/reports/banners-statistics/generate` — Coverage Promotion Report
- GET `https://api.partner.market.yandex.ru/v2/reports/info/{reportId}` — Getting a given report or document

---

## Getting a barcode file

`POST https://api.partner.market.yandex.ru/v1/reports/documents/barcodes/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby) and [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts generation PDF-a file with barcodes of the transferred goods or goods in the specified delivery request.

The file cannot be generated if it contains more than 1,500 barcodes.

You can find out the generation status and get a link to the finished file using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

| **⚙️ Limit without subscription:** 100 requests per hour **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/reports/documents/barcodes/generate
```

#### Body

application/json

```
{
  "campaignId": 1,
  "barcodeFormat": "F_30_20",
  "barcodeOfferInfos": [
    {
      "offerId": "example",
      "barcodeCount": 1
    }
  ],
  "supplyRequestId": 1
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *barcodeFormat* | **Type**: string  Page format and barcode size:   - `F_30_20` — A4, 30 × 20 mm barcodes. - `F_43_25` — A4, 43x25 mm barcodes. - `F_58_40` — A4, 58 × 40 mm barcodes. - `F_43_25_SINGLE` — for printing labels.   *Enum:* `F_30_20`, `F_43_25`, `F_58_40`, `F_43_25_SINGLE` |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *barcodeOfferInfos* | **Type**: object[] |  |  | | --- | --- | | *barcodeCount* | **Type**: integer  The number of barcodes to print.  *Min value:* `1`  *Max value:* `100` | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` |  The list of products.  Pass this parameter and the unique `offerId` to return a file with barcodes of specific products.  The request must contain either `barcodeOfferInfos`, or `supplyRequestId` but not both at once.  If information about a product that has several barcodes is transmitted, all barcodes will be added to the file, their number will be set by the parameter `barcodeCount`.  *Min items:* `1`  *Max items:* `100` **Example** ``` [   {     "offerId": "example",     "barcodeCount": 1   } ] ``` |
| *supplyRequestId* | **Type**: integer  The application ID.  Используется только в API  It will not be possible to find applications in the seller's account on the Market. To do this, use `marketplaceRequestId` or `warehouseRequestId`.  *Min value:* `1` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished file.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Getting the Assembly sheet

`POST https://api.partner.market.yandex.ru/v2/reports/documents/shipment-list/generate`

**The method is available for the [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts generation **the assembly sheet** for shipment.

In order for the external order ID to be displayed on the assembly sheet, pass it in the method [POST v2/campaigns/{campaignId}/orders/{orderId}/external-id](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateExternalOrderId).

You can find out the generation status and get a link to the finished document using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

| **⚙️ Limit:** 200 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/documents/shipment-list/generate
```

#### Body

application/json

```
{
  "campaignId": 1,
  "shipmentId": 0,
  "orderIds": [
    0
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *orderIds* | **Type**: integer[] | null  Filter by order IDs in the shipment.  In the request, be sure to send `shipmentId` or `orderIds`.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *shipmentId* | **Type**: integer  Shipment ID.  In the request, be sure to send `shipmentId` or `orderIds`. |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished document.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Ready‑made labels-stickers for all boxes in several orders

`POST https://api.partner.market.yandex.ru/v2/reports/documents/labels/generate`

**The method is available for models: [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts generation PDF-a file with labels for transferred orders. Details about why they are needed and what they look like are described [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/orders/fbs/packaging/marking.html).

To display the external order ID on the label, pass it in the method [POST v2/campaigns/{campaignId}/orders/{orderId}/external-id](https://yandex.ru/dev/market/partner-api/doc/en/reference/orders/updateExternalOrderId).

You can find out the generation status and get a link to the finished file using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/documents/labels/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  Setting up the placement of shortcuts on the page. If there is no parameter, it is returned PDF with format labels A7. Placing labels on a page PDF-file:   - `A9_HORIZONTALLY` — the label is 58 × 40 mm in size, without margins, close to the format A9. Пример ярлыка для продавцов Маркета Image of a horizontal format label A9 for Market sellers Пример ярлыка для продавцов Market Yandex Go An image of a horizontal label in A9 format for Market Yandex Go sellers - `A9` — the label is 40x58 mm in size without margins, close to the A9 format. Пример ярлыка для продавцов Маркета Image of the vertical label format A9 for Market sellers Пример ярлыка для продавцов Market Yandex Go Image of the vertical label format A9 for sellers of the Yandex Go Market - `A7` — the label is 75 × 120 mm (80.4 × 125.6 mm including margins), close to the format A7. Пример ярлыка для продавцов Маркета An image of an A7 format label for Market sellers Пример ярлыка для продавцов Market Yandex Go Image of the format label A7 for sellers of the Yandex Go Market - `A4` — on the A4 sheet there is a label of the format that is selected in the seller's office on the Market. — go to the page **Orders** → **Orders and shipments** → on the tab of the desired work model, click **Label format**.   *Enum:* `A9_HORIZONTALLY`, `A9`, `A7`, `A4` |

#### Body

application/json

```
{
  "businessId": 1,
  "orderIds": [
    0
  ],
  "sortingType": "SORT_BY_GIVEN_ORDER"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *orderIds* | **Type**: integer[]  List of order IDs.  *Min items:* `1`  *Max items:* `1000`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *sortingType* | **Type**: string  Label sorting type:   - `SORT_BY_GIVEN_ORDER` — The order labels will be arranged in the same order as the order IDs were passed in the request. - `SORT_BY_ORDER_CREATED_AT` — The labels will be arranged according to the date the order was created and grouped by stores.   If no parameter is specified, the labels are sorted by creation date.  *Enum:* `SORT_BY_GIVEN_ORDER`, `SORT_BY_ORDER_CREATED_AT` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished file.

If a part of the orders could not be found during the generation, the sub-status will be returned in response to the request to receive the finished file. `RESOURCE_NOT_FOUND`.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Sales Analytics Report

`POST https://api.partner.market.yandex.ru/v2/reports/shows-sales/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of the Sales Analytics report for the specified period. [What kind of report is this](https://yandex.ru/support/marketplace/analytics/shows-sales.html)

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Аналитика продаж** (file **sales\_funnel\_report**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DAY | day | День | string |
| MONTH | month | Месяц | string |
| YEAR | year | Год | integer |
| CATEGORY\_NAME | categoryName | Категория | string |
| BRAND\_NAME | brandName | Бренд | string |
| OFFER\_ID | offerId | Ваш SKU | string |
| OFFER\_NAME | offerName | Название товара | string |
| BY\_MSKU\_SHOWS | byMskuShows | Показы товаров всех продавцов, шт. | integer |
| VISIBILITY\_INDEX | visibilityIndex | Индекс видимости, % | string |
| SHOWS | shows | Показы моих товаров, шт. | integer |
| SHOWS\_WITH\_PROMOTION | showsWithPromotion | Показы моих товаров с акциями, шт. | integer |
| SHOWS\_SHARE | showsShare | Доля показов с бустом, % | number |
| CLICKS | clicks | Клики по товарам, шт. | integer |
| CLICKS\_WITH\_PROMOTION | clicksWithPromotion | Клики по товарам с акциями, шт. | integer |
| TO\_CART\_CONVERSION | toCartConversion | Конверсия из показа в корзину, % | number |
| TO\_CART | toCart | Добавления в корзину, шт. | integer |
| TO\_CART\_WITH\_PROMOTION | toCartWithPromotion | Добавления в корзину по акциям, шт. | integer |
| TO\_CART\_SHARE | toCartShare | Доля добавлений товаров с бустом в корзину, % | number |
| ORDER\_ITEMS | orderItems | Заказанные товары, шт. | integer |
| ORDER\_ITEMS\_WITH\_PROMOTION | orderItemsWithPromotion | Заказанные товары по акциям, шт. | integer |
| ORDER\_ITEMS\_TOTAL\_AMOUNT | orderItemsTotalAmount | Заказано товаров на сумму, ₽ | integer |
| ORDER\_ITEMS\_TOTAL\_AMOUNT\_WITH\_PROMOTION | orderItemsTotalAmountWithPromotion | Заказано товаров с акциями на сумму, ₽ | integer |
| TO\_ORDER\_CONVERSION | toOrderConversion | Конверсия из корзины в заказ, % | number |
| ORDER\_ITEMS\_SHARE | orderItemsShare | Доля заказанных товаров с бустом, % | number |
| ORDER\_ITEMS\_DELIVERED\_COUNT | orderItemsDeliveredCount | Доставлено за период, шт. | integer |
| ORDER\_ITEMS\_DELIVERED\_COUNT\_WITH\_PROMOTION | orderItemsDeliveredCountWithPromotion | Доставлено за период по акциям, шт. | string |
| ORDER\_ITEMS\_DELIVERED\_TOTAL\_AMOUNT | orderItemsDeliveredTotalAmount | Доставлено за период на сумму, ₽ | integer |
| ORDER\_ITEMS\_DELIVERED\_TOTAL\_AMOUNT\_WITH\_PROMOTION | orderItemsDeliveredTotalAmountWithPromotion | Доставлено за период по акциям на сумму, ₽ | integer |
| ORDER\_ITEMS\_DELIVERED\_FROM\_ORDERED\_COUNT | orderItemsDeliveredFromOrderedCount | Доставлено из заказанных за период, шт. | integer |
| ORDER\_ITEMS\_DELIVERED\_FROM\_ORDERED\_TOTAL\_AMOUNT | orderItemsDeliveredFromOrderedTotalAmount | Доставлено из заказанных на сумму за период, ₽ | integer |
| ORDER\_ITEMS\_DELIVERED\_FROM\_ORDERED\_TOTAL\_AMOUNT\_WITH\_PROMOTION | orderItemsDeliveredFromOrderedTotalAmountWithPromotion | Доставлено из заказанных на сумму за период по акциям, ₽ | integer |
| ORDER\_ITEMS\_CANCELED\_COUNT | orderItemsCanceledCount | Отмены и невыкупы за период, шт. | integer |
| ORDER\_ITEMS\_CANCELED\_BY\_CREATED\_AT\_COUNT | orderItemsCanceledByCreatedAtCount | Отмены и невыкупы заказанного за период, шт. | integer |
| ORDER\_ITEMS\_RETURNED\_COUNT | orderItemsReturnedCount | Возвращённые товары за период, шт. | integer |
| ORDER\_ITEMS\_RETURNED\_BY\_CREATED\_AT\_COUNT | orderItemsReturnedByCreatedAtCount | Возвраты заказанного за период, шт. | integer |

Ограничения по тарифному плану

The data upload period and the number of reports generated at the same time depend on your data plan:

- **Without subscription or the "Light" tariff** — data for the last 90 days is available, and 1 report can be generated at a time
- **The "Medium" tariff** — data for the last 400 days is available, and up to 10 reports can be generated simultaneously

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 10 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per 6 minutes |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/shows-sales/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |

#### Body

application/json

```
{
  "businessId": 1,
  "campaignId": 1,
  "dateFrom": "2025-08-22",
  "dateTo": "2025-09-22",
  "grouping": "CATEGORIES"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *dateFrom* | **Type**: string<date>  The beginning of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-08-22` |
| *dateTo* | **Type**: string<date>  End of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-09-22` |
| *grouping* | **Type**: string  Grouping of report data. Possible values:   - `CATEGORIES` — grouping by category. - `OFFERS` — grouping by product.   *Enum:* `CATEGORIES`, `OFFERS` |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Sales Geography Report

`POST https://api.partner.market.yandex.ru/v2/reports/sales-geography/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of a report on the geography of sales. [What kind of report is this](https://yandex.ru/support/marketplace/ru/analytics/sales-geography)

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **География продаж** (file **sales\_geography**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| OFFER\_ID | offerId | Информация о товарах/Ваш SKU | string |
| OFFER\_NAME | offerName | Информация о товарах/Название товара | string |
| CATEGORY | category | Информация о товарах/Категория | string |
| EXPENSES\_ON\_DELIVERY\_IN\_RUSSIA | expensesOnDeliveryInRussia | Доля локальных продаж и ваши расходы/Расходы на доставку по России | number |
| LOCAL\_SALES | localSales | Доля локальных продаж и ваши расходы/Локальных продаж | integer |
| DELIVERED\_ITEMS | deliveredItems | Доля локальных продаж и ваши расходы/Товаров доставлено | integer |
| CLUSTER\_MOSCOW | clusterMoscow | Сколько товаров доставлено в конкретные кластеры/Москва | integer |
| CLUSTER\_ROSTOV\_ON\_DON | clusterRostovOnDon | Сколько товаров доставлено в конкретные кластеры/Ростов-на-Дону | integer |
| CLUSTER\_EKATERINBURG | clusterEkaterinburg | Сколько товаров доставлено в конкретные кластеры/Екатеринбург | integer |
| CLUSTER\_SAINT\_PETERSBURG | clusterSaintPetersburg | Сколько товаров доставлено в конкретные кластеры/Санкт-Петербург | integer |
| CLUSTER\_SAMARA | clusterSamara | Сколько товаров доставлено в конкретные кластеры/Самара | integer |

Ограничения по тарифному плану

The data upload period and the number of reports generated at the same time depend on your data plan:

- **Without subscription or the "Light" tariff** — data for the last 90 days is available, and 1 report can be generated at a time
- **The "Medium" tariff** — data for the last 400 days is available, and up to 10 reports can be generated simultaneously

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/sales-geography/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |

#### Body

application/json

```
{
  "businessId": 1,
  "dateFrom": "2025-08-22",
  "dateTo": "2025-09-22",
  "categoryIds": [
    0
  ],
  "offerIds": [
    "example"
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *dateFrom* | **Type**: string<date>  The beginning of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-08-22` |
| *dateTo* | **Type**: string<date>  End of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-09-22` |
| *categoryIds* | **Type**: integer[] | null  Category IDs.  *Min items:* `1`  *Max items:* `1000`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *offerIds* | **Type**: string[] | null  Product IDs.  *Min items:* `1`  *Max items:* `1000`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Report on key indicators

`POST https://api.partner.market.yandex.ru/v2/reports/key-indicators/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- promotion:read-only — [View promotion information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of a report on key indicators. [What kind of report is this](https://yandex.ru/support/marketplace/ru/analytics/key-metrics)

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Основные** (file **key\_indicators\_summary**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| PERIOD | period | Период | string |
| GMV | gmv | Выручка, ₽ | number |
| ORDERS\_DELIVERED | ordersDelivered | Доставленные заказы, шт. | integer |
| ORDERS\_AVG\_PRICE | ordersAvgPrice | Средний чек заказа, ₽ | number |
| TOTAL\_SUBSIDY | totalSubsidy | Все платежи за скидки, ₽ | number |
| SERVICES\_WITHOUT\_PROMOTION | servicesWithoutPromotion | Стоимость всех услуг Маркета без продвижения, ₽ | number |
| PROMOTION\_SERVICES | promotionServices | Стоимость услуг продвижения, ₽ | number |

Sheet **Выручка** (file **key\_indicators\_revenue**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| PERIOD | period | Период | string |
| GMV | gmv | Выручка, ₽ | number |
| TOTAL\_SUBSIDY | totalSubsidy | Все платежи за скидки, ₽ | number |
| YANDEX\_PLUS | yandexPlus | Платежи за скидки по баллам Яндекс Плюса, ₽ | number |
| SUBSIDY | subsidy | Платежи за скидки маркетплейса, ₽ | number |

Sheet **Показатели продаж** (file **key\_indicators\_sales**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| PERIOD | period | Период | string |
| SHOWS | shows | Показы товаров | integer |
| TO\_CART\_CONVERSION | toCartConversion | Конверсия добавления в корзину, % | number |
| TO\_ORDER\_CONVERSION | toOrderConversion | Конверсия из корзины в заказ, % | number |
| ORDERS\_DELIVERED | ordersDelivered | Доставленные заказы, шт. | integer |
| GMV | gmv | Выручка, ₽ | number |
| ORDERS\_AVG\_PRICE | ordersAvgPrice | Средний чек заказа, ₽ | number |
| ORDER\_ITEMS\_DELIVERED | orderItemsDelivered | Доставленные товары, шт | integer |
| ORDER\_ITEM\_AVG\_PRICE | orderItemAvgPrice | Средняя стоимость доставленного товара, ₽ | number |

Sheet **Расходы** (file **key\_indicators\_expenses**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| PERIOD | period | Период | string |
| SERVICES\_WITHOUT\_PROMOTION | servicesWithoutPromotion | Стоимость всех услуг Маркета без продвижения, ₽ | number |
| FEE | fee | Стоимость размещения товаров на витрине, ₽ | number |
| PAYMENT\_ACCEPTANCE\_AND\_TRANSFER | paymentAcceptanceAndTransfer | Приём и перевод платежа покупателя, ₽ | number |
| LOGISTIC\_SERVICES | logisticServices | Стоимость услуг логистики, ₽ | number |
| WAREHOUSE\_SERVICES | warehouseServices | Стоимость услуг склада, ₽ | number |
| PROMOTION\_SERVICES | promotionServices | Стоимость услуг продвижения, ₽ | number |
| BOOST | boost | Расходы на буст продаж, ₽ | number |
| PROMOTION\_WITH\_SHOWS | promotionWithShows | Расходы на продвижение с оплатой за показы, ₽ | number |
| LOYALTY\_PARTICIPATION\_FEE | loyaltyParticipationFee | Участие в программе лояльности и отзывы, ₽ | number |
| EXTENDED\_ACCESS\_PAYMENT | extendedAccessPayment | Расширенный доступ к сервисам Маркетплейса, ₽ | number |

Sheet **Все** (file **key\_indicators\_full**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| PERIOD | period | Период | string |
| SHOWS | shows | Показы товаров | integer |
| TO\_CART\_CONVERSION | toCartConversion | Конверсия добавления в корзину, % | number |
| TO\_ORDER\_CONVERSION | toOrderConversion | Конверсия из корзины в заказ, % | number |
| ORDERS\_DELIVERED | ordersDelivered | Доставленные заказы, шт. | integer |
| GMV | gmv | Выручка, ₽ | number |
| ORDERS\_AVG\_PRICE | ordersAvgPrice | Средний чек заказа, ₽ | number |
| ORDER\_ITEMS\_DELIVERED | orderItemsDelivered | Доставленные товары, шт | integer |
| ORDER\_ITEM\_AVG\_PRICE | orderItemAvgPrice | Средняя стоимость доставленного товара, ₽ | number |
| TOTAL\_SUBSIDY | totalSubsidy | Все платежи за скидки, ₽ | number |
| YANDEX\_PLUS | yandexPlus | Платежи за скидки по баллам Яндекс Плюса, ₽ | number |
| SUBSIDY | subsidy | Платежи за скидки маркетплейса, ₽ | number |
| SERVICES\_WITHOUT\_PROMOTION | servicesWithoutPromotion | Стоимость всех услуг Маркета без продвижения, ₽ | number |
| FEE | fee | Стоимость размещения товаров на витрине, ₽ | number |
| PAYMENT\_ACCEPTANCE\_AND\_TRANSFER | paymentAcceptanceAndTransfer | Приём и перевод платежа покупателя, ₽ | number |
| LOGISTIC\_SERVICES | logisticServices | Стоимость услуг логистики, ₽ | number |
| WAREHOUSE\_SERVICES | warehouseServices | Стоимость услуг склада, ₽ | number |
| PROMOTION\_SERVICES | promotionServices | Стоимость услуг продвижения, ₽ | number |
| BOOST | boost | Расходы на буст продаж, ₽ | number |
| PROMOTION\_WITH\_SHOWS | promotionWithShows | Расходы на продвижение с оплатой за показы, ₽ | number |
| LOYALTY\_PARTICIPATION\_FEE | loyaltyParticipationFee | Участие в программе лояльности и отзывы, ₽ | number |
| EXTENDED\_ACCESS\_PAYMENT | extendedAccessPayment | Расширенный доступ к сервисам Маркетплейса, ₽ | number |

Ограничения по тарифному плану

The data upload period and the number of reports generated at the same time depend on your data plan:

- **Without subscription or the "Light" tariff** — data for the last 90 days is available, and 1 report can be generated at a time
- **The "Medium" tariff** — data for the last 400 days is available, and up to 10 reports can be generated simultaneously

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/key-indicators/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |

#### Body

application/json

```
{
  "businessId": 1,
  "campaignId": 1,
  "detalizationLevel": "WEEK"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *detalizationLevel* | **Type**: string  For which period the details are needed:   - `WEEK` — by the week. - `MONTH` — by month.   *Enum:* `WEEK`, `MONTH` |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Competitive Position Report

`POST https://api.partner.market.yandex.ru/v2/reports/competitors-position/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- promotion:read-only — [View promotion information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of the "Competitive Position" report for the specified period. [What kind of report is this](https://yandex.ru/support2/marketplace/ru/analytics/competitors.html)

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Значение -1 в отчете

If in the CSV file in the column **POSITION** it is -1, there were no orders for items in the specified category on that day.

Explanation of the report columns:

Sheet **Конкурентная позиция** (file **competitors\_position**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DAY | day | День | string |
| SELLERS\_COUNT | sellersCount | Продавцов в категории | integer |
| POSITION | position | Ваша позиция | integer |
| TOTAL\_GMV | totalGmv | Общий оборот в категории, ₽ | number |
| GMV | gmv | Ваш оборот в категории, ₽ | number |
| AVG\_TOTAL\_GMV | avgTotalGmv | Средний оборот в категории, ₽ | number |
| SHARE | share | Ваша доля, % | number |
| AVG\_GMV\_OF\_TOP\_FIVE\_PERCENT\_SELLERS | avgGmvOfTopFivePercentSellers | Средний оборот 5% лидеров, ₽ | number |
| NEAREST\_COMPETITOR\_GMV | nearestCompetitorGmv | Оборот ближайшего конкурента, ₽ | number |

Ограничения по тарифному плану

The data upload period and the number of reports generated at the same time depend on your data plan:

- **Without subscription or the "Light" tariff** — data for the last 90 days is available, and 1 report can be generated at a time
- **The "Medium" tariff** — data for the last 400 days is available, and up to 10 reports can be generated simultaneously

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 10 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per 6 minutes |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/competitors-position/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |

#### Body

application/json

```
{
  "businessId": 1,
  "categoryId": 0,
  "dateFrom": "2025-08-22",
  "dateTo": "2025-09-22"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *categoryId* | **Type**: integer  The category ID. |
| *dateFrom* | **Type**: string<date>  The beginning of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-08-22` |
| *dateTo* | **Type**: string<date>  End of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-09-22` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Order Report

`POST https://api.partner.market.yandex.ru/v2/reports/united-orders/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- promotion:read-only — [View promotion information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of a report on orders for a specified period. [What kind of report is this](https://yandex.ru/support/marketplace/ru/accounting/transactions#get-report)

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Order and product transactions** (file **orders\_and\_offers\_transactions**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Information about orders/Order number | integer |
| PARTNER\_ORDER\_ID | partnerOrderId | Information about orders/Your order number | string |
| CREATION\_DATE | creationDate | Information about orders/Creation date | string |
| ORDER\_TYPE | orderType | Information about orders/Order type | string |
| SHOP\_SKU | shopSku | Information about orders/Your SKU | string |
| OFFER\_NAME | offerName | Information about orders/Product name | string |
| PARTNER\_PRICE\_FOR\_DELIVERY | partnerPriceForDelivery | Information about orders/Your price (per item) | number |
| BILLING\_PRICE | billingPrice | Information about orders/Sale price (per item) | number |
| COFINANCE\_TRESHOLD | cofinanceTreshold | Information about orders/Your price reduction threshold for participating in co-financing at the time of ordering (per item) | number |
| COFINANCE\_VALUE | cofinanceValue | Information about orders/Your discount if the product was co-financed (per item) | number |
| COFINANCE\_SUBSIDY | cofinanceSubsidy | Information about orders/Yandex Market discount if item was co-financed | number |
| MARKETPLACE\_SUBSIDY | marketplaceSubsidy | Information about orders/Other Yandex Market discounts (per item) | number |
| SPASIBO | spasibo | Information about orders/Payment in Sberbank bonuses (per item) | number |
| YANDEX\_PLUS | yandexPlus | Information about orders/Payment by Yandex Plus points (per item) | number |
| TRANSFERRED\_FOR\_DELIVERY | transferredForDelivery | Information about orders/Transferred for delivery | integer |
| DELIVERED\_OR\_RETURNED | deliveredOrReturned | Information about orders/Delivered or returned | integer |
| DELIVERY\_DATE | deliveryDate | Information about orders/Order delivery date | string |
| OFFER\_STATUS | offerStatus | Information about orders/Product status | string |
| STATUS\_CHANGED | statusChanged | Information about orders/Status changed | string |
| PAYMENT\_TYPE | paymentType | Information about orders/Payment method | string |
| SHIPMENT\_WAREHOUSE | shipmentWarehouse | Information about orders/Shipment warehouse | string |
| SHIPMENT\_DATE | shipmentDate | Information about orders/Shipping date | string |
| DELIVERY\_REGION | deliveryRegion | Information about orders/Delivery region | string |
| BUYER\_PAYMENT\_AMOUNT | buyerPaymentAmount | Buyer payment/Payment amount | number |
| BUYER\_PAYMENT\_BANK\_ORDER\_ID | buyerPaymentBankOrderId | Buyer payment/Payment order number | string |
| BUYER\_PAYMENT\_BANK\_ORDER\_DATE | buyerPaymentBankOrderDate | Buyer payment/Payment order date | string |
| BUYER\_PAYMENT\_ID | buyerPaymentId | Buyer payment/Payment ID | string |
| BUYER\_PAYMENT\_HANDLING\_TIME | buyerPaymentHandlingTime | Buyer payment/Payment register date | string |
| MARKETPLACE\_DISCOUNT\_PAYMENT\_AMOUNT | marketplaceDiscountPaymentAmount | Payment for a Yandex Market discount/Payment amount | number |
| MARKETPLACE\_DISCOUNT\_PAYMENT\_BANK\_ORDER\_ID | marketplaceDiscountPaymentBankOrderId | Payment for a Yandex Market discount/Payment order number | string |
| MARKETPLACE\_DISCOUNT\_PAYMENT\_BANK\_ORDER\_DATE | marketplaceDiscountPaymentBankOrderDate | Payment for a Yandex Market discount/Payment order date | string |
| MARKETPLACE\_DISCOUNT\_PAYMENT\_ID | marketplaceDiscountPaymentId | Payment for a Yandex Market discount/Payment ID | string |
| MARKETPLACE\_DISCOUNT\_PAYMENT\_HANDLING\_TIME | marketplaceDiscountPaymentHandlingTime | Payment for a Yandex Market discount/Payment register date | string |
| SPASIBO\_PAYMENT\_AMOUNT | spasiboPaymentAmount | Payment for the discount with SberSpasibo bonus points/Payment amount | number |
| SPASIBO\_PAYMENT\_BANK\_ORDER\_ID | spasiboPaymentBankOrderId | Payment for the discount with SberSpasibo bonus points/Payment order number | string |
| SPASIBO\_PAYMENT\_BANK\_ORDER\_DATE | spasiboPaymentBankOrderDate | Payment for the discount with SberSpasibo bonus points/Payment order date | string |
| SPASIBO\_PAYMENT\_ID | spasiboPaymentId | Payment for the discount with SberSpasibo bonus points/Payment ID | string |
| SPASIBO\_PAYMENT\_HANDLING\_TIME | spasiboPaymentHandlingTime | Payment for the discount with SberSpasibo bonus points/Payment register date | string |
| YANDEX\_PLUS\_PAYMENT\_AMOUNT | yandexPlusPaymentAmount | Payment for Yandex Plus discount/Payment amount | number |
| YANDEX\_PLUS\_PAYMENT\_BANK\_ORDER\_ID | yandexPlusPaymentBankOrderId | Payment for Yandex Plus discount/Payment order number | string |
| YANDEX\_PLUS\_PAYMENT\_BANK\_ORDER\_DATE | yandexPlusPaymentBankOrderDate | Payment for Yandex Plus discount/Payment order date | string |
| YANDEX\_PLUS\_PAYMENT\_ID | yandexPlusPaymentId | Payment for Yandex Plus discount/Payment ID | string |
| YANDEX\_PLUS\_PAYMENT\_HANDLING\_TIME | yandexPlusPaymentHandlingTime | Payment for Yandex Plus discount/Payment register date | string |
| REFUND\_BUYER\_PAYMENT\_AMOUNT | refundBuyerPaymentAmount | Refund of buyer payment/Refund amount | number |
| REFUND\_BUYER\_PAYMENT\_BANK\_ORDER\_ID | refundBuyerPaymentBankOrderId | Refund of buyer payment/Payment order number | string |
| REFUND\_BUYER\_PAYMENT\_BANK\_ORDER\_DATE | refundBuyerPaymentBankOrderDate | Refund of buyer payment/Payment order date | string |
| REFUND\_BUYER\_PAYMENT\_ID | refundBuyerPaymentId | Refund of buyer payment/Payment ID | string |
| REFUND\_BUYER\_PAYMENT\_HANDLING\_TIME | refundBuyerPaymentHandlingTime | Refund of buyer payment/Payment register date | string |
| REFUND\_MARKETPLACE\_DISCOUNT\_PAYMENT\_AMOUNT | refundMarketplaceDiscountPaymentAmount | Refund of payment for Yandex Market discount/Refund amount | number |
| REFUND\_MARKETPLACE\_DISCOUNT\_PAYMENT\_BANK\_ORDER\_ID | refundMarketplaceDiscountPaymentBankOrderId | Refund of payment for Yandex Market discount/Payment order number | string |
| REFUND\_MARKETPLACE\_DISCOUNT\_PAYMENT\_BANK\_ORDER\_DATE | refundMarketplaceDiscountPaymentBankOrderDate | Refund of payment for Yandex Market discount/Payment order date | string |
| REFUND\_MARKETPLACE\_DISCOUNT\_PAYMENT\_ID | refundMarketplaceDiscountPaymentId | Refund of payment for Yandex Market discount/Payment ID | string |
| REFUND\_MARKETPLACE\_DISCOUNT\_PAYMENT\_HANDLING\_TIME | refundMarketplaceDiscountPaymentHandlingTime | Refund of payment for Yandex Market discount/Payment register date | string |
| REFUND\_SPASIBO\_PAYMENT\_AMOUNT | refundSpasiboPaymentAmount | Refund of the payment for the discount with SberSpasibo bonus points/Refund amount | number |
| REFUND\_SPASIBO\_PAYMENT\_BANK\_ORDER\_ID | refundSpasiboPaymentBankOrderId | Refund of the payment for the discount with SberSpasibo bonus points/Payment order number | string |
| REFUND\_SPASIBO\_PAYMENT\_BANK\_ORDER\_DATE | refundSpasiboPaymentBankOrderDate | Refund of the payment for the discount with SberSpasibo bonus points/Payment order date | string |
| REFUND\_SPASIBO\_PAYMENT\_ID | refundSpasiboPaymentId | Refund of the payment for the discount with SberSpasibo bonus points/Payment ID | string |
| REFUND\_SPASIBO\_PAYMENT\_HANDLING\_TIME | refundSpasiboPaymentHandlingTime | Refund of the payment for the discount with SberSpasibo bonus points/Payment register date | string |
| REFUND\_YANDEX\_PLUS\_PAYMENT\_AMOUNT | refundYandexPlusPaymentAmount | Refund of payment for Yandex Plus discount/Refund amount | number |
| REFUND\_YANDEX\_PLUS\_PAYMENT\_BANK\_ORDER\_ID | refundYandexPlusPaymentBankOrderId | Refund of payment for Yandex Plus discount/Payment order number | string |
| REFUND\_YANDEX\_PLUS\_PAYMENT\_BANK\_ORDER\_DATE | refundYandexPlusPaymentBankOrderDate | Refund of payment for Yandex Plus discount/Payment order date | string |
| REFUND\_YANDEX\_PLUS\_PAYMENT\_ID | refundYandexPlusPaymentId | Refund of payment for Yandex Plus discount/Payment ID | string |
| REFUND\_YANDEX\_PLUS\_PAYMENT\_HANDLING\_TIME | refundYandexPlusPaymentHandlingTime | Refund of payment for Yandex Plus discount/Payment register date | string |
| DEFECT\_REFUND\_PAYMENT\_AMOUNT | defectRefundPaymentAmount | Reimbursement of expenses to the buyer if products of substandard quality are returned/Amount withheld | number |
| DEFECT\_REFUND\_PAYMENT\_BANK\_ORDER\_ID | defectRefundPaymentBankOrderId | Reimbursement of expenses to the buyer if products of substandard quality are returned/Payment order number | string |
| DEFECT\_REFUND\_PAYMENT\_BANK\_ORDER\_DATE | defectRefundPaymentBankOrderDate | Reimbursement of expenses to the buyer if products of substandard quality are returned/Payment order date | string |
| DEFECT\_REFUND\_PAYMENT\_ID | defectRefundPaymentId | Reimbursement of expenses to the buyer if products of substandard quality are returned/Payment ID | string |
| DEFECT\_REFUND\_PAYMENT\_HANDLING\_TIME | defectRefundPaymentHandlingTime | Reimbursement of expenses to the buyer if products of substandard quality are returned/Payment register date | string |
| NETTING\_AMOUNT | nettingAmount | Points for Market discounts and Yandex Plus discounts/Bonuses amount | number |
| NETTING\_TRANSACTION\_STATUS | nettingTransactionStatus | Points for Market discounts and Yandex Plus discounts/Status (for reference) | string |

Sheet **Order services and margin** (file **services\_and\_orders\_margin**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Information about orders/Order number | integer |
| PARTNER\_ORDER\_ID | partnerOrderId | Information about orders/Your order number | string |
| ORDER\_STATUS | orderStatus | Information about orders/Order status | string |
| CREATION\_DATE | creationDate | Information about orders/Creation date | string |
| ORDER\_TYPE | orderType | Information about orders/Order type | string |
| SUMMARY\_COMMISSION | summaryCommission | Information about funds/All Yandex Market services for orders | number |
| SUM\_BILLING\_PRICE\_OF\_ITEMS | sumBillingPriceOfItems | Information about funds/Sale price (per item) | number |
| INCOME\_WITHOUT\_SERVICES | incomeWithoutServices | Information about funds/Revenue after deducting Yandex Market services | number |
| BUYER\_PAYMENT | buyerPayment | Information about funds/Buyer payment, excluding Yandex Market discounts and Plus points | number |
| BUYER\_PAYMENT\_STATUS | buyerPaymentStatus | Information about funds/Buyer payment status | string |
| BANK\_ORDER\_ID | bankOrderId | Information about funds/Payment order number | string |
| SALE\_COMMISSION | saleCommission | Service information/Product placement on the showcase | number |
| WAREHOUSE\_PROCESSING | warehouseProcessing | Service information/Warehouse processing | number |
| LOYALTY\_PROGRAM | loyaltyProgram | Service information/Loyalty program and reviews | number |
| BOOST | boost | Service information/Sales boosts | number |
| INSTALLMENT | installment | Service information/Installment plan | number |
| BUYER\_DELIVERY | buyerDelivery | Service information/Delivery to buyer | number |
| CROSSREGIONAL\_DELIVERY | crossregionalDelivery | Service information/Delivery (average mile) | number |
| BUYER\_EXPRESS\_DELIVERY | buyerExpressDelivery | Service information/Express delivery | number |
| CROSSBORDER\_DELIVERY | crossborderDelivery | Service information/Delivery from abroad | number |
| BUYER\_PAYMENT\_ACCEPT | buyerPaymentAccept | Service information/Acceptance of buyer payment | number |
| BUYER\_PAYMENT\_TRANSFER | buyerPaymentTransfer | Service information/Transfer of buyer payment | number |
| ORDER\_INTAKE | orderIntake | Service information/Order pickup arrangement | number |
| ORDER\_PROCESSING | orderProcessing | Service information/Order processing in SC or pvz | number |
| FF\_WITHDRAW | ffWithdraw | Service information/Export from a warehouse, SC, pvz | number |
| RESUPPLY\_HANDLING | resupplyHandling | Service information/Storage of unpurchased goods and returns | number |
| RETURN\_RESUPPLY | returnResupply | Service information/Processing orders in stock | number |
| EXPROPRIATION\_RESALE | expropriationResale | Service information/Expropriated goods sale commission | number |

Sheet **Orders with smart pricing** (file **services\_with\_decoupling**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Information about orders/Order number | integer |
| SHOP\_ORDER\_ID | shopOrderId | Information about orders/Your order number | string |
| ORDER\_STATUS | orderStatus | Information about orders/Order status | string |
| CREATION\_DATE | creationDate | Information about orders/Creation date | string |
| ORDER\_TYPE | orderType | Information about orders/Order type | string |
| SHOP\_SKU | shopSku | Information about orders/Your SKU | string |
| OFFER\_NAME | offerName | Information about orders/Product name | string |
| COUNT | count | Information about orders/Quantity | integer |
| SHOP\_PRICE | shopPrice | Information about funds/Your price (per item) | number |
| SELLING\_PRICE | sellingPrice | Information about funds/Sale price (per item) | number |
| BUYER\_PAYMENT | buyerPayment | Information about funds/Buyer payment, excluding Yandex Market discounts and Plus points | number |
| EXTRA\_INCOME | extraIncome | Information about funds/Difference between your price and sale price | number |
| SUMMARY\_COMMISSION | summaryCommission | Information about funds/All Yandex Market services for orders | number |
| INCOME\_WITHOUT\_SERVICES | incomeWithoutServices | Information about funds/Revenue after deducting Yandex Market services | number |
| EXTRA\_DECOUPLING\_MARGIN | extraDecouplingMargin | Information about funds/Additional turnover from smart offer | number |
| NET\_DECOUPLING\_GAIN | netDecouplingGain | Information about funds/Additional revenue from smart offer | number |
| SALE\_COMMISSION | saleCommission | Service information/Product placement on the showcase | number |
| EXTRA\_DECOUPLING\_SALE\_COMMISSION | extraDecouplingSaleCommission | Service information/Smart offer (additional rate for placement) | number |
| WAREHOUSE\_HANDLING | warehouseHandling | Service information/Warehouse processing | number |
| LOYALTY\_PROGRAM | loyaltyProgram | Service information/Loyalty program and reviews | number |
| BOOST | boost | Service information/Sales boosts | number |
| INSTALLMENT | installment | Service information/Installment plan | number |
| DELIVERY | delivery | Service information/Delivery to buyer | number |
| EXPRESS\_DELIVERY | expressDelivery | Service information/Express delivery | number |
| PAYMENT\_ACCEPTING | paymentAccepting | Service information/Acceptance of buyer payment | number |
| PAYMENT\_TRANSFER | paymentTransfer | Service information/Transfer of buyer payment | number |
| ORDER\_PROCESSING | orderProcessing | Service information/Order processing in SC or pvz | number |
| RESUPPLY\_STORAGE | resupplyStorage | Service information/Storage of unpurchased goods and returns | number |
| RESUPPLY\_RETURN | resupplyReturn | Service information/Processing orders in stock | number |
| ORDER\_INTAKE | orderIntake | Service information/Order pickup arrangement | number |

Ограничения по тарифному плану

The data upload period and the number of reports generated at the same time depend on your data plan:

- **Without subscription or the "Light" tariff** — data for the last 90 days is available, and 1 report can be generated at a time
- **The "Medium" tariff** — Up to 10 reports can be generated simultaneously.

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/united-orders/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |
| *language* | **Type**: string  The language of the report or document. Language of the report:   - `RU` — Russian language. - `EN` — English language.   *Enum:* `RU`, `EN` |

#### Body

application/json

```
{
  "businessId": 1,
  "dateFrom": "2025-08-22",
  "dateTo": "2025-01-01",
  "campaignIds": [
    1
  ],
  "promoId": "example"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *dateFrom* | **Type**: string<date>  The beginning of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-08-22` |
| *dateTo* | **Type**: string<date>  End of the period, inclusive. Maximum period — 1 year.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` |
| *campaignIds* | **Type**: integer[] | null  The list of campaign IDs of those stores that are needed in the report.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   1 ] ``` |
| *promoId* | **Type**: string  The ID of the promotion that the products from are needed in the report.  *Example:* `example` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Report on non-purchases and refunds

`POST https://api.partner.market.yandex.ru/v2/reports/united-returns/generate`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of a summary report on non-purchases and refunds for a specified period. [What kind of report is this](https://yandex.ru/support/marketplace/ru/orders/returns/logistic#rejected-orders)

The report contains information about non-purchases and refunds for the specified period, as well as those that are ready to be issued.

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Ready to be issued** (file **returns\_ready\_for\_pickup**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Information about orders/Order or shipment number | integer |
| PARTNER\_ORDER\_ID | partnerOrderId | Information about orders/Your order number | string |
| PLACEMENT\_DATE | placementDate | Information about orders/The date of the order | string |
| SHOP\_SKU | shopSku | Information about orders/Your SKU | string |
| PRODUCT\_NAME | productName | Information about orders/Product name | string |
| COUNT | count | Information about orders/Quantity, pcs. | integer |
| PRICE | price | Information about orders/Your price, pcs. | number |
| MARKETPLACE\_DISCOUNT | marketplaceDiscount | Information about orders/Marketplace discount, pcs. | number |
| SPASIBO\_DISCOUNT | spasiboDiscount | Information about orders/Payment with Sberbank bonuses, pcs. | number |
| YANDEX\_PLUS\_DISCOUNT | yandexPlusDiscount | Information about orders/Payment with Yandex Plus points | number |
| DELIVERY\_SERVICE | deliveryService | Information about orders/Product delivery service | string |
| TYPE | type | Information about refunds or non-purchases/Type | string |
| RETURN\_NUMBER | returnNumber | Information about refunds or non-purchases/Return Number | integer |
| STATUS | status | Information about refunds or non-purchases/Status | string |
| BOX\_BARCODES | boxBarcodes | Information about refunds or non-purchases/Barcode boxes | string |
| DATE\_OF\_RETURN\_CREATION | dateOfReturnCreation | Information about refunds or non-purchases/Date of return or unpurchased | string |
| DATE\_READY\_FOR\_ISSUANCE | dateReadyForIssuance | Information about refunds or non-purchases/Date of readiness for issuance | string |
| CHARGEABLE\_STORAGE\_DAYS\_NUMBER | chargeableStorageDaysNumber | Information about refunds or non-purchases/How many days is it stored for a fee | integer |
| DAYS\_BEFORE\_RECYCLING\_QUEUE | daysBeforeRecyclingQueue | Information about refunds or non-purchases/Count days before being queued for disposal | integer |
| DISPOSAL\_TRANSFER\_DATE | disposalTransferDate | Information about refunds or non-purchases/Date of transfer to disposal | string |
| DISPENSING\_PLACE | dispensingPlace | Information about refunds or non-purchases/Place of issue | string |

Sheet **Refunds & noransom** (file **returns\_for\_selected\_range**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Information about orders/Order or shipment number | integer |
| PARTNER\_ORDER\_ID | partnerOrderId | Information about orders/Your order number | string |
| PLACEMENT\_DATE | placementDate | Information about orders/The date of the order | string |
| SHOP\_SKU | shopSku | Information about orders/Your SKU | string |
| PRODUCT\_NAME | productName | Information about orders/Product name | string |
| PRICE | price | Information about orders/Your price, pcs. | number |
| MARKETPLACE\_DISCOUNT | marketplaceDiscount | Information about orders/Marketplace discount, pcs. | number |
| SPASIBO\_DISCOUNT | spasiboDiscount | Information about orders/Payment with Sberbank bonuses, pcs. | number |
| YANDEX\_PLUS\_DISCOUNT | yandexPlusDiscount | Information about orders/Payment with Yandex Plus points | number |
| DELIVERY\_SERVICE | deliveryService | Information about orders/Product delivery service | string |
| TYPE | type | Information about refunds or non-purchases/Type | string |
| COUNT | count | Information about refunds or non-purchases/Quantity, pcs. | integer |
| COUNT\_OF\_FIT | countOfFit | Information about refunds or non-purchases/The number of suitable ones, pcs. | integer |
| RETURN\_NUMBER | returnNumber | Information about refunds or non-purchases/Return Number | integer |
| STATUS | status | Information about refunds or non-purchases/Status | string |
| BOX\_BARCODES | boxBarcodes | Information about refunds or non-purchases/Barcode boxes | string |
| DATE\_OF\_RETURN\_CREATION | dateOfReturnCreation | Information about refunds or non-purchases/Date of return or unpurchased | string |
| DATE\_READY\_FOR\_ISSUANCE | dateReadyForIssuance | Information about refunds or non-purchases/Date of readiness for issuance | string |
| CHARGEABLE\_STORAGE\_DAYS\_NUMBER | chargeableStorageDaysNumber | Information about refunds or non-purchases/How many days is it stored for a fee | integer |
| DAYS\_BEFORE\_RECYCLING\_QUEUE | daysBeforeRecyclingQueue | Information about refunds or non-purchases/Count days before being queued for disposal | integer |
| DISPOSAL\_TRANSFER\_DATE | disposalTransferDate | Information about refunds or non-purchases/Date of transfer to disposal | string |
| DISPENSING\_PLACE | dispensingPlace | Information about refunds or non-purchases/Place of issue | string |
| RETURN\_PICKED\_DATE | returnPickedDate | Information about refunds or non-purchases/Date of issue to you or return to sale | string |
| RETURN\_LOST\_DATE | returnLostDate | Information about refunds or non-purchases/Date of loss | string |
| RETURN\_REASON | returnReason | Information about refunds or non-purchases/The reason for the refund | string |
| BUYER\_COMMENT | buyerComment | Information about refunds or non-purchases/Buyer's comment | string |

Ограничения по тарифному плану

The data upload period and the number of reports generated at the same time depend on your data plan:

- **Without subscription or the "Light" tariff** — data for the last 90 days is available, and 1 report can be generated at a time
- **The "Medium" tariff** — Up to 10 reports can be generated simultaneously.

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/united-returns/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |

#### Body

application/json

```
{
  "businessId": 1,
  "dateFrom": "2025-08-22",
  "dateTo": "2025-09-22",
  "campaignIds": [
    1
  ],
  "returnType": "UNREDEEMED",
  "returnStatusTypes": [
    "CREATED"
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *dateFrom* | **Type**: string<date>  The beginning of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-08-22` |
| *dateTo* | **Type**: string<date>  End of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-09-22` |
| *campaignIds* | **Type**: integer[] | null  The list of campaign IDs of those stores that are needed in the report.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   1 ] ``` |
| *returnStatusTypes* | **Type**: string[] | null  Refund transfer statuses that are needed in the report.  If you do not specify them, information on all refunds will be returned.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "CREATED" ] ``` |
| *returnType* | **Type**: string  Type of filtration:   - `UNREDEEMED` — non-purchases. - `RETURN` — refunds.   If you do not specify it, the response will include both non-purchases and refunds.  *Enum:* `UNREDEEMED`, `RETURN` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Warehouse balance report

`POST https://api.partner.market.yandex.ru/v2/reports/stocks-on-warehouses/generate`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- offers-and-cards-management:read-only — [View products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of a report on inventory balances. [What kind of report is this](https://yandex.ru/support/marketplace/ru/storage/logistics#remains-history)

**What information will be returned:**

- For models FBY and LaaS, if you specify `campaignId`, — about the leftovers in the Market warehouses.
- For other models, if you specify `campaignId`, — about the leftovers in the store's corresponding warehouse.
- For other models, if you specify `businessId`, — about the leftovers in all store warehouses in the cabinet, except FBY and LaaS. Use a filter `campaignIds` to specify specific stores.

⚠️ Do not transmit at the same time `campaignId` and `businessId`.

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Остатки на складе** (file **stocks\_on\_warehouses**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| SHOP\_SKU | shopSku | SSKU | string |
| ARTICLE | article | Ваш SKU | string |
| MARKET\_SKU | marketSku | SKU на Яндексе | integer |
| PRODUCT\_NAME | productName | Название товара | string |
| VALID | valid | Годный | integer |
| RESERVED | reserved | Резерв | integer |
| AVAILABLE\_FOR\_ORDER | availableForOrder | Доступно для заказа | integer |
| QUARANTINE | quarantine | Карантин | integer |
| UTILIZATION | utilization | Передан на утилизацию | integer |
| DEFECT | defect | Брак | integer |
| EXPIRED | expired | Просрочен | integer |
| LENGTH | length | Длина, см | integer |
| WIDTH | width | Ширина, см | integer |
| HEIGHT | height | Высота, см | integer |
| WEIGHT | weight | Вес, кг | number |
| WAREHOUSE | warehouse | Склад | string |
| SELLING\_STATUS | sellingStatus | Статус продаж | string |
| RECOMMENDATIONS | recommendations | Рекомендации | string |
| TURNOVER | turnover | Оборачиваемость за \d{2}.\d{2}.\d{2}-\d{2}.\d{2}.\d | string |

Explanation of the report columns:

Sheet **Список товаров** (file **mass\_shared\_stocks**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| ERRORS | errors | Критичные ошибки | string |
| WARNINGS | warnings | Некритичные ошибки | string |
| SHOP\_SKU | shopSku | Ваш SKU \* | string |
| PRODUCT\_NAME | productName | Название товара | string |
| COUNT | count | Доступное количество товара \* | integer |

Explanation of the report columns:

Sheet **Остатки на складах** (file **stocks\_business**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| ERRORS | errors | Критичные ошибки | string |
| SHOP\_SKU | shopSku | Ваш SKU \* | string |
| PRODUCT\_NAME | productName | Название товара | string |
| PLACEMENT\_TYPE | placementType | Модель работы | string |
| WAREHOUSE\_AND\_SHOP | warehouseAndShop | Склад \* | string |
| COUNT | count | Доступно для заказа \* | integer |
| RESERVE | reserve | Резерв | integer |
| PRICE | price | Цена | string |
| STATUS | status | Статус | string |
| COMMENT | comment | Примечание | string |

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/stocks-on-warehouses/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |

#### Body

application/json

```
{
  "campaignId": 1,
  "businessId": 1,
  "warehouseIds": [
    0
  ],
  "reportDate": "2025-01-01",
  "categoryIds": [
    0
  ],
  "hasStocks": true,
  "campaignIds": [
    1
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *campaignIds* | **Type**: integer[] | null  Filter by stores for the cabinet report (except models FBY and LaaS).  Transmit along with `businessId`.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   1 ] ``` |
| *categoryIds* | **Type**: integer[] | null  Filter by category on the Market (except models FBY and LaaS).  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *hasStocks* | **Type**: boolean  Filter by presence of leftovers (except models FBY and LaaS). |
| *reportDate* | **Type**: string<date>  Filter by date (for models FBY and LaaS). The report will include data for **the previous one** Good afternoon.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` |
| *warehouseIds* | **Type**: integer[] | null  Filter by warehouse IDs (models only FBY and LaaS). To find out the ID, use the request [GET v2/warehouses](https://yandex.ru/dev/market/partner-api/doc/en/reference/warehouses/getFulfillmentWarehouses).  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   0 ] ``` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## The Prices Report

`POST https://api.partner.market.yandex.ru/v2/reports/goods-prices/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- pricing:read-only — [View prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing_read-only)
- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- promotion:read-only — [View promotion information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of the "Prices" report.

**What information will be returned:**

- if you pass `businessId` — at the same cabinet prices;
- if The store prices are included and specify `campaignId` — according to the prices in the corresponding store.

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Список товаров** (file **business\_prices**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| ERRORS | errors | Критичные ошибки | string |
| WARNINGS | warnings | Некритичные ошибки | string |
| OFFER\_ID | offerId | Ваш SKU | string |
| OFFER\_NAME | offerName | Название товара | string |
| BASIC\_PRICE | basicPrice | Цена | integer |
| BASIC\_DISCOUNT\_BASE | basicDiscountBase | Зачёркнутая цена | integer |
| CURRENCY | currency | Валюта | string |
| MINIMUM\_FOR\_BESTSELLER | minimumForBestseller | Минимум для акции | integer |
| COST\_PRICE | costPrice | Себестоимость | integer |
| ADDITIONAL\_EXPENSES | additionalExpenses | Дополнительные расходы | integer |
| ON\_DISPLAY | onDisplay | На витрине | string |
| PRICE\_GREEN\_THRESHOLD | priceGreenThreshold | Порог для выгодной цены | integer |
| PRICE\_RED\_THRESHOLD | priceRedThreshold | Порог для умеренно привлекательной цены | integer |
| MINIMUM\_PRICE\_ON\_MARKETPLACES | minimumPriceOnMarketplaces | Минимальная на рынке | integer |
| MARKETPLACE\_WITH\_BEST\_PRICE\_WITHOUT\_MARKET | marketplaceWithBestPriceWithoutMarket | Площадка с лучшей ценой (без учёта Маркета) | string |
| PRICE\_VALUE\_OUTSIDE\_MARKET | priceValueOutsideMarket | Цена на этой площадке | integer |
| SHOP\_WITH\_BEST\_PRICE\_ON\_MARKET | shopWithBestPriceOnMarket | Магазин с лучшей ценой на Маркете | string |
| PRICE\_VALUE\_ON\_MARKET | priceValueOnMarket | Цена в этом магазине | integer |

Explanation of the report columns:

Sheet **Список товаров** (file **shop\_prices**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| ERRORS | errors | Критичные ошибки | string |
| WARNINGS | warnings | Некритичные ошибки | string |
| OFFER\_ID | offerId | Ваш SKU | string |
| OFFER\_NAME | offerName | Название товара | string |
| SHOP\_PRICE | shopPrice | Цена в магазине | integer |
| SHOP\_DISCOUNT\_BASE | shopDiscountBase | Зачёркнутая цена в магазине | integer |
| CURRENCY | currency | Валюта | string |
| VAT | vat | НДС | string |
| HIDE\_FROM\_DISPLAY | hideFromDisplay | Скрыть с витрины | string |
| BASIC\_PRICE | basicPrice | Цена | integer |
| BASIC\_DISCOUNT\_BASE | basicDiscountBase | Зачёркнутая цена | integer |
| ON\_DISPLAY | onDisplay | На витрине | string |
| PRICE\_GREEN\_THRESHOLD | priceGreenThreshold | Порог для выгодной цены | integer |
| PRICE\_RED\_THRESHOLD | priceRedThreshold | Порог для умеренно привлекательной цены | integer |
| MINIMUM\_PRICE\_ON\_MARKETPLACES | minimumPriceOnMarketplaces | Минимальная на рынке | integer |
| MARKETPLACE\_WITH\_BEST\_PRICE\_WITHOUT\_MARKET | marketplaceWithBestPriceWithoutMarket | Площадка с лучшей ценой (без учёта Маркета) | string |
| PRICE\_VALUE\_OUTSIDE\_MARKET | priceValueOutsideMarket | Цена на этой площадке | integer |
| SHOP\_WITH\_BEST\_PRICE\_ON\_MARKET | shopWithBestPriceOnMarket | Магазин с лучшей ценой на Маркете | string |
| PRICE\_VALUE\_ON\_MARKET | priceValueOnMarket | Цена в этом магазине | integer |

Ограничения по тарифному плану

The number of reports generated at the same time depends on your data plan:

- **Without subscription or the "Light" tariff** — 1 report can be generated at a time.
- **The "Medium" tariff** — Up to 10 reports can be generated simultaneously.

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/goods-prices/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |

#### Body

application/json

```
{
  "businessId": 1,
  "categoryIds": [
    0
  ],
  "campaignId": 1
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *categoryIds* | **Type**: integer[] | null  Filter by category on the Market.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   0 ] ``` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Product Reviews Report

`POST https://api.partner.market.yandex.ru/v2/reports/goods-feedback/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of a report on product reviews. [What kind of report is this](https://yandex.ru/support/marketplace/ru/marketing/plus-reviews#stat)

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Товары на витрине** (file **paid\_opinion\_models**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| SKU | sku | SKU | string |
| PRODUCT\_NAME | productName | Товар | string |
| RATING | rating | Рейтинг товара | number |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| CAMPAIGN\_STATUS | campaignStatus | Статус | string |
| MAX\_CHARGE | maxCharge | Баллы | integer |
| CURRENT\_OPINION\_COUNT | currentOpinionCount | Количество отзывов | integer |
| TARGET\_COUNT | targetCount | Цель | integer |
| PAID\_OPINIONS\_COLLECTED | paidOpinionsCollected | Платные отзывы | integer |
| MODEL\_ID | modelId | Идентификатор модели | integer |
| PRODUCT\_LINK | productLink | Ссылка на Маркет | string |

Ограничения по тарифному плану

The number of reports generated at the same time depends on your data plan:

- **Without subscription or the "Light" tariff** — 1 report can be generated at a time.
- **The "Medium" tariff** — Up to 10 reports can be generated simultaneously.

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 10 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per 6 minutes |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/goods-feedback/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |

#### Body

application/json

```
{
  "businessId": 1
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Turnover Report

`POST https://api.partner.market.yandex.ru/v2/reports/goods-turnover/generate`

**The method is available for the [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby) model.**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- offers-and-cards-management:read-only — [View products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of the turnover report for the specified date. [What kind of report is this](https://yandex.ru/support/marketplace/ru/storage/logistics#turnover)

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Все категории** (file **turnover**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| WAREHOUSE\_NAME | warehouseName | Склад Маркета | string |
| MACROREGION\_NAME | macroregionName | Кластер | string |
| CATEGORY | category | Категория | string |
| SHOP\_SKU | shopSku | Ваш SKU | string |
| MARKET\_SKU | marketSku | SKU на Маркете | integer |
| OFFER\_NAME | offerName | Название товара | string |
| LENGTH | length | Длина, мм | integer |
| WIDTH | width | Ширина, мм | integer |
| HEIGHT | height | Высота, мм | integer |
| VOLUME | volume | Объём, л | number |
| TURNOVER | turnover | Оборачиваемость | string |
| MARKET\_RECOMMENDATION | marketRecommendation | Рекомендация Маркета | string |
| AVG\_SOLD\_VOLUME | avgSoldVolume | Среднесуточный объём проданных товаров, л | number |
| AVG\_SOLD\_ITEMS | avgSoldItems | Среднесуточное количество проданных товаров, шт. | number |
| AVG\_SOLD\_VOLUME\_ON\_STOCK | avgSoldVolumeOnStock | Среднесуточный объём товаров на складе, л | number |
| ITEMS\_ON\_STOCK | itemsOnStock | Остаток на последний день периода, шт. | integer |
| AMOUNT | amount | Стоимость платного хранения.\* | number |

Sheet **Льготное хранение** (file **preferential\_categories\_turnover**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| WAREHOUSE\_NAME | warehouseName | Склад Маркета | string |
| MACROREGION\_NAME | macroregionName | Кластер | string |
| CATEGORY | category | Категория | string |
| SHOP\_SKU | shopSku | Ваш SKU | string |
| MARKET\_SKU | marketSku | SKU на Маркете | integer |
| OFFER\_NAME | offerName | Название товара | string |
| LENGTH | length | Длина, мм | integer |
| WIDTH | width | Ширина, мм | integer |
| HEIGHT | height | Высота, мм | integer |
| VOLUME | volume | Объём, л | number |
| TURNOVER | turnover | Оборачиваемость | number |
| MARKET\_RECOMMENDATION | marketRecommendation | Рекомендация Маркета | string |
| AVG\_SOLD\_VOLUME | avgSoldVolume | Среднесуточный объём проданных товаров, л | number |
| AVG\_SOLD\_ITEMS | avgSoldItems | Среднесуточное количество проданных товаров, шт. | number |
| AVG\_SOLD\_VOLUME\_ON\_STOCK | avgSoldVolumeOnStock | Среднесуточный объём товаров на складе, л | number |
| ITEMS\_ON\_STOCK | itemsOnStock | Остаток на последний день периода, шт. | integer |
| AMOUNT | amount | Стоимость платного хранения.\* | number |

Ограничения по тарифному плану

The data upload period and the number of reports generated at the same time depend on your data plan:

- **Without subscription or the "Light" tariff** — data for the last 90 days is available, and 1 report can be generated at a time
- **The "Medium" tariff** — Up to 10 reports can be generated simultaneously.

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/goods-turnover/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |

#### Body

application/json

```
{
  "campaignId": 1,
  "date": "2025-01-01"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *date* | **Type**: string<date>  The date for which the turnover needs to be calculated. If the parameter is omitted, the current date is used.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Report on the movement of goods

`POST https://api.partner.market.yandex.ru/v2/reports/goods-movement/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby) and [LaaS](https://yandex.ru/dev/market/partner-api/doc/en/overview/laas).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- offers-and-cards-management:read-only — [View products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of a report on the movement of goods. [What kind of report is this](https://yandex.ru/support/marketplace/analytics/reports-fby-fbs.html#flow)

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Отчет по движению товаров** (file **movement\_by\_sku**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| SHOP\_SKU | shopSku | SKU | string |
| SKU\_NAME | skuName | Название товара | string |
| SHIPMENTS\_INCOME | shipmentsIncome | Поставки | integer |
| RETURNS\_INCOME | returnsIncome | Возвраты | integer |
| INVENTORY\_SURPLUS | inventorySurplus | Излишки при инвентаризации | integer |
| ORDERS\_OUTCOME | ordersOutcome | Заказы | integer |
| WAREHOUSE\_WITHDRAWAL | warehouseWithdrawal | Вывоз со склада | integer |
| RECYCLING | recycling | Утилизация | integer |
| INVENTORY\_SHORTAGE | inventoryShortage | Недостача при инвентаризации | integer |
| WAREHOUSE\_NAME | warehouseName | Склад | string |

Sheet **Отчет по движению товара** (file **movement\_by\_type**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| MOVEMENT\_TYPE | movementType | Cобытие | string |
| MOVEMENT\_NUMBER | movementNumber | Номер документа | integer |
| ORDER\_ID | orderId | Номер заказа | integer |
| DATE | date | Дата | string |
| INCOME | income | Поступило | integer |
| OUTCOME | outcome | Выбыло | integer |
| WAREHOUSE\_NAME | warehouseName | Склад | string |

Ограничения по тарифному плану

The data upload period and the number of reports generated at the same time depend on your data plan:

- **Without subscription or the "Light" tariff** — data for the last 90 days is available, and 1 report can be generated at a time
- **The "Medium" tariff** — Up to 10 reports can be generated simultaneously.

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/goods-movement/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |

#### Body

application/json

```
{
  "campaignId": 1,
  "dateFrom": "2025-08-22",
  "dateTo": "2025-09-22",
  "shopSku": "example"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *dateFrom* | **Type**: string<date>  The beginning of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-08-22` |
| *dateTo* | **Type**: string<date>  End of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-09-22` |
| *shopSku* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Jewelry Order Report

`POST https://api.partner.market.yandex.ru/v2/reports/jewelry-fiscal/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- inventory-and-order-processing — [Order processing and inventory](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing)
- inventory-and-order-processing:read-only — [View order information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/inventory-and-order-processing_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts generating a report on jewelry orders.

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Отчет** (file **orders\_jewelry\_fiscal\_report**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| ORDER\_ID | orderId | Номер | integer |
| ORDER\_STATUS | orderStatus | Статус | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Время создания | string |
| OFFER\_ID | offerId | Идентификатор товара | string |
| OFFER\_NAME | offerName | Имя товара | string |
| BUYER\_PRICE | buyerPrice | Цена товара (руб) | integer |
| UIN | uin | УИН | string |
| FISCAL\_DEVICE\_ID | fiscalDeviceId | Номер накопителя | string |
| FISCAL\_DOCUMENT\_ID | fiscalDocumentId | Номер документа | integer |
| FISCAL\_DOCUMENT\_DATE | fiscalDocumentDate | Дата документа | string |
| SHIFT\_NUMBER | shiftNumber | Номер смены | string |

Ограничения по тарифному плану

The data upload period and the number of reports generated at the same time depend on your data plan:

- **Without subscription or the "Light" tariff** — data for the last 90 days is available, and 1 report can be generated at a time
- **The "Medium" tariff** — Up to 10 reports can be generated simultaneously.

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/jewelry-fiscal/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |

#### Body

application/json

```
{
  "campaignId": 1,
  "dateFrom": "2025-08-22",
  "dateTo": "2025-09-22"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *dateFrom* | **Type**: string<date>  The beginning of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-08-22` |
| *dateTo* | **Type**: string<date>  End of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-09-22` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Implementation Report

`POST https://api.partner.market.yandex.ru/v2/reports/goods-realization/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of the implementation report for the specified period. [What kind of report is this](https://yandex.ru/support/marketplace/ru/accounting/transactions#sales-report)

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Items handed over for delivery** (file **transferred\_to\_delivery**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| ORDER\_ID | orderId | Orders/Order number | integer |
| YOUR\_ORDER\_ID | yourOrderId | Orders/Your order number | string |
| ORDER\_TYPE | orderType | Orders/Order type | string |
| OFFER\_NAME | offerName | Orders/Product name | string |
| YOUR\_SKU | yourSku | Orders/Your SKU | string |
| SHOP\_SKU | shopSku | Orders/$ | string |
| TRANSFERRED\_TO\_DELIVERY\_COUNT | transferredToDeliveryCount | Orders/Number transferred for delivery, items | integer |
| ORDER\_CREATION\_DATE | orderCreationDate | Orders/Order creation date | string |
| TRANSFERRED\_TO\_DELIVERY\_DATE | transferredToDeliveryDate | Orders/Date goods were handed over for delivery | string |
| DELIVERY\_DATE | deliveryDate | Orders/Product delivery date | string |
| PAYMENT\_TYPE | paymentType | Orders/Payment method | string |
| VAT | vat | Orders/VAT rate | string |
| PRICE\_WITH\_VAT\_AND\_NO\_DISCOUNT | priceWithVatAndNoDiscount | Orders/The price includes VAT without discounts per piece. | number |
| SHOP\_MARKETPLACE\_DISCOUNT | shopMarketplaceDiscount | Orders/Your discount on the marketplace promotion is 1 pc. | number |
| SPASIBO\_DISCOUNT | spasiboDiscount | Orders/Your discount on Savings bonuses is only (per piece) for 1 piece. | number |
| YANDEX\_PLUS\_DISCOUNT | yandexPlusDiscount | Orders/Your discount on Yandex points.Advantages per 1 pc . | number |
| PRICE\_WITH\_VAT\_AND\_ALL\_DISCOUNTS | priceWithVatAndAllDiscounts | Orders/Price with VAT, including all discounts per piece. | number |
| TRANSFERRED\_TO\_DELIVERY\_PRICE\_SUM\_WITH\_VAT\_AND\_NO\_DISCOUNTS | transferredToDeliveryPriceSumWithVatAndNoDiscounts | Orders/The cost of all delivered pieces with VAT excluding discounts | number |
| TRANSFERRED\_TO\_DELIVERY\_DISCOUNT\_SUM | transferredToDeliveryDiscountSum | Orders/The sum of all discounts for delivered pieces | number |
| TRANSFERRED\_TO\_DELIVERY\_PRICE\_SUM\_WITH\_VAT\_AND\_DISCOUNTS | transferredToDeliveryPriceSumWithVatAndDiscounts | Orders/The cost of all delivered pieces with VAT, including all discounts | number |
| RNPT | rnpt | Orders/Registration number of the customs declaration or the Registration Number of Batch of Products subject to tracking (RNBP) | string |
| RECEIPT\_ID | receiptId | Orders/Receipt number | string |
| RECEIPT\_LINK | receiptLink | Orders/Receipt link | string |
| RECEIPT\_DATETIME | receiptDatetime | Orders/Receipt printing date | string |
| ORGANIZATION | organization | Sales to businesses/Information about buyer/Organization name | string |
| INN | inn | Sales to businesses/Information about buyer/INN (taxpayer identification number) | string |
| KPP | kpp | Sales to businesses/Information about buyer/KPP (Tax Registration Reason Code) | string |
| ORGANIZATION\_JUR\_ADDRESS | organizationJurAddress | Sales to businesses/Information about buyer/Legal address | string |
| UPD\_STATUS | updStatus | Sales to businesses/Electronic document management/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Electronic document management/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Electronic document management/UPD number | string |
| UPD\_STATUS | updStatus | Sales to businesses/Documents/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Documents/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Documents/UPD number | string |
| UKD\_STATUS | ukdStatus | Sales to businesses/Documents/UKD status | string |
| UKD\_DATE | ukdDate | Sales to businesses/Documents/UKD date | string |
| UKD\_NUMBER | ukdNumber | Sales to businesses/Documents/UKD number | string |
| CONSIGNMENT\_NOTE\_DATE | consignmentNoteDate | Sales to businesses/Paper document management/Packing list date | string |
| CONSIGNMENT\_NOTE\_NUMBER | consignmentNoteNumber | Sales to businesses/Paper document management/Packing list number | string |
| INVOICE\_DATE | invoiceDate | Sales to businesses/Paper document management/Invoice date | string |
| INVOICE\_NUMBER | invoiceNumber | Sales to businesses/Paper document management/Invoice number | string |

Sheet **Products delivered** (file **delivered**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| ORDER\_ID | orderId | Orders/Order number | integer |
| YOUR\_ORDER\_ID | yourOrderId | Orders/Your order number | string |
| ORDER\_TYPE | orderType | Orders/Order type | string |
| OFFER\_NAME | offerName | Orders/Product name | string |
| YOUR\_SKU | yourSku | Orders/Your SKU | string |
| SHOP\_SKU | shopSku | Orders/$ | string |
| TRANSFERRED\_TO\_DELIVERY\_COUNT | transferredToDeliveryCount | Orders/Number transferred for delivery, items | integer |
| DELIVERED\_COUNT | deliveredCount | Orders/Delivered, items | integer |
| ORDER\_CREATION\_DATE | orderCreationDate | Orders/Order creation date | string |
| TRANSFERRED\_TO\_DELIVERY\_DATE | transferredToDeliveryDate | Orders/Date goods were handed over for delivery | string |
| DELIVERY\_DATE | deliveryDate | Orders/Product delivery date | string |
| PAYMENT\_TYPE | paymentType | Orders/Payment method | string |
| VAT | vat | Orders/VAT rate | string |
| PRICE\_WITH\_VAT\_AND\_NO\_DISCOUNT | priceWithVatAndNoDiscount | Orders/The price includes VAT without discounts per piece. | number |
| SHOP\_MARKETPLACE\_DISCOUNT | shopMarketplaceDiscount | Orders/Your discount on the marketplace promotion is 1 pc. | number |
| SPASIBO\_DISCOUNT | spasiboDiscount | Orders/Your discount on Savings bonuses is only (per piece) for 1 piece. | number |
| YANDEX\_PLUS\_DISCOUNT | yandexPlusDiscount | Orders/Your discount on Yandex points.Advantages per 1 pc . | number |
| PRICE\_WITH\_VAT\_AND\_ALL\_DISCOUNTS | priceWithVatAndAllDiscounts | Orders/Price with VAT, including all discounts per piece. | number |
| DELIVERED\_PRICE\_SUM\_WITH\_VAT\_AND\_NO\_DISCOUNTS | deliveredPriceSumWithVatAndNoDiscounts | Orders/The cost of all delivered pieces with VAT excluding discounts | number |
| DELIVERED\_DISCOUNT\_SUM | deliveredDiscountSum | Orders/The sum of all discounts for delivered pieces | number |
| DELIVERED\_PRICE\_SUM\_WITH\_VAT\_AND\_DISCOUNTS | deliveredPriceSumWithVatAndDiscounts | Orders/The cost of all delivered pieces with VAT, including all discounts | number |
| RNPT | rnpt | Orders/Registration number of the customs declaration or the Registration Number of Batch of Products subject to tracking (RNBP) | string |
| RECEIPT\_ID | receiptId | Orders/Receipt number | string |
| RECEIPT\_LINK | receiptLink | Orders/Receipt link | string |
| RECEIPT\_DATETIME | receiptDatetime | Orders/Receipt printing date | string |
| ORGANIZATION | organization | Sales to businesses/Information about buyer/Organization name | string |
| INN | inn | Sales to businesses/Information about buyer/INN (taxpayer identification number) | string |
| KPP | kpp | Sales to businesses/Information about buyer/KPP (Tax Registration Reason Code) | string |
| ORGANIZATION\_JUR\_ADDRESS | organizationJurAddress | Sales to businesses/Information about buyer/Legal address | string |
| UPD\_STATUS | updStatus | Sales to businesses/Electronic document management/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Electronic document management/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Electronic document management/UPD number | string |
| UPD\_STATUS | updStatus | Продажи бизнесу/Документы/Статус УПД | string |
| UPD\_DATE | updDate | Продажи бизнесу/Документы/Дата УПД | string |
| UPD\_NUMBER | updNumber | Продажи бизнесу/Документы/Номер УПД | string |
| CONSIGNMENT\_NOTE\_DATE | consignmentNoteDate | Sales to businesses/Paper document management/Packing list date | string |
| CONSIGNMENT\_NOTE\_NUMBER | consignmentNoteNumber | Sales to businesses/Paper document management/Packing list number | string |
| INVOICE\_DATE | invoiceDate | Sales to businesses/Paper document management/Invoice date | string |
| INVOICE\_NUMBER | invoiceNumber | Sales to businesses/Paper document management/Invoice number | string |

Sheet **Unpurchased items** (file **unredeemed**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| ORDER\_ID | orderId | Orders/Order number | integer |
| YOUR\_ORDER\_ID | yourOrderId | Orders/Your order number | string |
| ORDER\_TYPE | orderType | Orders/Order type | string |
| OFFER\_NAME | offerName | Orders/Product name | string |
| YOUR\_SKU | yourSku | Orders/Your SKU | string |
| SHOP\_SKU | shopSku | Orders/$ | string |
| TRANSFERRED\_TO\_DELIVERY\_COUNT | transferredToDeliveryCount | Orders/Number transferred for delivery, items | integer |
| UNREDEEMED\_COUNT | unredeemedCount | Orders/Unpurchased, items | integer |
| ORDER\_CREATION\_DATE | orderCreationDate | Orders/Order creation date | string |
| TRANSFERRED\_TO\_DELIVERY\_DATE | transferredToDeliveryDate | Orders/Date goods were handed over for delivery | string |
| DELIVERY\_DATE | deliveryDate | Orders/Product delivery date | string |
| UNREDEEMED\_WAREHOUSE\_OR\_SC\_ACCEPT\_DATE | unredeemedWarehouseOrScAcceptDate | Orders/Date of acceptance of the non-purchase by the warehouse or sorting center | string |
| PAYMENT\_TYPE | paymentType | Orders/Payment method | string |
| VAT | vat | Orders/VAT rate | string |
| PRICE\_WITH\_VAT\_AND\_NO\_DISCOUNT | priceWithVatAndNoDiscount | Orders/The price includes VAT without discounts per piece. | number |
| SHOP\_MARKETPLACE\_DISCOUNT | shopMarketplaceDiscount | Orders/Your discount on the marketplace promotion is 1 pc. | number |
| SPASIBO\_DISCOUNT | spasiboDiscount | Orders/Your discount on Savings bonuses is only (per piece) for 1 piece. | number |
| YANDEX\_PLUS\_DISCOUNT | yandexPlusDiscount | Orders/Your discount on Yandex points.Advantages per 1 pc . | number |
| PRICE\_WITH\_VAT\_AND\_ALL\_DISCOUNTS | priceWithVatAndAllDiscounts | Orders/Price with VAT, including all discounts per piece. | number |
| UNREDEEMED\_PRICE\_SUM\_WITH\_VAT\_AND\_NO\_DISCOUNTS | unredeemedPriceSumWithVatAndNoDiscounts | Orders/The cost of all non-purchased pieces with VAT excluding discounts | number |
| UNREDEEMED\_DISCOUNT\_SUM | unredeemedDiscountSum | Orders/The sum of all discounts for non-purchased pieces | number |
| UNREDEEMED\_PRICE\_SUM\_WITH\_VAT\_AND\_DISCOUNTS | unredeemedPriceSumWithVatAndDiscounts | Orders/Стоимость всех невыкупленных штук с НДС с учётом всех скидок | number |
| RNPT | rnpt | Orders/Registration number of the customs declaration or the Registration Number of Batch of Products subject to tracking (RNBP) | string |
| RECEIPT\_ID | receiptId | Orders/Receipt number | string |
| RECEIPT\_LINK | receiptLink | Orders/Receipt link | string |
| RECEIPT\_DATETIME | receiptDatetime | Orders/Receipt printing date | string |
| ORGANIZATION | organization | Sales to businesses/Information about buyer/Organization name | string |
| INN | inn | Sales to businesses/Information about buyer/INN (taxpayer identification number) | string |
| KPP | kpp | Sales to businesses/Information about buyer/KPP (Tax Registration Reason Code) | string |
| ORGANIZATION\_JUR\_ADDRESS | organizationJurAddress | Sales to businesses/Information about buyer/Legal address | string |
| UKD\_STATUS | ukdStatus | Sales to businesses/Electronic document management/UKD status | string |
| UKD\_DATE | ukdDate | Sales to businesses/Electronic document management/UKD date | string |
| UKD\_NUMBER | ukdNumber | Sales to businesses/Electronic document management/UKD number | string |
| CONSIGNMENT\_NOTE\_DATE | consignmentNoteDate | Sales to businesses/Paper document management/Packing list date | string |
| CONSIGNMENT\_NOTE\_NUMBER | consignmentNoteNumber | Sales to businesses/Paper document management/Packing list number | string |
| INVOICE\_DATE | invoiceDate | Sales to businesses/Paper document management/Invoice date | string |
| INVOICE\_NUMBER | invoiceNumber | Sales to businesses/Paper document management/Invoice number | string |
| ADJUSTMENT\_INVOICE\_DATE | adjustmentInvoiceDate | Sales to businesses/Paper document management/Adjustment invoice date | string |
| ADJUSTMENT\_INVOICE\_NUMBER | adjustmentInvoiceNumber | Sales to businesses/Paper document management/Adjustment invoice number | string |
| REDEEMED\_PRICE | redeemedPrice | Sales to businesses/The cost of the purchased product | string |
| UPD\_STATUS | updStatus | Sales to businesses/Electronic document management/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Electronic document management/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Electronic document management/UPD number | string |
| UPD\_STATUS | updStatus | Sales to businesses/Documents/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Documents/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Documents/UPD number | string |
| UKD\_STATUS | ukdStatus | Sales to businesses/Documents/UKD status | string |
| UKD\_DATE | ukdDate | Sales to businesses/Documents/UKD date | string |
| UKD\_NUMBER | ukdNumber | Sales to businesses/Documents/UKD number | string |
| REDEEMED\_PRICE | redeemedPrice | Sales to businesses/Documents/The cost of the purchased product | string |

Sheet **Returned items** (file **returned**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| ORDER\_ID | orderId | Orders/Order number | integer |
| YOUR\_ORDER\_ID | yourOrderId | Orders/Your order number | string |
| ORDER\_TYPE | orderType | Orders/Order type | string |
| OFFER\_NAME | offerName | Orders/Product name | string |
| YOUR\_SKU | yourSku | Orders/Your SKU | string |
| SHOP\_SKU | shopSku | Orders/$ | string |
| DELIVERED\_COUNT | deliveredCount | Orders/Quantity, items | integer |
| RETURNED\_COUNT | returnedCount | Orders/Returned, items | integer |
| ORDER\_CREATION\_DATE | orderCreationDate | Orders/Order creation date | string |
| TRANSFERRED\_TO\_DELIVERY\_DATE | transferredToDeliveryDate | Orders/Date goods were handed over for delivery | string |
| DELIVERY\_DATE | deliveryDate | Orders/Product delivery date | string |
| RETURN\_WAREHOUSE\_OR\_SC\_ACCEPT\_DATE | returnWarehouseOrScAcceptDate | Orders/Return acceptance date by the warehouse or sorting center | string |
| PAYMENT\_TYPE | paymentType | Orders/Payment method | string |
| VAT | vat | Orders/VAT rate | string |
| PRICE\_WITH\_VAT\_AND\_NO\_DISCOUNT | priceWithVatAndNoDiscount | Orders/The price includes VAT without discounts per piece. | number |
| SHOP\_MARKETPLACE\_DISCOUNT | shopMarketplaceDiscount | Orders/Your discount on the marketplace promotion is 1 pc. | number |
| SPASIBO\_DISCOUNT | spasiboDiscount | Orders/Your discount on Savings bonuses is only (per piece) for 1 piece. | number |
| YANDEX\_PLUS\_DISCOUNT | yandexPlusDiscount | Orders/Your discount on Yandex points.Advantages per 1 pc . | number |
| PRICE\_WITH\_VAT\_AND\_ALL\_DISCOUNTS | priceWithVatAndAllDiscounts | Orders/Price with VAT, including all discounts per piece. | number |
| RETURN\_PRICE\_SUM\_WITH\_VAT\_AND\_NO\_DISCOUNTS | returnPriceSumWithVatAndNoDiscounts | Orders/The cost of all returned pieces with VAT excluding discounts | number |
| RETURN\_DISCOUNT\_SUM | returnDiscountSum | Orders/The sum of all discounts for returned pieces | number |
| RETURN\_PRICE\_SUM\_WITH\_VAT\_AND\_DISCOUNTS | returnPriceSumWithVatAndDiscounts | Orders/The cost of all returned pieces with VAT, including all discounts | number |
| ORGANIZATION | organization | Sales to businesses/Information about buyer/Organization name | string |
| INN | inn | Sales to businesses/Information about buyer/INN (taxpayer identification number) | string |
| KPP | kpp | Sales to businesses/Information about buyer/KPP (Tax Registration Reason Code) | string |
| ORGANIZATION\_JUR\_ADDRESS | organizationJurAddress | Sales to businesses/Information about buyer/Legal address | string |
| UPD\_STATUS | updStatus | Sales to businesses/Documents/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Documents/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Documents/UPD number | string |
| UKD\_STATUS | ukdStatus | Sales to businesses/Documents/UKD status | string |
| UKD\_DATE | ukdDate | Sales to businesses/Documents/UKD date | string |
| UKD\_NUMBER | ukdNumber | Sales to businesses/Documents/UKD number | string |
| REDEEMED\_PRICE | redeemedPrice | Sales to businesses/Documents/The cost of the purchased product | number |
| UPD\_STATUS | updStatus | Sales to businesses/Electronic document management/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Electronic document management/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Electronic document management/UPD number | string |
| UKD\_STATUS | ukdStatus | Sales to businesses/Electronic document management/UKD status | string |
| UKD\_DATE | ukdDate | Sales to businesses/Electronic document management/UKD date | string |
| UKD\_NUMBER | ukdNumber | Sales to businesses/Electronic document management/UKD number | string |
| CONSIGNMENT\_NOTE\_DATE | consignmentNoteDate | Sales to businesses/Paper document management/Packing list date | string |
| CONSIGNMENT\_NOTE\_NUMBER | consignmentNoteNumber | Sales to businesses/Paper document management/Packing list number | string |
| INVOICE\_DATE | invoiceDate | Sales to businesses/Paper document management/Invoice date | string |
| INVOICE\_NUMBER | invoiceNumber | Sales to businesses/Paper document management/Invoice number | string |
| ADJUSTMENT\_INVOICE\_DATE | adjustmentInvoiceDate | Sales to businesses/Paper document management/Adjustment invoice date | string |
| ADJUSTMENT\_INVOICE\_NUMBER | adjustmentInvoiceNumber | Sales to businesses/Paper document management/Adjustment invoice number | string |
| REDEEMED\_PRICE | redeemedPrice | Sales to businesses/The cost of the purchased product | number |
| RNPT | rnpt | Orders/Registration number of the customs declaration or the Registration Number of Batch of Products subject to tracking (RNBP) | string |
| RECEIPT\_ID | receiptId | Orders/Receipt number | string |
| RECEIPT\_LINK | receiptLink | Orders/Receipt link | string |
| RECEIPT\_DATETIME | receiptDatetime | Orders/Receipt printing date | string |

Sheet **Lost items** (file **lost\_items**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| ORDER\_ID | orderId | Orders/Order number | integer |
| YOUR\_ORDER\_ID | yourOrderId | Orders/Your order number | string |
| ORDER\_TYPE | orderType | Orders/Order type | string |
| OFFER\_NAME | offerName | Orders/Product name | string |
| YOUR\_SKU | yourSku | Orders/Your SKU | string |
| SHOP\_SKU | shopSku | Orders/$ | string |
| TRANSFERRED\_TO\_DELIVERY\_COUNT | transferredToDeliveryCount | Orders/Number transferred for delivery, items | integer |
| ORDER\_CREATION\_DATE | orderCreationDate | Orders/Order creation date | string |
| TRANSFERRED\_TO\_DELIVERY\_DATE | transferredToDeliveryDate | Orders/Date goods were handed over for delivery | string |
| DELIVERY\_DATE | deliveryDate | Orders/Product delivery date | string |
| PAYMENT\_TYPE | paymentType | Orders/Payment method | string |
| VAT | vat | Orders/VAT rate | string |
| PRICE\_WITH\_VAT\_AND\_NO\_DISCOUNT | priceWithVatAndNoDiscount | Orders/The price includes VAT without discounts per piece. | number |
| SHOP\_MARKETPLACE\_DISCOUNT | shopMarketplaceDiscount | Orders/Your discount on the marketplace promotion is 1 pc. | number |
| SPASIBO\_DISCOUNT | spasiboDiscount | Orders/Your discount on Savings bonuses is only (per piece) for 1 piece. | number |
| YANDEX\_PLUS\_DISCOUNT | yandexPlusDiscount | Orders/Your discount on Yandex points.Advantages per 1 pc . | number |
| PRICE\_WITH\_VAT\_AND\_ALL\_DISCOUNTS | priceWithVatAndAllDiscounts | Orders/Price with VAT, including all discounts per piece. | number |
| TRANSFERRED\_TO\_DELIVERY\_PRICE\_SUM\_WITH\_VAT\_AND\_NO\_DISCOUNTS | transferredToDeliveryPriceSumWithVatAndNoDiscounts | Orders/The cost of all delivered pieces with VAT excluding discounts | number |
| TRANSFERRED\_TO\_DELIVERY\_DISCOUNT\_SUM | transferredToDeliveryDiscountSum | Orders/The sum of all discounts for delivered pieces | number |
| TRANSFERRED\_TO\_DELIVERY\_PRICE\_SUM\_WITH\_VAT\_AND\_DISCOUNTS | transferredToDeliveryPriceSumWithVatAndDiscounts | Orders/The cost of all delivered pieces with VAT, including all discounts | number |
| RNPT | rnpt | Orders/Registration number of the customs declaration or the Registration Number of Batch of Products subject to tracking (RNBP) | string |
| RECEIPT\_ID | receiptId | Orders/Receipt number | string |
| RECEIPT\_LINK | receiptLink | Orders/Receipt link | string |
| RECEIPT\_DATETIME | receiptDatetime | Orders/Receipt printing date | string |
| COMPENSATION\_DATE | compensationDate | Compensations/Autocompensation date | string |
| COMPENSATION\_AMOUNT | compensationAmount | Compensations/The amount of auto compensation | number |
| LOST\_RETURN\_RECEIVED\_DATE | lostReturnReceivedDate | Compensations/Warehouse acceptance or merchant pickup date | string |
| DECOMPENSATION\_DATE | decompensationDate | Compensations/Decompensation date | string |
| DECOMPENSATION\_AMOUNT | decompensationAmount | Compensations/The amount of decompensation | number |
| ORGANIZATION | organization | Sales to businesses/Information about buyer/Organization name | string |
| INN | inn | Sales to businesses/Information about buyer/INN (taxpayer identification number) | string |
| KPP | kpp | Sales to businesses/Information about buyer/KPP (Tax Registration Reason Code) | string |
| ORGANIZATION\_JUR\_ADDRESS | organizationJurAddress | Sales to businesses/Information about buyer/Legal address | string |
| UPD\_STATUS | updStatus | Sales to businesses/Electronic document management/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Electronic document management/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Electronic document management/UPD number | string |
| CONSIGNMENT\_NOTE\_DATE | consignmentNoteDate | Sales to businesses/Paper document management/Packing list date | string |
| CONSIGNMENT\_NOTE\_NUMBER | consignmentNoteNumber | Sales to businesses/Paper document management/Packing list number | string |
| INVOICE\_DATE | invoiceDate | Sales to businesses/Paper document management/Invoice date | string |
| INVOICE\_NUMBER | invoiceNumber | Sales to businesses/Paper document management/Invoice number | string |
| UKD\_STATUS | ukdStatus | Sales to businesses/Electronic document management/UKD status | string |
| UKD\_DATE | ukdDate | Sales to businesses/Electronic document management/UKD date | string |
| UKD\_NUMBER | ukdNumber | Sales to businesses/Electronic document management/UKD number | string |
| ADJUSTMENT\_INVOICE\_DATE | adjustmentInvoiceDate | Sales to businesses/Paper document management/Adjustment invoice date | string |
| ADJUSTMENT\_INVOICE\_NUMBER | adjustmentInvoiceNumber | Sales to businesses/Paper document management/Adjustment invoice number | string |

Explanation of the report columns:

Sheet **Sent for delivery** (file **transferred\_to\_delivery**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| ORDER\_ID | orderId | Orders/Order number | integer |
| YOUR\_ORDER\_ID | yourOrderId | Orders/Your order number | string |
| ORDER\_TYPE | orderType | Orders/Order type | string |
| OFFER\_NAME | offerName | Orders/Title | string |
| YOUR\_SKU | yourSku | Orders/Your SKU | string |
| SHOP\_SKU | shopSku | Orders/$ | string |
| TRANSFERRED\_TO\_DELIVERY\_COUNT | transferredToDeliveryCount | Orders/Number transferred for delivery, items | integer |
| ORDER\_CREATION\_DATE | orderCreationDate | Orders/Order creation date | string |
| TRANSFERRED\_TO\_DELIVERY\_DATE | transferredToDeliveryDate | Orders/Date goods were handed over for delivery | string |
| DELIVERY\_DATE | deliveryDate | Orders/Product delivery date | string |
| PAYMENT\_TYPE | paymentType | Orders/Payment method | string |
| VAT | vat | Orders/VAT rate | string |
| PRICE\_WITH\_VAT\_AND\_NO\_DISCOUNT | priceWithVatAndNoDiscount | Orders/The price includes VAT without discounts per piece. | number |
| SHOP\_MARKETPLACE\_DISCOUNT | shopMarketplaceDiscount | Orders/Your discount on the marketplace promotion is 1 pc. | number |
| SPASIBO\_DISCOUNT | spasiboDiscount | Orders/Your discount on Savings bonuses is only (per piece) for 1 piece. | number |
| YANDEX\_PLUS\_DISCOUNT | yandexPlusDiscount | Orders/Your discount on Yandex points.Advantages per 1 pc . | number |
| PRICE\_WITH\_VAT\_AND\_ALL\_DISCOUNTS | priceWithVatAndAllDiscounts | Orders/Price with VAT, including all discounts per piece. | number |
| TRANSFERRED\_TO\_DELIVERY\_PRICE\_SUM\_WITH\_VAT\_AND\_NO\_DISCOUNTS | transferredToDeliveryPriceSumWithVatAndNoDiscounts | Orders/The cost of all delivered pieces with VAT excluding discounts | number |
| TRANSFERRED\_TO\_DELIVERY\_DISCOUNT\_SUM | transferredToDeliveryDiscountSum | Orders/The sum of all discounts for delivered pieces | number |
| TRANSFERRED\_TO\_DELIVERY\_PRICE\_SUM\_WITH\_VAT\_AND\_DISCOUNTS | transferredToDeliveryPriceSumWithVatAndDiscounts | Orders/The cost of all delivered pieces with VAT, including all discounts | number |
| RNPT | rnpt | Orders/Registration number of the customs declaration or the Registration Number of Batch of Products subject to tracking (RNBP) | string |
| RECEIPT\_ID | receiptId | Orders/Receipt number | string |
| RECEIPT\_LINK | receiptLink | Orders/Receipt link | string |
| RECEIPT\_DATETIME | receiptDatetime | Orders/Receipt printing date | string |
| ORGANIZATION | organization | Sales to businesses/Information about buyer/Organization name | string |
| INN | inn | Sales to businesses/Information about buyer/INN (taxpayer identification number) | string |
| KPP | kpp | Sales to businesses/Information about buyer/KPP (Tax Registration Reason Code) | string |
| ORGANIZATION\_JUR\_ADDRESS | organizationJurAddress | Sales to businesses/Information about buyer/Legal address | string |
| UPD\_STATUS | updStatus | Sales to businesses/Electronic document management/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Electronic document management/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Electronic document management/UPD number | string |
| UPD\_STATUS | updStatus | Sales to businesses/Documents/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Documents/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Documents/UPD number | string |
| UKD\_STATUS | ukdStatus | Sales to businesses/Documents/UKD status | string |
| UKD\_DATE | ukdDate | Sales to businesses/Documents/UKD date | string |
| UKD\_NUMBER | ukdNumber | Sales to businesses/Documents/UKD number | string |
| CONSIGNMENT\_NOTE\_DATE | consignmentNoteDate | Sales to businesses/Paper document management/Packing list date | string |
| CONSIGNMENT\_NOTE\_NUMBER | consignmentNoteNumber | Sales to businesses/Paper document management/Packing list number | string |
| INVOICE\_DATE | invoiceDate | Sales to businesses/Paper document management/Invoice date | string |
| INVOICE\_NUMBER | invoiceNumber | Sales to businesses/Paper document management/Invoice number | string |

Sheet **Delivered** (file **delivered**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| ORDER\_ID | orderId | Orders/Order number | integer |
| YOUR\_ORDER\_ID | yourOrderId | Orders/Your order number | string |
| ORDER\_TYPE | orderType | Orders/Order type | string |
| OFFER\_NAME | offerName | Orders/Title | string |
| YOUR\_SKU | yourSku | Orders/Your SKU | string |
| SHOP\_SKU | shopSku | Orders/$ | string |
| TRANSFERRED\_TO\_DELIVERY\_COUNT | transferredToDeliveryCount | Orders/Number transferred for delivery, items | integer |
| DELIVERED\_COUNT | deliveredCount | Orders/Delivered, items | integer |
| ORDER\_CREATION\_DATE | orderCreationDate | Orders/Order creation date | string |
| TRANSFERRED\_TO\_DELIVERY\_DATE | transferredToDeliveryDate | Orders/Date goods were handed over for delivery | string |
| DELIVERY\_DATE | deliveryDate | Orders/Product delivery date | string |
| PAYMENT\_TYPE | paymentType | Orders/Payment method | string |
| VAT | vat | Orders/VAT rate | string |
| PRICE\_WITH\_VAT\_AND\_NO\_DISCOUNT | priceWithVatAndNoDiscount | Orders/The price includes VAT without discounts per piece. | number |
| SHOP\_MARKETPLACE\_DISCOUNT | shopMarketplaceDiscount | Orders/Your discount on the marketplace promotion is 1 pc. | number |
| SPASIBO\_DISCOUNT | spasiboDiscount | Orders/Your discount on Savings bonuses is only (per piece) for 1 piece. | number |
| YANDEX\_PLUS\_DISCOUNT | yandexPlusDiscount | Orders/Your discount on Yandex points.Advantages per 1 pc . | number |
| PRICE\_WITH\_VAT\_AND\_ALL\_DISCOUNTS | priceWithVatAndAllDiscounts | Orders/Price with VAT, including all discounts per piece. | number |
| DELIVERED\_PRICE\_SUM\_WITH\_VAT\_AND\_NO\_DISCOUNTS | deliveredPriceSumWithVatAndNoDiscounts | Orders/The cost of all delivered pieces with VAT excluding discounts | number |
| DELIVERED\_DISCOUNT\_SUM | deliveredDiscountSum | Orders/The sum of all discounts for delivered pieces | number |
| DELIVERED\_PRICE\_SUM\_WITH\_VAT\_AND\_DISCOUNTS | deliveredPriceSumWithVatAndDiscounts | Orders/The cost of all delivered pieces with VAT, including all discounts | number |
| RNPT | rnpt | Orders/Registration number of the customs declaration or the Registration Number of Batch of Products subject to tracking (RNBP) | string |
| RECEIPT\_ID | receiptId | Orders/Receipt number | string |
| RECEIPT\_LINK | receiptLink | Orders/Receipt link | string |
| RECEIPT\_DATETIME | receiptDatetime | Orders/Receipt printing date | string |
| ORGANIZATION | organization | Sales to businesses/Information about buyer/Organization name | string |
| INN | inn | Sales to businesses/Information about buyer/INN (taxpayer identification number) | string |
| KPP | kpp | Sales to businesses/Information about buyer/KPP (Tax Registration Reason Code) | string |
| ORGANIZATION\_JUR\_ADDRESS | organizationJurAddress | Sales to businesses/Information about buyer/Legal address | string |
| UPD\_STATUS | updStatus | Sales to businesses/Electronic document management/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Electronic document management/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Electronic document management/UPD number | string |
| UPD\_STATUS | updStatus | Продажи бизнесу/Документы/Статус УПД | string |
| UPD\_DATE | updDate | Продажи бизнесу/Документы/Дата УПД | string |
| UPD\_NUMBER | updNumber | Продажи бизнесу/Документы/Номер УПД | string |
| CONSIGNMENT\_NOTE\_DATE | consignmentNoteDate | Sales to businesses/Paper document management/Packing list date | string |
| CONSIGNMENT\_NOTE\_NUMBER | consignmentNoteNumber | Sales to businesses/Paper document management/Packing list number | string |
| INVOICE\_DATE | invoiceDate | Sales to businesses/Paper document management/Invoice date | string |
| INVOICE\_NUMBER | invoiceNumber | Sales to businesses/Paper document management/Invoice number | string |

Sheet **Unbought** (file **unredeemed**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| ORDER\_ID | orderId | Orders/Order number | integer |
| YOUR\_ORDER\_ID | yourOrderId | Orders/Your order number | string |
| ORDER\_TYPE | orderType | Orders/Order type | string |
| OFFER\_NAME | offerName | Orders/Title | string |
| YOUR\_SKU | yourSku | Orders/Your SKU | string |
| SHOP\_SKU | shopSku | Orders/$ | string |
| TRANSFERRED\_TO\_DELIVERY\_COUNT | transferredToDeliveryCount | Orders/Number transferred for delivery, items | integer |
| UNREDEEMED\_COUNT | unredeemedCount | Orders/Not redeemed, PCs. | integer |
| ORDER\_CREATION\_DATE | orderCreationDate | Orders/Order creation date | string |
| TRANSFERRED\_TO\_DELIVERY\_DATE | transferredToDeliveryDate | Orders/Date goods were handed over for delivery | string |
| DELIVERY\_DATE | deliveryDate | Orders/Product delivery date | string |
| UNREDEEMED\_WAREHOUSE\_OR\_SC\_ACCEPT\_DATE | unredeemedWarehouseOrScAcceptDate | Orders/Date of acceptance of the non-purchase by the warehouse or sorting center | string |
| PAYMENT\_TYPE | paymentType | Orders/Payment method | string |
| VAT | vat | Orders/VAT rate | string |
| PRICE\_WITH\_VAT\_AND\_NO\_DISCOUNT | priceWithVatAndNoDiscount | Orders/The price includes VAT without discounts per piece. | number |
| SHOP\_MARKETPLACE\_DISCOUNT | shopMarketplaceDiscount | Orders/Your discount on the marketplace promotion is 1 pc. | number |
| SPASIBO\_DISCOUNT | spasiboDiscount | Orders/Your discount on Savings bonuses is only (per piece) for 1 piece. | number |
| YANDEX\_PLUS\_DISCOUNT | yandexPlusDiscount | Orders/Your discount on Yandex points.Advantages per 1 pc . | number |
| PRICE\_WITH\_VAT\_AND\_ALL\_DISCOUNTS | priceWithVatAndAllDiscounts | Orders/Price with VAT, including all discounts per piece. | number |
| UNREDEEMED\_PRICE\_SUM\_WITH\_VAT\_AND\_NO\_DISCOUNTS | unredeemedPriceSumWithVatAndNoDiscounts | Orders/The cost of all non-purchased pieces with VAT excluding discounts | number |
| UNREDEEMED\_DISCOUNT\_SUM | unredeemedDiscountSum | Orders/The sum of all discounts for non-purchased pieces | number |
| UNREDEEMED\_PRICE\_SUM\_WITH\_VAT\_AND\_DISCOUNTS | unredeemedPriceSumWithVatAndDiscounts | Orders/Стоимость всех невыкупленных штук с НДС с учётом всех скидок | number |
| RNPT | rnpt | Orders/Registration number of the customs declaration or the Registration Number of Batch of Products subject to tracking (RNBP) | string |
| RECEIPT\_ID | receiptId | Orders/Receipt number | string |
| RECEIPT\_LINK | receiptLink | Orders/Receipt link | string |
| RECEIPT\_DATETIME | receiptDatetime | Orders/Receipt printing date | string |
| ORGANIZATION | organization | Sales to businesses/Information about buyer/Organization name | string |
| INN | inn | Sales to businesses/Information about buyer/INN (taxpayer identification number) | string |
| KPP | kpp | Sales to businesses/Information about buyer/KPP (Tax Registration Reason Code) | string |
| ORGANIZATION\_JUR\_ADDRESS | organizationJurAddress | Sales to businesses/Information about buyer/Legal address | string |
| UKD\_STATUS | ukdStatus | Sales to businesses/Electronic document management/UKD status | string |
| UKD\_DATE | ukdDate | Sales to businesses/Electronic document management/UKD date | string |
| UKD\_NUMBER | ukdNumber | Sales to businesses/Electronic document management/UKD number | string |
| CONSIGNMENT\_NOTE\_DATE | consignmentNoteDate | Sales to businesses/Paper document management/Packing list date | string |
| CONSIGNMENT\_NOTE\_NUMBER | consignmentNoteNumber | Sales to businesses/Paper document management/Packing list number | string |
| INVOICE\_DATE | invoiceDate | Sales to businesses/Paper document management/Invoice date | string |
| INVOICE\_NUMBER | invoiceNumber | Sales to businesses/Paper document management/Invoice number | string |
| ADJUSTMENT\_INVOICE\_DATE | adjustmentInvoiceDate | Sales to businesses/Paper document management/Adjustment invoice date | string |
| ADJUSTMENT\_INVOICE\_NUMBER | adjustmentInvoiceNumber | Sales to businesses/Paper document management/Adjustment invoice number | string |
| REDEEMED\_PRICE | redeemedPrice | Sales to businesses/The cost of the purchased product | string |
| UPD\_STATUS | updStatus | Sales to businesses/Electronic document management/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Electronic document management/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Electronic document management/UPD number | string |
| UPD\_STATUS | updStatus | Sales to businesses/Documents/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Documents/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Documents/UPD number | string |
| UKD\_STATUS | ukdStatus | Sales to businesses/Documents/UKD status | string |
| UKD\_DATE | ukdDate | Sales to businesses/Documents/UKD date | string |
| UKD\_NUMBER | ukdNumber | Sales to businesses/Documents/UKD number | string |
| REDEEMED\_PRICE | redeemedPrice | Sales to businesses/Documents/The cost of the purchased product | string |

Sheet **Returned** (file **returned**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| ORDER\_ID | orderId | Orders/Order number | integer |
| YOUR\_ORDER\_ID | yourOrderId | Orders/Your order number | string |
| ORDER\_TYPE | orderType | Orders/Order type | string |
| OFFER\_NAME | offerName | Orders/Title | string |
| YOUR\_SKU | yourSku | Orders/Your SKU | string |
| SHOP\_SKU | shopSku | Orders/$ | string |
| DELIVERED\_COUNT | deliveredCount | Orders/Quantity, items | integer |
| RETURNED\_COUNT | returnedCount | Orders/Returned, items | integer |
| ORDER\_CREATION\_DATE | orderCreationDate | Orders/Order creation date | string |
| TRANSFERRED\_TO\_DELIVERY\_DATE | transferredToDeliveryDate | Orders/Date goods were handed over for delivery | string |
| DELIVERY\_DATE | deliveryDate | Orders/Product delivery date | string |
| RETURN\_WAREHOUSE\_OR\_SC\_ACCEPT\_DATE | returnWarehouseOrScAcceptDate | Orders/Date of issue of the refund to you | string |
| PAYMENT\_TYPE | paymentType | Orders/Payment method | string |
| VAT | vat | Orders/VAT rate | string |
| PRICE\_WITH\_VAT\_AND\_NO\_DISCOUNT | priceWithVatAndNoDiscount | Orders/The price includes VAT without discounts per piece. | number |
| SHOP\_MARKETPLACE\_DISCOUNT | shopMarketplaceDiscount | Orders/Your discount on the marketplace promotion is 1 pc. | number |
| SPASIBO\_DISCOUNT | spasiboDiscount | Orders/Your discount on Savings bonuses is only (per piece) for 1 piece. | number |
| YANDEX\_PLUS\_DISCOUNT | yandexPlusDiscount | Orders/Your discount on Yandex points.Advantages per 1 pc . | number |
| PRICE\_WITH\_VAT\_AND\_ALL\_DISCOUNTS | priceWithVatAndAllDiscounts | Orders/Price with VAT, including all discounts per piece. | number |
| RETURN\_PRICE\_SUM\_WITH\_VAT\_AND\_NO\_DISCOUNTS | returnPriceSumWithVatAndNoDiscounts | Orders/The cost of all returned pieces with VAT excluding discounts | number |
| RETURN\_DISCOUNT\_SUM | returnDiscountSum | Orders/The sum of all discounts for returned pieces | number |
| RETURN\_PRICE\_SUM\_WITH\_VAT\_AND\_DISCOUNTS | returnPriceSumWithVatAndDiscounts | Orders/The cost of all returned pieces with VAT, including all discounts | number |
| ORGANIZATION | organization | Sales to businesses/Information about buyer/Organization name | string |
| INN | inn | Sales to businesses/Information about buyer/INN (taxpayer identification number) | string |
| KPP | kpp | Sales to businesses/Information about buyer/KPP (Tax Registration Reason Code) | string |
| ORGANIZATION\_JUR\_ADDRESS | organizationJurAddress | Sales to businesses/Information about buyer/Legal address | string |
| UPD\_STATUS | updStatus | Sales to businesses/Documents/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Documents/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Documents/UPD number | string |
| UKD\_STATUS | ukdStatus | Sales to businesses/Documents/UKD status | string |
| UKD\_DATE | ukdDate | Sales to businesses/Documents/UKD date | string |
| UKD\_NUMBER | ukdNumber | Sales to businesses/Documents/UKD number | string |
| REDEEMED\_PRICE | redeemedPrice | Sales to businesses/Documents/The cost of the purchased product | number |
| UPD\_STATUS | updStatus | Sales to businesses/Electronic document management/UPD status | string |
| UPD\_DATE | updDate | Sales to businesses/Electronic document management/UPD date | string |
| UPD\_NUMBER | updNumber | Sales to businesses/Electronic document management/UPD number | string |
| UKD\_STATUS | ukdStatus | Sales to businesses/Electronic document management/UKD status | string |
| UKD\_DATE | ukdDate | Sales to businesses/Electronic document management/UKD date | string |
| UKD\_NUMBER | ukdNumber | Sales to businesses/Electronic document management/UKD number | string |
| CONSIGNMENT\_NOTE\_DATE | consignmentNoteDate | Sales to businesses/Paper document management/Packing list date | string |
| CONSIGNMENT\_NOTE\_NUMBER | consignmentNoteNumber | Sales to businesses/Paper document management/Packing list number | string |
| INVOICE\_DATE | invoiceDate | Sales to businesses/Paper document management/Invoice date | string |
| INVOICE\_NUMBER | invoiceNumber | Sales to businesses/Paper document management/Invoice number | string |
| ADJUSTMENT\_INVOICE\_DATE | adjustmentInvoiceDate | Sales to businesses/Paper document management/Adjustment invoice date | string |
| ADJUSTMENT\_INVOICE\_NUMBER | adjustmentInvoiceNumber | Sales to businesses/Paper document management/Adjustment invoice number | string |
| REDEEMED\_PRICE | redeemedPrice | Sales to businesses/The cost of the purchased product | number |
| RNPT | rnpt | Orders/Registration number of the customs declaration or the Registration Number of Batch of Products subject to tracking (RNBP) | string |
| RECEIPT\_ID | receiptId | Orders/Receipt number | string |
| RECEIPT\_LINK | receiptLink | Orders/Receipt link | string |
| RECEIPT\_DATETIME | receiptDatetime | Orders/Receipt printing date | string |

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/goods-realization/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |

#### Body

application/json

```
{
  "campaignId": 1,
  "year": 2025,
  "month": 12
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *month* | **Type**: integer  The month number.  *Min value:* `1`  *Max value:* `12` |
| *year* | **Type**: integer  Year. |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Payment Report

`POST https://api.partner.market.yandex.ru/v2/reports/united-netting/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of the payment report for the specified period. [What kind of report is this](https://yandex.ru/support/marketplace/ru/accounting/transactions#all-pay)

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

The type of report depends on which fields are filled in in the request:

|  |  |  |
| --- | --- | --- |
| **Report type** | **What fields are needed?** | **Comment** |
| About payments for the period | `dateFrom` and `dateTo` | The report includes all payments that were paid and accrued during the selected period.  Example: if the transfer was completed on August 31 and credited on September 1, it will be included in the report for both months. |
| About the payment order | `bankOrderId` and `bankOrderDateTime` | — |
| [About Yandex.Market points](https://yandex.ru/dev/market/partner-api/doc/\*баллы\_маркета) | `monthOfYear` | — |

You cannot order multiple types of reports with a single request.

Explanation of the report columns:

Sheet **Payment report** (file **transaction\_date**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Order or shipment number | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/Order creation date | string |
| ORDER\_DELIVERY\_DATE | orderDeliveryDate | Payment information/Order delivery date | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| SHOP\_SKU | shopSku | Payment information/Your SKU | string |
| ACT\_ID | actId | Payment information/Certificate of services rendered number | integer |
| ACT\_DATE | actDate | Payment information/Date of the сertificate of services rendered | string |
| OFFER\_OR\_SERVICE\_NAME | offerOrServiceName | Payment information/Product name (for accrual) or service (for withholding) | string |
| COUNT | count | Payment information/Quantity | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BONUS\_ACCOUNT\_YEAR\_MONTH | bonusAccountYearMonth | Payment information/The billing period of the bonus for participation in joint promotions | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_SUM | bankSum | Payment information/Payment order amount or the amount withheld for services | number |
| COMMENTS | comments | Payment information/Comments | string |

Sheet **Payment order report** (file **netting\_report\_accruals**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Information about accruals/Order or shipment number | integer |
| ORDER\_CREATION\_DATE | orderCreationDate | Information about accruals/Order creation date | string |
| ORDER\_DELIVERY\_DATE | orderDeliveryDate | Information about accruals/Order delivery date | string |
| CLAIM\_NUMBER | claimNumber | Information about accruals/Claim number and date | string |
| ORDER\_TYPE | orderType | Information about accruals/Order type | string |
| SHOP\_SKU | shopSku | Information about accruals/Your SKU | string |
| OFFER\_NAME | offerName | Information about accruals/Product name | string |
| COUNT | count | Information about accruals/Quantity | integer |
| TRANSACTION\_SUM | transactionSum | Information about accruals/Transaction amount | number |
| TRANSACTION\_SOURCE | transactionSource | Information about accruals/Transaction source | string |
| ACT\_ID | actId | Information about accruals/Certificate of services rendered number | integer |
| ACT\_DATE | actDate | Information about accruals/Date of the сertificate of services rendered | string |
| TRANSACTION\_DATE | transactionDate | Information about accruals/Transaction date | string |
| TRANSACTION\_ID | transactionId | Information about accruals/Transaction ID | string |

Sheet **Payment order report** (file **netting\_report\_returns\_and\_compensations**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Information about buyer refunds and compensation/Order or shipment number | integer |
| ORDER\_CREATION\_DATE | orderCreationDate | Information about buyer refunds and compensation/Creation date | string |
| ORDER\_DELIVERY\_DATE | orderDeliveryDate | Information about buyer refunds and compensation/Order delivery date | string |
| ORDER\_TYPE | orderType | Information about buyer refunds and compensation/Order type | string |
| SHOP\_SKU | shopSku | Information about buyer refunds and compensation/Your SKU | string |
| OFFER\_NAME | offerName | Information about buyer refunds and compensation/Product name | string |
| COUNT | count | Information about buyer refunds and compensation/Quantity | integer |
| TRANSACTION\_SUM | transactionSum | Information about buyer refunds and compensation/Transaction amount | number |
| TRANSACTION\_SOURCE | transactionSource | Information about buyer refunds and compensation/Transaction source | string |
| TRANSACTION\_DATE | transactionDate | Information about buyer refunds and compensation/Transaction date | string |
| TRANSACTION\_ID | transactionId | Information about buyer refunds and compensation/Transaction ID | string |

Sheet **Payment order report** (file **netting\_report\_retentions**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ACT\_ID | actId | Information about withheld amounts/Certificate of services rendered number | integer |
| ACT\_DATE | actDate | Information about withheld amounts/Date of the сertificate of services rendered | string |
| SERVICE\_NAME | serviceName | Information about withheld amounts/Name of service to be withheld | string |
| TRANSACTION\_SUM | transactionSum | Information about withheld amounts/Transaction amount | number |
| TRANSACTION\_SOURCE | transactionSource | Information about withheld amounts/Transaction source | string |
| TRANSACTION\_DATE | transactionDate | Information about withheld amounts/Transaction date | string |
| TRANSACTION\_ID | transactionId | Information about withheld amounts/Transaction ID | string |

Sheet **Bonuses report** (file **netting\_bonuses**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| ORDER\_ID | orderId | Payment information/Order or shipment number | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/Order creation date | string |
| ORDER\_DELIVERY\_DATE | orderDeliveryDate | Payment information/Order delivery date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| SHOP\_SKU | shopSku | Payment information/Your SKU | string |
| OFFER\_OR\_SERVICE\_NAME | offerOrServiceName | Payment information/Product name (for accrual) or service (for withholding) | string |
| COUNT | count | Payment information/Quantity | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| COMMENTS | comments | Payment information/Comments | string |
| BONUS\_ACCOUNT\_YEAR\_MONTH | bonusAccountYearMonth | Payment information/The month of the premium formation for participation in joint promotions | string |

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/united-netting/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |
| *language* | **Type**: string  The language of the report or document. Language of the report:   - `RU` — Russian language. - `EN` — English language.   *Enum:* `RU`, `EN` |

#### Body

application/json

```
{
  "businessId": 1,
  "dateTimeFrom": "2025-01-01T00:00:00Z",
  "dateTimeTo": "2025-01-01T00:00:00Z",
  "dateFrom": "2025-08-22",
  "dateTo": "2025-01-01",
  "bankOrderId": 0,
  "bankOrderDateTime": "2025-01-01T00:00:00Z",
  "monthOfYear": {
    "year": 2025,
    "month": 12
  },
  "placementPrograms": [
    "FBS"
  ],
  "inns": [
    "example"
  ],
  "campaignIds": [
    1
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *bankOrderDateTime* | **Type**: string<date-time>  The date of the payment order.  *Example:* `2025-01-01T00:00:00Z` |
| *bankOrderId* | **Type**: integer  The number of the payment order. |
| *campaignIds* | **Type**: integer[] | null  The list of campaign IDs of those stores that are needed in the report.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   1 ] ``` |
| *dateFrom* | **Type**: string<date>  The beginning of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-08-22` |
| *dateTimeFrom* | **Type**: string<date-time>  The beginning of the period, inclusive.  *Example:* `2025-01-01T00:00:00Z` |
| *dateTimeTo* | **Type**: string<date-time>  End of the period, inclusive. Maximum period — 3 months.  *Example:* `2025-01-01T00:00:00Z` |
| *dateTo* | **Type**: string<date>  End of the period, inclusive. Maximum period — 3 months.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` |
| *inns* | **Type**: string[] | null  The list of INN's that are needed in the report.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *monthOfYear* | **Type**: object |  |  | | --- | --- | | *month* | **Type**: integer  The month number.  *Min value:* `1`  *Max value:* `12` | | *year* | **Type**: integer  Year. |  The month for which the report on the Market points is needed. **Example** ``` {   "year": 2025,   "month": 12 } ``` |
| *placementPrograms* | **Type**: string[] | null  The list of models that are needed in the report.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "FBS" ] ``` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Report on the cost of services

`POST https://api.partner.market.yandex.ru/v2/reports/united-marketplace-services/generate`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of a report on the cost of services for a specified period. [What kind of report is this](https://yandex.ru/support/marketplace/ru/accounting/transactions#reports)

The type of report depends on which fields are filled in in the request:

| **Report type** | **What fields are needed?** |
| --- | --- |
| By the date of service accrual | `dateFrom` and `dateTo` |
| By the date of the act formation | `year` and `month` |

You cannot order both types of reports with a single request.

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Product placement on the showcase** (file **placement**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Order and product information/Order or shipment number | integer |
| ORDER\_CREATION\_DATE\_TIME | orderCreationDateTime | Order and product information/Order creation date | string |
| SHOP\_SKU | shopSku | Order and product information/Your SKU | string |
| OFFER\_NAME | offerName | Order and product information/Product name | string |
| TURBO\_GOODS | turboGoods | Order and product information/Product type | string |
| PRICE | price | Order and product information/Your price per item | number |
| DECOUPLING\_MARKUP | decouplingMarkup | Order and product information/Difference between your price and sale price | number |
| COUNT | count | Order and product information/Quantity, units | integer |
| BATCH\_SIZE | batchSize | Order and product information/Sale quantum | integer |
| BATCH\_COUNT | batchCount | Order and product information/Quanta in the order | integer |
| BATCH\_PRICE | batchPrice | Order and product information/Price per quantum | number |
| WEIGHT | weight | Order and product information/Weight, kg | number |
| VOLUME | volume | Order and product information/Volume, l | number |
| LENGTH | length | Order and product information/Length, cm | number |
| WIDTH | width | Order and product information/Width, cm | number |
| HEIGHT | height | Order and product information/Height, cm | number |
| DIMENSIONS\_SUM | dimensionsSum | Order and product information/Sum of three dimensions, cm | number |
| PAYMENT\_TYPE | paymentType | Order and product information/Payment acceptance method | string |
| QUALITY\_INDEX | qualityIndex | Order and product information/Quality index value | string |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| TARIFF\_TERMS | tariffTerms | Service information/Tariff conditions | string |
| TARIFF | tariff | Service information/Rate per item | number |
| UNIT | unit | Service information/Unit of measurement | string |
| MIN\_TARIFF | minTariff | Service information/Minimum rate per item | number |
| MAX\_TARIFF | maxTariff | Service information/Maximum rate per item | number |
| SERVICE\_BEFORE\_TARIFF | serviceBeforeTariff | Service information/Service price up to minimum rate | number |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| AMOUNT\_WITHOUT\_BONUSES | amountWithoutBonuses | Service information/Price of service without discounts and surcharges | number |
| FEE\_BENEFIT\_TARIFF | feeBenefitTariff | Service price decrease (discount) and increase/Removals and rewards/Rate, % | number |
| FEE\_BENEFIT\_DISCOUNT | feeBenefitDiscount | Service price decrease (discount) and increase/Removals and rewards/Discount based on the minimum tariff | number |
| DAYS\_OF\_DELAY | daysOfDelay | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Delay in shipment or delivery, days | integer |
| LATE\_ORDER\_EXECUTION\_FEE\_TARIFF | lateOrderExecutionFeeTariff | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Rate for late shipment or delivery, % of placement rate | number |
| CANCELLATION\_ORDER\_FEE\_TARIFF | cancellationOrderFeeTariff | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Rate when canceled due to seller's fault, % of placement rate | number |
| QUALITY\_INDEX\_MIN\_TARIFF | qualityIndexMinTariff | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Min price per item | number |
| QUALITY\_INDEX\_MAX\_TARIFF | qualityIndexMaxTariff | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Max price per item | number |
| QUALITY\_INDEX\_AMOUNT | qualityIndexAmount | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Service price change | number |
| DECOUPLING\_TARIFF | decouplingTariff | Service price decrease (discount) and increase/Smart offer/Rate, % | number |
| DECOUPLING\_PRICE\_CHANGE | decouplingPriceChange | Service price decrease (discount) and increase/Smart offer/Service price change | number |
| INDIVIDUAL\_DISCOUNT | individualDiscount | Service price decrease (discount) and increase/Other discounts/Custom discount for service | number |
| LOYALTY\_DISCOUNT | loyaltyDiscount | Service price decrease (discount) and increase/Other discounts/Loyalty discount | number |
| NETTING | netting | Service price decrease (discount) and increase/Other discounts/Discount for participation in joint promotions | number |
| TOTAL\_AMOUNT | totalAmount | Service cost | number |

Sheet **Order for sale** (file **sale\_commission**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Order and product information/Order or shipment number | integer |
| ORDER\_CREATION\_DATE\_TIME | orderCreationDateTime | Order and product information/Order creation date | string |
| SHOP\_SKU | shopSku | Order and product information/Your SKU | string |
| OFFER\_NAME | offerName | Order and product information/Product name | string |
| PRICE | price | Order and product information/Your price per item | number |
| COUNT | count | Order and product information/Quantity, units | integer |
| PAYMENT\_TYPE | paymentType | Order and product information/Payment acceptance method | string |
| QUALITY\_INDEX | qualityIndex | Order and product information/Quality index value | string |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| TARIFF | tariff | Service information/Rate per item | number |
| UNIT | unit | Service information/Unit of measurement | string |
| MIN\_TARIFF | minTariff | Service information/Minimum rate per item | number |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| AMOUNT\_WITHOUT\_BONUSES | amountWithoutBonuses | Service information/Price of service without discounts and surcharges | number |
| FEE\_BENEFIT\_TARIFF | feeBenefitTariff | Service price decrease (discount) and increase/Removals and rewards/Rate, % | number |
| FEE\_BENEFIT\_DISCOUNT | feeBenefitDiscount | Service price decrease (discount) and increase/Removals and rewards/Discount based on the minimum tariff | number |
| DAYS\_OF\_DELAY | daysOfDelay | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Delay in shipment or delivery, days | integer |
| LATE\_ORDER\_EXECUTION\_FEE\_TARIFF | lateOrderExecutionFeeTariff | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Rate for late shipment or delivery, % of placement rate | number |
| CANCELLATION\_ORDER\_FEE\_TARIFF | cancellationOrderFeeTariff | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Rate when canceled due to seller's fault, % of placement rate | number |
| QUALITY\_INDEX\_MIN\_TARIFF | qualityIndexMinTariff | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Min price per item | number |
| QUALITY\_INDEX\_MAX\_TARIFF | qualityIndexMaxTariff | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Max price per item | number |
| QUALITY\_INDEX\_AMOUNT | qualityIndexAmount | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Service price change | number |
| INDIVIDUAL\_DISCOUNT | individualDiscount | Service price decrease (discount) and increase/Other discounts/Custom discount for service | number |
| LOYALTY\_DISCOUNT | loyaltyDiscount | Service price decrease (discount) and increase/Other discounts/Loyalty discount | number |
| TOTAL\_AMOUNT | totalAmount | Service cost | number |

Sheet **Warehouse processing** (file **warehouse\_processing**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Order and product information/Order or shipment number | integer |
| WAREHOUSE | warehouse | Order and product information/Warehouse | string |
| SHOP\_SKU | shopSku | Order and product information/Your SKU | string |
| OFFER\_NAME | offerName | Order and product information/Product name | string |
| PRICE | price | Order and product information/Your price per item | number |
| COUNT | count | Order and product information/Quantity, units | integer |
| BATCH\_SIZE | batchSize | Order and product information/Sale quantum | integer |
| BATCH\_COUNT | batchCount | Order and product information/Quanta in the order | integer |
| BATCH\_PRICE | batchPrice | Order and product information/Price per quantum | number |
| WEIGHT | weight | Order and product information/Weight, kg | number |
| LENGTH | length | Order and product information/Length, cm | number |
| WIDTH | width | Order and product information/Width, cm | number |
| HEIGHT | height | Order and product information/Height, cm | number |
| DIMENSIONS\_SUM | dimensionsSum | Order and product information/Sum of three dimensions, cm | number |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| TARIFF | tariff | Service information/Rate per item | number |
| UNIT | unit | Service information/Unit of measurement | string |
| MIN\_TARIFF | minTariff | Service information/Minimum rate per item | number |
| MAX\_TARIFF | maxTariff | Service information/Maximum rate per item | number |
| SERVICE\_PRICE\_BEFORE\_TARIFF | servicePriceBeforeTariff | Service information/Service price without rate restrictions | number |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Acceptance of supply** (file **goods\_acceptance**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| FF\_REEQUEST\_ID | ffReequestId | Service information/Yandex Market delivery number | string |
| WMS\_ID | wmsId | Service information/Supply number in warehouse | string |
| WAREHOUSE | warehouse | Service information/Warehouse | string |
| SHOP\_SKU | shopSku | Service information/Your SKU | string |
| OFFER\_NAME | offerName | Service information/Product name | string |
| WEIGHT | weight | Service information/Weight, kg | number |
| LENGTH | length | Service information/Length, cm | number |
| WIDTH | width | Service information/Width, cm | number |
| HEIGHT | height | Service information/Height, cm | number |
| DIMENSIONS\_SUM | dimensionsSum | Service information/Sum of three dimensions, cm | number |
| CARGO\_PLACE\_TYPE | cargoPlaceType | Service information/Type of cargo space or goods | string |
| COUNT | count | Service information/Quantity, units | integer |
| ACCEPTANCE\_STAGE | acceptanceStage | Service information/Stage | string |
| TARIFF | tariff | Service information/Rate per item | number |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Loyalty program and reviews** (file **loyalty\_and\_reviews**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Service information/Order or shipment number | integer |
| SHOP\_SKU | shopSku | Service information/Your SKU | string |
| OFFER\_NAME | offerName | Service information/Product name | string |
| PRICE | price | Service information/Your price per item | number |
| CLIENT\_PRICE | clientPrice | Service information/Paid by buyer | number |
| COUNT | count | Service information/Quantity, units | integer |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| REVIEW\_ID | reviewId | Service information/Review ID | string |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |
| TARIFF\_OR\_BET\_FOR\_REVIEW | tariffOrBetForReview | Service information/Rate per item or seller bet per review | number |
| PROMO\_AMOUNT | promoAmount | Service information/Promotion-based rate | number |
| CUSTOMER\_BONUS\_AMOUNT | customerBonusAmount | Service information/Customer points amount | number |
| DISCOUNT | discount | Service information/Discount | number |
| PAYMENT\_WITH\_BONUSES | paymentWithBonuses | Service information/Payment in bonuses | number |

Sheet **Sales boost, payment for sales** (file **boost**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Service information/Order or shipment number | integer |
| SHOP\_SKU | shopSku | Service information/Your SKU | string |
| OFFER\_NAME | offerName | Service information/Product name | string |
| CATEGORY | category | Service information/Category | string |
| PRICE | price | Service information/Your price per item | number |
| COUNT | count | Service information/Quantity, units | integer |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| BET | bet | Service information/Effective bid, % of sale price | number |
| PREPAID | prepaid | Service information/Prepayment | number |
| POSTPAID | postpaid | Service information/Post-payment | number |
| BONUS\_PAID | bonusPaid | Service information/Payment in bonuses | number |
| NETTING | netting | Service information/Discount for participation in joint promotions | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Installment plan** (file **installment\_plan**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Service information/Order or shipment number | integer |
| SHOP\_SKU | shopSku | Service information/Your SKU | string |
| OFFER\_NAME | offerName | Service information/Product name | string |
| PRICE | price | Service information/Your price per item | number |
| COUNT | count | Service information/Quantity, units | integer |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| TARIFF | tariff | Service information/Rate per item (applied to product price before discounts) | number |
| UNIT | unit | Service information/Unit of measurement | string |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| TYPE | type | Service information/Record type | string |

Sheet **Shelves** (file **shelf**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ADVERTISER\_ID | advertiserId | Service information/Advertiser ID | integer |
| LIMIT\_TYPE | limitType | Service information/Budget type | string |
| CAMPAIGN\_ID | campaignId | Service information/Campaign number | integer |
| CAMPAIGN\_NAME | campaignName | Service information/Campaign name | string |
| SURFACE\_TYPE | surfaceType | Service information/Service | string |
| EVENTS\_COUNT | eventsCount | Service information/Number of impressions | string |
| DAILY\_LIMIT | dailyLimit | Service information/Budget | number |
| PAYMENT | payment | Service information/Payment | number |
| BONUS\_PAID | bonusPaid | Service information/Payment in bonuses | number |
| NETTING | netting | Service information/Discount for participation in joint promotions | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Boost sales with pay-per-views** (file **cpm-boost**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ADVERTISER\_ID | advertiserId | Service information/Advertiser ID | integer |
| CAMPAIGN\_ID | campaignId | Service information/Campaign number | integer |
| CAMPAIGN\_NAME | campaignName | Service information/Campaign name | string |
| SURFACE\_TYPE | surfaceType | Service information/Service | string |
| EVENTS\_COUNT | eventsCount | Service information/Number of impressions | integer |
| DAILY\_LIMIT | dailyLimit | Service information/Budget | number |
| PAYMENT | payment | Service information/Payment | number |
| BONUS\_PAID | bonusPaid | Service information/Payment in bonuses | number |
| NETTING | netting | Service information/Discount for participation in joint promotions | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **${mbi.reports.united.services:sheet.product-banners}** (file **product-banners**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ADVERTISER\_ID | advertiserId | Service information/Advertiser ID | integer |
| CAMPAIGN\_ID | campaignId | Service information/Campaign number | integer |
| CAMPAIGN\_NAME | campaignName | Service information/Campaign name | string |
| SURFACE\_TYPE | surfaceType | Service information/Service | string |
| EVENTS\_COUNT | eventsCount | Service information/Number of impressions | integer |
| DAILY\_LIMIT | dailyLimit | Service information/Budget | number |
| PAYMENT | payment | Service information/Payment | number |
| BONUS\_PAID | bonusPaid | Service information/Payment in bonuses | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Banners** (file **banners**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ADVERTISER\_ID | advertiserId | Service information/Advertiser ID | integer |
| CAMPAIGN\_ID | campaignId | Service information/Campaign number | integer |
| CAMPAIGN\_NAME | campaignName | Service information/Campaign name | string |
| SURFACE\_TYPE | surfaceType | Service information/Service | string |
| EVENTS\_COUNT | eventsCount | Service information/Number of impressions | integer |
| DAILY\_LIMIT | dailyLimit | Service information/Budget | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| LIMIT\_TYPE | limitType | Service information/Budget type | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Push-notifications** (file **pushes**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ADVERTISER\_ID | advertiserId | Service information/Advertiser ID | integer |
| CAMPAIGN\_ID | campaignId | Service information/Campaign number | integer |
| CAMPAIGN\_NAME | campaignName | Service information/Campaign name | string |
| SURFACE\_TYPE | surfaceType | Service information/Service | string |
| EVENTS\_COUNT | eventsCount | Service information/Number of impressions | integer |
| DAILY\_LIMIT | dailyLimit | Service information/Budget | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| LIMIT\_TYPE | limitType | Service information/Budget type | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Pop-up notifications** (file **popups**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ADVERTISER\_ID | advertiserId | Service information/Advertiser ID | integer |
| CAMPAIGN\_ID | campaignId | Service information/Campaign number | integer |
| CAMPAIGN\_NAME | campaignName | Service information/Campaign name | string |
| SURFACE\_TYPE | surfaceType | Service information/Service | string |
| EVENTS\_COUNT | eventsCount | Service information/Number of impressions | integer |
| DAILY\_LIMIT | dailyLimit | Service information/Budget | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| LIMIT\_TYPE | limitType | Service information/Budget type | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Delivery to buyer** (file **delivery**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Order and product information/Order or shipment number | integer |
| SHOP\_SKU | shopSku | Order and product information/Your SKU | string |
| OFFER\_NAME | offerName | Order and product information/Product name | string |
| PRICE | price | Order and product information/Your price per item | number |
| COUNT | count | Order and product information/Quantity, units | integer |
| BATCH\_SIZE | batchSize | Order and product information/Sale quantum | integer |
| BATCH\_COUNT | batchCount | Order and product information/Quanta in the order | integer |
| BATCH\_PRICE | batchPrice | Order and product information/Price per quantum | number |
| WEIGHT | weight | Order and product information/Weight, kg | number |
| DIMENSIONAL\_WEIGHT | dimensionalWeight | Order and product information/Volumetric weight, kg | number |
| VOLUME | volume | Order and product information/Volume, l | number |
| LENGTH | length | Order and product information/Length, cm | number |
| WIDTH | width | Order and product information/Width, cm | number |
| HEIGHT | height | Order and product information/Height, cm | number |
| DIMENSIONS\_SUM | dimensionsSum | Order and product information/Sum of three dimensions, cm | number |
| LOCALITY\_INDEX | localityIndex | Order and product information/Share of local sales, % | string |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| FROM | from | Service information/From | string |
| TO | to | Service information/Destination | string |
| DELIVERY\_TYPE | deliveryType | Service information/Shipping method | string |
| TARIFF | tariff | Service information/Rate per item | number |
| UNIT | unit | Service information/Unit of measurement | string |
| MIN\_TARIFF | minTariff | Service information/Minimum rate per item | number |
| MAX\_TARIFF | maxTariff | Service information/Maximum rate per item | number |
| SERVICE\_PRICE\_BEFORE\_TARIFF | servicePriceBeforeTariff | Service information/Service price without rate restrictions | number |
| LOCALITY\_COEFFICIENT | localityCoefficient | Service information/Locality coefficient | number |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Delivery (middle mile)** (file **crossregional\_delivery**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Order and product information/Order or shipment number | integer |
| SHOP\_SKU | shopSku | Order and product information/Your SKU | string |
| OFFER\_NAME | offerName | Order and product information/Product name | string |
| PRICE | price | Order and product information/Your price per item | number |
| COUNT | count | Order and product information/Quantity, units | integer |
| WEIGHT | weight | Order and product information/Weight, kg | number |
| DIMENSIONAL\_WEIGHT | dimensionalWeight | Order and product information/Volumetric weight, kg | number |
| VOLUME | volume | Order and product information/Volume, l | number |
| LENGTH | length | Order and product information/Length, cm | number |
| WIDTH | width | Order and product information/Width, cm | number |
| HEIGHT | height | Order and product information/Height, cm | number |
| DIMENSIONS\_SUM | dimensionsSum | Order and product information/Sum of three dimensions, cm | number |
| LOCALITY\_INDEX | localityIndex | Order and product information/Share of local sales, % | string |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| FROM | from | Service information/From | string |
| TO | to | Service information/Destination | string |
| DELIVERY\_TYPE | deliveryType | Service information/Shipping method | string |
| TARIFF | tariff | Service information/Rate per item | number |
| UNIT | unit | Service information/Unit of measurement | string |
| MIN\_TARIFF | minTariff | Service information/Minimum rate per item | number |
| MAX\_TARIFF | maxTariff | Service information/Maximum rate per item | number |
| SERVICE\_PRICE\_BEFORE\_TARIFF | servicePriceBeforeTariff | Service information/Service price without rate restrictions | number |
| LOCALITY\_COEFFICIENT | localityCoefficient | Service information/Locality coefficient | number |
| NETTING | netting | Service information/Discount for participation in joint promotions | number |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Express delivery** (file **express\_delivery**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Order and product information/Order or shipment number | integer |
| SHOP\_SKU | shopSku | Order and product information/Your SKU | string |
| OFFER\_NAME | offerName | Order and product information/Product name | string |
| PRICE | price | Order and product information/Your price per item | number |
| COUNT | count | Order and product information/Quantity, units | integer |
| BATCH\_SIZE | batchSize | Order and product information/Sale quantum | integer |
| BATCH\_COUNT | batchCount | Order and product information/Quanta in the order | integer |
| BATCH\_PRICE | batchPrice | Order and product information/Price per quantum | number |
| WEIGHT | weight | Order and product information/Weight, kg | number |
| LENGTH | length | Order and product information/Length, cm | number |
| WIDTH | width | Order and product information/Width, cm | number |
| HEIGHT | height | Order and product information/Height, cm | number |
| DIMENSIONS\_SUM | dimensionsSum | Order and product information/Sum of three dimensions, cm | number |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| TARIFF | tariff | Service information/Rate per order/item | number |
| UNIT | unit | Service information/Unit of measurement | string |
| MIN\_TARIFF | minTariff | Service information/Minimum rate per item | number |
| MAX\_TARIFF | maxTariff | Service information/Maximum rate per item | number |
| SERVICE\_PRICE\_BEFORE\_TARIFF | servicePriceBeforeTariff | Service information/Service price without rate restrictions | number |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Delivery from abroad** (file **delivery\_from\_abroad**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Order information/Order or shipment number | integer |
| PARCELS\_COUNT | parcelsCount | Order information/Number of products in the order (items) | integer |
| WEIGHT | weight | Order information/Total weight of items in the order, kg | number |
| WEIGHT\_ROUNDED | weightRounded | Order information/Weight after rounding, kg | number |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| FROM | from | Service information/From | string |
| TO | to | Service information/Destination | string |
| SHIPPING\_TARIFF | shippingTariff | Service information/Rate for shipment | number |
| TARIFF\_FOR\_WEIGHT | tariffForWeight | Service information/Rate per 1 kg | number |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Payment acceptance** (file **payment\_accepting**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Service information/Order or shipment number | integer |
| SHOP\_SKU | shopSku | Service information/Your SKU | string |
| OFFER\_NAME | offerName | Service information/Product name | string |
| BUYER\_PAID | buyerPaid | Service information/Paid by buyer | number |
| TARIFF | tariff | Service information/Rate per item | number |
| UNIT | unit | Service information/Unit of measurement | string |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |
| RECORD\_TYPE | recordType | Service information/Record type | string |

Sheet **Payment transfer** (file **payment\_transfer**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Service information/Order or shipment number | integer |
| SHOP\_SKU | shopSku | Service information/Your SKU | string |
| OFFER\_NAME | offerName | Service information/Product name | string |
| MERCHANT\_PRICE | merchantPrice | Service information/Your price | number |
| BUYER\_PAID | buyerPaid | Service information/Paid by buyer | number |
| TARIFF\_FOR\_TRANSFER | tariffForTransfer | Service information/Transfer rate, before 28.02.26 - % of the paid amount, after 1.03.2026 - % of your price | number |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |
| RECORD\_TYPE | recordType | Service information/Record type | string |

Sheet **Order for payment transfer** (file **money\_withdraw**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Service information/Order or shipment number | integer |
| SHOP\_SKU | shopSku | Service information/Your SKU | string |
| OFFER\_NAME | offerName | Service information/Product name | string |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| ITEM\_PRICE | itemPrice | Service information/Your price per item | number |
| TARIFF\_FOR\_TRANSFER | tariffForTransfer | Service information/Transfer rate, before 28.02.26 - % of the paid amount, after 1.03.2026 - % of your price | number |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |
| RECORD\_TYPE | recordType | Service information/Record type | string |

Sheet **Product booking** (file **item\_booking**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Order and product information/Order or shipment number | integer |
| ORDER\_CREATION\_DATE\_TIME | orderCreationDateTime | Order and product information/Order creation date | string |
| SHOP\_SKU | shopSku | Order and product information/Your SKU | string |
| OFFER\_NAME | offerName | Order and product information/Product name | string |
| PRICE | price | Order and product information/Your price per item | number |
| COUNT | count | Order and product information/Quantity, units | integer |
| PAYMENT\_TYPE | paymentType | Order and product information/Payment acceptance method | string |
| QUALITY\_INDEX | qualityIndex | Order and product information/Quality index value | string |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| TARIFF | tariff | Service information/Rate per item | number |
| UNIT | unit | Service information/Unit of measurement | string |
| MIN\_TARIFF | minTariff | Service information/Minimum rate per item | number |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| AMOUNT\_WITHOUT\_BONUSES | amountWithoutBonuses | Service information/Price of service without discounts and surcharges | number |
| FEE\_BENEFIT\_TARIFF | feeBenefitTariff | Service price decrease (discount) and increase/Removals and rewards/Rate, % | number |
| FEE\_BENEFIT\_DISCOUNT | feeBenefitDiscount | Service price decrease (discount) and increase/Removals and rewards/Discount based on the minimum tariff | number |
| DAYS\_OF\_DELAY | daysOfDelay | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Delay in shipment or delivery, days | integer |
| LATE\_ORDER\_EXECUTION\_FEE\_TARIFF | lateOrderExecutionFeeTariff | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Rate for late shipment or delivery, % of placement rate | number |
| CANCELLATION\_ORDER\_FEE\_TARIFF | cancellationOrderFeeTariff | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Rate when canceled due to seller's fault, % of placement rate | number |
| QUALITY\_INDEX\_MIN\_TARIFF | qualityIndexMinTariff | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Min price per item | number |
| QUALITY\_INDEX\_MAX\_TARIFF | qualityIndexMaxTariff | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Max price per item | number |
| QUALITY\_INDEX\_AMOUNT | qualityIndexAmount | Service price decrease (discount) and increase/Cancellations due to seller's fault, late shipment or delivery/Service price change | number |
| INDIVIDUAL\_DISCOUNT | individualDiscount | Service price decrease (discount) and increase/Other discounts/Custom discount for service | number |
| LOYALTY\_DISCOUNT | loyaltyDiscount | Service price decrease (discount) and increase/Other discounts/Loyalty discount | number |
| TOTAL\_AMOUNT | totalAmount | Service cost | number |

Sheet **Paid storage through May 31, 2022** (file **paid\_storage\_before\_31-05-22**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| SHOP\_SKU | shopSku | Service information/Your SKU | string |
| MARKET\_SKU | marketSku | Service information/SKU in Yandex | string |
| OFFER\_NAME | offerName | Service information/Product name | string |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| COUNT | count | Service information/Quantity, units | integer |
| WEIGHT | weight | Service information/Weight, kg | number |
| LENGTH | length | Service information/Length, cm | number |
| WIDTH | width | Service information/Width, cm | number |
| HEIGHT | height | Service information/Height, cm | number |
| DIMENSIONS\_SUM | dimensionsSum | Service information/Sum of three dimensions, cm | number |
| TARIFF | tariff | Service information/Rate per item | number |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Paid storage from June 1, 2022** (file **paid\_storage\_after\_01-06-22**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| CATEGORY | category | Service information/Category | string |
| SHOP\_SKU | shopSku | Service information/Your SKU | string |
| OFFER\_NAME | offerName | Service information/Product name | string |
| WAREHOUSE | warehouse | Service information/Warehouse or cluster | string |
| AVG\_STOCK\_LITERS | avgStockLiters | Service information/Average daily volume of goods in stock, liters | number |
| AVG\_SOLD\_LITERS | avgSoldLiters | Service information/Average daily volume of goods sold, liters | number |
| TURNOVER\_DAYS | turnoverDays | Service information/Turnover, days | string |
| LENGTH\_PRODUCT\_M | lengthProductM | Service information/Length of the product unit, m | string |
| WIDTH\_PRODUCT\_M | widthProductM | Service information/Product unit width, m | string |
| HEIGHT\_PRODUCT\_M | heightProductM | Service information/The height of the product unit, m | string |
| COUNT\_PRODUCT\_UNIT | countProductUnit | Service information/Number of product units, pcs. | string |
| VOLUME\_UNITS\_OF\_GOODS | volumeUnitsOfGoods | Service information/The volume of all units of goods, cubic meters | string |
| MEASUREMENT\_UNIT | measurementUnit | Service information/Unit of measurement | string |
| TARIFF | tariff | Service information/Rate | number |
| TRANSACTION\_TYPE | transactionType | Service information/Transaction type | string |
| STORAGE\_PERIOD | storagePeriod | Service information/Number of storage days according to rate | integer |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| PAID\_STORAGE | paidStorage | Service information/Cost of paid storage | number |

Sheet **Supply via transit warehouse** (file **delivery\_via\_transit\_warehouse**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| MARKET\_DELIVERY\_ID | marketDeliveryId | Service information/Yandex Market delivery number | string |
| WAREHOUSE\_DELIVERY\_ID | warehouseDeliveryId | Service information/Supply number in warehouse | integer |
| SERVICES\_COLUMN\_MANY\_WAREHOUSES\_SUPPLY | servicesColumnManyWarehousesSupply | Service information/Supply for multiple warehouses | string |
| SERVICES\_COLUMN\_VDC\_DIRECTIONS\_COUNT | servicesColumnVdcDirectionsCount | Service information/The number of destinations reached in the supply | integer |
| IS\_BOX | isBox | Service information/Pallet or box | string |
| TURBO\_PERCENTAGE | turboPercentage | Service information/The share of turbo in the supply, % | number |
| TARIFF | tariff | Service information/Rate per item | number |
| BOX\_COUNT | boxCount | Service information/Number of pallets or boxes | integer |
| DISCOUNT\_PERCENT | discountPercent | Service information/Discount, % | number |
| DISCOUNT\_AMOUNT | discountAmount | Service information/Discount | number |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Acceptance of surplus products at warehouse** (file **reception\_of\_surplus**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| MARKET\_DELIVERY\_ID | marketDeliveryId | Service information/Yandex Market delivery number | string |
| WAREHOUSE\_DELIVERY\_ID | warehouseDeliveryId | Service information/Supply number in warehouse | integer |
| SHOP\_SKU | shopSku | Service information/Your SKU | string |
| TARIFF | tariff | Service information/Rate per item | number |
| COUNT | count | Service information/Quantity, units | integer |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |
| PAYMENT\_TYPE | paymentType | Service information/Accrual type | string |

Sheet **Applying the marking sign** (file **product\_marking**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| MARKET\_DELIVERY\_ID | marketDeliveryId | Service information/Yandex Market delivery number | integer |
| WAREHOUSE\_DELIVERY\_ID | warehouseDeliveryId | Service information/Supply number in warehouse | string |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| TARIFF | tariff | Service information/Rate per item | number |
| COUNT | count | Service information/Quantity, units | integer |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Removal from warehouse, sorting center, order pickup point** (file **export\_from\_warehouse**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| MARKET\_REQUEST\_ID | marketRequestId | Service information/Yandex Market request number | string |
| WAREHOUSE\_REQUEST\_ID | warehouseRequestId | Service information/Request number in warehouse | string |
| WAREHOUSE | warehouse | Service information/Warehouse | string |
| SHOP\_SKU | shopSku | Service information/Your SKU | string |
| OFFER\_NAME | offerName | Service information/Product name | string |
| STOCK | stock | Service information/Stock | string |
| ESTIMATED\_COST | estimatedCost | Service information/Estimated price | number |
| COUNT | count | Service information/Quantity, units | integer |
| WEIGHT | weight | Service information/Weight, kg | number |
| LENGTH | length | Service information/Length, cm | number |
| WIDTH | width | Service information/Width, cm | number |
| HEIGHT | height | Service information/Height, cm | number |
| DIMENSIONS\_SUM | dimensionsSum | Service information/Sum of three dimensions, cm | number |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| TARIFF | tariff | Service information/Rate per item | number |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Order pickup arrangement** (file **intake\_logistics**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Service information/Order or shipment number | integer |
| OFFER\_NAME | offerName | Service information/Product name | string |
| GOODS\_COUNT | goodsCount | Service information/Number of products (items) | integer |
| CARGO\_TYPE | cargoType | Service information/Product type | string |
| WEIGHT | weight | Service information/Weight, kg | number |
| DIMENSIONAL\_WEIGHT | dimensionalWeight | Service information/Volumetric weight, kg | number |
| LENGTH | length | Service information/Length, cm | number |
| WIDTH | width | Service information/Width, cm | number |
| HEIGHT | height | Service information/Height, cm | number |
| DIMENSIONS\_SUM | dimensionsSum | Service information/Sum of three dimensions, cm | number |
| ORDER\_COUNT | orderCount | Service information/Order quantity | integer |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| UNIT\_NAME | unitName | Service information/What the rate is applied to | string |
| TARIFF | tariff | Service information/Rate per order/item | number |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |
| RECORD\_TYPE | recordType | Service information/Record type | string |

Sheet **Processing orders in the sorting center or order pickup point** (file **order\_processing**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Service information/Order or shipment number | integer |
| BOX\_EXTERNAL\_ID | boxExternalId | Service information/Return package number (box bar code) | string |
| LOCATION | location | Service information/Place of order shipment | string |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| TARIFF | tariff | Service information/Rate per order or shipment | number |
| MIN\_AMOUNT | minAmount | Service information/Minimum amount | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |
| RECORD\_TYPE | recordType | Service information/Record type | string |

Sheet **Processing orders in the warehouse** (file **order\_processing\_on\_warehouse**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_ID | orderId | Service information/Order or shipment number | integer |
| BOX\_EXTERNAL\_ID | boxExternalId | Service information/Return package number (box bar code) | string |
| TARIFF | tariff | Service information/Rate for shipment | number |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Storage of unpurchased goods and returns** (file **storage\_of\_returns**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| RESUPPLY\_TYPE | resupplyType | Service information/Return or non-purchase | string |
| ORDER\_ID | orderId | Service information/Order or shipment number | integer |
| RETURN\_ID | returnId | Service information/Return number | integer |
| RETURN\_COUNT | returnCount | Service information/Number of returned products (items) | integer |
| UNREDEEMED\_ORDER\_TARIFF | unredeemedOrderTariff | Service information/Rate for storing unpurchased order | number |
| RETURN\_TARIFF | returnTariff | Service information/Rate for storing return | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |
| RECORD\_TYPE | recordType | Service information/Record type | string |

Sheet **Resale commission** (file **expropriation**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ORDER\_NUMBER | orderNumber | Order and product information/Order or shipment number | integer |
| SKU | sku | Order and product information/Your SKU | string |
| PRODUCT\_NAME | productName | Order and product information/Product name | string |
| MERCHANT\_PRICE | merchantPrice | Order and product information/Your price | number |
| SELL\_PRICE | sellPrice | Order and product information/Sale price | number |
| SERVICE | service | Service information/Service | string |
| TARIFF\_PER\_ITEM | tariffPerItem | Service information/Rate per item | number |
| MEASUREMENT\_UNIT | measurementUnit | Service information/Unit of measurement | string |
| DATE\_TIME | dateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| FULL\_PRICE | fullPrice | Service information/Service price | number |

Sheet **Disposal arrangement** (file **utilization**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| UTILIZATION\_REQUEST\_ID | utilizationRequestId | Service information/Disposal request number | string |
| UTILIZATION\_REQUEST\_DATE\_TIME | utilizationRequestDateTime | Service information/Date and time of disposal request creation | string |
| SHOP\_SKU | shopSku | Service information/Your SKU | string |
| OFFER\_NAME | offerName | Service information/Product name | string |
| COUNT | count | Service information/Quantity, units | integer |
| WEIGHT | weight | Service information/Weight, kg | number |
| LENGTH | length | Service information/Length, cm | number |
| WIDTH | width | Service information/Width, cm | number |
| HEIGHT | height | Service information/Height, cm | number |
| DIMENSIONS\_SUM | dimensionsSum | Service information/Sum of three dimensions, cm | number |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| TARIFF | tariff | Service information/Rate | number |
| SERVICE\_DATE\_TIME | serviceDateTime | Service information/Service date and time | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Extended access to services** (file **extended\_service\_access**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| SECURITY\_PAYMENT\_ID | securityPaymentId | Service information/Security payment number | string |
| SECURITY\_PAYMENT\_DATE | securityPaymentDate | Service information/Security payment date | string |
| SECURITY\_PAYMENT\_AMOUNT | securityPaymentAmount | Service information/Security payment amount | number |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| TARIFF | tariff | Service information/Rate | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Subscriptions** (file **business\_subscription**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| TARIFF | tariff | Service information/Rate per month | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |
| COMMENTARY | commentary | Service information/Commentary | string |

Sheet **Personal manager** (file **personal\_manager**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| TARIFF | tariff | Service information/Rate per month | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |
| COMMENTARY | commentary | Service information/Commentary | string |

Sheet **Mailing** (file **mailing**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ADVERTISER\_ID | advertiserId | Service information/Advertiser ID | integer |
| CAMPAIGN\_ID | campaignId | Service information/Campaign number | integer |
| CAMPAIGN\_NAME | campaignName | Service information/Campaign name | string |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| EVENTS\_COUNT | eventsCount | Service information/Number of impressions | integer |
| DAILY\_LIMIT | dailyLimit | Service information/Budget | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| LIMIT\_TYPE | limitType | Service information/Budget type | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Advertising on external platforms** (file **web**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ADVERTISER\_ID | advertiserId | Service information/Advertiser ID | integer |
| CAMPAIGN\_ID | campaignId | Service information/Campaign number | integer |
| CAMPAIGN\_NAME | campaignName | Service information/Campaign name | string |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| EVENTS\_COUNT | eventsCount | Service information/Number of impressions | integer |
| DAILY\_LIMIT | dailyLimit | Service information/Budget | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| LIMIT\_TYPE | limitType | Service information/Budget type | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **TV advertising** (file **tv**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ADVERTISER\_ID | advertiserId | Service information/Advertiser ID | integer |
| CAMPAIGN\_ID | campaignId | Service information/Campaign number | integer |
| CAMPAIGN\_NAME | campaignName | Service information/Campaign name | string |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| EVENTS\_COUNT | eventsCount | Service information/Number of impressions | integer |
| DAILY\_LIMIT | dailyLimit | Service information/Budget | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| LIMIT\_TYPE | limitType | Service information/Budget type | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Advertising on the Market** (file **yandex-market**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ADVERTISER\_ID | advertiserId | Service information/Advertiser ID | integer |
| CAMPAIGN\_ID | campaignId | Service information/Campaign number | integer |
| CAMPAIGN\_NAME | campaignName | Service information/Campaign name | string |
| SERVICE\_NAME | serviceName | Service information/Service | string |
| EVENTS\_COUNT | eventsCount | Service information/Number of impressions | integer |
| DAILY\_LIMIT | dailyLimit | Service information/Budget | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| LIMIT\_TYPE | limitType | Service information/Budget type | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

Sheet **Video banners in taxi** (file **pads**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| PLACEMENT\_MODEL | placementModel | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| PARTNER\_NAME | partnerName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| ADVERTISER\_ID | advertiserId | Service information/Advertiser ID | integer |
| CAMPAIGN\_ID | campaignId | Service information/Campaign number | integer |
| CAMPAIGN\_NAME | campaignName | Service information/Campaign name | string |
| SURFACE\_TYPE | surfaceType | Service information/Service | string |
| EVENTS\_COUNT | eventsCount | Service information/Number of impressions | integer |
| DAILY\_LIMIT | dailyLimit | Service information/Budget | number |
| SERVICE\_DATE | serviceDate | Service information/Service date | string |
| ACT\_DATE | actDate | Service information/Certificate creation date | string |
| LIMIT\_TYPE | limitType | Service information/Budget type | string |
| SERVICE\_PRICE | servicePrice | Service information/Service price | number |

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/united-marketplace-services/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |
| *language* | **Type**: string  The language of the report or document. Language of the report:   - `RU` — Russian language. - `EN` — English language.   *Enum:* `RU`, `EN` |

#### Body

application/json

```
{
  "businessId": 1,
  "dateTimeFrom": "2025-01-01T00:00:00Z",
  "dateTimeTo": "2025-01-01T00:00:00Z",
  "dateFrom": "2025-08-22",
  "dateTo": "2025-01-01",
  "yearFrom": 2025,
  "monthFrom": 12,
  "yearTo": 2025,
  "monthTo": 12,
  "placementPrograms": [
    "FBS"
  ],
  "inns": [
    "example"
  ],
  "campaignIds": [
    1
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *campaignIds* | **Type**: integer[] | null  The list of campaign IDs of those stores that are needed in the report.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   1 ] ``` |
| *dateFrom* | **Type**: string<date>  The beginning of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-08-22` |
| *dateTimeFrom* | **Type**: string<date-time>  The beginning of the period, inclusive.  *Example:* `2025-01-01T00:00:00Z` |
| *dateTimeTo* | **Type**: string<date-time>  End of the period, inclusive. Maximum period — 3 months.  *Example:* `2025-01-01T00:00:00Z` |
| *dateTo* | **Type**: string<date>  End of the period, inclusive. Maximum period — 3 months.  Date format: `YYYY-MM-DD`.  *Example:* `2025-01-01` |
| *inns* | **Type**: string[] | null  The list of INN's that are needed in the report.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *monthFrom* | **Type**: integer  The month number.  *Min value:* `1`  *Max value:* `12` |
| *monthTo* | **Type**: integer  The month number.  *Min value:* `1`  *Max value:* `12` |
| *placementPrograms* | **Type**: string[] | null  The list of models that are needed in the report.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "FBS" ] ``` |
| *yearFrom* | **Type**: integer  Year. |
| *yearTo* | **Type**: integer  Year. |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Closing documents

`POST https://api.partner.market.yandex.ru/v2/reports/closure-documents/generate`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a ZIP archive with closing documents in the format PDF for the specified month.

Состав документов в зависимости от типа договора

- **Placement agreement**

  - the act of rendered services
  - the invoice
  - summary report on statistics data
  - report on the execution of the assignment and on the settlement of mutual claims (agent's report)
- **Promotion agreement** (not concluded in Russia after September 30, 2024)

  - the act of rendering services
  - the invoice if the tax scheme requires it
- **Marketing agreement**

  - the act of rendered services
  - the invoice
  - advance payment invoice
  - personal account statement
  - details of the report

You can find out the generation status and get a link to the archive using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/closure-documents/generate
```

#### Body

application/json

```
{
  "campaignId": 1,
  "monthOfYear": {
    "year": 2025,
    "month": 12
  },
  "contractTypes": [
    "INCOME"
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *monthOfYear* | **Type**: object |  |  | | --- | --- | | *month* | **Type**: integer  The month number.  *Min value:* `1`  *Max value:* `12` | | *year* | **Type**: integer  Year. |  Month and year. **Example** ``` {   "year": 2025,   "month": 12 } ``` |
| *contractTypes* | **Type**: string[] | null  Types of contracts that require closing documents.  If you do not specify them, the archive with documents for all found contracts will be returned.  *Min items:* `1`  *Max items:* `3`  *Unique items:* `true` **Example** ``` [   "INCOME" ] ``` |

### Responses

### 200 OK

ZIP archive with closing documents in the format PDF.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Report on convergence with closing documents

`POST https://api.partner.market.yandex.ru/v2/reports/closure-documents/detalization/generate`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of a report on convergence with closing documents, depending on the type of contract.

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Order execution report** (file **period\_closure\_income\_summary**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| PAYMENTS | payments | Report payments | string |
| PAYMENTS\_DESCRIPTION | paymentsDescription | What are these payments? | string |
| PAYMENT\_SUM | paymentSum | Payment amount\* | number |

Sheet **Received from consumers** (file **period\_closure\_income\_payments**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Sheet **Returned to consumers** (file **period\_closure\_income\_refunds**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Sheet **Sold on behalf of the customer** (file **period\_closure\_income\_sold\_refunds**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Sheet **Returned sold items** (file **period\_closure\_income\_sold\_defect\_refunds**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Sheet **Withheld for Yandex Market services** (file **period\_closure\_income\_fees**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Sheet **Fines withheld** (file **period\_closure\_income\_fines**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Sheet **Compensation from Yandex Market** (file **period\_closure\_income\_compensations**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Sheet **Premium** (file **period\_closure\_income\_netting**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Sheet **Premium correction** (file **period\_closure\_income\_premium\_correction**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Sheet **Acquired the right of claim** (file **period\_closure\_income\_cession**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Sheet **To be transferred to you** (file **period\_closure\_income\_will\_be\_paid**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Sheet **Transferred to your account** (file **period\_closure\_income\_paid**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Explanation of the report columns:

Sheet **Certificate of promotion services** (file **period\_closure\_outcome\_summary**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| SERVICES | services | Services in the certificate | string |
| SERVICES\_DESCRIPTION | servicesDescription | Compensation for this service | string |
| SERVICES\_SUM | servicesSum | Service cost\* | number |

Sheet **Marketplace discounts** (file **period\_closure\_outcome\_subsidy**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Sheet **Yandex Plus points** (file **period\_closure\_outcome\_plus**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Sheet **Bonus for completing challenge** (file **period\_closure\_outcome\_benefits**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

Sheet **Marketplace discounts on delivery** (file **period\_closure\_outcome\_delivery**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| BUSINESS\_ID | businessId | Business information/Business account ID | integer |
| MODEL | model | Business information/Operation models | string |
| PARTNER\_ID | partnerId | Business information/Store IDs | integer |
| SHOP\_NAME | shopName | Business information/Store names | string |
| INN | inn | Business information/INN (taxpayer identification number) | string |
| PLACEMENT\_CONTRACT | placementContract | Business information/Agreement numbers for placement | string |
| PROMOTION\_CONTRACT | promotionContract | Business information/Agreement numbers for promotion | string |
| TRANSACTION\_DATE | transactionDate | Payment information/Transaction date | string |
| TRANSACTION\_ID | transactionId | Payment information/Transaction ID | string |
| ORDER\_ID | orderId | Payment information/Number of order or certificate of services rendered | integer |
| SHOP\_ORDER\_ID | shopOrderId | Payment information/Your order number | string |
| ORDER\_CREATION\_DATE | orderCreationDate | Payment information/The date of the order or certificate of services rendered | string |
| CLAIM\_NUMBER | claimNumber | Payment information/Claim number and date | string |
| ORDER\_TYPE | orderType | Payment information/Order type | string |
| OFFER\_ID | offerId | Payment information/Your SKU | string |
| OFFER\_NAME | offerName | Payment information/Product name | string |
| COUNT | count | Payment information/Quantity, units | integer |
| TRANSACTION\_SUM | transactionSum | Payment information/Transaction amount | number |
| TRANSACTION\_TYPE | transactionType | Payment information/Transaction type | string |
| TRANSACTION\_SOURCE | transactionSource | Payment information/Transaction source | string |
| PAYMENT\_STATUS | paymentStatus | Payment information/Status | string |
| BANK\_ORDER\_DATE | bankOrderDate | Payment information/Payment order date | string |
| BANK\_ORDER\_ID | bankOrderId | Payment information/Payment order number | integer |
| BANK\_ORDER\_SUM | bankOrderSum | Payment information/Payment order amount or the amount withheld for services | number |

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/closure-documents/detalization/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |

#### Body

application/json

```
{
  "campaignId": 1,
  "monthOfYear": {
    "year": 2025,
    "month": 12
  },
  "contractType": "INCOME"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` |
| *contractType* | **Type**: string  Type of agreement:   - `INCOME` — the accommodation agreement. - `OUTCOME` — the promotion agreement.   *Enum:* `INCOME`, `OUTCOME`, `MARKETING` |
| *monthOfYear* | **Type**: object |  |  | | --- | --- | | *month* | **Type**: integer  The month number.  *Min value:* `1`  *Max value:* `12` | | *year* | **Type**: integer  Year. |  Month and year. **Example** ``` {   "year": 2025,   "month": 12 } ``` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Marketing Account Report

`POST https://api.partner.market.yandex.ru/v1/businesses/{businessId}/reports/marketing-detalization/generate`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of the marketing account report.

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Полки** (file **advertiser\_operations\_shelf**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| SURFACE | surface | Площадки | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Буст продаж, оплата за показы** (file **advertiser\_operations\_cpm\_boost**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| SURFACE | surface | Площадки | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Товарные баннеры** (file **advertiser\_operations\_product\_banners**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| SURFACE | surface | Площадки | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Буст продаж, оплата за продажи** (file **advertiser\_operations\_cpa\_auction\_promotion**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Баннеры (бронирование)** (file **advertiser\_operations\_package\_banners**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| SURFACE | surface | Площадки | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Баннеры (аукцион)** (file **advertiser\_operations\_auction\_banners**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| SURFACE | surface | Площадки | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Баннеры кликаут (бронирование)** (file **advertiser\_operations\_package\_banners\_clickout**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Баннеры кликаут (аукцион)** (file **advertiser\_operations\_auction\_banners\_clickout**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Пуши (бронирование)** (file **advertiser\_operations\_package\_pushes**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| SURFACE | surface | Площадки | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Пуши (аукцион)** (file **advertiser\_operations\_auction\_pushes**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| SURFACE | surface | Площадки | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Поп-ап уведомления (бронирование)** (file **advertiser\_operations\_package\_popups**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| SURFACE | surface | Площадки | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Поп-ап уведомления (аукцион)** (file **advertiser\_operations\_auction\_popups**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| SURFACE | surface | Площадки | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Полки с оплатой по дням** (file **advertiser\_operations\_cpd\_promotion**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| SURFACE | surface | Площадки | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Рекламные материалы** (file **advertiser\_operations\_marketing\_promo\_yandex\_market**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| SERVICE\_TYPE | serviceType | Тип услуги | string |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Реклама на внешних площадках** (file **advertiser\_operations\_marketing\_promo\_web**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| SERVICE\_TYPE | serviceType | Тип услуги | string |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Реклама на внешних площадках-М** (file **advertiser\_operations\_marketing\_promo\_web\_mark**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| SERVICE\_TYPE | serviceType | Тип услуги | string |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **ТВ реклама** (file **advertiser\_operations\_marketing\_promo\_tv**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| SERVICE\_TYPE | serviceType | Тип услуги | string |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Рассылка по сегментам** (file **advertiser\_operations\_marketing\_promo\_mailing**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| SERVICE\_TYPE | serviceType | Тип услуги | string |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Организация и проведение маркет** (file **advertiser\_operations\_marketing\_promo\_for\_sales**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| SERVICE\_TYPE | serviceType | Тип услуги | string |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Специальные размещения** (file **advertiser\_operations\_marketing\_promo\_adfox**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| SERVICE\_TYPE | serviceType | Тип услуги | string |
| CAMPAIGN\_NAME | campaignName | Кампания | string |
| OPERATION\_TYPE | operationType | Тип операции | string |
| CABINET\_TYPE | cabinetType | Тип кабинета | string |
| CABINET\_NAME | cabinetName | Название кабинета | string |

Sheet **Отзывы за баллы** (file **advertiser\_operations\_paid\_opinion**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SUM | sum | Сумма (с НДС), ₽ | number |
| BRAND | brand | Бренд | string |
| CATEGORY | category | Категория | string |
| MODEL | model | Товар | string |
| MARKET\_URL | marketUrl | Ссылка на Маркет | string |

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/businesses/{businessId}/reports/marketing-detalization/generate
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
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |
| *sourceType* | **Type**: string  Indicates the type of cabinet that the method is being called on behalf of:   - `SELLER` — seller.   Cabinet type:   - `SELLER` — seller. - `ADVERTISER` — the advertiser.   *Enum:* `SELLER`, `ADVERTISER` |

#### Body

application/json

```
{
  "monthOfYear": {
    "year": 2025,
    "month": 12
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *monthOfYear* | **Type**: object |  |  | | --- | --- | | *month* | **Type**: integer  The month number.  *Min value:* `1`  *Max value:* `12` | | *year* | **Type**: integer  Year. |  Month and year. **Example** ``` {   "year": 2025,   "month": 12 } ``` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Impression Boost Report

`POST https://api.partner.market.yandex.ru/v2/reports/shows-boost/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- promotion:read-only — [View promotion information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of a summary report on the boost of impressions for the specified period. [What is a boost of impressions?](https://yandex.ru/support/marketplace/ru/marketing/boost-shows)

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Отчёт по кампаниям** (file **business\_shows\_boost\_consolidated\_campaigns**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| SALE\_CAMPAIGN\_ID | saleCampaignId | ID кампании | integer |
| SALE\_CAMPAIGN\_NAME | saleCampaignName | Название кампании | string |
| SHOWS | shows | Показы, шт. | integer |
| COVERAGE | coverage | Охват, чел. | integer |
| CLICKS | clicks | Клики, шт. | integer |
| CTR | ctr | CTR, % | number |
| SHOWS\_FREQUENCY | showsFrequency | Частота показа | number |
| CART\_ADDITION | cartAddition | Добавления в корзину, шт. | integer |
| ORDERED\_COUNT | orderedCount | Заказанные товары, шт. | integer |
| CONVERSION | conversion | Конверсия в заказы, % | number |
| ORDERED\_AMOUNT | orderedAmount | Стоимость заказанных товаров, ₽ | number |
| CPO | cpo | СРО, ₽ | number |
| COST | cost | Расчётные расходы, ₽ | number |
| COST\_SHARE | costShare | Доля расчетных расходов от выручки с бустом продаж с оплатой за показы | number |
| CPM | cpm | CPM, ₽ | number |
| REAL\_COST | realCost | Фактические расходы, ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |

Sheet **Отчёт по товарам** (file **business\_shows\_boost\_consolidated\_offers**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| OFFER\_ID | offerId | Ваш SKU | string |
| OFFER\_NAME | offerName | Название товара | string |
| SHOWS | shows | Показы товаров с бустом продаж с оплатой за показы | integer |
| CLICKS | clicks | Клики по товарам с бустом продаж с оплатой за показы | integer |
| CART\_ADDITION | cartAddition | Добавления в корзину с бустом продаж с оплатой за показы | integer |
| ORDERED\_COUNT | orderedCount | Заказанные товары с бустом продаж с оплатой за показы | integer |
| CPM | cpm | CPM | number |
| COST | cost | Расчётные расходы на буст продаж с оплатой за показы, ₽ | number |
| ORDERED\_AMOUNT | orderedAmount | Выручка с бустом продаж с оплатой за показы | number |
| SALES\_CAMPAIGN\_IDS | salesCampaignIds | ID кампаний | string |
| SALES\_CAMPAIGN\_NAMES | salesCampaignNames | Названия кампаний | string |

Ограничения по тарифному плану

The data upload period and the number of reports generated at the same time depend on your data plan:

- **Without subscription or the "Light" tariff** — data for the last 90 days is available, and 1 report can be generated at a time
- **The "Medium" tariff** — data for the last 400 days is available, and up to 10 reports can be generated simultaneously

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/shows-boost/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |
| *sourceType* | **Type**: string  Indicates the type of cabinet that the method is being called on behalf of:   - `SELLER` — seller.   Cabinet type:   - `SELLER` — seller. - `ADVERTISER` — the advertiser.   *Enum:* `SELLER`, `ADVERTISER` |

#### Body

application/json

```
{
  "businessId": 1,
  "dateFrom": "2025-08-22",
  "dateTo": "2025-09-22",
  "attributionType": "CLICKS"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *attributionType* | **Type**: string  Attribution type:   - `CLICKS` — by clicks. - `SHOWS` — by impressions.     For information about which data in the report depends and does not depend on the type of attribution, read [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/marketing/shelf#stats).  *Enum:* `CLICKS`, `SHOWS` |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *dateFrom* | **Type**: string<date>  The beginning of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-08-22` |
| *dateTo* | **Type**: string<date>  End of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-09-22` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Sales Boost Report

`POST https://api.partner.market.yandex.ru/v2/reports/boost-consolidated/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- promotion:read-only — [View promotion information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of a summary report on the sales boost for the specified period. [What is a sales boost?](https://yandex.ru/support/marketplace/ru/marketing/campaigns)

The report contains information on all campaigns created both through the API and in the dashboard.

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Сводный отчет** (file **business\_boost\_consolidated**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| SHOP\_SKU | shopSku | Ваш SKU | string |
| OFFER\_NAME | offerName | Название товара | string |
| SHOWS\_WITH\_FEE | showsWithFee | Показы товара с бустом, шт. | integer |
| SHOWS | shows | Все показы товара, шт. | integer |
| CLICKS\_VENDOR\_WITH\_FEE | clicksVendorWithFee | Клики по товару с бустом, шт. | integer |
| CLICKS\_VENDOR | clicksVendor | Все клики по товару, шт. | integer |
| CLICKS\_CPA\_WITH\_FEE | clicksCpaWithFee | Добавления в корзину товаров с бустом, шт. | integer |
| CLICKS\_CPA | clicksCpa | Все добавления товаров в корзину, шт. | integer |
| ORDER\_ITEMS\_WITH\_FEE | orderItemsWithFee | Заказанные товары с бустом, шт. | integer |
| ORDER\_ITEMS | orderItems | Все заказанные товары, шт. | integer |
| ORDER\_ITEMS\_DELIVERED\_WITH\_FEE | orderItemsDeliveredWithFee | Доставленные товары с бустом, шт. | integer |
| ORDER\_ITEMS\_DELIVERED | orderItemsDelivered | Всего доставлено товаров, шт. | integer |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |
| COST\_REVENUE\_RATIO | costRevenueRatio | Доля расходов на буст от выручки с бустом, % | number |
| REVENUE\_SHARE | revenueShare | Доля выручки с бустом от всей выручки, % | number |
| SALES\_CAMPAIGN\_IDS | salesCampaignIds | ID кампаний | string |
| SALES\_CAMPAIGN\_NAMES | salesCampaignNames | Названия кампаний | string |
| BILLED\_AMOUNT | billedAmount | Расходы на буст,.\* | number |
| AVERAGE\_BOOST\_COST | averageBoostCost | Средняя стоимость буста,.\* | number |
| ORDERS\_GVM\_DELIVERED\_WITH\_FEE | ordersGvmDeliveredWithFee | Выручка с бустом,.\* | number |
| ORDERS\_GVM\_DELIVERED | ordersGvmDelivered | Вся выручка,.\* | number |

Ограничения по тарифному плану

The data upload period and the number of reports generated at the same time depend on your data plan:

- **Without subscription or the "Light" tariff** — data for the last 90 days is available, and 1 report can be generated at a time
- **The "Medium" tariff** — data for the last 400 days is available, and up to 10 reports can be generated simultaneously

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/boost-consolidated/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |
| *sourceType* | **Type**: string  Indicates the type of cabinet that the method is being called on behalf of:   - `SELLER` — seller.   Cabinet type:   - `SELLER` — seller. - `ADVERTISER` — the advertiser.   *Enum:* `SELLER`, `ADVERTISER` |

#### Body

application/json

```
{
  "businessId": 1,
  "dateFrom": "2025-08-22",
  "dateTo": "2025-09-22"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *dateFrom* | **Type**: string<date>  The beginning of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-08-22` |
| *dateTo* | **Type**: string<date>  End of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-09-22` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Shelf Report

`POST https://api.partner.market.yandex.ru/v2/reports/shelf-statistics/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- promotion:read-only — [View promotion information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of a summary report on the shelves — ad blocks with a banner or video and a set of products. Read more about them [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/marketing/shelf).

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Общий отчет** (file **shelfs\_statistics\_summary**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| INCUT\_ID | incutId | ID кампании | integer |
| TITLE | title | Название кампании | string |
| IMPRESSIONS | impressions | Показы, шт. | integer |
| COVERAGE | coverage | Охват, чел. | integer |
| CLICKS | clicks | Клики, шт. | integer |
| CTR | ctr | CTR, % | number |
| AVERAGE\_IMPRESSION\_FREQUENCY | averageImpressionFrequency | Частота показа | number |
| TO\_CART | toCart | Добавления в корзину, шт. | integer |
| ORDERED | ordered | Заказанные товары, шт. | integer |
| CONVERSION | conversion | Конверсия в заказы, % | number |
| ORDERED\_AMOUNT | orderedAmount | Стоимость заказанных товаров, ₽ | number |
| CPO | cpo | СРО, ₽ | number |
| COST | cost | Расчётные расходы, ₽ | number |
| CPM | cpm | CPM, ₽ | number |
| DRR | drr | Доля расчётных расходов от выручки с полкой | number |
| REAL\_COST | realCost | Фактические расходы (с НДС), ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |

Sheet **Таргетинг по категориям** (file **shelfs\_statistics\_by\_category**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| INCUT\_ID | incutId | ID кампании | integer |
| TITLE | title | Название кампании | string |
| SHOW\_CATEGORY\_NAME | showCategoryName | Категория показа полки | string |
| IMPRESSIONS | impressions | Показы, шт. | integer |
| COVERAGE | coverage | Охват, чел. | integer |
| CLICKS | clicks | Клики, шт. | integer |
| CTR | ctr | CTR, % | number |
| AVERAGE\_IMPRESSION\_FREQUENCY | averageImpressionFrequency | Частота показа | number |
| TO\_CART | toCart | Добавления в корзину, шт. | integer |
| ORDERED | ordered | Заказанные товары, шт. | integer |
| CONVERSION | conversion | Конверсия в заказы, % | number |
| ORDERED\_AMOUNT | orderedAmount | Стоимость заказанных товаров, ₽ | number |
| CPO | cpo | СРО, ₽ | number |
| COST | cost | Расчётные расходы, ₽ | number |
| CPM | cpm | CPM, ₽ | number |
| DRR | drr | Доля расчётных расходов от выручки с полкой | number |

Ограничения по тарифному плану

The data upload period and the number of reports generated at the same time depend on your data plan:

- **Without subscription or the "Light" tariff** — data for the last 90 days is available, and 1 report can be generated at a time
- **The "Medium" tariff** — data for the last 400 days is available, and up to 10 reports can be generated simultaneously

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/shelf-statistics/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |
| *sourceType* | **Type**: string  Indicates the type of cabinet that the method is being called on behalf of:   - `SELLER` — seller.   Cabinet type:   - `SELLER` — seller. - `ADVERTISER` — the advertiser.   *Enum:* `SELLER`, `ADVERTISER` |

#### Body

application/json

```
{
  "businessId": 1,
  "dateFrom": "2025-01-01",
  "dateTo": "2025-01-01",
  "attributionType": "CLICKS"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *attributionType* | **Type**: string  Attribution type:   - `CLICKS` — by clicks. - `SHOWS` — by impressions.     For information about which data in the report depends and does not depend on the type of attribution, read [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/marketing/shelf#stats).  *Enum:* `CLICKS`, `SHOWS` |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *dateFrom* | **Type**: string<date>  The beginning of the period, inclusive.  *Example:* `2025-01-01` |
| *dateTo* | **Type**: string<date>  End of the period, inclusive.  *Example:* `2025-01-01` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Coverage Promotion Report

`POST https://api.partner.market.yandex.ru/v2/reports/banners-statistics/generate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- promotion — [Product promotion](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion)
- promotion:read-only — [View promotion information](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/promotion_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Starts the generation of a summary report on the coverage promotion. What kind of report is this: [for banners](https://yandex.ru/support/marketplace/ru/marketing/advertising-tools/banner#statistics), [for push notifications](https://yandex.ru/support/marketplace/ru/marketing/advertising-tools/push-notifications#statistics).

You can find out the generation status and get a link to the finished report using a request. [GET v2/reports/info/{reportId}](https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/getReportInfo).

Explanation of the report columns:

Sheet **Общий отчет** (file **banners\_statistics\_report\_consolidated**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| CAMPAIGN\_TYPE | campaignType | Тип кампании | string |
| CAMPAIGN\_ID | campaignId | ID кампании | integer |
| CAMPAIGN\_NAME | campaignName | Название кампании | string |
| SHOWS | shows | Показы, шт. | integer |
| COVERAGE | coverage | Охват, чел. | integer |
| CLICKS | clicks | Клики, шт. | integer |
| CTR | ctr | CTR, % | number |
| SHOWS\_FREQUENCY | showsFrequency | Частота показа | number |
| WATCHED\_VIDEO\_25 | watchedVideo25 | Просмотры 25% | number |
| WATCHED\_VIDEO\_50 | watchedVideo50 | Просмотры 50% | number |
| WATCHED\_VIDEO\_75 | watchedVideo75 | Просмотры 75% | number |
| WATCHED\_VIDEO\_100 | watchedVideo100 | Просмотры 100% | number |
| VTR\_25 | vtr25 | VTR 25% | number |
| VTR\_50 | vtr50 | VTR 50% | number |
| VTR\_75 | vtr75 | VTR 75% | number |
| VTR\_100 | vtr100 | VTR 100% | number |
| TURN\_ON\_VOLUME | turnOnVolume | Включения звука | integer |
| TURN\_OFF\_VOLUME | turnOffVolume | Выключения звука | integer |
| CART\_ADDICTION | cartAddiction | Добавления в корзину, шт. | integer |
| ORDERED\_COUNT | orderedCount | Заказанные товары, шт. | integer |
| CONVERSION | conversion | Конверсия в заказы, % | number |
| ORDERED\_AMOUNT | orderedAmount | Стоимость заказанных товаров, ₽ | number |
| CPO | cpo | СРО, ₽ | number |
| COST | cost | Расчётные расходы, ₽ | number |
| CPM | cpm | CPM, ₽ | number |
| CPV | cpv | CPV, ₽ | number |
| REAL\_COST | realCost | Фактические расходы (с НДС), ₽ | number |
| DEDUCTED\_BONUSES | deductedBonuses | Списано бонусов | number |
| DRR | drr | Доля расчётных расходов от выручки с баннером, % | number |

Sheet **Таргетинг по площадкам** (file **banners\_statistics\_report\_by\_service\_type**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| CAMPAIGN\_TYPE | campaignType | Тип кампании | string |
| CAMPAIGN\_ID | campaignId | ID кампании | integer |
| CAMPAIGN\_NAME | campaignName | Название кампании | string |
| SERVICE\_TYPE | serviceType | Площадка | string |
| SHOWS | shows | Показы, шт. | integer |
| COVERAGE | coverage | Охват, чел. | integer |
| CLICKS | clicks | Клики, шт. | integer |
| CTR | ctr | CTR, % | number |
| SHOWS\_FREQUENCY | showsFrequency | Частота показа | number |
| WATCHED\_VIDEO\_25 | watchedVideo25 | Просмотры 25% | number |
| WATCHED\_VIDEO\_50 | watchedVideo50 | Просмотры 50% | number |
| WATCHED\_VIDEO\_75 | watchedVideo75 | Просмотры 75% | number |
| WATCHED\_VIDEO\_100 | watchedVideo100 | Просмотры 100% | number |
| VTR\_25 | vtr25 | VTR 25% | number |
| VTR\_50 | vtr50 | VTR 50% | number |
| VTR\_75 | vtr75 | VTR 75% | number |
| VTR\_100 | vtr100 | VTR 100% | number |
| TURN\_ON\_VOLUME | turnOnVolume | Включения звука | integer |
| TURN\_OFF\_VOLUME | turnOffVolume | Выключения звука | integer |
| CART\_ADDICTION | cartAddiction | Добавления в корзину, шт. | integer |
| ORDERED\_COUNT | orderedCount | Заказанные товары, шт. | integer |
| CONVERSION | conversion | Конверсия в заказы, % | number |
| ORDERED\_AMOUNT | orderedAmount | Стоимость заказанных товаров, ₽ | number |
| CPO | cpo | СРО, ₽ | number |
| COST | cost | Расчётные расходы, ₽ | number |
| CPM | cpm | CPM, ₽ | number |
| CPV | cpv | CPV, ₽ | number |
| DRR | drr | Доля расчётных расходов от выручки с баннером, % | number |

Sheet **Данные по срезам** (file **banners\_statistics\_report\_by\_slices**)

|  |  |  |  |
| --- | --- | --- | --- |
| **CSV column name** | **JSON column name** | **XLSX column name** | **Value type** |
| DATE | date | Дата | string |
| CAMPAIGN\_TYPE | campaignType | Тип кампании | string |
| CAMPAIGN\_ID | campaignId | ID кампании | integer |
| CAMPAIGN\_NAME | campaignName | Название кампании | string |
| SERVICE\_TYPE | serviceType | Площадка | string |
| CREATIVE\_FORMAT | creativeFormat | Формат | string |
| POSITION\_NUMBER | positionNumber | Номер варианта | string |
| CREATIVE\_HASH | creativeHash | Id варианта | string |
| CREATIVE\_URL | creativeUrl | Ссылка на креатив | string |
| COPYRIGHT | copyright | Копирайт | string |
| SHOWS | shows | Показы, шт. | integer |
| COVERAGE | coverage | Охват, чел. | integer |
| CLICKS | clicks | Клики, шт. | integer |
| CTR | ctr | CTR, % | number |
| SHOWS\_FREQUENCY | showsFrequency | Частота показа | number |
| WATCHED\_VIDEO\_25 | watchedVideo25 | Просмотры 25% | number |
| WATCHED\_VIDEO\_50 | watchedVideo50 | Просмотры 50% | number |
| WATCHED\_VIDEO\_75 | watchedVideo75 | Просмотры 75% | number |
| WATCHED\_VIDEO\_100 | watchedVideo100 | Просмотры 100% | number |
| VTR\_25 | vtr25 | VTR 25% | number |
| VTR\_50 | vtr50 | VTR 50% | number |
| VTR\_75 | vtr75 | VTR 75% | number |
| VTR\_100 | vtr100 | VTR 100% | number |
| TURN\_ON\_VOLUME | turnOnVolume | Включения звука | integer |
| TURN\_OFF\_VOLUME | turnOffVolume | Выключения звука | integer |
| CART\_ADDICTION | cartAddiction | Добавления в корзину, шт. | integer |
| ORDERED\_COUNT | orderedCount | Заказанные товары, шт. | integer |
| CONVERSION | conversion | Конверсия в заказы, % | number |
| ORDERED\_AMOUNT | orderedAmount | Стоимость заказанных товаров, ₽ | number |
| CPO | cpo | СРО, ₽ | number |
| COST | cost | Расчётные расходы, ₽ | number |
| CPM | cpm | CPM, ₽ | number |
| CPV | cpv | CPV, ₽ | number |
| DRR | drr | Доля расчётных расходов от выручки с кампании, % | number |

Ограничения по тарифному плану

The data upload period and the number of reports generated at the same time depend on your data plan:

- **Without subscription or the "Light" tariff** — data for the last 90 days is available, and 1 report can be generated at a time
- **The "Medium" tariff** — data for the last 400 days is available, and up to 10 reports can be generated simultaneously

Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

| **⚙️ Limit without subscription:** 1 request per 2 minutes **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 request per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/reports/banners-statistics/generate
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *format* | **Type**: string  The format of the report or document. Report format:   - `FILE` — the spreadsheet file (XLSX). - `CSV` — A ZIP archive with CSV files for each report sheet. - `JSON` — A ZIP archive with JSON files for each report sheet.   *Default:* `FILE`  *Enum:* `FILE`, `CSV`, `JSON` |
| *sourceType* | **Type**: string  Indicates the type of cabinet that the method is being called on behalf of:   - `SELLER` — seller.   Cabinet type:   - `SELLER` — seller. - `ADVERTISER` — the advertiser.   *Enum:* `SELLER`, `ADVERTISER` |

#### Body

application/json

```
{
  "businessId": 1,
  "dateFrom": "2025-08-22",
  "dateTo": "2025-09-22"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` |
| *dateFrom* | **Type**: string<date>  The beginning of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-08-22` |
| *dateTo* | **Type**: string<date>  End of the period, inclusive.  Date format: `YYYY-MM-DD`.  *Example:* `2025-09-22` |

### Responses

### 200 OK

In response, you receive an identifier that allows you to find out the generation status and download the finished report.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *reportId* | **Type**: string  The ID that will be needed to track the generation status and receive the finished report or document.  *Example:* `example` |  The ID that will be needed to track the generation status and receive the finished report or document. **Example** ``` {   "reportId": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Getting a given report or document

`GET https://api.partner.market.yandex.ru/v2/reports/info/{reportId}`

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

Returns the generation status of the specified report or document and, if it is ready, a download link.

To use this request, you first need to start generating a report or document. [Instruction manual](https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/reports)

| **⚙️ Limit:** 100 requests per minute |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/reports/info/{reportId}
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *reportId* | **Type**: string  ID of the report or document that you received after generating it.  *Min length:* `1`  *Max length:* `255`  *Example:* `` |

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *sourceType* | **Type**: string  Indicates the type of cabinet that the method is being called on behalf of:   - `SELLER` — seller.   Cabinet type:   - `SELLER` — seller. - `ADVERTISER` — the advertiser.   *Enum:* `SELLER`, `ADVERTISER` |

### Responses

### 200 OK

The status of the report or document generation and the link, if it already exists.

Статус генерации `FAILED` или `NO_DATA`

Check the correctness of the generation request. For example, whether the campaign ID, period, or payment order number is correct.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "status": "PENDING",
    "subStatus": "NO_DATA",
    "generationRequestedAt": "2025-01-01T00:00:00Z",
    "generationFinishedAt": "2025-01-01T00:00:00Z",
    "file": "example",
    "estimatedGenerationTime": 0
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  | | --- | --- | | *generationRequestedAt* | **Type**: string<date-time>  Date and time of the generation request.  *Example:* `2025-01-01T00:00:00Z` | | *status* | **Type**: string  Generation status:  - `PENDING` — awaiting generation. - `PROCESSING` — generated. - `FAILED` — an error occurred during generation. - `DONE` — the report or document is ready. *Enum:* `PENDING`, `PROCESSING`, `FAILED`, `DONE` | | *estimatedGenerationTime* | **Type**: integer  Expected generation time in milliseconds. | | *file* | **Type**: string  A link to the finished report or document.  Срок действия ссылки  The link is current **60 minutes** from the moment of receiving the response. With each request `GET /v2/reports/info/{reportId}` a new link is generated, which has a limited validity period.  **Recommendation for integrations:** Immediately after receiving the link, download the report and save it to yourself. Do not save the link for later use. — it will become invalid after the expiration date.  *Example:* `example` | | *generationFinishedAt* | **Type**: string<date-time>  The date and time when the generation was completed.  *Example:* `2025-01-01T00:00:00Z` | | *subStatus* | **Type**: string  Generation sub-status:  - `NO_DATA` — There is no data available for such a report or document. - `TOO_LARGE` — the report or document exceeded the allowed size — specify a shorter time period or specify the terms of the request. - `RESOURCE_NOT_FOUND` — Some of the entities could not be found for such a report or document. *Enum:* `NO_DATA`, `TOO_LARGE`, `RESOURCE_NOT_FOUND` |  The generation status and a link to the finished report or document. **Example** ``` {   "status": "PENDING",   "subStatus": "NO_DATA",   "generationRequestedAt": "2025-01-01T00:00:00Z",   "generationFinishedAt": "2025-01-01T00:00:00Z",   "file": "example",   "estimatedGenerationTime": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "status": "PENDING",
      "subStatus": "NO_DATA",
      "generationRequestedAt": "2025-01-01T00:00:00Z",
      "generationFinishedAt": "2025-01-01T00:00:00Z",
      "file": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

