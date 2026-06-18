# Catalog: products & cards

Yandex Market Partner API — Catalog: products & cards. 10 method(s).

- POST `https://api.partner.market.yandex.ru/v2/categories/tree` — The category tree
- POST `https://api.partner.market.yandex.ru/v2/category/{categoryId}/parameters` — Lists of product characteristics by category
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings/update` — Adding products to the catalog and changing information about them
- POST `https://api.partner.market.yandex.ru/v1/businesses/{businessId}/offer-mappings/barcodes/generate` — Barcode generation
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-cards` — Getting information about the fullness of store cards
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-cards/update` — Editing product category characteristics
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings` — Information about the products in the catalog
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings/delete` — Removing products from the catalog
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings/archive` — Adding products to the archive
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings/unarchive` — Deleting products from the archive

---

## The category tree

`POST https://api.partner.market.yandex.ru/v2/categories/tree`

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

Returns the category tree of the Market.

| **⚙️ Limit without subscription:** 50 requests per hour **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 100 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/categories/tree
```

#### Body

application/json

```
{
  "language": "RU"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *language* | **Type**: string  Language:   - `RU` — Russian. - `EN` — English.   *Enum:* `RU`, `EN` |

### Responses

### 200 OK

Market categories.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "id": 0,
    "name": "example",
    "children": [
      null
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
  | *result* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  The category ID. | | *name* | **Type**: string  The name of the category.  *Example:* `example` | | *children* | **Type**: unknown[] | null  Child categories.  *Min items:* `1` **Example** ``` [   null ] ``` |  Information about the category.  A category is considered a leaf category if it has no child categories. **Example** ``` {   "id": 0,   "name": "example",   "children": [     null   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "id": 0,
      "name": "example",
      "children": [
        null
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Lists of product characteristics by category

`POST https://api.partner.market.yandex.ru/v2/category/{categoryId}/parameters`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- offers-and-cards-management:read-only — [View products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a list of characteristics with acceptable values for a given The leaf category.

The fields in the response define the rules for transmitting characteristics in methods:

- [POST v2/businesses/{businessId}/offer-mappings/update](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/updateOfferMappings)
- [POST v2/businesses/{businessId}/offer-cards/update](https://yandex.ru/dev/market/partner-api/doc/en/reference/content/updateOfferContent)

| **⚙️ Limit:** 100 requests per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/category/{categoryId}/parameters
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *categoryId* | **Type**: integer  The ID of the category on the Market.  To find out the ID of the category to which the product you are interested in belongs, use the request [POST v2/categories/tree](https://yandex.ru/dev/market/partner-api/doc/en/reference/categories/getCategoriesTree).  *Min value:* `0`  *Exclusive min:* `true` |

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  Pass the parameter to get the characteristics that are the features of the product variant in this cabinet.  *Min value:* `1` |

### Responses

### 200 OK

A list of product characteristics from the specified category.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "categoryId": 0,
    "parameters": [
      {
        "id": 1,
        "name": "example",
        "type": "TEXT",
        "unit": {},
        "description": "example",
        "recommendationTypes": [
          null
        ],
        "required": true,
        "filtering": true,
        "distinctive": true,
        "multivalue": true,
        "allowCustomValues": true,
        "values": [
          null
        ],
        "constraints": {},
        "valueRestrictions": [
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  | | --- | --- | | *categoryId* | **Type**: integer  The ID of the category on the Market.  When changing the category, make sure that the product characteristics and their values in the parameter `parameterValues` you are submitting for a new category.  You can get a list of Market categories using a request. [POST v2/categories/tree](https://yandex.ru/dev/market/partner-api/doc/en/reference/categories/getCategoriesTree).  *Min value:* `0`  *Exclusive min:* `true` | | *parameters* | **Type**: object[] |  |  | | --- | --- | | *allowCustomValues* | **Type**: boolean  Is it possible to pass a custom value that is not in the list of Market options? Only for type characteristics `ENUM`. | | *distinctive* | **Type**: boolean  Whether the characteristic is a feature of the variant. | | *filtering* | **Type**: boolean  Whether the characteristic is used in the filter. | | *id* | **Type**: integer  The identifier of the characteristic.  *Min value:* `1` | | *multivalue* | **Type**: boolean  Is it possible to pass multiple values at once? | | *required* | **Type**: boolean  Mandatory characteristics. | | *type* | **Type**: string  Data type:  - `TEXT` — text. - `ENUM` — a list of possible values. - `BOOLEAN` — `true` or `false`. - `NUMERIC` — number. *Enum:* `TEXT`, `ENUM`, `BOOLEAN`, `NUMERIC` | | *constraints* | **Type**: object |  |  | | --- | --- | | *maxLength* | **Type**: integer  The maximum length of the text. | | *maxValue* | **Type**: number  The maximum number. | | *minValue* | **Type**: number  The minimum number. |  Restrictions on the values of characteristics. **Example** ``` {   "minValue": 0.5,   "maxValue": 0.5,   "maxLength": 0 } ``` | | *description* | **Type**: string  Description of the characteristic.  *Example:* `example` | | *name* | **Type**: string  The name of the characteristic.  *Example:* `example` | | *recommendationTypes* | **Type**: string[] | null  A list of possible recommendations for filling out the card, to which this characteristic applies.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "HAS_VIDEO" ] ``` | | *unit* | **Type**: object |  |  | | --- | --- | | *defaultUnitId* | **Type**: integer  The default unit of measurement. | | *units* | **Type**: object[] |  |  | | --- | --- | | *fullName* | **Type**: string  The full name of the unit of measurement.  *Example:* `килограмм` | | *id* | **Type**: integer  ID of the unit of measurement. | | *name* | **Type**: string  The abbreviated name of the unit of measurement.  *Example:* `кг` |  Acceptable units of measurement. **Example** ``` [   {     "id": 0,     "name": "кг",     "fullName": "килограмм"   } ] ``` |  Units of measurement of product characteristics. **Example** ``` {   "defaultUnitId": 0,   "units": [     {       "id": 0,       "name": "кг",       "fullName": "килограмм"     }   ] } ``` | | *valueRestrictions* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *limitedValues* | **Type**: object[] |  |  | | --- | --- | | *limitingOptionValueId* | **Type**: integer  ID of the value of the limiting characteristic. | | *optionValueIds* | **Type**: integer[]  Ids of acceptable values of the restricted characteristic.  *Unique items:* `true` **Example** ``` [   1 ] ``` |  The values of the limiting characteristic and the corresponding allowable values of the current characteristic. **Example** ``` [   {     "limitingOptionValueId": 0,     "optionValueIds": [       1     ]   } ] ``` | | *limitingParameterId* | **Type**: integer  ID of the limiting characteristic.  *Min value:* `1` |  Restrictions on values imposed by other characteristics. Only for type characteristics `ENUM`.  *Min items:* `1` **Example** ``` [   {     "limitingParameterId": 1,     "limitedValues": [       {         "limitingOptionValueId": 0,         "optionValueIds": [           1         ]       }     ]   } ] ``` | | *values* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: integer  ID of the value. | | *value* | **Type**: string  Meaning.  *Example:* `example` | | *description* | **Type**: string  Description of the value.  *Example:* `example` |  A list of acceptable parameter values. Only for type characteristics `ENUM`.  *Min items:* `1` **Example** ``` [   {     "id": 0,     "value": "example",     "description": "example"   } ] ``` |  A list of characteristics.  *Min items:* `1` **Example** ``` [   {     "id": 1,     "name": "example",     "type": "TEXT",     "unit": {       "defaultUnitId": 0,       "units": [         {           "id": 0,           "name": "кг",           "fullName": "килограмм"         }       ]     },     "description": "example",     "recommendationTypes": [       "HAS_VIDEO"     ],     "required": true,     "filtering": true,     "distinctive": true,     "multivalue": true,     "allowCustomValues": true,     "values": [       {         "id": 0,         "value": "example",         "description": "example"       }     ],     "constraints": {       "minValue": 0.5,       "maxValue": 0.5,       "maxLength": 0     },     "valueRestrictions": [       {         "limitingParameterId": 1,         "limitedValues": [           {}         ]       }     ]   } ] ``` |  Information about the category parameters. **Example** ``` {   "categoryId": 0,   "parameters": [     {       "id": 1,       "name": "example",       "type": "TEXT",       "unit": {         "defaultUnitId": 0,         "units": [           {}         ]       },       "description": "example",       "recommendationTypes": [         "HAS_VIDEO"       ],       "required": true,       "filtering": true,       "distinctive": true,       "multivalue": true,       "allowCustomValues": true,       "values": [         {           "id": 0,           "value": "example",           "description": "example"         }       ],       "constraints": {         "minValue": 0.5,         "maxValue": 0.5,         "maxLength": 0       },       "valueRestrictions": [         {           "limitingParameterId": 1,           "limitedValues": [             null           ]         }       ]     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "categoryId": 0,
      "parameters": [
        {
          "id": 1,
          "name": "example",
          "type": "TEXT",
          "unit": {
            "defaultUnitId": 0,
            "units": [
              null
            ]
          },
          "description": "example",
          "recommendationTypes": [
            "HAS_VIDEO"
          ],
          "required": true,
          "filtering": true,
          "distinctive": true,
          "multivalue": true,
          "allowCustomValues": true,
          "values": [
            {}
          ],
          "constraints": {
            "minValue": 0.5,
            "maxValue": 0.5,
            "maxLength": 0
          },
          "valueRestrictions": [
            {}
          ]
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Adding products to the catalog and changing information about them

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings/update`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- all-methods — Full account management

Adds products to the catalog and transmits:

- their leaf categories on the Market and categorical characteristics;
- main features;
- prices of goods in the cabinet.

It also combines products on the card, edits and deletes information about already added products, including prices in the cabinet and product categories.

You can get a list of Market categories using a request. [POST v2/categories/tree](https://yandex.ru/dev/market/partner-api/doc/en/reference/categories/getCategoriesTree), and product characteristics by category using [POST v2/category/{categoryId}/parameters](https://yandex.ru/dev/market/partner-api/doc/en/reference/content/getCategoryContentParameters).

Добавить новый товар

Transfer it with a new ID that has never been used in the folder before.

Be sure to specify the parameters: `offerId`, `name`, `marketCategoryId`, `pictures`, `vendor`, `description`.

Try to convey as much information as possible at once — The Market will need it to select a suitable card or create a new one.

If you know which card on the Market corresponds to the product, you can immediately specify the ID of this card (SKU on the Market) in the field `marketSKU`.

**For sellers of the Yandex Go Market:**

When you add products to the catalog, specify the parameter values `name` and `description` in Russian. To display them in a different language on the showcase, make the request again. `POST v2/businesses/{businessId}/offer-mappings/update` where to specify:

- the language in the parameter `language`;
- parameter values `name` and `description` in the specified language.

You do not need to retransmit the remaining product characteristics.

Изменить информацию о товаре

Send the new data by specifying in `offerId` SKU the product is in your system.

Fields where nothing changes can be omitted.

Удалить переданные ранее параметры товара

In `deleteParameters` specify the parameter values that you want to delete. You can pass multiple values at once.

For parameters with the type `string` you can also pass an empty value.

Parameter `offerId` (SKU the product in your system) must be **unique** for all the products that you transfer.

Правила использования SKU

- For each product SKU there must be one.
- Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.

SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).

Данные в каталоге обновляются не мгновенно

It takes up to a few minutes.

| **⚙️ Limit without subscription:** 5 000 offers per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings/update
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
| *language* | **Type**: string  The language in which the values in the parameters are accepted and returned `name` and `description`.  Default value: `RU`.  Language:   - `RU` — Russian. - `UZ` — uzbek.   *Enum:* `RU`, `UZ` |

#### Body

application/json

```
{
  "offerMappings": [
    {
      "offer": {
        "offerId": "example",
        "name": "Ударная дрель Makita HP1630, 710 Вт",
        "marketCategoryId": 0,
        "category": "example",
        "pictures": [
          null
        ],
        "videos": [
          null
        ],
        "manuals": [
          null
        ],
        "vendor": "LEVENHUK",
        "barcodes": [
          null
        ],
        "description": "example",
        "manufacturerCountries": [
          null
        ],
        "weightDimensions": {},
        "vendorCode": "VNDR-0005A",
        "tags": [
          null
        ],
        "shelfLife": {},
        "lifeTime": {},
        "guaranteePeriod": {},
        "customsCommodityCode": "8517610008",
        "commodityCodes": [
          null
        ],
        "certificates": [
          null
        ],
        "boxCount": 1,
        "condition": {},
        "type": "DEFAULT",
        "downloadable": true,
        "adult": true,
        "age": {},
        "params": [
          null
        ],
        "parameterValues": [
          null
        ],
        "basicPrice": {},
        "purchasePrice": {},
        "additionalExpenses": {},
        "firstVideoAsCover": true,
        "deleteParameters": [
          null
        ]
      },
      "mapping": {
        "marketSku": 1
      }
    }
  ],
  "onlyPartnerMediaContent": true
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *offerMappings* | **Type**: object[] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *offer* | **Type**: object **All of 2 types** - **Type**: object     |  |  |   | --- | --- |   | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` |   | *adult* | **Type**: boolean  The parameter includes the label 18+ for the product. Set it only for products that are related to satisfying sexual needs. |   | *age* | **Type**: object |  |  | | --- | --- | | *ageUnit* | **Type**: string  Age measurement units:  - `YEAR` — year. - `MONTH` — month. *Enum:* `YEAR`, `MONTH` | | *value* | **Type**: number  Meaning.  *Min value:* `0` |  Age in the specified units of measurement. **Example** ``` {   "value": 0,   "ageUnit": "YEAR" } ``` |   | *barcodes* | **Type**: string[] | null  Barcode.  Specify it as a sequence of numbers. The codes will do EAN-13, EAN-8, UPC-A, UPC-E or Code 128. For books — ISBN.  For products [certain categories and brands](https://yastatic.net/s3/doc-binary/src/support/market/ru/yandex-market-list-for-gtin.xlsx) The barcode must be a valid code. GTIN. Please note: internal barcodes starting with 2 or 02, and format codes Code 128 They are not GTIN.  What is it GTIN  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "46012300000000" ] ``` |   | *boxCount* | **Type**: integer  The number of cargo spaces.  This parameter is used if the product consists of several boxes, packages, and so on. For example, the air conditioner takes up two seats — the external and internal units are in two boxes.  For products that occupy one place, do not pass this parameter.  *Min value:* `1` |   | *category* | **Type**: string  Вместо него используйте `marketCategoryId`.  The product category in your store.  *Example:* `example` |   | *certificates* | **Type**: string[] | null  The numbers of the documents for the product: certificate, declaration of conformity, etc.  You can only transfer the document numbers, the scans of which are uploaded in the merchant's office by [Instructions](https://yandex.ru/support/marketplace/assortment/restrictions/certificates.html).  *Min items:* `1`  *Max items:* `6`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |   | *commodityCodes* | **Type**: object[] |  |  | | --- | --- | | *code* | **Type**: string  Product code.  *Example:* `example` | | *type* | **Type**: string  Type of product code:  - `CUSTOMS_COMMODITY_CODE` — the product code in the unified Commodity Nomenclature of Foreign Economic Activity (HS) — 10 or 14 digits without spaces. - `IKPU_CODE` — The identification code of products and services in Uzbekistan is 17 digits without spaces. Do not send multiple codes of the same type.  *Enum:* `CUSTOMS_COMMODITY_CODE`, `IKPU_CODE` |  Product codes.  *Min items:* `1` **Example** ``` [   {     "code": "example",     "type": "CUSTOMS_COMMODITY_CODE"   } ] ``` |   | *condition* | **Type**: object |  |  | | --- | --- | | *quality* | **Type**: string  Product appearance:  - `PERFECT` — ideal. - `EXCELLENT` — excellent. - `GOOD` — good. - `NOT_SPECIFIED` — not selected. *Enum:* `PERFECT`, `EXCELLENT`, `GOOD`, `NOT_SPECIFIED` | | *reason* | **Type**: string  Product description. Describe the defects in detail, how noticeable they are and where to look for them.  *Example:* `example` | | *type* | **Type**: string  Markdown type:  - `PREOWNED` — used goods that used to belong to another person. - `SHOWCASESAMPLE` — showcase sample. - `REFURBISHED` — re-sale of the product. - `REDUCTION` — the product is defective. - `RENOVATED` — the restored product. - `NOT_SPECIFIED` — not selected. `REFURBISHED` — special significance for clothing, shoes, and accessories. It is used only for discounted products from this category. Other values for clothing, shoes, and accessories are not used.  *Enum:* `PREOWNED`, `SHOWCASESAMPLE`, `REFURBISHED`, `REDUCTION`, `RENOVATED`, `NOT_SPECIFIED` |  The condition of the discounted product. **Example** ``` {   "type": "PREOWNED",   "quality": "PERFECT",   "reason": "example" } ``` |   | *customsCommodityCode* | **Type**: string  Вместо него используйте `commodityCodes` с типом `CUSTOMS_COMMODITY_CODE`.  The product code in the unified Commodity Nomenclature of Foreign Economic Activity (HS) — 10 or 14 digits without spaces.  Be sure to indicate if there is one.  *Example:* `8517610008` |   | *description* | **Type**: string  Detailed product description: for example, its advantages and features.  Do not provide installation and assembly instructions in the description. Do not use the words "discount", "sale", "cheap", "gift" (except gift categories), "free", "special offer", "special price", "novelty", "new", "analog", "order", "hit". Do not provide any contact information or links.  You can use HTML tags to format the text:  - <h>, <h1>, <h2> and so on — for headlines; - <br> and <p> — for line breaks; - <ol> — for a numbered list; - <ul> — for a bulleted list. - <li> — to create list items (must be inside <ol> or <ul>); - <div> — It is supported, but it does not affect the text display. Optimal length — 400-600 characters.  [Recommendations and rules](https://yandex.ru/support/marketplace/assortment/fields/description.html)  *Max length:* `6000`  *Example:* `example` |   | *downloadable* | **Type**: boolean  A sign of a digital product. Specify `true` if the product is delivered by e-mail.  [How to work with digital goods](https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/digital) |   | *guaranteePeriod* | **Type**: object |  |  | | --- | --- | | *timePeriod* | **Type**: integer  Duration in the specified units. | | *timeUnit* | **Type**: string  Time measurement unit:  - `HOUR` — hour. - `DAY` — day. - `WEEK` — a week. - `MONTH` — month. - `YEAR` — year. *Enum:* `HOUR`, `DAY`, `WEEK`, `MONTH`, `YEAR` | | *comment* | **Type**: string  Comment.  *Max length:* `500`  *Example:* `example` |  A time period with a comment. The requirements for the comment content depend on the context of the parameter usage and are specified in the description of the field that contains it. **Example** ``` {   "timePeriod": 0,   "timeUnit": "HOUR",   "comment": "example" } ``` |   | *lifeTime* | **Type**: object |  |  | | --- | --- | | *timePeriod* | **Type**: integer  Duration in the specified units. | | *timeUnit* | **Type**: string  Time measurement unit:  - `HOUR` — hour. - `DAY` — day. - `WEEK` — a week. - `MONTH` — month. - `YEAR` — year. *Enum:* `HOUR`, `DAY`, `WEEK`, `MONTH`, `YEAR` | | *comment* | **Type**: string  Comment.  *Max length:* `500`  *Example:* `example` |  A time period with a comment. The requirements for the comment content depend on the context of the parameter usage and are specified in the description of the field that contains it. **Example** ``` {   "timePeriod": 0,   "timeUnit": "HOUR",   "comment": "example" } ``` |   | *manuals* | **Type**: object[] |  |  | | --- | --- | | *url* | **Type**: string  *Min length:* `1`  *Max length:* `2000`  *Example:* `example` | | *title* | **Type**: string  The name of the instruction that will be displayed on the product card.  *Max length:* `500`  *Example:* `example` |  A list of instructions for using the product.  *Min items:* `1`  *Max items:* `6` **Example** ``` [   {     "url": "example",     "title": "example"   } ] ``` |   | *manufacturerCountries* | **Type**: string[] | null  The country where the product was produced.  Write down the names of the countries as they are written in [the list](https://yastatic.net/s3/doc-binary/src/support/market/ru/countries.xlsx).  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "Россия" ] ``` |   | *marketCategoryId* | **Type**: integer  The ID of the category on the Market to which you attribute your product.  Всегда указывайте, когда передаете `parameterValues`  If, when changing the characteristics, you pass `parameterValues` and don't specify `marketCategoryId`, the characteristics will be updated, but you will receive a warning in the response (parameter `warnings`).  If you do not pass both of them, information from outdated parameters will be used. `params` and `category`, and `marketCategoryId` it will be detected automatically.  When changing the category, make sure that the product characteristics and their values in the parameter `parameterValues` you are submitting for a new category.  You can get a list of Market categories using a request. [POST v2/categories/tree](https://yandex.ru/dev/market/partner-api/doc/en/reference/categories/getCategoriesTree).  *Min value:* `0`  *Exclusive min:* `true` |   | *name* | **Type**: string  Make up the name according to the scheme: type + brand or manufacturer + model + features, if any (for example, color, size or weight) and quantity in the package.  Do not include emotional characteristics ("hit", "super", etc.) in the name of the terms of sale (for example, "discount", "free shipping", etc.). Don't write words in capital letters — except for well-established brand names and models.  Optimal length — 50-60 characters.  [Recommendations and rules](https://yandex.ru/support/marketplace/assortment/fields/title.html)  *Max length:* `256`  *Example:* `Ударная дрель Makita HP1630, 710 Вт` |   | *params* | **Type**: object[] |  |  | | --- | --- | | *name* | **Type**: string  The name of the characteristic.  It must match the name of the feature on the Market. You can find it from the category's Excel template or through a query. [POST v2/category/{categoryId}/parameters](https://yandex.ru/dev/market/partner-api/doc/en/reference/content/getCategoryContentParameters).  *Max length:* `200`  *Example:* `Wi-Fi` | | *value* | **Type**: string  Meaning.  *Example:* `есть` |  При передаче характеристик используйте `parameterValues`.  Characteristics that only products of a specific category have. — for example, the diameter of the bicycle wheels or the material of the shoe sole.  *Min items:* `1` **Example** ``` [   {     "name": "Wi-Fi",     "value": "есть"   } ] ``` |   | *pictures* | **Type**: string[] | null  Links to product images. The image on the first link is considered the main one, the others are additional.  **Link Requirements**  - Specify the entire link, including the http or https protocol. - Russian letters in URL may. - You can use direct links to images and to Yandex.Disk. Links on Yandex.Disk must be copied using the function **Share**. Relative links and links to other cloud storage — They don't work. ✅ `https://example-shop.ru/images/sku12345.jpg`  ✅ `https://yadi.sk/i/NaBoRsimVOLov`  ❌ `/images/sku12345.jpg`  ❌ `https://www.dropbox.com/s/818f/tovar.jpg`  Links to the image must be permanent. You cannot use dynamic links that change from upload to upload.  If you need to replace the image, upload the new image via a new link, and delete the link to the old one. If you simply replace the image using the old link, it will not update.  [Image Requirements](https://yandex.ru/support/marketplace/assortment/fields/images.html)  *Min items:* `1`  *Max items:* `30` **Example** ``` [   "example" ] ``` |   | *shelfLife* | **Type**: object |  |  | | --- | --- | | *timePeriod* | **Type**: integer  Duration in the specified units. | | *timeUnit* | **Type**: string  Time measurement unit:  - `HOUR` — hour. - `DAY` — day. - `WEEK` — a week. - `MONTH` — month. - `YEAR` — year. *Enum:* `HOUR`, `DAY`, `WEEK`, `MONTH`, `YEAR` | | *comment* | **Type**: string  Comment.  *Max length:* `500`  *Example:* `example` |  A time period with a comment. The requirements for the comment content depend on the context of the parameter usage and are specified in the description of the field that contains it. **Example** ``` {   "timePeriod": 0,   "timeUnit": "HOUR",   "comment": "example" } ``` |   | *tags* | **Type**: string[] | null  Product labels that the store uses. The tags are not visible to customers. You can group and filter different products in the catalog by tags. — for example, products of the same series, collection, or line.  Maximum tag length — 20 characters. One product can have a maximum of 10 tags.  *Min items:* `1`  *Max items:* `50`  *Unique items:* `true` **Example** ``` [   "до 500 рублей" ] ``` |   | *type* | **Type**: string  Special type of product:  - `DEFAULT` — products for which you previously provided a special type and want to remove it. - `MEDICINE` — medicines. - `BOOK` — paper and electronic books. - `AUDIOBOOK` — Audiobooks. - `ARTIST_TITLE` — music and video production. - `ON_DEMAND` — custom-made products. - `ALCOHOL` — alcohol. Если ваш товар — книга  Specify the year of publication in the product specifications. [More information about the parameter](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/updateOfferMappings#offerparamdto)  *Enum:* `DEFAULT`, `MEDICINE`, `BOOK`, `AUDIOBOOK`, `ARTIST_TITLE`, `ON_DEMAND`, `ALCOHOL` |   | *vendor* | **Type**: string  The name of the brand or manufacturer. It should be written the way the brand itself writes it.  *Example:* `LEVENHUK` |   | *vendorCode* | **Type**: string  The article of the product from the manufacturer.  *Example:* `VNDR-0005A` |   | *videos* | **Type**: string[] | null  Links (URL) on the product video.  **Link Requirements**  - Specify the entire link, including the http or https protocol. - Russian letters in URL may. - You can use direct links to videos and to Yandex.Disk. Links on Yandex.Disk must be copied using the function **Share**. Relative links and links to other cloud storage — They don't work. ✅ `https://example-shop.ru/video/sku12345.avi`  ✅ `https://yadi.sk/i/NaBoRsimVOLov`  ❌ `/video/sku12345.avi`  ❌ `https://www.dropbox.com/s/818f/super-tovar.avi`  Links to videos must be permanent. You cannot use dynamic links that change from upload to upload.  If you need to replace the video, upload the new video via a new link, and delete the link to the old one. If you just replace the video using the old link, it will not update.  [Video Requirements](https://yandex.ru/support/marketplace/assortment/fields/video.html)  *Min items:* `1`  *Max items:* `6` **Example** ``` [   "example" ] ``` |   | *weightDimensions* | **Type**: object |  |  | | --- | --- | | *height* | **Type**: number  Package height in cm.  *Min value:* `0` | | *length* | **Type**: number  Package length in cm.  *Min value:* `0` | | *weight* | **Type**: number  The weight of the product in kg, including packaging (gross).  *Min value:* `0` | | *width* | **Type**: number  Package width in cm.  *Min value:* `0` |  The dimensions of the package and the weight of the product.  If the product takes up several boxes, fold them compactly before measuring the dimensions.  Multi-seat cargo measurement scheme **Example** ``` {   "length": 65.55,   "width": 50.7,   "height": 20,   "weight": 1.001 } ``` |     The main parameters of the product. **Example** ```   {     "offerId": "example",     "name": "Ударная дрель Makita HP1630, 710 Вт",     "marketCategoryId": 0,     "category": "example",     "pictures": [       "example"     ],     "videos": [       "example"     ],     "manuals": [       {         "url": "example",         "title": "example"       }     ],     "vendor": "LEVENHUK",     "barcodes": [       "46012300000000"     ],     "description": "example",     "manufacturerCountries": [       "Россия"     ],     "weightDimensions": {       "length": 65.55,       "width": 50.7,       "height": 20,       "weight": 1.001     },     "vendorCode": "VNDR-0005A",     "tags": [       "до 500 рублей"     ],     "shelfLife": {       "timePeriod": 0,       "timeUnit": "HOUR",       "comment": "example"     },     "lifeTime": {       "timePeriod": 0,       "timeUnit": "HOUR",       "comment": "example"     },     "guaranteePeriod": {       "timePeriod": 0,       "timeUnit": "HOUR",       "comment": "example"     },     "customsCommodityCode": "8517610008",     "commodityCodes": [       {         "code": "example",         "type": "CUSTOMS_COMMODITY_CODE"       }     ],     "certificates": [       "example"     ],     "boxCount": 1,     "condition": {       "type": "PREOWNED",       "quality": "PERFECT",       "reason": "example"     },     "type": "DEFAULT",     "downloadable": true,     "adult": true,     "age": {       "value": 0,       "ageUnit": "YEAR"     },     "params": [       {         "name": "Wi-Fi",         "value": "есть"       }     ]   }   ``` - **Type**: object     |  |  |  |  |  |  |   | --- | --- | --- | --- | --- | --- |   | *additionalExpenses* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |  The price of the product. **Example** ``` {   "value": 0,   "currencyId": "RUR" } ``` |   | *basicPrice* | **Type**: object **All of 2 types** - **Type**: object     |  |  |   | --- | --- |   | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` |   | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |     The price of the product. **Example** ```   {     "value": 0,     "currencyId": "RUR"   }   ``` - **Type**: object     |  |  |   | --- | --- |   | *discountBase* | **Type**: number  The crossed-out price.  The number must be an integer. You can specify a price with a discount from 5 to 99%.  Pass this parameter every time the price is updated if you provide a discount on the product.  *Min value:* `0`  *Exclusive min:* `true` |    **Example** ```   {     "discountBase": 0   }   ```  Price with discount indication. **Example** ``` {   "value": 0,   "currencyId": "RUR",   "discountBase": 0 } ``` |   | *deleteParameters* | **Type**: string[] | null  The parameters that you previously passed to `UpdateOfferDTO`, and now you want to delete it.  If you send `adult`, `downloadable` and `firstVideoAsCover` They will not be deleted — their value will change to `false`.  You can pass multiple values at once.  Do not use together with the corresponding parameter in `UpdateOfferDTO`. This will result in an error. `400`.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "ADDITIONAL_EXPENSES" ] ``` |   | *firstVideoAsCover* | **Type**: boolean  Use the first video in the card as a video background.  Pass it on `true` for the first video to be used as a video background, or `false` so that the video background is not displayed in the product profile. |   | *parameterValues* | **Type**: object[] |  |  | | --- | --- | | *parameterId* | **Type**: integer  The identifier of the characteristic.  *Min value:* `1` | | *unitId* | **Type**: integer  ID of the unit of measurement. If you did not pass the parameter `unitId`, the default unit of measurement is used. | | *value* | **Type**: string  Meaning.  For type characteristics `ENUM` send:  - Together with `valueId`, if you take the value from the directory; - without `valueId`, if the value is its own. *Example:* `example` | | *valueId* | **Type**: integer  ID of the value.  - Be sure to specify the identifier if you are transmitting a value from the list of acceptable values received from the Market. - Do not specify for your own values. - Only for type characteristics `ENUM`. |  A list of characteristics with their values.  Всегда передавайте вместе с `marketCategoryId`  If you don't pass it `marketCategoryId` when the characteristics change, they will be updated, but a warning will be received in the response (parameter `warnings`).  If you do not pass both of them, information from outdated parameters will be used. `params` and `category`, and `marketCategoryId` it will be detected automatically.  When **changing** characteristics, transmit only those whose value needs to be updated. If in `marketCategoryId` you are changing the category, the values of the common characteristics for the old and new categories will remain, and you do not need to transfer them.  Read more in ["Transfer of characteristic values"](https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/parameter-values).  *Min items:* `1`  *Max items:* `300` **Example** ``` [   {     "parameterId": 1,     "unitId": 0,     "valueId": 0,     "value": "example"   } ] ``` |   | *purchasePrice* | **Type**: object |  |  | | --- | --- | | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` | | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |  The price of the product. **Example** ``` {   "value": 0,   "currencyId": "RUR" } ``` |    **Example** ```   {     "parameterValues": [       {         "parameterId": 1,         "unitId": 0,         "valueId": 0,         "value": "example"       }     ],     "basicPrice": {       "value": 0,       "currencyId": "RUR",       "discountBase": 0     },     "purchasePrice": {       "value": 0,       "currencyId": "RUR"     },     "additionalExpenses": {       "value": 0,       "currencyId": "RUR"     },     "firstVideoAsCover": true,     "deleteParameters": [       "ADDITIONAL_EXPENSES"     ]   }   ```  Product parameters. **Example** ``` {   "offerId": "example",   "name": "Ударная дрель Makita HP1630, 710 Вт",   "marketCategoryId": 0,   "category": "example",   "pictures": [     "example"   ],   "videos": [     "example"   ],   "manuals": [     {       "url": "example",       "title": "example"     }   ],   "vendor": "LEVENHUK",   "barcodes": [     "46012300000000"   ],   "description": "example",   "manufacturerCountries": [     "Россия"   ],   "weightDimensions": {     "length": 65.55,     "width": 50.7,     "height": 20,     "weight": 1.001   },   "vendorCode": "VNDR-0005A",   "tags": [     "до 500 рублей"   ],   "shelfLife": {     "timePeriod": 0,     "timeUnit": "HOUR",     "comment": "example"   },   "lifeTime": {     "timePeriod": 0,     "timeUnit": "HOUR",     "comment": "example"   },   "guaranteePeriod": {     "timePeriod": 0,     "timeUnit": "HOUR",     "comment": "example"   },   "customsCommodityCode": "8517610008",   "commodityCodes": [     {       "code": "example",       "type": "CUSTOMS_COMMODITY_CODE"     }   ],   "certificates": [     "example"   ],   "boxCount": 1,   "condition": {     "type": "PREOWNED",     "quality": "PERFECT",     "reason": "example"   },   "type": "DEFAULT",   "downloadable": true,   "adult": true,   "age": {     "value": 0,     "ageUnit": "YEAR"   },   "params": [     {       "name": "Wi-Fi",       "value": "есть"     }   ],   "parameterValues": [     {       "parameterId": 1,       "unitId": 0,       "valueId": 0,       "value": "example"     }   ],   "basicPrice": {     "value": 0,     "currencyId": "RUR",     "discountBase": 0   },   "purchasePrice": {     "value": 0,     "currencyId": "RUR"   },   "additionalExpenses": {     "value": 0,     "currencyId": "RUR"   },   "firstVideoAsCover": true,   "deleteParameters": [     "ADDITIONAL_EXPENSES"   ] } ``` | | *mapping* | **Type**: object |  |  | | --- | --- | | *marketSku* | **Type**: integer  The ID of the product card on the Market.  *Min value:* `1` |  A card on the Market that, from your point of view, fits the product. To determine the ID of the appropriate card, use the search in the cabinet (**Products** → **Catalog** → **Upload products**).  Based on the verification results, the Market can link the product to a more suitable card. **Example** ``` {   "marketSku": 1 } ``` |  A list of products that need to be added or updated.  Скоро мы уменьшим максимальное количество товаров в запросе  Don't send more than 100 right now.    *Min items:* `1`  *Max items:* `500` **Example** ``` [   {     "offer": {       "offerId": "example",       "name": "Ударная дрель Makita HP1630, 710 Вт",       "marketCategoryId": 0,       "category": "example",       "pictures": [         "example"       ],       "videos": [         "example"       ],       "manuals": [         {}       ],       "vendor": "LEVENHUK",       "barcodes": [         "46012300000000"       ],       "description": "example",       "manufacturerCountries": [         "Россия"       ],       "weightDimensions": {         "length": 65.55,         "width": 50.7,         "height": 20,         "weight": 1.001       },       "vendorCode": "VNDR-0005A",       "tags": [         "до 500 рублей"       ],       "shelfLife": {         "timePeriod": 0,         "timeUnit": "HOUR",         "comment": "example"       },       "lifeTime": {         "timePeriod": 0,         "timeUnit": "HOUR",         "comment": "example"       },       "guaranteePeriod": {         "timePeriod": 0,         "timeUnit": "HOUR",         "comment": "example"       },       "customsCommodityCode": "8517610008",       "commodityCodes": [         {}       ],       "certificates": [         "example"       ],       "boxCount": 1,       "condition": {         "type": "PREOWNED",         "quality": "PERFECT",         "reason": "example"       },       "type": "DEFAULT",       "downloadable": true,       "adult": true,       "age": {         "value": 0,         "ageUnit": "YEAR"       },       "params": [         {}       ],       "parameterValues": [         {}       ],       "basicPrice": {},       "purchasePrice": {         "value": 0,         "currencyId": "RUR"       },       "additionalExpenses": {         "value": 0,         "currencyId": "RUR"       },       "firstVideoAsCover": true,       "deleteParameters": [         "ADDITIONAL_EXPENSES"       ]     },     "mapping": {       "marketSku": 1     }   } ] ``` |
| *onlyPartnerMediaContent* | **Type**: boolean  Whether only the product data you provided will be used.  Default value: `false`. To delete the data that the Market added, pass the value `true`. |

### Responses

### 200 OK

The request was executed correctly, and the data has been processed.

Ответ `200` сам по себе не значит, что переданные значения корректны

Be sure to look at the details of the response.: `status`, as well as a list of errors (`results.errors`) and comments (`results.warnings`), if there are any.

- If an error is returned for at least one product (`results.errors`), field `status` = `ERROR`. Changes to all transferred items will not be applied.
- If there are no errors, but at least one product has a comment returned (`results.warnings`), field `status` = `OK`, and the changes will be applied.

#### Body

application/json

```
{
  "status": "OK",
  "results": [
    {
      "offerId": "example",
      "errors": [
        {}
      ],
      "warnings": [
        {}
      ]
    }
  ]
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
  | *results* | **Type**: object[] |  |  | | --- | --- | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *errors* | **Type**: object[] |  |  | | --- | --- | | *message* | **Type**: string  The text of the error or warning.  *Example:* `example` | | *type* | **Type**: string  Types of errors and warnings:  - `UNKNOWN_CATEGORY` — an unknown category is specified. - `INVALID_CATEGORY` — a non-leaf category is specified. Specify the one that has no child categories. - `EMPTY_MARKET_CATEGORY` — the Market category is not specified when transmitting the category characteristics. - `UNKNOWN_PARAMETER` — A characteristic has been transmitted that is not among the characteristics of the category. - `UNEXPECTED_BOOLEAN_VALUE` — something else is passed instead of the boolean value. - `NUMBER_FORMAT` — a string is passed that does not represent a number, instead of a number. - `INVALID_UNIT_ID` — the unit of measurement that is unacceptable for the characteristic has been passed. - `INVALID_GROUP_ID_LENGTH` — the allowed character value is exceeded in the name — 255. - `INVALID_GROUP_ID_CHARACTERS` — transferred invalid characters. - `INVALID_PICKER_URL` — a link to the thumbnail image was transmitted, which is not included in the transmitted links to the product image. - `LOCKED_DIMENSIONS` — the dimensions of the package have been transferred, which cannot be changed. - `INVALID_COMMODITY_CODE` — an incorrect product code was transmitted. You can check which category characteristics are available for a given category and get their settings using a request. [POST v2/category/{categoryId}/parameters](https://yandex.ru/dev/market/partner-api/doc/en/reference/content/getCategoryContentParameters).  *Enum:* `UNKNOWN_CATEGORY`, `INVALID_CATEGORY`, `EMPTY_MARKET_CATEGORY`, `UNKNOWN_PARAMETER`, `UNEXPECTED_BOOLEAN_VALUE`, `NUMBER_FORMAT`, `INVALID_UNIT_ID`, `INVALID_GROUP_ID_LENGTH`, `INVALID_GROUP_ID_CHARACTERS`, `INVALID_PICKER_URL`, `LOCKED_DIMENSIONS`, `INVALID_COMMODITY_CODE` | | *parameterId* | **Type**: integer  ID of the feature that the error or warning is associated with. |  Mistakes.  If there is an error for at least one product, the information in the catalog will not be updated for all transferred products.  *Min items:* `1` **Example** ``` [   {     "type": "UNKNOWN_CATEGORY",     "parameterId": 0,     "message": "example"   } ] ``` | | *warnings* | **Type**: object[] |  |  | | --- | --- | | *message* | **Type**: string  The text of the error or warning.  *Example:* `example` | | *type* | **Type**: string  Types of errors and warnings:  - `UNKNOWN_CATEGORY` — an unknown category is specified. - `INVALID_CATEGORY` — a non-leaf category is specified. Specify the one that has no child categories. - `EMPTY_MARKET_CATEGORY` — the Market category is not specified when transmitting the category characteristics. - `UNKNOWN_PARAMETER` — A characteristic has been transmitted that is not among the characteristics of the category. - `UNEXPECTED_BOOLEAN_VALUE` — something else is passed instead of the boolean value. - `NUMBER_FORMAT` — a string is passed that does not represent a number, instead of a number. - `INVALID_UNIT_ID` — the unit of measurement that is unacceptable for the characteristic has been passed. - `INVALID_GROUP_ID_LENGTH` — the allowed character value is exceeded in the name — 255. - `INVALID_GROUP_ID_CHARACTERS` — transferred invalid characters. - `INVALID_PICKER_URL` — a link to the thumbnail image was transmitted, which is not included in the transmitted links to the product image. - `LOCKED_DIMENSIONS` — the dimensions of the package have been transferred, which cannot be changed. - `INVALID_COMMODITY_CODE` — an incorrect product code was transmitted. You can check which category characteristics are available for a given category and get their settings using a request. [POST v2/category/{categoryId}/parameters](https://yandex.ru/dev/market/partner-api/doc/en/reference/content/getCategoryContentParameters).  *Enum:* `UNKNOWN_CATEGORY`, `INVALID_CATEGORY`, `EMPTY_MARKET_CATEGORY`, `UNKNOWN_PARAMETER`, `UNEXPECTED_BOOLEAN_VALUE`, `NUMBER_FORMAT`, `INVALID_UNIT_ID`, `INVALID_GROUP_ID_LENGTH`, `INVALID_GROUP_ID_CHARACTERS`, `INVALID_PICKER_URL`, `LOCKED_DIMENSIONS`, `INVALID_COMMODITY_CODE` | | *parameterId* | **Type**: integer  ID of the feature that the error or warning is associated with. |  Warnings.  The information in the catalog will be updated.  *Min items:* `1` **Example** ``` [   {     "type": "UNKNOWN_CATEGORY",     "parameterId": 0,     "message": "example"   } ] ``` |  Errors and warnings that appeared when processing the list of characteristics. Each item in the list corresponds to one product.  If there are no errors or warnings, the field is not passed.  *Min items:* `1` **Example** ``` [   {     "offerId": "example",     "errors": [       {         "type": "UNKNOWN_CATEGORY",         "parameterId": 0,         "message": "example"       }     ],     "warnings": [       {         "type": "UNKNOWN_CATEGORY",         "parameterId": 0,         "message": "example"       }     ]   } ] ``` |

  **Example**

  ```
  {
    "results": [
      {
        "offerId": "example",
        "errors": [
          {
            "type": "UNKNOWN_CATEGORY",
            "parameterId": 0,
            "message": "example"
          }
        ],
        "warnings": [
          {
            "type": "UNKNOWN_CATEGORY",
            "parameterId": 0,
            "message": "example"
          }
        ]
      }
    ]
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 423, 500 — standard `ApiErrorResponse` (see Overview).

---

## Barcode generation

`POST https://api.partner.market.yandex.ru/v1/businesses/{businessId}/offer-mappings/barcodes/generate`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- all-methods — Full account management

Generates barcodes and assigns them to the specified products.

If the product already has the manufacturer's barcode on the package, pass it in the parameter `barcodes` in the method [POST v2/businesses/{businessId}/offer-mappings/update](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/updateOfferMappings). You don't need to generate a new one.

| **⚙️ Limit without subscription:** 5 000 offers per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/businesses/{businessId}/offer-mappings/barcodes/generate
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
  ],
  "skipIfExists": true
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *offerIds* | **Type**: string[]  A list of products to generate barcodes for.  *Min items:* `1`  *Max items:* `100`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *skipIfExists* | **Type**: boolean  For which products you need to generate barcodes:   - `false` — for all that are passed in the request. - `true` — only for those who don't have them.   *Default:* `true` |

### Responses

### 200 OK

An empty response if the generation was completed successfully for all transferred items.

Or a list of products for which barcodes could not be generated.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "unprocessedOfferIds": [
      "example"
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
  | *result* | **Type**: object |  |  | | --- | --- | | *unprocessedOfferIds* | **Type**: string[]  A list of products for which barcodes could not be generated.  *Unique items:* `true` **Example** ``` [   "example" ] ``` |  Products for which barcodes could not be generated.  Check the correctness of the transmitted data. `offerId`. If the error persists, contact customer support. — go to [seller's account on the Market](https://partner.market.yandex.ru/business/any/support) and press the button **Create an appeal**. **Example** ``` {   "unprocessedOfferIds": [     "example"   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "unprocessedOfferIds": [
        "example"
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 420, 423, 500 — standard `ApiErrorResponse` (see Overview).

---

## Getting information about the fullness of store cards

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-cards`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- offers-and-cards-management:read-only — [View products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns information about the content status for the specified products:

- whether a product card has been created and what is its status.
- card rating — how many percent is it filled;
- transmitted product characteristics;
- are there any errors or warnings related to the content;
- recommendations for filling out the card.

To get other product characteristics, use the method [POST v2/businesses/{businessId}/offer-mappings](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/getOfferMappings).

| **⚙️ Limit without subscription:** 100 requests per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 600 requests per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-cards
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
  "withRecommendations": false
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *cardStatuses* | **Type**: string[] | null  Filter by card status.  [What is a product card?](https://yandex.ru/support/marketplace/assortment/content/index.html)  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "HAS_CARD_CAN_NOT_UPDATE" ] ``` |
| *categoryIds* | **Type**: integer[] | null  Filter by category on the Market.  *Min items:* `1`  *Max items:* `200`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *offerIds* | **Type**: string[] | null  The IDs of the products that information is needed about.    ⚠️ Do not use this field at the same time as filters based on card statuses, categories, brands, or tags. If you want to use filters, leave the field empty.  *Min items:* `1`  *Max items:* `200`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *withRecommendations* | **Type**: boolean  Should I return the list of recommendations for filling out the card and the average rating of the card for products of the category indicated in `marketCategoryId`.  Default value: `false`. If the information is needed, pass the value `true`.  *Default:* `false` |

### Responses

### 200 OK

Information about the cards of the specified products.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "offerCards": [
      {
        "offerId": "example",
        "mapping": {},
        "parameterValues": [
          null
        ],
        "cardStatus": "HAS_CARD_CAN_NOT_UPDATE",
        "contentRating": 0,
        "averageContentRating": 0,
        "contentRatingStatus": "UPDATING",
        "recommendations": [
          null
        ],
        "groupId": "example",
        "errors": [
          null
        ],
        "warnings": [
          null
        ]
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *offerCards* | **Type**: object[] |  |  | | --- | --- | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *averageContentRating* | **Type**: integer  The average rating of the card for products of the category indicated in `marketCategoryId`.  Returned only if the parameter `withRecommendations` it matters `true`. | | *cardStatus* | **Type**: string  Product card status:  - `HAS_CARD_CAN_NOT_UPDATE` — The Market card. - `HAS_CARD_CAN_UPDATE` — You can add it. - `HAS_CARD_CAN_UPDATE_ERRORS` — The changes have not been accepted. - `HAS_CARD_CAN_UPDATE_PROCESSING` — Changes are under review. - `NO_CARD_NEED_CONTENT` — Create a card. - `NO_CARD_MARKET_WILL_CREATE` — Creates a Marketplace. - `NO_CARD_ERRORS` — It was not created due to an error. - `NO_CARD_PROCESSING` — We check the data. - `NO_CARD_ADD_TO_CAMPAIGN` — Place the product in the store. *Enum:* `HAS_CARD_CAN_NOT_UPDATE`, `HAS_CARD_CAN_UPDATE`, `HAS_CARD_CAN_UPDATE_ERRORS`, `HAS_CARD_CAN_UPDATE_PROCESSING`, `NO_CARD_NEED_CONTENT`, `NO_CARD_MARKET_WILL_CREATE`, `NO_CARD_ERRORS`, `NO_CARD_PROCESSING`, `NO_CARD_ADD_TO_CAMPAIGN` | | *contentRating* | **Type**: integer  The rating of the card. | | *contentRatingStatus* | **Type**: string  The status of calculating the rating of the product card and recommendations:  - `UPDATING` — the rating is updated. - `ACTUAL` — the rating is current. *Enum:* `UPDATING`, `ACTUAL` | | *errors* | **Type**: object[] |  |  | | --- | --- | | *comment* | **Type**: string  Explanation.  *Example:* `example` | | *message* | **Type**: string  The type of error.  *Example:* `example` |  Errors in the content that prevent the product from being placed in the showcase.  *Min items:* `1` **Example** ``` [   {     "message": "example",     "comment": "example"   } ] ``` | | *groupId* | **Type**: string  The identifier of the product group.  Products that are grouped together will have the same identifier.  [How to combine products on a card](https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/assortment-add-goods#combine-variants)  *Example:* `example` | | *mapping* | **Type**: object **All of 2 types** - **Type**: object     |  |  |   | --- | --- |   | *marketSku* | **Type**: integer  The ID of the product card on the Market.  *Min value:* `1` |     A card on the Market that, from your point of view, fits the product. To determine the ID of the appropriate card, use the search in the cabinet (**Products** → **Catalog** → **Upload products**).  Based on the verification results, the Market can link the product to a more suitable card. **Example** ```   {     "marketSku": 1   }   ``` - **Type**: object     |  |  |   | --- | --- |   | *marketCategoryId* | **Type**: integer  ID of the category on the Market that the product belongs to.  It may be missing from the response if the Market has not yet determined the product category. |   | *marketCategoryName* | **Type**: string  The name of the card's category on the Market.  It may be missing from the response if the Market has not yet determined the product category.  *Example:* `example` |   | *marketModelName* | **Type**: string  The name of the model on the Market.  It may not be included in the response if the product is not linked to the card yet.  *Example:* `example` |   | *marketSkuName* | **Type**: string  The name of the product card.  It may not be included in the response if the product is not linked to the card yet.  *Example:* `example` |    **Example** ```   {     "marketSkuName": "example",     "marketModelName": "example",     "marketCategoryId": 0,     "marketCategoryName": "example"   }   ```  Information about the products in the catalog. **Example** ``` {   "marketSku": 1,   "marketSkuName": "example",   "marketModelName": "example",   "marketCategoryId": 0,   "marketCategoryName": "example" } ``` | | *parameterValues* | **Type**: object[] |  |  | | --- | --- | | *parameterId* | **Type**: integer  The identifier of the characteristic.  *Min value:* `1` | | *unitId* | **Type**: integer  ID of the unit of measurement. If you did not pass the parameter `unitId`, the default unit of measurement is used. | | *value* | **Type**: string  Meaning.  For type characteristics `ENUM` send:  - Together with `valueId`, if you take the value from the directory; - without `valueId`, if the value is its own. *Example:* `example` | | *valueId* | **Type**: integer  ID of the value.  - Be sure to specify the identifier if you are transmitting a value from the list of acceptable values received from the Market. - Do not specify for your own values. - Only for type characteristics `ENUM`. |  A list of characteristics with their values.  *Min items:* `1` **Example** ``` [   {     "parameterId": 1,     "unitId": 0,     "valueId": 0,     "value": "example"   } ] ``` | | *recommendations* | **Type**: object[] |  |  | | --- | --- | | *type* | **Type**: string  A recommendation for adding or replacing content. It is not refunded for cards that are filled with the Market or contain used goods.  Some of the recommendations relate to the **main parameters** that products of any category have. Other — to those **characteristics** which the product has because it belongs to a certain category.  **1. Recommendations related to the main parameters**  Each such recommendation refers to **a single parameter**. To fill in this parameter, use the request [POST v2/businesses/{businessId}/offer-mappings/update](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/updateOfferMappings).  Recommendations for filling in the parameters in `updateOfferMappings`:  - `RECOGNIZED_VENDOR` — write the manufacturer's name as the manufacturer himself writes it (parameter `vendor`). - `PICTURE_COUNT` — add images (parameter `pictures`). [Requirements](https://yandex.ru/support2/marketplace/ru/assortment/fields/images)  The percentage of its completion is sent for the recommendation. - `FIRST_PICTURE_SIZE`— replace the first image with a larger one (parameter `pictures`). [Requirements](https://yandex.ru/support2/marketplace/ru/assortment/fields/images) - `TITLE_LENGTH` — change the name (parameter `name`). Make a name according to the scheme: type + brand or manufacturer + model + features, if any (size, weight, color). [Requirements](https://yandex.ru/support2/marketplace/ru/assortment/fields/title) - `DESCRIPTION_LENGTH` — add a description of the recommended size (parameter `description`). [Requirements](https://yandex.ru/support2/marketplace/ru/assortment/fields/description) - `AVERAGE_PICTURE_SIZE` — replace all images with high-quality images (parameter `pictures`). [Requirements](https://yandex.ru/support2/marketplace/ru/assortment/fields/images) - `FIRST_VIDEO_LENGTH` — add the first video of the recommended length (parameter `videos`). [Requirements](https://yandex.ru/support2/marketplace/ru/assortment/fields/video) - `FIRST_VIDEO_SIZE` — replace the first video with a high-quality video (parameter `videos`). [Requirements](https://yandex.ru/support2/marketplace/ru/assortment/fields/video) - `AVERAGE_VIDEO_SIZE` — replace all videos with high-quality videos (parameter `videos`). [Requirements](https://yandex.ru/support2/marketplace/ru/assortment/fields/video) - `VIDEO_COUNT` — add at least one video (parameter `videos`). [Requirements](https://yandex.ru/support2/marketplace/ru/assortment/fields/video)  The percentage of its completion is sent for the recommendation. **2. Recommendations related to characteristics by category**  Each such recommendation requires filling in one or more characteristics \*\*. To find out exactly which characteristics you need to fill out, use the request [POST v2/category/{categoryId}/parameters](https://yandex.ru/dev/market/partner-api/doc/en/reference/content/getCategoryContentParameters). For example, if you have received a recommendation `MAIN`, you need to fill in the characteristics that have `MAIN` in the array `recommendationTypes`.  Recommendations:  - `MAIN` — fill in the key product characteristics that are used in the search and filters.  The percentage of its completion is sent for the recommendation. - `ADDITIONAL` — fill in additional product specifications.  The percentage of its completion is sent for the recommendation. - `DISTINCTIVE` — fill in the characteristics that distinguish the product options from each other.  The percentage of its completion is sent for the recommendation. **3. Outdated recommendations**  - `HAS_VIDEO`. - `FILTERABLE`. - `HAS_DESCRIPTION`. - `HAS_BARCODE`. *Enum:* `HAS_VIDEO`, `RECOGNIZED_VENDOR`, `MAIN`, `ADDITIONAL`, `DISTINCTIVE`, `FILTERABLE`, `PICTURE_COUNT`, `HAS_DESCRIPTION`, `HAS_BARCODE`, `FIRST_PICTURE_SIZE`, `TITLE_LENGTH`, `DESCRIPTION_LENGTH`, `AVERAGE_PICTURE_SIZE`, `FIRST_VIDEO_SIZE`, `FIRST_VIDEO_LENGTH`, `AVERAGE_VIDEO_SIZE`, `VIDEO_COUNT` | | *percent* | **Type**: integer  Percentage of implementation of the recommendation.  Specified for certain types of recommendations:  - `PICTURE_COUNT`. - `VIDEO_COUNT`. - `MAIN`. - `ADDITIONAL`. - `DISTINCTIVE`. *Min value:* `0`  *Max value:* `100`  *Exclusive max:* `true` | | *remainingRatingPoints* | **Type**: integer  The maximum number of card rating points that can be obtained for following recommendations.  *Min value:* `1`  *Max value:* `100` |  A list of recommendations for filling out the card.  Returned only if the parameter `withRecommendations` it matters `true`.  Yandex.Market recommendations help you fill out the card so that it is easier for customers to find your product and decide to make a purchase.  *Min items:* `1` **Example** ``` [   {     "type": "HAS_VIDEO",     "percent": 0,     "remainingRatingPoints": 1   } ] ``` | | *warnings* | **Type**: object[] |  |  | | --- | --- | | *comment* | **Type**: string  Explanation.  *Example:* `example` | | *message* | **Type**: string  The type of error.  *Example:* `example` |  Content-related warnings that do not prevent the product from being placed in the showcase.  *Min items:* `1` **Example** ``` [   {     "message": "example",     "comment": "example"   } ] ``` |  The product list page with information about the status of the cards. **Example** ``` [   {     "offerId": "example",     "mapping": {       "marketSku": 1,       "marketSkuName": "example",       "marketModelName": "example",       "marketCategoryId": 0,       "marketCategoryName": "example"     },     "parameterValues": [       {         "parameterId": 1,         "unitId": 0,         "valueId": 0,         "value": "example"       }     ],     "cardStatus": "HAS_CARD_CAN_NOT_UPDATE",     "contentRating": 0,     "averageContentRating": 0,     "contentRatingStatus": "UPDATING",     "recommendations": [       {         "type": "HAS_VIDEO",         "percent": 0,         "remainingRatingPoints": 1       }     ],     "groupId": "example",     "errors": [       {         "message": "example",         "comment": "example"       }     ],     "warnings": [       {         "message": "example",         "comment": "example"       }     ]   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  A list of products with information about the status of the cards. **Example** ``` {   "offerCards": [     {       "offerId": "example",       "mapping": {         "marketSku": 1,         "marketSkuName": "example",         "marketModelName": "example",         "marketCategoryId": 0,         "marketCategoryName": "example"       },       "parameterValues": [         {           "parameterId": 1,           "unitId": 0,           "valueId": 0,           "value": "example"         }       ],       "cardStatus": "HAS_CARD_CAN_NOT_UPDATE",       "contentRating": 0,       "averageContentRating": 0,       "contentRatingStatus": "UPDATING",       "recommendations": [         {           "type": "HAS_VIDEO",           "percent": 0,           "remainingRatingPoints": 1         }       ],       "groupId": "example",       "errors": [         {           "message": "example",           "comment": "example"         }       ],       "warnings": [         {           "message": "example",           "comment": "example"         }       ]     }   ],   "paging": {     "nextPageToken": "example"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "offerCards": [
        {
          "offerId": "example",
          "mapping": {},
          "parameterValues": [
            {}
          ],
          "cardStatus": "HAS_CARD_CAN_NOT_UPDATE",
          "contentRating": 0,
          "averageContentRating": 0,
          "contentRatingStatus": "UPDATING",
          "recommendations": [
            {}
          ],
          "groupId": "example",
          "errors": [
            {}
          ],
          "warnings": [
            {}
          ]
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

## Editing product category characteristics

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-cards/update`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- all-methods — Full account management

Edits product characteristics that are specific to the category it belongs to.

Здесь только то, что относится к конкретной категории

If you need to change the main parameters of the product (name, description, images, video, manufacturer, barcode), use the request [POST v2/businesses/{businessId}/offer-mappings/update](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/updateOfferMappings).

To remove the characteristics that are set in the parameters with the type `string`, pass an empty value.

Данные в каталоге обновляются не мгновенно

It takes up to a few minutes.

| **⚙️ Limit without subscription:** 5 000 offers per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-cards/update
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
  "offersContent": [
    {
      "offerId": "example",
      "categoryId": 0,
      "parameterValues": [
        {
          "parameterId": 1,
          "unitId": 0,
          "valueId": 0,
          "value": "example"
        }
      ]
    }
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *offersContent* | **Type**: object[] |  |  | | --- | --- | | *categoryId* | **Type**: integer  The ID of the category on the Market.  When changing the category, make sure that the product characteristics and their values in the parameter `parameterValues` you are submitting for a new category.  You can get a list of Market categories using a request. [POST v2/categories/tree](https://yandex.ru/dev/market/partner-api/doc/en/reference/categories/getCategoriesTree).  *Min value:* `0`  *Exclusive min:* `true` | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *parameterValues* | **Type**: object[] |  |  | | --- | --- | | *parameterId* | **Type**: integer  The identifier of the characteristic.  *Min value:* `1` | | *unitId* | **Type**: integer  ID of the unit of measurement. If you did not pass the parameter `unitId`, the default unit of measurement is used. | | *value* | **Type**: string  Meaning.  For type characteristics `ENUM` send:   - Together with `valueId`, if you take the value from the directory; - without `valueId`, if the value is its own.   *Example:* `example` | | *valueId* | **Type**: integer  ID of the value.   - Be sure to specify the identifier if you are transmitting a value from the list of acceptable values received from the Market. - Do not specify for your own values. - Only for type characteristics `ENUM`. |  A list of characteristics with their values.  When **changing** characteristics, transmit only those whose value needs to be updated. If in `categoryId` you are changing the category, the values of the common characteristics for the old and new categories will remain, and you do not need to transfer them.  Read more in ["Transfer of characteristic values"](https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/parameter-values).  *Min items:* `1`  *Max items:* `300` **Example** ``` [   {     "parameterId": 1,     "unitId": 0,     "valueId": 0,     "value": "example"   } ] ``` |  A list of products with the specified characteristics.  *Min items:* `1`  *Max items:* `100` **Example** ``` [   {     "offerId": "example",     "categoryId": 0,     "parameterValues": [       {         "parameterId": 1,         "unitId": 0,         "valueId": 0,         "value": "example"       }     ]   } ] ``` |

### Responses

### 200 OK

The request was executed correctly, and the data has been processed.

Ответ `200` сам по себе не значит, что переданные значения корректны

Be sure to look at the details of the response.: `status`, as well as a list of errors (`results.errors`) and comments (`results.warnings`), if there are any.

- If an error is returned for at least one product (`results.errors`), field `status` = `ERROR`. Changes to all transferred items will not be applied.
- If there are no errors, but at least one product has a comment returned (`results.warnings`), field `status` = `OK`, and the changes will be applied.

If in `status` It's back `ERROR`, make sure that:

- All required specifications are filled in.
- the characteristics actually exist in the specified categories;
- the values correspond to the characteristics;
- your own values have the desired data type.

Fields will help you find problems. `errors` and `warnings`.

#### Body

application/json

```
{
  "status": "OK",
  "results": [
    {
      "offerId": "example",
      "errors": [
        {}
      ],
      "warnings": [
        {}
      ]
    }
  ]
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
  | *results* | **Type**: object[] |  |  | | --- | --- | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *errors* | **Type**: object[] |  |  | | --- | --- | | *message* | **Type**: string  The text of the error or warning.  *Example:* `example` | | *type* | **Type**: string  Types of errors and warnings:  - `OFFER_NOT_FOUND` — there is no such product in the catalog. - `UNKNOWN_CATEGORY` — an unknown category is specified. - `INVALID_CATEGORY` — a non-leaf category is specified. Specify the one that has no child categories. - `UNKNOWN_PARAMETER` — A characteristic has been transmitted that is not among the characteristics of the category. - `UNEXPECTED_BOOLEAN_VALUE` — something else is passed instead of the boolean value. - `NUMBER_FORMAT` — a string is passed that does not represent a number, instead of a number. - `INVALID_UNIT_ID` — the unit of measurement that is unacceptable for the characteristic has been passed. - `INVALID_GROUP_ID_LENGTH` — the allowed character value is exceeded in the name — 255. - `INVALID_GROUP_ID_CHARACTERS` — transferred invalid characters. You can check which category characteristics are available for a given category and get their settings using a request. [POST v2/category/{categoryId}/parameters](https://yandex.ru/dev/market/partner-api/doc/en/reference/content/getCategoryContentParameters).  *Enum:* `OFFER_NOT_FOUND`, `UNKNOWN_CATEGORY`, `INVALID_CATEGORY`, `UNKNOWN_PARAMETER`, `UNEXPECTED_BOOLEAN_VALUE`, `NUMBER_FORMAT`, `INVALID_UNIT_ID`, `INVALID_GROUP_ID_LENGTH`, `INVALID_GROUP_ID_CHARACTERS` | | *parameterId* | **Type**: integer  ID of the feature that the error or warning is associated with. |  Mistakes.  If there is an error for at least one product, the information in the catalog will not be updated for all transferred products.  *Min items:* `1` **Example** ``` [   {     "type": "OFFER_NOT_FOUND",     "parameterId": 0,     "message": "example"   } ] ``` | | *warnings* | **Type**: object[] |  |  | | --- | --- | | *message* | **Type**: string  The text of the error or warning.  *Example:* `example` | | *type* | **Type**: string  Types of errors and warnings:  - `OFFER_NOT_FOUND` — there is no such product in the catalog. - `UNKNOWN_CATEGORY` — an unknown category is specified. - `INVALID_CATEGORY` — a non-leaf category is specified. Specify the one that has no child categories. - `UNKNOWN_PARAMETER` — A characteristic has been transmitted that is not among the characteristics of the category. - `UNEXPECTED_BOOLEAN_VALUE` — something else is passed instead of the boolean value. - `NUMBER_FORMAT` — a string is passed that does not represent a number, instead of a number. - `INVALID_UNIT_ID` — the unit of measurement that is unacceptable for the characteristic has been passed. - `INVALID_GROUP_ID_LENGTH` — the allowed character value is exceeded in the name — 255. - `INVALID_GROUP_ID_CHARACTERS` — transferred invalid characters. You can check which category characteristics are available for a given category and get their settings using a request. [POST v2/category/{categoryId}/parameters](https://yandex.ru/dev/market/partner-api/doc/en/reference/content/getCategoryContentParameters).  *Enum:* `OFFER_NOT_FOUND`, `UNKNOWN_CATEGORY`, `INVALID_CATEGORY`, `UNKNOWN_PARAMETER`, `UNEXPECTED_BOOLEAN_VALUE`, `NUMBER_FORMAT`, `INVALID_UNIT_ID`, `INVALID_GROUP_ID_LENGTH`, `INVALID_GROUP_ID_CHARACTERS` | | *parameterId* | **Type**: integer  ID of the feature that the error or warning is associated with. |  Warnings.  The information in the catalog will be updated.  *Min items:* `1` **Example** ``` [   {     "type": "OFFER_NOT_FOUND",     "parameterId": 0,     "message": "example"   } ] ``` |  Errors and warnings that appeared when processing the transmitted values. Each item in the list corresponds to one product.  If there are no errors or warnings, the field is not passed.  *Min items:* `1` **Example** ``` [   {     "offerId": "example",     "errors": [       {         "type": "OFFER_NOT_FOUND",         "parameterId": 0,         "message": "example"       }     ],     "warnings": [       {         "type": "OFFER_NOT_FOUND",         "parameterId": 0,         "message": "example"       }     ]   } ] ``` |

  **Example**

  ```
  {
    "results": [
      {
        "offerId": "example",
        "errors": [
          {
            "type": "OFFER_NOT_FOUND",
            "parameterId": 0,
            "message": "example"
          }
        ],
        "warnings": [
          {
            "type": "OFFER_NOT_FOUND",
            "parameterId": 0,
            "message": "example"
          }
        ]
      }
    ]
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 423, 500 — standard `ApiErrorResponse` (see Overview).

---

## Information about the products in the catalog

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- offers-and-cards-management:read-only — [View products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management_read-only)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a list of products in the catalog, their categories on the Market, and the characteristics of each product.

It can be used in three ways:

- set a list of people of interest SKU;
- set a filter — in this case, the results are returned page by page.
- do not send the request body to get a list of all the products in the catalog.

To get the categorical characteristics of the products, use the method [POST v2/businesses/{businessId}/offer-cards](https://yandex.ru/dev/market/partner-api/doc/en/reference/content/getOfferCardsContentStatus).

| **⚙️ Limit without subscription:** 100 requests per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 600 requests per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings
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
| *language* | **Type**: string  The language in which the values in the parameters are accepted and returned `name` and `description`.  Default value: `RU`.  Language:   - `RU` — Russian. - `UZ` — uzbek.   *Enum:* `RU`, `UZ` |
| *limit* | **Type**: integer  The number of values per page.    If the parameter value exceeds the maximum allowed value, it will be reduced to the maximum.  *Default:* `50`  *Min value:* `1`  *Max value:* `100` |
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
  ],
  "archived": true
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *archived* | **Type**: boolean  Filter by location in the archive.  Pass it on `true` to receive the items in the archive. If the filter is not filled or passed `false`, the response returns items that are not in the archive. |
| *cardStatuses* | **Type**: string[] | null  Filter by card status.  [What is a product card?](https://yandex.ru/support/marketplace/assortment/content/index.html)  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "HAS_CARD_CAN_NOT_UPDATE" ] ``` |
| *categoryIds* | **Type**: integer[] | null  Filter by category on the Market.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *offerIds* | **Type**: string[] | null  The IDs of the products that information is needed about.  Такой список возвращается только целиком  If you are requesting information on specific SKU, do not fill in:   - `pageToken`; - `limit`; - `cardStatuses`; - `categoryIds`; - `vendorNames`; - `tags`; - `archived`.    *Min items:* `1`  *Max items:* `100`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *tags* | **Type**: string[] | null  Filter by tags.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *vendorNames* | **Type**: string[] | null  Filter by brand.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

Information about the products in the catalog.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "paging": {
      "nextPageToken": "example"
    },
    "offerMappings": [
      {
        "offer": {},
        "mapping": {},
        "showcaseUrls": [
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *offerMappings* | **Type**: object[] |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *mapping* | **Type**: object **All of 2 types** - **Type**: object     |  |  |   | --- | --- |   | *marketSku* | **Type**: integer  The ID of the product card on the Market.  *Min value:* `1` |     A card on the Market that, from your point of view, fits the product. To determine the ID of the appropriate card, use the search in the cabinet (**Products** → **Catalog** → **Upload products**).  Based on the verification results, the Market can link the product to a more suitable card. **Example** ```   {     "marketSku": 1   }   ``` - **Type**: object     |  |  |   | --- | --- |   | *marketCategoryId* | **Type**: integer  ID of the category on the Market that the product belongs to.  It may be missing from the response if the Market has not yet determined the product category. |   | *marketCategoryName* | **Type**: string  The name of the card's category on the Market.  It may be missing from the response if the Market has not yet determined the product category.  *Example:* `example` |   | *marketModelName* | **Type**: string  The name of the model on the Market.  It may not be included in the response if the product is not linked to the card yet.  *Example:* `example` |   | *marketSkuName* | **Type**: string  The name of the product card.  It may not be included in the response if the product is not linked to the card yet.  *Example:* `example` |    **Example** ```   {     "marketSkuName": "example",     "marketModelName": "example",     "marketCategoryId": 0,     "marketCategoryName": "example"   }   ```  Information about the products in the catalog. **Example** ``` {   "marketSku": 1,   "marketSkuName": "example",   "marketModelName": "example",   "marketCategoryId": 0,   "marketCategoryName": "example" } ``` | | *offer* | **Type**: object **All of 2 types** - **Type**: object     |  |  |   | --- | --- |   | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` |   | *adult* | **Type**: boolean  The parameter includes the label 18+ for the product. Set it only for products that are related to satisfying sexual needs. |   | *age* | **Type**: object |  |  | | --- | --- | | *ageUnit* | **Type**: string  Age measurement units:  - `YEAR` — year. - `MONTH` — month. *Enum:* `YEAR`, `MONTH` | | *value* | **Type**: number  Meaning.  *Min value:* `0` |  Age in the specified units of measurement. **Example** ``` {   "value": 0,   "ageUnit": "YEAR" } ``` |   | *barcodes* | **Type**: string[] | null  Barcode.  Specify it as a sequence of numbers. The codes will do EAN-13, EAN-8, UPC-A, UPC-E or Code 128. For books — ISBN.  For products [certain categories and brands](https://yastatic.net/s3/doc-binary/src/support/market/ru/yandex-market-list-for-gtin.xlsx) The barcode must be a valid code. GTIN. Please note: internal barcodes starting with 2 or 02, and format codes Code 128 They are not GTIN.  What is it GTIN  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "46012300000000" ] ``` |   | *boxCount* | **Type**: integer  The number of cargo spaces.  This parameter is used if the product consists of several boxes, packages, and so on. For example, the air conditioner takes up two seats — the external and internal units are in two boxes.  For products that occupy one place, do not pass this parameter.  *Min value:* `1` |   | *category* | **Type**: string  Вместо него используйте `marketCategoryId`.  The product category in your store.  *Example:* `example` |   | *certificates* | **Type**: string[] | null  The numbers of the documents for the product: certificate, declaration of conformity, etc.  You can only transfer the numbers of the documents, the scans of which are uploaded in the merchant's office by [Instructions](https://yandex.ru/support/marketplace/assortment/restrictions/certificates.html).  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |   | *commodityCodes* | **Type**: object[] |  |  | | --- | --- | | *code* | **Type**: string  Product code.  *Example:* `example` | | *type* | **Type**: string  Type of product code:  - `CUSTOMS_COMMODITY_CODE` — the product code in the unified Commodity Nomenclature of Foreign Economic Activity (HS) — 10 or 14 digits without spaces. - `IKPU_CODE` — The identification code of products and services in Uzbekistan is 17 digits without spaces. Do not send multiple codes of the same type.  *Enum:* `CUSTOMS_COMMODITY_CODE`, `IKPU_CODE` |  Product codes.  *Min items:* `1` **Example** ``` [   {     "code": "example",     "type": "CUSTOMS_COMMODITY_CODE"   } ] ``` |   | *condition* | **Type**: object |  |  | | --- | --- | | *quality* | **Type**: string  Product appearance:  - `PERFECT` — ideal. - `EXCELLENT` — excellent. - `GOOD` — good. - `NOT_SPECIFIED` — not selected. *Enum:* `PERFECT`, `EXCELLENT`, `GOOD`, `NOT_SPECIFIED` | | *reason* | **Type**: string  Product description. Describe the defects in detail, how noticeable they are and where to look for them.  *Example:* `example` | | *type* | **Type**: string  Markdown type:  - `PREOWNED` — used goods that used to belong to another person. - `SHOWCASESAMPLE` — showcase sample. - `REFURBISHED` — re-sale of the product. - `REDUCTION` — the product is defective. - `RENOVATED` — the restored product. - `NOT_SPECIFIED` — not selected. `REFURBISHED` — special significance for clothing, shoes, and accessories. It is used only for discounted products from this category. Other values for clothing, shoes, and accessories are not used.  *Enum:* `PREOWNED`, `SHOWCASESAMPLE`, `REFURBISHED`, `REDUCTION`, `RENOVATED`, `NOT_SPECIFIED` |  The condition of the discounted product. **Example** ``` {   "type": "PREOWNED",   "quality": "PERFECT",   "reason": "example" } ``` |   | *customsCommodityCode* | **Type**: string  Вместо него используйте `commodityCodes` с типом `CUSTOMS_COMMODITY_CODE`.  The product code in the unified Commodity Nomenclature of Foreign Economic Activity (HS) — 10 or 14 digits without spaces.  Be sure to indicate if there is one.  *Example:* `8517610008` |   | *description* | **Type**: string  Detailed product description: for example, its advantages and features.  Do not provide installation and assembly instructions in the description. Do not use the words "discount", "sale", "cheap", "gift" (except gift categories), "free", "special offer", "special price", "novelty", "new", "analog", "order", "hit". Do not provide any contact information or links.  You can use HTML tags to format the text:  - <h>, <h1>, <h2> and so on — for headlines; - <br> and <p> — for line breaks; - <ol> — for a numbered list; - <ul> — for a bulleted list. - <li> — to create list items (must be inside <ol> or <ul>); - <div> — It is supported, but it does not affect the text display. Optimal length — 400-600 characters.  [Recommendations and rules](https://yandex.ru/support/marketplace/assortment/fields/description.html)  *Example:* `example` |   | *downloadable* | **Type**: boolean  A sign of a digital product. Specify `true` if the product is delivered by e-mail.  [How to work with digital goods](https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/digital) |   | *guaranteePeriod* | **Type**: object |  |  | | --- | --- | | *timePeriod* | **Type**: integer  Duration in the specified units. | | *timeUnit* | **Type**: string  Time measurement unit:  - `HOUR` — hour. - `DAY` — day. - `WEEK` — a week. - `MONTH` — month. - `YEAR` — year. *Enum:* `HOUR`, `DAY`, `WEEK`, `MONTH`, `YEAR` | | *comment* | **Type**: string  Comment.  *Max length:* `500`  *Example:* `example` |  A time period with a comment. The requirements for the comment content depend on the context of the parameter usage and are specified in the description of the field that contains it. **Example** ``` {   "timePeriod": 0,   "timeUnit": "HOUR",   "comment": "example" } ``` |   | *lifeTime* | **Type**: object |  |  | | --- | --- | | *timePeriod* | **Type**: integer  Duration in the specified units. | | *timeUnit* | **Type**: string  Time measurement unit:  - `HOUR` — hour. - `DAY` — day. - `WEEK` — a week. - `MONTH` — month. - `YEAR` — year. *Enum:* `HOUR`, `DAY`, `WEEK`, `MONTH`, `YEAR` | | *comment* | **Type**: string  Comment.  *Max length:* `500`  *Example:* `example` |  A time period with a comment. The requirements for the comment content depend on the context of the parameter usage and are specified in the description of the field that contains it. **Example** ``` {   "timePeriod": 0,   "timeUnit": "HOUR",   "comment": "example" } ``` |   | *manuals* | **Type**: object[] |  |  | | --- | --- | | *url* | **Type**: string  *Min length:* `1`  *Max length:* `2000`  *Example:* `example` | | *title* | **Type**: string  The name of the instruction that will be displayed on the product card.  *Max length:* `500`  *Example:* `example` |  A list of instructions for using the product.  *Min items:* `1` **Example** ``` [   {     "url": "example",     "title": "example"   } ] ``` |   | *manufacturerCountries* | **Type**: string[] | null  The country where the product was produced.  Write down the names of the countries as they are written in [the list](https://yastatic.net/s3/doc-binary/src/support/market/ru/countries.xlsx).  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "Россия" ] ``` |   | *marketCategoryId* | **Type**: integer  The ID of the category on the Market to which you attribute your product.  Всегда указывайте, когда передаете `parameterValues`  If, when changing the characteristics, you pass `parameterValues` and don't specify `marketCategoryId`, the characteristics will be updated, but you will receive a warning in the response (parameter `warnings`).  If you do not pass both of them, information from outdated parameters will be used. `params` and `category`, and `marketCategoryId` it will be detected automatically.  When changing the category, make sure that the product characteristics and their values in the parameter `parameterValues` you are submitting for a new category.  You can get a list of Market categories using a request. [POST v2/categories/tree](https://yandex.ru/dev/market/partner-api/doc/en/reference/categories/getCategoriesTree).  *Min value:* `0`  *Exclusive min:* `true` |   | *name* | **Type**: string  Make up the name according to the scheme: type + brand or manufacturer + model + features, if any (for example, color, size or weight) and quantity in the package.  Do not include emotional characteristics ("hit", "super", etc.) in the name of the terms of sale (for example, "discount", "free shipping", etc.). Don't write words in capital letters. — except for well-established brand names and models.  Optimal length — 50-60 characters.  [Recommendations and rules](https://yandex.ru/support/marketplace/assortment/fields/title.html)  *Example:* `Ударная дрель Makita HP1630, 710 Вт` |   | *params* | **Type**: object[] |  |  | | --- | --- | | *name* | **Type**: string  The name of the characteristic.  It must match the name of the feature on the Market. You can find it from the category's Excel template or through a query. [POST v2/category/{categoryId}/parameters](https://yandex.ru/dev/market/partner-api/doc/en/reference/content/getCategoryContentParameters).  *Max length:* `200`  *Example:* `Wi-Fi` | | *value* | **Type**: string  Meaning.  *Example:* `есть` |  При передаче характеристик используйте `parameterValues`.  Characteristics that only products of a specific category have. — for example, the diameter of the bicycle wheels or the material of the shoe sole.  *Min items:* `1` **Example** ``` [   {     "name": "Wi-Fi",     "value": "есть"   } ] ``` |   | *pictures* | **Type**: string[] | null  Links to product images. The image on the first link is considered the main one, the others are additional.  **Link Requirements**  - There can be up to 30 links. - Specify the entire link, including the http or https protocol. - Maximum length — 512 characters. - Russian letters in URL may. - You can use direct links to images and to Yandex.Disk. Links on Yandex.Disk must be copied using the function **Share**. Relative links and links to other cloud storage — They don't work. ✅ `https://example-shop.ru/images/sku12345.jpg`  ✅ `https://yadi.sk/i/NaBoRsimVOLov`  ❌ `/images/sku12345.jpg`  ❌ `https://www.dropbox.com/s/818f/tovar.jpg`  Links to the image must be permanent. You cannot use dynamic links that change from upload to upload.  If you need to replace the image, upload the new image via a new link, and delete the link to the old one. If you simply replace the image using the old link, it will not update.  [Image Requirements](https://yandex.ru/support/marketplace/assortment/fields/images.html)  *Min items:* `1` **Example** ``` [   "example" ] ``` |   | *shelfLife* | **Type**: object |  |  | | --- | --- | | *timePeriod* | **Type**: integer  Duration in the specified units. | | *timeUnit* | **Type**: string  Time measurement unit:  - `HOUR` — hour. - `DAY` — day. - `WEEK` — a week. - `MONTH` — month. - `YEAR` — year. *Enum:* `HOUR`, `DAY`, `WEEK`, `MONTH`, `YEAR` | | *comment* | **Type**: string  Comment.  *Max length:* `500`  *Example:* `example` |  A time period with a comment. The requirements for the comment content depend on the context of the parameter usage and are specified in the description of the field that contains it. **Example** ``` {   "timePeriod": 0,   "timeUnit": "HOUR",   "comment": "example" } ``` |   | *tags* | **Type**: string[] | null  Product labels that the store uses. The tags are not visible to customers. You can group and filter different products in the catalog by tags. — for example, products of the same series, collection, or line.  Maximum tag length — 20 characters. One product can have a maximum of 10 tags.  *Min items:* `1`  *Max items:* `50`  *Unique items:* `true` **Example** ``` [   "до 500 рублей" ] ``` |   | *type* | **Type**: string  Special type of product:  - `DEFAULT` — products for which you previously provided a special type and want to remove it. - `MEDICINE` — medicines. - `BOOK` — paper and electronic books. - `AUDIOBOOK` — Audiobooks. - `ARTIST_TITLE` — music and video production. - `ON_DEMAND` — custom-made products. - `ALCOHOL` — alcohol. Если ваш товар — книга  Specify the year of publication in the product specifications. [More information about the parameter](https://yandex.ru/dev/market/partner-api/doc/en/reference/business-assortment/updateOfferMappings#offerparamdto)  *Enum:* `DEFAULT`, `MEDICINE`, `BOOK`, `AUDIOBOOK`, `ARTIST_TITLE`, `ON_DEMAND`, `ALCOHOL` |   | *vendor* | **Type**: string  The name of the brand or manufacturer. It should be written the way the brand itself writes it.  *Example:* `LEVENHUK` |   | *vendorCode* | **Type**: string  The article of the product from the manufacturer.  *Example:* `VNDR-0005A` |   | *videos* | **Type**: string[] | null  Links (URL) on the product video.  **Link Requirements**  - Specify the entire link, including the http or https protocol. - Maximum length — 512 characters. - Russian letters in URL may. - You can use direct links to videos and to Yandex.Disk. Links on Yandex.Disk must be copied using the function **Share**. Relative links and links to other cloud storage — They don't work. ✅ `https://example-shop.ru/video/sku12345.avi`  ✅ `https://yadi.sk/i/NaBoRsimVOLov`  ❌ `/video/sku12345.avi`  ❌ `https://www.dropbox.com/s/818f/super-tovar.avi`  Links to videos must be permanent. You cannot use dynamic links that change from upload to upload.  If you need to replace the video, upload the new video via a new link, and delete the link to the old one. If you just replace the video using the old link, it will not update.  [Video Requirements](https://yandex.ru/support/marketplace/assortment/fields/video.html)  *Min items:* `1` **Example** ``` [   "example" ] ``` |   | *weightDimensions* | **Type**: object |  |  | | --- | --- | | *height* | **Type**: number  Package height in cm.  *Min value:* `0` | | *length* | **Type**: number  Package length in cm.  *Min value:* `0` | | *weight* | **Type**: number  The weight of the product in kg, including packaging (gross).  *Min value:* `0` | | *width* | **Type**: number  Package width in cm.  *Min value:* `0` |  The dimensions of the package and the weight of the product.  If the product takes up several boxes, fold them compactly before measuring the dimensions.  Multi-seat cargo measurement scheme **Example** ``` {   "length": 65.55,   "width": 50.7,   "height": 20,   "weight": 1.001 } ``` |     The main parameters of the product. **Example** ```   {     "offerId": "example",     "name": "Ударная дрель Makita HP1630, 710 Вт",     "marketCategoryId": 0,     "category": "example",     "pictures": [       "example"     ],     "videos": [       "example"     ],     "manuals": [       {         "url": "example",         "title": "example"       }     ],     "vendor": "LEVENHUK",     "barcodes": [       "46012300000000"     ],     "description": "example",     "manufacturerCountries": [       "Россия"     ],     "weightDimensions": {       "length": 65.55,       "width": 50.7,       "height": 20,       "weight": 1.001     },     "vendorCode": "VNDR-0005A",     "tags": [       "до 500 рублей"     ],     "shelfLife": {       "timePeriod": 0,       "timeUnit": "HOUR",       "comment": "example"     },     "lifeTime": {       "timePeriod": 0,       "timeUnit": "HOUR",       "comment": "example"     },     "guaranteePeriod": {       "timePeriod": 0,       "timeUnit": "HOUR",       "comment": "example"     },     "customsCommodityCode": "8517610008",     "commodityCodes": [       {         "code": "example",         "type": "CUSTOMS_COMMODITY_CODE"       }     ],     "certificates": [       "example"     ],     "boxCount": 1,     "condition": {       "type": "PREOWNED",       "quality": "PERFECT",       "reason": "example"     },     "type": "DEFAULT",     "downloadable": true,     "adult": true,     "age": {       "value": 0,       "ageUnit": "YEAR"     },     "params": [       {         "name": "Wi-Fi",         "value": "есть"       }     ]   }   ``` - **Type**: object     |  |  |  |  |  |  |  |  |   | --- | --- | --- | --- | --- | --- | --- | --- |   | *additionalExpenses* | **Type**: object **All of 2 types** - **Type**: object     |  |  |   | --- | --- |   | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` |   | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |     The price of the product. **Example** ```   {     "value": 0,     "currencyId": "RUR"   }   ``` - **Type**: object     |  |  |   | --- | --- |   | *updatedAt* | **Type**: string<date-time>  The time of the last update.  *Example:* `2025-01-01T00:00:00Z` |     The time of the last update. **Example** ```   {     "updatedAt": "2025-01-01T00:00:00Z"   }   ```  Price indicating the time of the last update. **Example** ``` {   "value": 0,   "currencyId": "RUR",   "updatedAt": "2025-01-01T00:00:00Z" } ``` |   | *archived* | **Type**: boolean  The product has been archived. |   | *basicPrice* | **Type**: object **All of 2 types** - **Type**: object **All of 2 types** - **Type**: object       |  |  |     | --- | --- |     | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` |     | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |       The price of the product. **Example** ```     {       "value": 0,       "currencyId": "RUR"     }     ```   - **Type**: object       |  |  |     | --- | --- |     | *discountBase* | **Type**: number  The crossed-out price.  The number must be an integer. You can specify a price with a discount from 5 to 99%.  Pass this parameter every time the price is updated if you provide a discount on the product.  *Min value:* `0`  *Exclusive min:* `true` |      **Example** ```     {       "discountBase": 0     }     ```  Price with discount indication. **Example** ```   {     "value": 0,     "currencyId": "RUR",     "discountBase": 0   }   ``` - **Type**: object     |  |  |   | --- | --- |   | *updatedAt* | **Type**: string<date-time>  The time of the last update.  *Example:* `2025-01-01T00:00:00Z` |     The time of the last update. **Example** ```   {     "updatedAt": "2025-01-01T00:00:00Z"   }   ```  The price includes the currency, discount, and the time of the last update. **Example** ``` {   "value": 0,   "currencyId": "RUR",   "discountBase": 0,   "updatedAt": "2025-01-01T00:00:00Z" } ``` |   | *campaigns* | **Type**: object[] |  |  | | --- | --- | | *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:  - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**. ⚠️ Do not confuse it with:  - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns. *Min value:* `1` | | *status* | **Type**: string  Product status:  - `PUBLISHED` — Ready for sale. - `CHECKING` — Under review. - `DISABLED_BY_PARTNER` — Hidden by you. - `REJECTED_BY_MARKET` — Rejected. - `DISABLED_AUTOMATICALLY` — Fix the errors. - `CREATING_CARD` — A card is being created. - `NO_CARD` — I need a card. - `NO_STOCKS` — Not in stock. - `ARCHIVED` — In the archive. - `READY_FOR_PUBLICATION` — The store is in the process of activation. [What does each of the statuses mean?](https://yandex.ru/support/marketplace/assortment/add/statuses.html)  *Enum:* `PUBLISHED`, `CHECKING`, `DISABLED_BY_PARTNER`, `DISABLED_AUTOMATICALLY`, `REJECTED_BY_MARKET`, `CREATING_CARD`, `NO_CARD`, `NO_STOCKS`, `ARCHIVED`, `READY_FOR_PUBLICATION` |  The list of stores where the product is placed.  *Min items:* `1` **Example** ``` [   {     "campaignId": 1,     "status": "PUBLISHED"   } ] ``` |   | *cardStatus* | **Type**: string  Product card status:  - `HAS_CARD_CAN_NOT_UPDATE` — The Market card. - `HAS_CARD_CAN_UPDATE` — You can add it. - `HAS_CARD_CAN_UPDATE_ERRORS` — The changes have not been accepted. - `HAS_CARD_CAN_UPDATE_PROCESSING` — Changes are under review. - `NO_CARD_NEED_CONTENT` — Create a card. - `NO_CARD_MARKET_WILL_CREATE` — Creates a Marketplace. - `NO_CARD_ERRORS` — It was not created due to an error. - `NO_CARD_PROCESSING` — We check the data. - `NO_CARD_ADD_TO_CAMPAIGN` — Place the product in the store. *Enum:* `HAS_CARD_CAN_NOT_UPDATE`, `HAS_CARD_CAN_UPDATE`, `HAS_CARD_CAN_UPDATE_ERRORS`, `HAS_CARD_CAN_UPDATE_PROCESSING`, `NO_CARD_NEED_CONTENT`, `NO_CARD_MARKET_WILL_CREATE`, `NO_CARD_ERRORS`, `NO_CARD_PROCESSING`, `NO_CARD_ADD_TO_CAMPAIGN` |   | *groupId* | **Type**: string  The identifier of the product group.  Products that are grouped together will have the same identifier.  [How to combine products on a card](https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/assortment-add-goods#combine-variants)  *Example:* `example` |   | *mediaFiles* | **Type**: object |  |  | | --- | --- | | *firstVideoAsCover* | **Type**: boolean  Use the first video in the card as a video background.  Pass it on `true` for the first video to be used as a video background, or `false` so that the video background is not displayed in the product profile. | | *manuals* | **Type**: object[] |  |  | | --- | --- | | *title* | **Type**: string  The name of the media file.  *Example:* `example` | | *uploadState* | **Type**: string  Media file download status:  - `UPLOADING` — It's loading. - `UPLOADED` — uploaded successfully. - `FAILED` — an error occurred when uploading. Please try again later. *Enum:* `UPLOADING`, `UPLOADED`, `FAILED` | | *url* | **Type**: string  *Min length:* `1`  *Max length:* `2000`  *Example:* `example` |  Product usage guidelines.  *Min items:* `1` **Example** ``` [   {     "url": "example",     "title": "example",     "uploadState": "UPLOADING"   } ] ``` | | *pictures* | **Type**: object[] |  |  | | --- | --- | | *title* | **Type**: string  The name of the media file.  *Example:* `example` | | *uploadState* | **Type**: string  Media file download status:  - `UPLOADING` — It's loading. - `UPLOADED` — uploaded successfully. - `FAILED` — an error occurred when uploading. Please try again later. *Enum:* `UPLOADING`, `UPLOADED`, `FAILED` | | *url* | **Type**: string  *Min length:* `1`  *Max length:* `2000`  *Example:* `example` |  Product images.  *Min items:* `1` **Example** ``` [   {     "url": "example",     "title": "example",     "uploadState": "UPLOADING"   } ] ``` | | *videos* | **Type**: object[] |  |  | | --- | --- | | *title* | **Type**: string  The name of the media file.  *Example:* `example` | | *uploadState* | **Type**: string  Media file download status:  - `UPLOADING` — It's loading. - `UPLOADED` — uploaded successfully. - `FAILED` — an error occurred when uploading. Please try again later. *Enum:* `UPLOADING`, `UPLOADED`, `FAILED` | | *url* | **Type**: string  *Min length:* `1`  *Max length:* `2000`  *Example:* `example` |  Video files of the product.  *Min items:* `1` **Example** ``` [   {     "url": "example",     "title": "example",     "uploadState": "UPLOADING"   } ] ``` |  Information about the product's media files. **Example** ``` {   "firstVideoAsCover": true,   "videos": [     {       "url": "example",       "title": "example",       "uploadState": "UPLOADING"     }   ],   "pictures": [     {       "url": "example",       "title": "example",       "uploadState": "UPLOADING"     }   ],   "manuals": [     {       "url": "example",       "title": "example",       "uploadState": "UPLOADING"     }   ] } ``` |   | *purchasePrice* | **Type**: object **All of 2 types** - **Type**: object     |  |  |   | --- | --- |   | *currencyId* | **Type**: string  Currency codes:  - `RUR` — the Russian ruble. - `UAH` — the Ukrainian hryvnia. - `BYR` — the Belarusian ruble. - `KZT` — Kazakhstani tenge. - `UZS` — Uzbek sum. *Enum:* `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE` |   | *value* | **Type**: number  The price of the product.  *Min value:* `0`  *Exclusive min:* `true` |     The price of the product. **Example** ```   {     "value": 0,     "currencyId": "RUR"   }   ``` - **Type**: object     |  |  |   | --- | --- |   | *updatedAt* | **Type**: string<date-time>  The time of the last update.  *Example:* `2025-01-01T00:00:00Z` |     The time of the last update. **Example** ```   {     "updatedAt": "2025-01-01T00:00:00Z"   }   ```  Price indicating the time of the last update. **Example** ``` {   "value": 0,   "currencyId": "RUR",   "updatedAt": "2025-01-01T00:00:00Z" } ``` |   | *sellingPrograms* | **Type**: object[] |  |  | | --- | --- | | *sellingProgram* | **Type**: string  Working model:  - `FBY` — FBY. - `FBS` — FBS. - `DBS` — DBS. - `EXPRESS` — Express. - `LAAS` — LaaS. *Enum:* `FBY`, `FBS`, `DBS`, `EXPRESS`, `LAAS` | | *status* | **Type**: string  Information about availability or unavailability.  - `FINE` — available. - `REJECT` — unavailable. *Enum:* `FINE`, `REJECT` |  Information about which placement models are available for the product.  *Min items:* `1` **Example** ``` [   {     "sellingProgram": "FBY",     "status": "FINE"   } ] ``` |    **Example** ```   {     "basicPrice": {       "value": 0,       "currencyId": "RUR",       "discountBase": 0,       "updatedAt": "2025-01-01T00:00:00Z"     },     "purchasePrice": {       "value": 0,       "currencyId": "RUR",       "updatedAt": "2025-01-01T00:00:00Z"     },     "additionalExpenses": {       "value": 0,       "currencyId": "RUR",       "updatedAt": "2025-01-01T00:00:00Z"     },     "cardStatus": "HAS_CARD_CAN_NOT_UPDATE",     "campaigns": [       {         "campaignId": 1,         "status": "PUBLISHED"       }     ],     "sellingPrograms": [       {         "sellingProgram": "FBY",         "status": "FINE"       }     ],     "mediaFiles": {       "firstVideoAsCover": true,       "videos": [         {           "url": "example",           "title": "example",           "uploadState": "UPLOADING"         }       ],       "pictures": [         {           "url": "example",           "title": "example",           "uploadState": "UPLOADING"         }       ],       "manuals": [         {           "url": "example",           "title": "example",           "uploadState": "UPLOADING"         }       ]     },     "archived": true,     "groupId": "example"   }   ```  Product parameters. **Example** ``` {   "offerId": "example",   "name": "Ударная дрель Makita HP1630, 710 Вт",   "marketCategoryId": 0,   "category": "example",   "pictures": [     "example"   ],   "videos": [     "example"   ],   "manuals": [     {       "url": "example",       "title": "example"     }   ],   "vendor": "LEVENHUK",   "barcodes": [     "46012300000000"   ],   "description": "example",   "manufacturerCountries": [     "Россия"   ],   "weightDimensions": {     "length": 65.55,     "width": 50.7,     "height": 20,     "weight": 1.001   },   "vendorCode": "VNDR-0005A",   "tags": [     "до 500 рублей"   ],   "shelfLife": {     "timePeriod": 0,     "timeUnit": "HOUR",     "comment": "example"   },   "lifeTime": {     "timePeriod": 0,     "timeUnit": "HOUR",     "comment": "example"   },   "guaranteePeriod": {     "timePeriod": 0,     "timeUnit": "HOUR",     "comment": "example"   },   "customsCommodityCode": "8517610008",   "commodityCodes": [     {       "code": "example",       "type": "CUSTOMS_COMMODITY_CODE"     }   ],   "certificates": [     "example"   ],   "boxCount": 1,   "condition": {     "type": "PREOWNED",     "quality": "PERFECT",     "reason": "example"   },   "type": "DEFAULT",   "downloadable": true,   "adult": true,   "age": {     "value": 0,     "ageUnit": "YEAR"   },   "params": [     {       "name": "Wi-Fi",       "value": "есть"     }   ],   "basicPrice": {     "value": 0,     "currencyId": "RUR",     "discountBase": 0,     "updatedAt": "2025-01-01T00:00:00Z"   },   "purchasePrice": {     "value": 0,     "currencyId": "RUR",     "updatedAt": "2025-01-01T00:00:00Z"   },   "additionalExpenses": {     "value": 0,     "currencyId": "RUR",     "updatedAt": "2025-01-01T00:00:00Z"   },   "cardStatus": "HAS_CARD_CAN_NOT_UPDATE",   "campaigns": [     {       "campaignId": 1,       "status": "PUBLISHED"     }   ],   "sellingPrograms": [     {       "sellingProgram": "FBY",       "status": "FINE"     }   ],   "mediaFiles": {     "firstVideoAsCover": true,     "videos": [       {         "url": "example",         "title": "example",         "uploadState": "UPLOADING"       }     ],     "pictures": [       {         "url": "example",         "title": "example",         "uploadState": "UPLOADING"       }     ],     "manuals": [       {         "url": "example",         "title": "example",         "uploadState": "UPLOADING"       }     ]   },   "archived": true,   "groupId": "example" } ``` | | *showcaseUrls* | **Type**: object[] |  |  | | --- | --- | | *showcaseType* | **Type**: string  Showcase Type:  - `B2B` — [Yandex Market for Business](https://business.market.yandex.ru/) (products for legal entities and sole proprietors). Read more about the service in [Help](https://yandex.ru/support/market-for-enterprise/ru/). - `B2C` — [the main showcase of the Market](https://market.yandex.ru/) (goods for individuals). *Enum:* `B2B`, `B2C` | | *showcaseUrl* | **Type**: string  Product link.  *Example:* `example` |  Links to the same product on different storefronts of the Market.  *Min items:* `1` **Example** ``` [   {     "showcaseType": "B2B",     "showcaseUrl": "example"   } ] ``` |  Information about the products. **Example** ``` [   {     "offer": {       "offerId": "example",       "name": "Ударная дрель Makita HP1630, 710 Вт",       "marketCategoryId": 0,       "category": "example",       "pictures": [         "example"       ],       "videos": [         "example"       ],       "manuals": [         {}       ],       "vendor": "LEVENHUK",       "barcodes": [         "46012300000000"       ],       "description": "example",       "manufacturerCountries": [         "Россия"       ],       "weightDimensions": {         "length": 65.55,         "width": 50.7,         "height": 20,         "weight": 1.001       },       "vendorCode": "VNDR-0005A",       "tags": [         "до 500 рублей"       ],       "shelfLife": {         "timePeriod": 0,         "timeUnit": "HOUR",         "comment": "example"       },       "lifeTime": {         "timePeriod": 0,         "timeUnit": "HOUR",         "comment": "example"       },       "guaranteePeriod": {         "timePeriod": 0,         "timeUnit": "HOUR",         "comment": "example"       },       "customsCommodityCode": "8517610008",       "commodityCodes": [         {}       ],       "certificates": [         "example"       ],       "boxCount": 1,       "condition": {         "type": "PREOWNED",         "quality": "PERFECT",         "reason": "example"       },       "type": "DEFAULT",       "downloadable": true,       "adult": true,       "age": {         "value": 0,         "ageUnit": "YEAR"       },       "params": [         {}       ],       "basicPrice": {},       "purchasePrice": {},       "additionalExpenses": {},       "cardStatus": "HAS_CARD_CAN_NOT_UPDATE",       "campaigns": [         {}       ],       "sellingPrograms": [         {}       ],       "mediaFiles": {         "firstVideoAsCover": true,         "videos": [           null         ],         "pictures": [           null         ],         "manuals": [           null         ]       },       "archived": true,       "groupId": "example"     },     "mapping": {       "marketSku": 1,       "marketSkuName": "example",       "marketModelName": "example",       "marketCategoryId": 0,       "marketCategoryName": "example"     },     "showcaseUrls": [       {         "showcaseType": "B2B",         "showcaseUrl": "example"       }     ]   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  Information about the products. **Example** ``` {   "paging": {     "nextPageToken": "example"   },   "offerMappings": [     {       "offer": {         "offerId": "example",         "name": "Ударная дрель Makita HP1630, 710 Вт",         "marketCategoryId": 0,         "category": "example",         "pictures": [           null         ],         "videos": [           null         ],         "manuals": [           null         ],         "vendor": "LEVENHUK",         "barcodes": [           null         ],         "description": "example",         "manufacturerCountries": [           null         ],         "weightDimensions": {},         "vendorCode": "VNDR-0005A",         "tags": [           null         ],         "shelfLife": {},         "lifeTime": {},         "guaranteePeriod": {},         "customsCommodityCode": "8517610008",         "commodityCodes": [           null         ],         "certificates": [           null         ],         "boxCount": 1,         "condition": {},         "type": "DEFAULT",         "downloadable": true,         "adult": true,         "age": {},         "params": [           null         ],         "basicPrice": {},         "purchasePrice": {},         "additionalExpenses": {},         "cardStatus": "HAS_CARD_CAN_NOT_UPDATE",         "campaigns": [           null         ],         "sellingPrograms": [           null         ],         "mediaFiles": {},         "archived": true,         "groupId": "example"       },       "mapping": {         "marketSku": 1,         "marketSkuName": "example",         "marketModelName": "example",         "marketCategoryId": 0,         "marketCategoryName": "example"       },       "showcaseUrls": [         {           "showcaseType": "B2B",           "showcaseUrl": "example"         }       ]     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "paging": {
        "nextPageToken": "example"
      },
      "offerMappings": [
        {
          "offer": {},
          "mapping": {},
          "showcaseUrls": [
            {}
          ]
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Removing products from the catalog

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings/delete`

**The method is available for [all models](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- all-methods — Full account management

Deletes products from the catalog.

| **⚙️ Limit without subscription:** 5 000 offers per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings/delete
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
| *offerIds* | **Type**: string[]  List SKU products that need to be deleted.  *Min items:* `1`  *Max items:* `500`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

If not all products were deleted, the 200 response returns a list of those that were in the request but remained in the store.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "notDeletedOfferIds": [
      "example"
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
  | *result* | **Type**: object |  |  | | --- | --- | | *notDeletedOfferIds* | **Type**: string[] | null  List SKU items that could not be deleted.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |  A list of products that could not be deleted because they are stored in the Market warehouse. **Example** ``` {   "notDeletedOfferIds": [     "example"   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "notDeletedOfferIds": [
        "example"
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 423, 500 — standard `ApiErrorResponse` (see Overview).

---

## Adding products to the archive

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings/archive`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- all-methods — Full account management

Puts the products in the archive. The items stored in the archive are hidden from the display case in all the cabinet stores.

В архив нельзя отправить товар, который хранится на складе Маркета

First, such goods need to be sold or exported.

| **⚙️ Limit without subscription:** 5 000 offers per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings/archive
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
| *offerIds* | **Type**: string[]  A list of products that need to be archived.  *Min items:* `1`  *Max items:* `200`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

If some products could not be added to the archive, the 200 response will contain a list of them.

The list of successfully added products is not returned.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "notArchivedOffers": [
      {
        "offerId": "example",
        "error": "OFFER_HAS_STOCKS"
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
  | *result* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *notArchivedOffers* | **Type**: object[] |  |  | | --- | --- | | *error* | **Type**: string  The reason why the product could not be archived:  - `OFFER_HAS_STOCKS` — the product is stored in the Market warehouse. - `UNKNOWN` — unknown error cause. Most likely, there was a failure on the Market side. If the error persists for a long time, contact support. *Enum:* `OFFER_HAS_STOCKS`, `UNKNOWN` | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` |  A list of products that could not be archived.  *Min items:* `1` **Example** ``` [   {     "offerId": "example",     "error": "OFFER_HAS_STOCKS"   } ] ``` |  Items that could not be archived. **Example** ``` {   "notArchivedOffers": [     {       "offerId": "example",       "error": "OFFER_HAS_STOCKS"     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "notArchivedOffers": [
        {
          "offerId": "example",
          "error": "OFFER_HAS_STOCKS"
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 423, 500 — standard `ApiErrorResponse` (see Overview).

---

## Deleting products from the archive

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings/unarchive`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- offers-and-cards-management — [Manage products and cards](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/offers-and-cards-management)
- all-methods — Full account management

Restores items from the archive.

| **⚙️ Limit without subscription:** 5 000 offers per minute **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 offers per minute |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/offer-mappings/unarchive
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
| *offerIds* | **Type**: string[]  A list of products that need to be restored from the archive.  *Min items:* `1`  *Max items:* `200`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |

### Responses

### 200 OK

If some items could not be restored from the archive, the 200 response will contain a list of them.

The list of successfully restored items is not returned.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "notUnarchivedOfferIds": [
      "example"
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
  | *result* | **Type**: object |  |  | | --- | --- | | *notUnarchivedOfferIds* | **Type**: string[] | null  A list of products that could not be restored from the archive.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |  Items that could not be restored from the archive. **Example** ``` {   "notUnarchivedOfferIds": [     "example"   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "notUnarchivedOfferIds": [
        "example"
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 423, 500 — standard `ApiErrorResponse` (see Overview).

---

