# Prices

Yandex Market Partner API — Prices. 10 method(s).

- POST `https://api.partner.market.yandex.ru/v2/tariffs/calculate` — Service Cost Calculator
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-prices/updates` — Setting product prices for all stores
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offer-prices/updates` — Setting prices for products in a specific store
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-prices` — View prices for specified products in all stores
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offer-prices` — View prices for specified products in a specific store
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offers/recommendations` — Yandex.Market's recommendations regarding prices
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/price-quarantine` — List of quarantined products by price in the cabinet
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/price-quarantine` — List of quarantined products by price in the store
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/price-quarantine/confirm` — Removing an item from quarantine based on the price in the cabinet
- POST `https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/price-quarantine/confirm` — Removing an item from quarantine for the price in the store

---

## Service Cost Calculator

`POST https://api.partner.market.yandex.ru/v2/tariffs/calculate`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- pricing:read-only — [View prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing_read-only)
- finance-and-accounting — [View financial data and reports](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/finance-and-accounting)
- all-methods — Full account management
- all-methods:read-only — View all data

Calculates the cost of Market services for products with the specified parameters. The order of the items in the request and response is saved to determine,
for which product the cost of the service is calculated.

Please note: the calculator performs approximate calculations. The final cost for each order depends on the services provided.

If you have a subscription, the reduced rate will be applied in the calculations. Read more about the subscription for sellers [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/subscription).

In the request, you can specify either the parameter `campaignId`, or `sellingProgram`. Sharing the parameters will result in an error.

