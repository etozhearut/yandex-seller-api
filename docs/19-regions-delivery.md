# Regions & delivery

Yandex Market Partner API — Regions & delivery. 5 method(s).

- GET `https://api.partner.market.yandex.ru/v2/delivery/services` — Directory of delivery services
- POST `https://api.partner.market.yandex.ru/v2/regions/countries` — List of valid country codes
- GET `https://api.partner.market.yandex.ru/v2/regions` — Search for regions by their name
- GET `https://api.partner.market.yandex.ru/v2/regions/{regionId}` — Information about the region
- GET `https://api.partner.market.yandex.ru/v2/regions/{regionId}/children` — Information about child regions

---

## Directory of delivery services

`GET https://api.partner.market.yandex.ru/v2/delivery/services`

**The method is available for models: [FBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/fbs), [Express](https://yandex.ru/dev/market/partner-api/doc/en/overview/express) and [DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/dbs).**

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

Returns the directory of delivery services: IDs and names.

| **⚙️ Limit:** 5 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/delivery/services
```

### Responses

### 200 OK

Information about delivery services.

#### Body

application/json

```
{
  "result": {
    "deliveryService": [
      {
        "id": 0,
        "name": "example"
      }
    ]
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *result* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *deliveryService* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: integer  The delivery service ID. | | *name* | **Type**: string  The name of the delivery service.  *Example:* `example` |  Information about the delivery service. **Example** ``` [   {     "id": 0,     "name": "example"   } ] ``` |  Information about delivery services. **Example** ``` {   "deliveryService": [     {       "id": 0,       "name": "example"     }   ] } ``` |

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## List of valid country codes

`POST https://api.partner.market.yandex.ru/v2/regions/countries`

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

Returns a list of countries with their codes in the format ISO 3166-1 alpha-2.

Country of manufacture `countryCode` it will be needed when selling goods from abroad for business. [Instruction manual](https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/business-info)

| **⚙️ Limit:** 100 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/regions/countries
```

### Responses

### 200 OK

A list of countries with their codes in the format ISO 3166-1 alpha-2.

#### Body

application/json

```
{
  "countries": [
    {
      "region": {
        "id": 0,
        "name": "example",
        "type": "OTHER",
        "parent": null
      },
      "countryCode": "RU"
    }
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *countries* | **Type**: object[] |  |  | | --- | --- | | *countryCode* | **Type**: string  The country of manufacture is in the ISO 3166-1 alpha-2 format. [How to get](https://yandex.ru/dev/market/partner-api/doc/en/reference/regions/getRegionsCodes)  *Min length:* `2`  *Max length:* `2`  *Pattern:* `^[A-Z]{2}$`  *Example:* `RU` | | *region* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  ID of the region. | | *name* | **Type**: string  The name of the region.  *Example:* `example` | | *type* | **Type**: string  The type of region.  Possible values:   - `CITY_DISTRICT` — the area of the city. - `CITY` — a large city. - `CONTINENT` — the continent. - `COUNTRY_DISTRICT` — area. - `COUNTRY` — country. - `REGION` — region. - `REPUBLIC_AREA` — the district of the subject of the federation. - `REPUBLIC` — the subject of the Federation. - `SUBWAY_STATION` — the metro station. - `VILLAGE` — city. - `OTHER` — unknown region.   *Enum:* `OTHER`, `CONTINENT`, `REGION`, `COUNTRY`, `COUNTRY_DISTRICT`, `REPUBLIC`, `CITY`, `VILLAGE`, `CITY_DISTRICT`, `SUBWAY_STATION`, `REPUBLIC_AREA` | | *parent* | **Type**: unknown  Information about the parent region.  Parent regions are specified up to the country level.  *Example:* `null` |  The delivery region. **Example** ``` {   "id": 0,   "name": "example",   "type": "OTHER",   "parent": null } ``` |  A list of countries with their codes in the format ISO 3166-1 alpha-2. **Example** ``` [   {     "region": {       "id": 0,       "name": "example",       "type": "OTHER",       "parent": null     },     "countryCode": "RU"   } ] ``` |

**Error responses:** 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Search for regions by their name

`GET https://api.partner.market.yandex.ru/v2/regions`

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

Returns information about the region that meets the search conditions specified in the query.

If several regions are found that meet the search conditions, information is returned for each region found (but no more than ten regions) to determine the desired region by parent regions.

| **⚙️ Limit:** 50 000 regions per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/regions
```

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *name* | **Type**: string  The name of the region.  It is important to take into account the case: the first letter should be uppercase, the rest — lowercase letters. For example, `Moscow`.  *Example:* `` |
| *limit* | **Type**: integer  The number of values per page.  *Default:* `10`  *Min value:* `1`  *Max value:* `20` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

### Responses

### 200 OK

A list of found regions.

#### Body

application/json

```
{
  "regions": [
    {
      "id": 0,
      "name": "example",
      "type": "OTHER",
      "parent": null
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
| *regions* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: integer  ID of the region. | | *name* | **Type**: string  The name of the region.  *Example:* `example` | | *type* | **Type**: string  The type of region.  Possible values:   - `CITY_DISTRICT` — the area of the city. - `CITY` — a large city. - `CONTINENT` — the continent. - `COUNTRY_DISTRICT` — area. - `COUNTRY` — country. - `REGION` — region. - `REPUBLIC_AREA` — the district of the subject of the federation. - `REPUBLIC` — the subject of the Federation. - `SUBWAY_STATION` — the metro station. - `VILLAGE` — city. - `OTHER` — unknown region.   *Enum:* `OTHER`, `CONTINENT`, `REGION`, `COUNTRY`, `COUNTRY_DISTRICT`, `REPUBLIC`, `CITY`, `VILLAGE`, `CITY_DISTRICT`, `SUBWAY_STATION`, `REPUBLIC_AREA` | | *parent* | **Type**: unknown  Information about the parent region.  Parent regions are specified up to the country level.  *Example:* `null` |  The delivery region. **Example** ``` [   {     "id": 0,     "name": "example",     "type": "OTHER",     "parent": null   } ] ``` |
| *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |

**Error responses:** 401, 403, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Information about the region

`GET https://api.partner.market.yandex.ru/v2/regions/{regionId}`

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

Returns information about the region.

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/regions/{regionId}
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *regionId* | **Type**: integer  ID of the region.  You can get the region ID using a request [GET v2/regions](https://yandex.ru/dev/market/partner-api/doc/en/reference/regions/searchRegionsByName). |

### Responses

### 200 OK

The found region.

#### Body

application/json

```
{
  "regions": [
    {
      "id": 0,
      "name": "example",
      "type": "OTHER",
      "parent": null
    }
  ],
  "region": {
    "id": 0,
    "name": "example",
    "type": "OTHER",
    "parent": null
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *region* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  ID of the region. | | *name* | **Type**: string  The name of the region.  *Example:* `example` | | *type* | **Type**: string  The type of region.  Possible values:   - `CITY_DISTRICT` — the area of the city. - `CITY` — a large city. - `CONTINENT` — the continent. - `COUNTRY_DISTRICT` — area. - `COUNTRY` — country. - `REGION` — region. - `REPUBLIC_AREA` — the district of the subject of the federation. - `REPUBLIC` — the subject of the Federation. - `SUBWAY_STATION` — the metro station. - `VILLAGE` — city. - `OTHER` — unknown region.   *Enum:* `OTHER`, `CONTINENT`, `REGION`, `COUNTRY`, `COUNTRY_DISTRICT`, `REPUBLIC`, `CITY`, `VILLAGE`, `CITY_DISTRICT`, `SUBWAY_STATION`, `REPUBLIC_AREA` | | *parent* | **Type**: unknown  Information about the parent region.  Parent regions are specified up to the country level.  *Example:* `null` |  The delivery region. **Example** ``` {   "id": 0,   "name": "example",   "type": "OTHER",   "parent": null } ``` |
| *regions* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: integer  ID of the region. | | *name* | **Type**: string  The name of the region.  *Example:* `example` | | *type* | **Type**: string  The type of region.  Possible values:   - `CITY_DISTRICT` — the area of the city. - `CITY` — a large city. - `CONTINENT` — the continent. - `COUNTRY_DISTRICT` — area. - `COUNTRY` — country. - `REGION` — region. - `REPUBLIC_AREA` — the district of the subject of the federation. - `REPUBLIC` — the subject of the Federation. - `SUBWAY_STATION` — the metro station. - `VILLAGE` — city. - `OTHER` — unknown region.   *Enum:* `OTHER`, `CONTINENT`, `REGION`, `COUNTRY`, `COUNTRY_DISTRICT`, `REPUBLIC`, `CITY`, `VILLAGE`, `CITY_DISTRICT`, `SUBWAY_STATION`, `REPUBLIC_AREA` | | *parent* | **Type**: unknown  Information about the parent region.  Parent regions are specified up to the country level.  *Example:* `null` |  The delivery region.  Warning  One region is always returned in the array, use the field `region` instead of him.  *Min items:* `1`  *Max items:* `1` **Example** ``` [   {     "id": 0,     "name": "example",     "type": "OTHER",     "parent": null   } ] ``` |

**Error responses:** 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Information about child regions

`GET https://api.partner.market.yandex.ru/v2/regions/{regionId}/children`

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

Returns information about regions that are children of the region whose ID is specified in the request.

| **⚙️ Limit:** 1 000 child regions per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/regions/{regionId}/children
```

#### Path parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *regionId* | **Type**: integer  ID of the region.  You can get the region ID using a request [GET v2/regions](https://yandex.ru/dev/market/partner-api/doc/en/reference/regions/searchRegionsByName). |

#### Query parameters

|  |  |
| --- | --- |
| **Name** | **Description** |
| *limit* | **Type**: integer  The number of values per page.    If the parameter value exceeds the maximum allowed value, it will be reduced to the maximum.  Warning  This limit does not have a default value.  *Min value:* `1`  *Max value:* `50` |
| *page* | **Type**: integer  Устаревший параметр  Instead of `page` and `pageSize` use pagination by `pageToken` and `limit`.  [Learn more about the types of pagination and their use](https://yandex.ru/dev/market/partner-api/doc/en/concepts/pagination)  The number of the results page.  Used together with the parameter `pageSize`.  *Default:* `1`  *Max value:* `10000` |
| *pageSize* | **Type**: integer  Устаревший параметр  Instead of `page` and `pageSize` use pagination by `pageToken` and `limit`.  [Learn more about the types of pagination and their use](https://yandex.ru/dev/market/partner-api/doc/en/concepts/pagination)  Page size.  Used together with the parameter `page`. |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

### Responses

### 200 OK

Regions that are children of the one specified in the request.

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
  "paging": {
    "nextPageToken": "example"
  },
  "regions": {
    "id": 0,
    "name": "example",
    "type": "OTHER",
    "parent": null,
    "children": [
      {
        "id": 0,
        "name": "example",
        "type": "OTHER",
        "parent": null
      }
    ]
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *pager* | **Type**: object |  |  | | --- | --- | | *currentPage* | **Type**: integer  The current page. | | *from* | **Type**: integer  The initial number of the found element on the page. | | *pagesCount* | **Type**: integer  The total number of pages. | | *pageSize* | **Type**: integer  Page size. | | *to* | **Type**: integer  The final number of the found element on the page. | | *total* | **Type**: integer  How many items were found in total. |  A model for pagination. **Example** ``` {   "total": 0,   "from": 0,   "to": 0,   "currentPage": 0,   "pagesCount": 0,   "pageSize": 0 } ``` |
| *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |
| *regions* | **Type**: object **All of 2 types** - **Type**: object     |  |  |   | --- | --- |   | *id* | **Type**: integer  ID of the region. |   | *name* | **Type**: string  The name of the region.  *Example:* `example` |   | *type* | **Type**: string  The type of region.  Possible values:  - `CITY_DISTRICT` — the area of the city. - `CITY` — a large city. - `CONTINENT` — the continent. - `COUNTRY_DISTRICT` — area. - `COUNTRY` — country. - `REGION` — region. - `REPUBLIC_AREA` — the district of the subject of the federation. - `REPUBLIC` — the subject of the Federation. - `SUBWAY_STATION` — the metro station. - `VILLAGE` — city. - `OTHER` — unknown region. *Enum:* `OTHER`, `CONTINENT`, `REGION`, `COUNTRY`, `COUNTRY_DISTRICT`, `REPUBLIC`, `CITY`, `VILLAGE`, `CITY_DISTRICT`, `SUBWAY_STATION`, `REPUBLIC_AREA` |   | *parent* | **Type**: unknown  Information about the parent region.  Parent regions are specified up to the country level.  *Example:* `null` |     The delivery region. **Example** ```   {     "id": 0,     "name": "example",     "type": "OTHER",     "parent": null   }   ``` - **Type**: object     |  |  |  |  |  |  |  |  |  |  |   | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |   | *children* | **Type**: object[] |  |  | | --- | --- | | *id* | **Type**: integer  ID of the region. | | *name* | **Type**: string  The name of the region.  *Example:* `example` | | *type* | **Type**: string  The type of region.  Possible values:  - `CITY_DISTRICT` — the area of the city. - `CITY` — a large city. - `CONTINENT` — the continent. - `COUNTRY_DISTRICT` — area. - `COUNTRY` — country. - `REGION` — region. - `REPUBLIC_AREA` — the district of the subject of the federation. - `REPUBLIC` — the subject of the Federation. - `SUBWAY_STATION` — the metro station. - `VILLAGE` — city. - `OTHER` — unknown region. *Enum:* `OTHER`, `CONTINENT`, `REGION`, `COUNTRY`, `COUNTRY_DISTRICT`, `REPUBLIC`, `CITY`, `VILLAGE`, `CITY_DISTRICT`, `SUBWAY_STATION`, `REPUBLIC_AREA` | | *parent* | **Type**: unknown  Information about the parent region.  Parent regions are specified up to the country level.  *Example:* `null` |  Child regions.  *Min items:* `1` **Example** ``` [   {     "id": 0,     "name": "example",     "type": "OTHER",     "parent": null   } ] ``` |    **Example** ```   {     "children": [       {         "id": 0,         "name": "example",         "type": "OTHER",         "parent": null       }     ]   }   ```  Information about the parent and child regions. **Example** ``` {   "id": 0,   "name": "example",   "type": "OTHER",   "parent": null,   "children": [     {       "id": 0,       "name": "example",       "type": "OTHER",       "parent": null     }   ] } ``` |

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