| **⚙️ Limit:** 100 requests per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/tariffs/calculate
```

#### Body

application/json

```
{
  "parameters": {
    "campaignId": 1,
    "sellingProgram": "FBY",
    "frequency": "DAILY",
    "paymentDelayWeeks": 0,
    "currency": "RUR"
  },
  "offers": [
    {
      "categoryId": 0,
      "price": 0,
      "length": 0,
      "width": 0,
      "height": 0,
      "weight": 0,
      "quantity": 1
    }
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *offers* | **Type**: object[] |  |  | | --- | --- | | *categoryId* | **Type**: integer  The identifier of the product category on the Market.  To calculate the cost of services, you must specify the identifier The leaf category the product.  To find out the ID of the category to which the product belongs, use the request [POST v2/categories/tree](https://yandex.ru/dev/market/partner-api/doc/en/reference/categories/getCategoriesTree).  *Min value:* `0`  *Exclusive min:* `true` | | *height* | **Type**: number  The height of the product in centimeters.  *Min value:* `0`  *Exclusive min:* `true` | | *length* | **Type**: number  The length of the product in centimeters.  *Min value:* `0`  *Exclusive min:* `true` | | *price* | **Type**: number  The price of the product in rubles.  *Min value:* `0`  *Exclusive min:* `true` | | *weight* | **Type**: number  The weight of the product in kilograms.  *Min value:* `0`  *Exclusive min:* `true` | | *width* | **Type**: number  The width of the product in centimeters.  *Min value:* `0`  *Exclusive min:* `true` | | *quantity* | **Type**: integer  Quantum of sale — the number of product units in one product offer.  *Default:* `1`  *Min value:* `1` |  Products for which you need to calculate the cost of services.  *Min items:* `1`  *Max items:* `200` **Example** ``` [   {     "categoryId": 0,     "price": 0,     "length": 0,     "width": 0,     "height": 0,     "weight": 0,     "quantity": 1   } ] ``` |
| *parameters* | **Type**: object |  |  | | --- | --- | | *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:   - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**.   ⚠️ Do not confuse it with:   - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns.   *Min value:* `1` | | *currency* | **Type**: string  Currency codes:   - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum.   *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *frequency* | **Type**: string  Frequency of payments:   - `DAILY` — daily. - `WEEKLY` — once a week. - `BIWEEKLY` — every two weeks. - `MONTHLY` — once a month.   Read more about the payment schedule. [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/introduction/rates/acquiring.html).  *Enum:* `DAILY`, `WEEKLY`, `BIWEEKLY`, `MONTHLY` | | *paymentDelayWeeks* | **Type**: integer  Postponement of payments on a weekly schedule — how many weeks ago were the orders delivered, for which the payment is coming.  Acceptable values are 0, 1, 2, or 4.  Parameter values `paymentDelayWeeks`, other than 0, are allowed only together with the parameter `frequency` equal to 'WEEKLY'. Using other parameter values `frequency` together with `paymentDelayWeeks` will result in an error.  *Min value:* `0`  *Max value:* `4` | | *sellingProgram* | **Type**: string  Working model:   - `FBY` — FBY. - `FBS` — FBS. - `DBS` — DBS. - `EXPRESS` — Express. - `LAAS` — LaaS.   *Enum:* `FBY`, `FBS`, `DBS`, `EXPRESS`, `LAAS` |  Parameters for calculating the cost of services. You must specify the parameter `campaignId` or `sellingProgram`. Sharing the parameters will result in an error. **Example** ``` {   "campaignId": 1,   "sellingProgram": "FBY",   "frequency": "DAILY",   "paymentDelayWeeks": 0,   "currency": "RUR" } ``` |

### Responses

### 200 OK

The cost of services.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "offers": [
      {
        "offer": {},
        "tariffs": [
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *offers* | **Type**: object[] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *offer* | **Type**: object |  |  | | --- | --- | | *categoryId* | **Type**: integer  The identifier of the product category on the Market.  To calculate the cost of services, you must specify the identifier The leaf category the product.  To find out the ID of the category to which the product belongs, use the request [POST v2/categories/tree](https://yandex.ru/dev/market/partner-api/doc/en/reference/categories/getCategoriesTree).  *Min value:* `0`  *Exclusive min:* `true` | | *height* | **Type**: number  The height of the product in centimeters.  *Min value:* `0`  *Exclusive min:* `true` | | *length* | **Type**: number  The length of the product in centimeters.  *Min value:* `0`  *Exclusive min:* `true` | | *price* | **Type**: number  The price of the product in rubles.  *Min value:* `0`  *Exclusive min:* `true` | | *weight* | **Type**: number  The weight of the product in kilograms.  *Min value:* `0`  *Exclusive min:* `true` | | *width* | **Type**: number  The width of the product in centimeters.  *Min value:* `0`  *Exclusive min:* `true` | | *quantity* | **Type**: integer  Quantum of sale — the number of product units in one product offer.  *Default:* `1`  *Min value:* `1` |  The parameters of the product for which you need to calculate the cost of services. **Example** ``` {   "categoryId": 0,   "price": 0,   "length": 0,   "width": 0,   "height": 0,   "weight": 0,   "quantity": 1 } ``` | | *tariffs* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *parameters* | **Type**: object[] |  |  | | --- | --- | | *name* | **Type**: string Название параметра. Parameter `name` It can take the following values:  **Main parameters:**  - `value` — the value of the tariff. - `billingUnit` — units of measurement for the product. - `valueType` — type of fare value: `absolute` (monetary value) or `relative` (percentage). - `priceDependence` — the dependence of the tariff on the price of the product. **Product price range parameters:**  - `priceFrom` — the minimum price of the product from which the tariff is applied. - `priceTo` — the maximum price of the product to which the tariff applies. **Parameters of the tariff value restrictions:**  - `minValue` — the minimum value of the tariff. - `maxValue` — the maximum value of the tariff. **Parameters of the day ranges:**  - `dayFrom` — the day on which the tariff (for storage) begins to apply. - `dayTo` — the day on which the tariff expires (for storage). **Transit delivery route parameters:**  - `xdocFrom` — the starting point of the route. - `xdocTo` — the end point of the route. **Frequency Parameters:**  - `frequency` — the frequency of payments. - `paymentDelayWeeks` — postponement of payments on a weekly schedule — how many weeks ago were the orders delivered, for which the payment is coming. **Warehouse and logistics parameters:**  - `transitWarehouseType` — the type of place where the goods were brought by the seller. - `orderCargoType` — the type of the order's cargo. **Turnover parameters:**  - `turnoverFrom` — the lower limit of the turnover range, starting from which the tariff is applied. - `turnoverTo` — the upper limit of the turnover range, excluding which the tariff is applied. **Rating parameters:**  - `ratingLowerBound` — the lower limit of the rating range for which the tariff is applied. - `ratingUpperBound` — the upper limit of the rating range for which the tariff is applied. **Order quantity parameters:**  - `fromOrders` — the number of orders starting from which the tariff is applied (inclusive). - `toOrders` — the number of orders up to which the tariff is applied (not inclusive). **Delivery parameters from abroad:**  - `shippingPrice` — the cost of the shipment upon delivery from abroad. - `totalSurchargeForWeight` — the amount of the extra charge for the weight of the shipment upon delivery from abroad. Не все параметры возвращаются для каждого тарифа.  The set of parameters depends on the type of service and the terms of the tariff.  *Example:* `example` | | *value* | **Type**: string  The value of the parameter.  *Example:* `example` |  Tariff calculation parameters. **Example** ``` [   {     "name": "example",     "value": "example"   } ] ``` | | *type* | **Type**: string  The Market service:  - `AGENCY_COMMISSION` — accepting the buyer's payment. - `PAYMENT_TRANSFER` — transfer of the buyer's payment. - `FEE` — product placement on the Market. - `DELIVERY_TO_CUSTOMER` — delivery to the buyer. - `CROSSREGIONAL_DELIVERY` — delivery to the federal district, city or town. - `EXPRESS_DELIVERY` — express delivery to the buyer. - `SORTING` — order processing. - `MIDDLE_MILE` — the average mile. - `ITEM_BOOKING` — booking of the product. Read more about Yandex.Market services [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/introduction/rates/index.html).  *Enum:* `AGENCY_COMMISSION`, `PAYMENT_TRANSFER`, `FEE`, `DELIVERY_TO_CUSTOMER`, `CROSSREGIONAL_DELIVERY`, `EXPRESS_DELIVERY`, `SORTING`, `MIDDLE_MILE`, `ITEM_BOOKING` | | *amount* | **Type**: number  The cost of the service is in rubles. | | *currency* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` |  The list of services and their cost.  For some services, several different values may be returned. For example, in the model FBS the cost of the service `SORTING` (order processing) depends on the shipping method and the number of orders in the shipment. Read more about the tariffs for services [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/introduction/rates/models/). **Example** ``` [   {     "type": "AGENCY_COMMISSION",     "amount": 0.5,     "currency": "RUR",     "parameters": [       {         "name": "example",         "value": "example"       }     ]   } ] ``` |  The cost of services. **Example** ``` [   {     "offer": {       "categoryId": 0,       "price": 0,       "length": 0,       "width": 0,       "height": 0,       "weight": 0,       "quantity": 1     },     "tariffs": [       {         "type": "AGENCY_COMMISSION",         "amount": 0.5,         "currency": "RUR",         "parameters": [           {}         ]       }     ]   } ] ``` |  Calculation of the cost of services. **Example** ``` {   "offers": [     {       "offer": {         "categoryId": 0,         "price": 0,         "length": 0,         "width": 0,         "height": 0,         "weight": 0,         "quantity": 1       },       "tariffs": [         {           "type": "AGENCY_COMMISSION",           "amount": 0.5,           "currency": "RUR",           "parameters": [             null           ]         }       ]     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "offers": [
        {
          "offer": {
            "categoryId": 0,
            "price": 0,
            "length": 0,
            "width": 0,
            "height": 0,
            "weight": 0,
            "quantity": 1
          },
          "tariffs": [
            {}
          ]
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Setting product prices for all stores

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-prices/updates`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- all-methods — Full account management

Sets prices that are valid in all stores. To get the Market's recommendations regarding prices, make a request [POST v2/businesses/{businessId}/offers/recommendations](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/getOfferRecommendations).

If necessary, transfer VAT using the parameter `vat` in the request [POST v2/campaigns/{campaignId}/offers/update](https://yandex.ru/dev/market/partner-api/doc/en/reference/assortment/updateCampaignOffers).

Данные в каталоге обновляются не мгновенно

It takes up to a few minutes.

| **⚙️ Limit:** 10 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-prices/updates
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
  "offers": [
    {
      "offerId": "example",
      "price": {
        "minimumForBestseller": 0
      }
    }
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *offers* | **Type**: object[] |  |  | | --- | --- | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *price* | **Type**: object **All of 2 types** - **Type**: object **All of 2 types** - **Type**: object       |  |  |     | --- | --- |     | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` |     | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |       The price of the product. **Example** ```     {       "value": 0,       "currencyId": "RUR"     }     ```   - **Type**: object       |  |  |     | --- | --- |     | *discountBase* | **Type**: number  The crossed-out price.  The number must be an integer. You can specify a price with a discount from 5 to 99%.  Pass this parameter every time the price is updated if you provide a discount on the product.  *Min value:* `0`  *Exclusive min:* `true` |      **Example** ```     {       "discountBase": 0     }     ```  Price with discount indication. **Example** ```   {     "value": 0,     "currencyId": "RUR",     "discountBase": 0   }   ``` - **Type**: object     |  |  |   | --- | --- |   | *minimumForBestseller* | **Type**: number  The minimum price of the product to be included in the "Best Sellers of the Market" promotion. Read more about this method of participation. [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/promos/market/bestsellers#minimum).  When transmitting the price, focus on the value of the parameter `maxPromoPrice` (the maximum possible price for participation in the promotion) in the method [POST v2/businesses/{businessId}/promos/offers](https://yandex.ru/dev/market/partner-api/doc/en/reference/promos/getPromoOffers).  The product will not be included in the promotion using this method if:  - Do not pass this parameter. The value that you specified earlier will be deleted. - In the method [POST v2/businesses/{businessId}/offer-prices](https://yandex.ru/dev/market/partner-api/doc/en/reference/prices/getDefaultPrices) The parameter is returned for this product `excludedFromBestsellers` with the value `true`.  But the product will still be able to get into the promotion through automatic participation or manual addition. *Min value:* `0`  *Max value:* `100000000`  *Exclusive min:* `true` |    **Example** ```   {     "minimumForBestseller": 0   }   ```  Prices. **Example** ``` {   "value": 0,   "currencyId": "RUR",   "discountBase": 0,   "minimumForBestseller": 0 } ``` |  A list of products with prices.  Within a single query, all values are `offerId` they must be unique. It is not allowed to transfer two objects with the same name. `offerId`.  *Min items:* `1`  *Max items:* `500` **Example** ``` [   {     "offerId": "example",     "price": {       "value": 0,       "currencyId": "RUR",       "discountBase": 0,       "minimumForBestseller": 0     }   } ] ``` |

### Responses

### 200 OK

The market has accepted information about the new prices.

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

## Setting prices for products in a specific store

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offer-prices/updates`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/comparison).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- all-methods — Full account management

Sets the prices of the goods in the store. To get the Market's recommendations regarding prices, make a request [POST v2/businesses/{businessId}/offers/recommendations](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/getOfferRecommendations).

Метод только для отдельных магазинов

This method is available to you if it is possible to set unique prices in individual stores in the seller's office on the Market. How to check it — in the method [POST v2/businesses/{businessId}/settings](https://yandex.ru/dev/market/partner-api/doc/en/reference/businesses/getBusinessSettings) in the parameter `onlyDefaultPrice` the value is returned `false`.

Otherwise, use the price management method that applies in all stores., — [POST v2/businesses/{businessId}/offer-prices/updates](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/updateBusinessPrices).

Данные в каталоге обновляются не мгновенно

It takes up to a few minutes.

| **⚙️ Limit:** 10 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offer-prices/updates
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
      "price": {
        "value": 0,
        "discountBase": 0,
        "currencyId": "RUR",
        "vat": 0
      },
      "id": "example",
      "shopSku": "example"
    }
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *offers* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *price* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:   - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum.   *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *discountBase* | **Type**: number  The crossed-out price.  The number must be an integer. You can specify a price with a discount from 5 to 99%.  Pass this parameter every time the price is updated if you provide a discount on the product.  *Min value:* `0`  *Exclusive min:* `true` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` | | *vat* | **Type**: integer  The VAT identifier used for the product:   - `2` — 10% VAT. For example, it is used in the sale of certain food and medical products. - `5` — VAT is 0%. For example, it is used when selling goods exported in the customs procedure of export, or when providing services for the international transportation of goods. - `6` — VAT is not charged, it is used only for certain types of services. - `7` — VAT 20%. Basic VAT from 2019 to January 1, 2026. Upon transfer, it is automatically replaced with 22% VAT (14). Starting from July 1, 2026, the value will no longer be available for transmission. - `10` — VAT is 5%. VAT for the simplified taxation system (USN). - `11` — VAT is 7%. VAT for the simplified taxation system (USN). - `14` — VAT is 22%. Basic VAT starting from January 1, 2026.   If the parameter is omitted, the VAT set in the cabinet is used.  **For sellers Market Yandex Go** transfer and receipt of VAT is not available. |  The price includes the discount, currency, and the time of the last update. **Example** ``` {   "value": 0,   "discountBase": 0,   "currencyId": "RUR",   "vat": 0 } ``` | | *shopSku* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` |  The list of products.  *Min items:* `1`  *Max items:* `2000` **Example** ``` [   {     "offerId": "example",     "price": {       "value": 0,       "discountBase": 0,       "currencyId": "RUR",       "vat": 0     },     "id": "example",     "shopSku": "example"   } ] ``` |

### Responses

### 200 OK

The market has accepted information about the new prices.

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

## View prices for specified products in all stores

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-prices`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- pricing:read-only — [View prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a list of prices that you have set for all stores using any method. For example, through the API or using an Excel template.

Read about the ways to set prices [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/assortment/operations/prices.html).

| **⚙️ Limit without subscription:** 5 000 offers per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-prices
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
  "offerIds": [
    "example"
  ],
  "archived": true
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *archived* | **Type**: boolean  Whether the product is in the archive. |
| *offerIds* | **Type**: string[] | null  The IDs of the products that information is needed about.  *Min items:* `1`  *Max items:* `200`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

A list of all products with set prices.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "offers": [
      {
        "offerId": "example",
        "price": {}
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *offers* | **Type**: object[] |  |  | | --- | --- | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *price* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *discountBase* | **Type**: number  The crossed-out price.  The number must be an integer. You can specify a price with a discount from 5 to 99%.  Pass this parameter every time the price is updated if you provide a discount on the product.  *Min value:* `0`  *Exclusive min:* `true` | | *excludedFromBestsellers* | **Type**: boolean  A sign that the product is not included in the "Best Sellers of the Market" promotion. Read more about the promotion [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/marketing/promos/market/bestsellers).  If the value is `true`, in the method [POST v2/businesses/{businessId}/offer-prices/updates](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/updateBusinessPrices) parameter `minimumForBestseller` ignored. | | *minimumForBestseller* | **Type**: number  The minimum price of the product to be included in the "Best Sellers of the Market" promotion. Read more about this method of participation. [in the Help of the Market for sellers](https://yandex.ru/support/marketplace/ru/marketing/promos/market/bestsellers#minimum).  Passed in the method [POST v2/businesses/{businessId}/offer-prices/updates](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/updateBusinessPrices).  *Min value:* `0`  *Max value:* `100000000`  *Exclusive min:* `true` | | *updatedAt* | **Type**: string<date-time>  The time of the last update.  *Example:* `2025-01-01T00:00:00Z` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |  The price includes the currency, discount, and time of the last update, as well as the minimum price for entry into the "Best Sellers of the Market" promotion. **Example** ``` {   "minimumForBestseller": 0,   "excludedFromBestsellers": true,   "value": 0,   "currencyId": "RUR",   "discountBase": 0,   "updatedAt": "2025-01-01T00:00:00Z" } ``` |  The list of products. **Example** ``` [   {     "offerId": "example",     "price": {       "minimumForBestseller": 0,       "excludedFromBestsellers": true,       "value": 0,       "currencyId": "RUR",       "discountBase": 0,       "updatedAt": "2025-01-01T00:00:00Z"     }   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  A list of product prices. **Example** ``` {   "offers": [     {       "offerId": "example",       "price": {         "minimumForBestseller": 0,         "excludedFromBestsellers": true,         "value": 0,         "currencyId": "RUR",         "discountBase": 0,         "updatedAt": "2025-01-01T00:00:00Z"       }     }   ],   "paging": {     "nextPageToken": "example"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "offers": [
        {
          "offerId": "example",
          "price": {
            "minimumForBestseller": 0,
            "excludedFromBestsellers": true,
            "value": 0,
            "currencyId": "RUR",
            "discountBase": 0,
            "updatedAt": "2025-01-01T00:00:00Z"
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

## View prices for specified products in a specific store

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offer-prices`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/comparison).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- pricing:read-only — [View prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a list of prices for the specified products in the store.

Метод только для отдельных магазинов

Use this method only if the cabinet has unique prices in individual stores.

To view the prices that are valid in all stores, use [POST v2/businesses/{businessId}/offer-mappings](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/getOfferMappings).

| **⚙️ Limit without subscription:** 10 000 offers per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 100 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/offer-prices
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
| *limit* | **Type**: integer  The number of values per page.    If the parameter value exceeds the maximum allowed value, it will be reduced to the maximum.  *Default:* `250`  *Min value:* `1`  *Max value:* `500` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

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
| *offerIds* | **Type**: string[] | null  List SKU.  Такой список возвращается только целиком  If you are requesting information on specific SKU, do not fill in:   - `pageToken` - `limit`    *Min items:* `1`  *Max items:* `500`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

A list of products with prices set for a given store.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "offers": [
      {
        "offerId": "example",
        "price": {},
        "updatedAt": "2025-01-01T00:00:00Z"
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *offers* | **Type**: object[] |  |  | | --- | --- | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *price* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *discountBase* | **Type**: number  The crossed-out price.  The number must be an integer. You can specify a price with a discount from 5 to 99%.  Pass this parameter every time the price is updated if you provide a discount on the product.  *Min value:* `0`  *Exclusive min:* `true` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` | | *vat* | **Type**: integer  The VAT identifier used for the product:  - `2` — 10% VAT. For example, it is used in the sale of certain food and medical products. - `5` — VAT is 0%. For example, it is used when selling goods exported in the customs procedure of export, or when providing services for the international transportation of goods. - `6` — VAT is not charged, it is used only for certain types of services. - `7` — VAT 20%. Basic VAT from 2019 to January 1, 2026. Upon transfer, it is automatically replaced with 22% VAT (14). Starting from July 1, 2026, the value will no longer be available for transmission. - `10` — VAT is 5%. VAT for the simplified taxation system (USN). - `11` — VAT is 7%. VAT for the simplified taxation system (USN). - `14` — VAT is 22%. Basic VAT starting from January 1, 2026. If the parameter is omitted, the VAT set in the cabinet is used.  **For sellers Market Yandex Go** transfer and receipt of VAT is not available. |  The price includes the discount, currency, and the time of the last update. **Example** ``` {   "value": 0,   "discountBase": 0,   "currencyId": "RUR",   "vat": 0 } ``` | | *updatedAt* | **Type**: string<date-time>  Date and time of the last price update.  *Example:* `2025-01-01T00:00:00Z` |  The price list page. **Example** ``` [   {     "offerId": "example",     "price": {       "value": 0,       "discountBase": 0,       "currencyId": "RUR",       "vat": 0     },     "updatedAt": "2025-01-01T00:00:00Z"   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  List of prices. **Example** ``` {   "offers": [     {       "offerId": "example",       "price": {         "value": 0,         "discountBase": 0,         "currencyId": "RUR",         "vat": 0       },       "updatedAt": "2025-01-01T00:00:00Z"     }   ],   "paging": {     "nextPageToken": "example"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "offers": [
        {
          "offerId": "example",
          "price": {
            "value": 0,
            "discountBase": 0,
            "currencyId": "RUR",
            "vat": 0
          },
          "updatedAt": "2025-01-01T00:00:00Z"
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

## Yandex.Market's recommendations regarding prices

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offers/recommendations`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

Not yet available for Market Yandex Go sellers.

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- pricing:read-only — [View prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

The method returns several types of recommendations.

1. The threshold for an attractive price.
2. Evaluation of the attractiveness of prices in the showcase.

The recommendations show you what prices you need to set in order to attract a buyer.

Filters can be used in the request. The results are returned page by page.

| **⚙️ Limit without subscription:** 50 requests per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 100 requests per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offers/recommendations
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
| *limit* | **Type**: integer  The number of values per page.  *Default:* `100`  *Min value:* `1`  *Max value:* `200` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "offerIds": [
    "example"
  ],
  "competitivenessFilter": "OPTIMAL"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *competitivenessFilter* | **Type**: string  The attractiveness of the price:   - `OPTIMAL` — attractive. - `AVERAGE` — moderate. - `LOW` — Unattractive.   *Enum:* `OPTIMAL`, `AVERAGE`, `LOW` |
| *offerIds* | **Type**: string[] | null  The IDs of the products that information is needed about. ⚠️ Do not use this field at the same time as the other filters. If you want to use filters, leave the field empty.  *Min items:* `1`  *Max items:* `200`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

A list of products with recommendations.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "paging": {
      "nextPageToken": "example"
    },
    "offerRecommendations": [
      {
        "offer": {},
        "recommendation": {}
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *offerRecommendations* | **Type**: object[] |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *offer* | **Type**: object |  |  | | --- | --- | | *competitiveness* | **Type**: string  The attractiveness of the price:  - `OPTIMAL` — attractive. - `AVERAGE` — moderate. - `LOW` — Unattractive. *Enum:* `OPTIMAL`, `AVERAGE`, `LOW` | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *price* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |  The price of the product. **Example** ``` {   "value": 0,   "currencyId": "RUR" } ``` | | *shows* | **Type**: integer  The number of product card impressions in the last 7 days. |  Information about the price status of the product. **Example** ``` {   "offerId": "example",   "price": {     "value": 0,     "currencyId": "RUR"   },   "competitiveness": "OPTIMAL",   "shows": 0 } ``` | | *recommendation* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *competitivenessThresholds* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *averagePrice* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |  The price of the product. **Example** ``` {   "value": 0,   "currencyId": "RUR" } ``` | | *optimalPrice* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |  The price of the product. **Example** ``` {   "value": 0,   "currencyId": "RUR" } ``` |  The maximum price values at which it is attractive or moderate. **Example** ``` {   "optimalPrice": {     "value": 0,     "currencyId": "RUR"   },   "averagePrice": {     "value": 0,     "currencyId": "RUR"   } } ``` | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` |  Recommendations regarding the price of the product. **Example** ``` {   "offerId": "example",   "competitivenessThresholds": {     "optimalPrice": {       "value": 0,       "currencyId": "RUR"     },     "averagePrice": {       "value": 0,       "currencyId": "RUR"     }   } } ``` |  The product list page. **Example** ``` [   {     "offer": {       "offerId": "example",       "price": {         "value": 0,         "currencyId": "RUR"       },       "competitiveness": "OPTIMAL",       "shows": 0     },     "recommendation": {       "offerId": "example",       "competitivenessThresholds": {         "optimalPrice": {           "value": 0,           "currencyId": "RUR"         },         "averagePrice": {           "value": 0,           "currencyId": "RUR"         }       }     }   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  A list of products with recommendations. **Example** ``` {   "paging": {     "nextPageToken": "example"   },   "offerRecommendations": [     {       "offer": {         "offerId": "example",         "price": {           "value": 0,           "currencyId": "RUR"         },         "competitiveness": "OPTIMAL",         "shows": 0       },       "recommendation": {         "offerId": "example",         "competitivenessThresholds": {           "optimalPrice": {},           "averagePrice": {}         }       }     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "paging": {
        "nextPageToken": "example"
      },
      "offerRecommendations": [
        {
          "offer": {
            "offerId": "example",
            "price": {},
            "competitiveness": "OPTIMAL",
            "shows": 0
          },
          "recommendation": {
            "offerId": "example",
            "competitivenessThresholds": {}
          }
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## List of quarantined products by price in the cabinet

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/price-quarantine`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- pricing:read-only — [View prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a list of products that are in quarantine at the price set for all stores in the cabinet.

Check the price of each of the quarantined items. If there is no error and the price is correct, confirm it with a request. [POST v2/businesses/{businessId}/price-quarantine/confirm](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/confirmBusinessPrices). If the price is really wrong, set the correct price using a query. [POST v2/businesses/{businessId}/offer-prices/updates](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/updateBusinessPrices).

Что такое карантин?

A product is quarantined if its price changes too sharply or differs too much from the market price. [More detailed](https://yandex.ru/support/marketplace/assortment/operations/prices.html#quarantine)

Filters can be used in the request.

The results are returned page by page.

| **⚙️ Limit without subscription:** 5 000 requests per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 requests per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/price-quarantine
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
| *limit* | **Type**: integer  The number of values per page.  *Default:* `100`  *Min value:* `1`  *Max value:* `200` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "offerIds": [
    "example"
  ],
  "cardStatuses": [
    "HAS_CARD_CAN_NOT_UPDATE"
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
| *cardStatuses* | **Type**: string[] | null  Filter by card status.  [What is a product card?](https://yandex.ru/support/marketplace/assortment/content/index.html)  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "HAS_CARD_CAN_NOT_UPDATE" ] ``` |
| *categoryIds* | **Type**: integer[] | null  Filter by category on the Market.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *offerIds* | **Type**: string[] | null  The IDs of the products that information is needed about.    ⚠️ Do not use this field at the same time as filters based on card statuses, categories, brands, or tags. If you want to use filters, leave the field empty.  *Min items:* `1`  *Max items:* `200`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *tags* | **Type**: string[] | null  Filter by tags.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *vendorNames* | **Type**: string[] | null  Filter by brand.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

The list of products in quarantine.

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
      {
        "offerId": "example",
        "currentPrice": {},
        "lastValidPrice": {},
        "verdicts": [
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *offers* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *currentPrice* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |  The price of the product. **Example** ``` {   "value": 0,   "currencyId": "RUR" } ``` | | *lastValidPrice* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |  The price of the product. **Example** ``` {   "value": 0,   "currencyId": "RUR" } ``` | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *verdicts* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *params* | **Type**: object[] |  |  | | --- | --- | | *name* | **Type**: string  The name of the parameter for the reason for hiding the product by price.  - `CURRENT_PRICE` — the price that caused the product to be quarantined. - `LAST_VALID_PRICE` — the last price before entering quarantine (only for quarantine type `PRICE_CHANGE`). - `MIN_PRICE` — quarantine threshold (only for quarantine types `LOW_PRICE` and `LOW_PRICE_PROMO`). - `CURRENCY` — currency. *Enum:* `CURRENT_PRICE`, `LAST_VALID_PRICE`, `MIN_PRICE`, `CURRENCY` | | *value* | **Type**: string  The value of the parameter.  *Example:* `example` |  The price that caused the product to be quarantined, and the values for comparison. The specific set of parameters depends on the type of quarantine. **Example** ``` [   {     "name": "CURRENT_PRICE",     "value": "example"   } ] ``` | | *type* | **Type**: string  Types of quarantine:  - `PRICE_CHANGE` — the new price differs too much from the previous one. In the field `params` There will be a new price `CURRENT_PRICE` and the last price before being quarantined `LAST_VALID_PRICE`. - `LOW_PRICE` — the set price differs too much from the market price. In the field `params` the price will be set by you `CURRENT_PRICE` and the quarantine threshold `MIN_PRICE`. - `LOW_PRICE_PROMO` — The price after applying the shares differs too much from the market price. In the field `params` there will be a price after applying the shares `CURRENT_PRICE` and the quarantine threshold `MIN_PRICE`. *Enum:* `PRICE_CHANGE`, `LOW_PRICE`, `LOW_PRICE_PROMO` |  The reasons for the product being quarantined.  *Min items:* `1` **Example** ``` [   {     "type": "PRICE_CHANGE",     "params": [       {         "name": "CURRENT_PRICE",         "value": "example"       }     ]   } ] ``` |  The page of the list of products in quarantine. **Example** ``` [   {     "offerId": "example",     "currentPrice": {       "value": 0,       "currencyId": "RUR"     },     "lastValidPrice": {       "value": 0,       "currencyId": "RUR"     },     "verdicts": [       {         "type": "PRICE_CHANGE",         "params": [           {}         ]       }     ]   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  The list of products in quarantine. **Example** ``` {   "paging": {     "nextPageToken": "example"   },   "offers": [     {       "offerId": "example",       "currentPrice": {         "value": 0,         "currencyId": "RUR"       },       "lastValidPrice": {         "value": 0,         "currencyId": "RUR"       },       "verdicts": [         {           "type": "PRICE_CHANGE",           "params": [             null           ]         }       ]     }   ] } ``` |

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
          "currentPrice": {
            "value": 0,
            "currencyId": "RUR"
          },
          "lastValidPrice": {
            "value": 0,
            "currencyId": "RUR"
          },
          "verdicts": [
            {}
          ]
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## List of quarantined products by price in the store

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/price-quarantine`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- pricing:read-only — [View prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a list of products that are in quarantine at the price set in the specified store.

Check the price of each of the quarantined items. If there is no error and the price is correct, confirm it with a request. [POST v2/campaigns/{campaignId}/price-quarantine/confirm](https://yandex.ru/dev/market/partner-api/doc/en/reference/assortment/confirmCampaignPrices). If the price is really wrong, set the correct price using a query. [POST v2/campaigns/{campaignId}/offer-prices/updates](https://yandex.ru/dev/market/partner-api/doc/en/reference/assortment/updatePrices).

Что такое карантин?

A product is quarantined if its price changes too sharply or differs too much from the market price. [More detailed](https://yandex.ru/support/marketplace/assortment/operations/prices.html#quarantine)

Filters can be used in the request.

The results are returned page by page.

| **⚙️ Limit without subscription:** 5 000 requests per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 requests per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/price-quarantine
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
  "cardStatuses": [
    "HAS_CARD_CAN_NOT_UPDATE"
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
| *cardStatuses* | **Type**: string[] | null  Filter by card status.  [What is a product card?](https://yandex.ru/support/marketplace/assortment/content/index.html)  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "HAS_CARD_CAN_NOT_UPDATE" ] ``` |
| *categoryIds* | **Type**: integer[] | null  Filter by category on the Market.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *offerIds* | **Type**: string[] | null  The IDs of the products that information is needed about.    ⚠️ Do not use this field at the same time as filters based on card statuses, categories, brands, or tags. If you want to use filters, leave the field empty.  *Min items:* `1`  *Max items:* `200`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *tags* | **Type**: string[] | null  Filter by tags.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *vendorNames* | **Type**: string[] | null  Filter by brand.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

The list of products in quarantine.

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
      {
        "offerId": "example",
        "currentPrice": {},
        "lastValidPrice": {},
        "verdicts": [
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *offers* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *currentPrice* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |  The price of the product. **Example** ``` {   "value": 0,   "currencyId": "RUR" } ``` | | *lastValidPrice* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |  The price of the product. **Example** ``` {   "value": 0,   "currencyId": "RUR" } ``` | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *verdicts* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *params* | **Type**: object[] |  |  | | --- | --- | | *name* | **Type**: string  The name of the parameter for the reason for hiding the product by price.  - `CURRENT_PRICE` — the price that caused the product to be quarantined. - `LAST_VALID_PRICE` — the last price before entering quarantine (only for quarantine type `PRICE_CHANGE`). - `MIN_PRICE` — quarantine threshold (only for quarantine types `LOW_PRICE` and `LOW_PRICE_PROMO`). - `CURRENCY` — currency. *Enum:* `CURRENT_PRICE`, `LAST_VALID_PRICE`, `MIN_PRICE`, `CURRENCY` | | *value* | **Type**: string  The value of the parameter.  *Example:* `example` |  The price that caused the product to be quarantined, and the values for comparison. The specific set of parameters depends on the type of quarantine. **Example** ``` [   {     "name": "CURRENT_PRICE",     "value": "example"   } ] ``` | | *type* | **Type**: string  Types of quarantine:  - `PRICE_CHANGE` — the new price differs too much from the previous one. In the field `params` There will be a new price `CURRENT_PRICE` and the last price before being quarantined `LAST_VALID_PRICE`. - `LOW_PRICE` — the set price differs too much from the market price. In the field `params` the price will be set by you `CURRENT_PRICE` and the quarantine threshold `MIN_PRICE`. - `LOW_PRICE_PROMO` — The price after applying the shares differs too much from the market price. In the field `params` there will be a price after applying the shares `CURRENT_PRICE` and the quarantine threshold `MIN_PRICE`. *Enum:* `PRICE_CHANGE`, `LOW_PRICE`, `LOW_PRICE_PROMO` |  The reasons for the product being quarantined.  *Min items:* `1` **Example** ``` [   {     "type": "PRICE_CHANGE",     "params": [       {         "name": "CURRENT_PRICE",         "value": "example"       }     ]   } ] ``` |  The page of the list of products in quarantine. **Example** ``` [   {     "offerId": "example",     "currentPrice": {       "value": 0,       "currencyId": "RUR"     },     "lastValidPrice": {       "value": 0,       "currencyId": "RUR"     },     "verdicts": [       {         "type": "PRICE_CHANGE",         "params": [           {}         ]       }     ]   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  The list of products in quarantine. **Example** ``` {   "paging": {     "nextPageToken": "example"   },   "offers": [     {       "offerId": "example",       "currentPrice": {         "value": 0,         "currencyId": "RUR"       },       "lastValidPrice": {         "value": 0,         "currencyId": "RUR"       },       "verdicts": [         {           "type": "PRICE_CHANGE",           "params": [             null           ]         }       ]     }   ] } ``` |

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
          "currentPrice": {
            "value": 0,
            "currencyId": "RUR"
          },
          "lastValidPrice": {
            "value": 0,
            "currencyId": "RUR"
          },
          "verdicts": [
            {}
          ]
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Removing an item from quarantine based on the price in the cabinet

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/price-quarantine/confirm`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- all-methods — Full account management

Confirms the price of quarantined goods in all stores and removes them from quarantine.

A product is quarantined if its price changes too dramatically. [How to set up quarantine](https://yandex.ru/support/marketplace/assortment/operations/prices.html#quarantine)

To see the list of products that have been quarantined, use a request [POST v2/businesses/{businessId}/price-quarantine](https://yandex.ru/dev/market/partner-api/doc/en/api/price-quarantine/getBusinessQuarantineOffers).

| **⚙️ Limit without subscription:** 5 000 offers per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/price-quarantine/confirm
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
  "offerIds": [
    "example"
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *offerIds* | **Type**: string[]  The IDs of the products for which the price is confirmed.  *Min items:* `1`  *Max items:* `200`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

Answer `200` indicates that the prices have been confirmed.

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

## Removing an item from quarantine for the price in the store

`POST https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/price-quarantine/confirm`

**The method is available for models: [FBY](https://yandex.ru/dev/market/partner-api/doc/en/overview/fby), [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- pricing — [Manage prices](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/pricing)
- all-methods — Full account management

Confirms the price of quarantined goods in the specified store and removes them from quarantine.

A product is quarantined if its price changes too dramatically. [How to set up quarantine](https://yandex.ru/support/marketplace/assortment/operations/prices.html#quarantine)

To see the list of products that have been quarantined, use a request [POST v2/campaigns/{campaignId}/price-quarantine](https://yandex.ru/dev/market/partner-api/doc/en/api/price-quarantine/getCampaignQuarantineOffers).

| **⚙️ Limit without subscription:** 5 000 offers per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/price-quarantine/confirm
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
| *offerIds* | **Type**: string[]  The IDs of the products for which the price is confirmed.  *Min items:* `1`  *Max items:* `200`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

Answer `200` indicates that prices have been confirmed.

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

