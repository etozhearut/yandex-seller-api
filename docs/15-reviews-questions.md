# Reviews & questions

Yandex Market Partner API — Reviews & questions. 8 method(s).

- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback` — Getting reviews of the seller's products
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback/comments` — Getting comments on a review
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback/comments/update` — Adding a new or changing a created comment
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback/skip-reaction` — Skipping reactions to reviews
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback/comments/delete` — Deleting a review comment
- POST `https://api.partner.market.yandex.ru/v1/businesses/{businessId}/goods-questions` — Getting questions about the seller's products
- POST `https://api.partner.market.yandex.ru/v1/businesses/{businessId}/goods-questions/answers` — Getting answers to a question
- POST `https://api.partner.market.yandex.ru/v1/businesses/{businessId}/goods-questions/update` — Creating, editing, and deleting a response or comment

---

## Getting reviews of the seller's products

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns reviews of the seller's products using the specified filters. **Exception:** reviews that were deleted by customers or the Market.

Вы также можете настроить API-уведомления

Yandex.Market will send you [request](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/reference/sendNotification) when there is a new review. And full information about it can be obtained using this method.

[How to work with notifications](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/)

The results are returned page by page.

The reviews are arranged in the order of publication, so you can send a specific page ID to `pageToken` if you have received it before.

| **⚙️ Limit without subscription:** 5 000 requests per hour **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback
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
| *limit* | **Type**: integer  The number of values per page.  *Default:* `25`  *Min value:* `1`  *Max value:* `50` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "feedbackIds": [
    0
  ],
  "dateTimeFrom": "2020-02-02T14:30:30+03:00",
  "dateTimeTo": "2020-02-02T14:30:30+03:00",
  "reactionStatus": "ALL",
  "ratingValues": [
    0
  ],
  "offerIds": [
    "example"
  ],
  "paid": true
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *dateTimeFrom* | **Type**: string<date-time>  The beginning of the period. Not inclusive.  If the parameter is omitted, the information is returned 6 months before the date specified in `dateTimeTo` dates.  The maximum interval is 6 months.  *Example:* `2020-02-02T14:30:30+03:00` |
| *dateTimeTo* | **Type**: string<date-time>  End of the period. Not inclusive.  If the parameter is omitted, the current date is used.  The maximum interval is 6 months.  *Example:* `2020-02-02T14:30:30+03:00` |
| *feedbackIds* | **Type**: integer[] | null  Review IDs.  ⚠️ Do not use this field at the same time as other filters. If you want to use them, leave the field empty.  *Min items:* `1`  *Max items:* `50`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *offerIds* | **Type**: string[] | null  Filter by product ID.  *Min items:* `1`  *Max items:* `20`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |
| *paid* | **Type**: boolean  Filter reviews for Plus points. |
| *ratingValues* | **Type**: integer[] | null  Product evaluation.  *Min items:* `1`  *Max items:* `5`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *reactionStatus* | **Type**: string  Review response status:   - `ALL` — all reviews. - `NEED_REACTION` — reviews to respond to.   *Enum:* `ALL`, `NEED_REACTION` |

### Responses

### 200 OK

A list of reviews.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "feedbacks": [
      {
        "feedbackId": 0,
        "createdAt": "2025-01-01T00:00:00Z",
        "needReaction": true,
        "identifiers": {},
        "author": "example",
        "description": {},
        "media": {},
        "statistics": {}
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *feedbacks* | **Type**: object[] |  |  | | --- | --- | | *createdAt* | **Type**: string<date-time>  The date and time when the review was created.  *Example:* `2025-01-01T00:00:00Z` | | *feedbackId* | **Type**: integer  The review ID. | | *identifiers* | **Type**: object |  |  | | --- | --- | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *orderId* | **Type**: integer  The order ID on the Market. |  IDs that are associated with the review. **Example** ``` {   "orderId": 0,   "offerId": "example" } ``` | | *needReaction* | **Type**: boolean  Whether the review has been read.  Takes the value `false` If the store:  - I read the review in the seller's office on the Market. - Marked the review as read — method [POST v2/businesses/{businessId}/goods-feedback/skip-reaction](https://yandex.ru/dev/market/partner-api/doc/en/reference/goods-feedback/skipGoodsFeedbacksReaction). - Left a comment on the review — method [POST v2/businesses/{businessId}/goods-feedback/comments/update](https://yandex.ru/dev/market/partner-api/doc/en/reference/goods-feedback/updateGoodsFeedbackComment). | | *statistics* | **Type**: object |  |  | | --- | --- | | *commentsCount* | **Type**: integer  The number of comments on the review.  Only responses to reviews are counted, not child comments. | | *rating* | **Type**: integer  Product evaluation.  *Min value:* `1`  *Max value:* `5` | | *paidAmount* | **Type**: integer  The number of Plus points that the author received for the review. | | *recommended* | **Type**: boolean  Whether this product is recommended. |  Statistical information about the review. **Example** ``` {   "rating": 1,   "commentsCount": 0,   "recommended": true,   "paidAmount": 0 } ``` | | *author* | **Type**: string  The name of the review author.  *Example:* `example` | | *description* | **Type**: object |  |  | | --- | --- | | *advantages* | **Type**: string  Description of the advantages of the product in the review.  *Example:* `example` | | *comment* | **Type**: string  A comment in the review.  *Example:* `example` | | *disadvantages* | **Type**: string  Description of the disadvantages of the product in the review.  *Example:* `example` |  The text part of the review. **Example** ``` {   "advantages": "example",   "disadvantages": "example",   "comment": "example" } ``` | | *media* | **Type**: object |  |  | | --- | --- | | *photos* | **Type**: string[] | null  Links to photos.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` | | *videos* | **Type**: string[] | null  Links to the video.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   "example" ] ``` |  Photos and videos. **Example** ``` {   "photos": [     "example"   ],   "videos": [     "example"   ] } ``` |  A list of reviews. **Example** ``` [   {     "feedbackId": 0,     "createdAt": "2025-01-01T00:00:00Z",     "needReaction": true,     "identifiers": {       "orderId": 0,       "offerId": "example"     },     "author": "example",     "description": {       "advantages": "example",       "disadvantages": "example",       "comment": "example"     },     "media": {       "photos": [         "example"       ],       "videos": [         "example"       ]     },     "statistics": {       "rating": 1,       "commentsCount": 0,       "recommended": true,       "paidAmount": 0     }   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  A list of product reviews. **Example** ``` {   "feedbacks": [     {       "feedbackId": 0,       "createdAt": "2025-01-01T00:00:00Z",       "needReaction": true,       "identifiers": {         "orderId": 0,         "offerId": "example"       },       "author": "example",       "description": {         "advantages": "example",         "disadvantages": "example",         "comment": "example"       },       "media": {         "photos": [           "example"         ],         "videos": [           "example"         ]       },       "statistics": {         "rating": 1,         "commentsCount": 0,         "recommended": true,         "paidAmount": 0       }     }   ],   "paging": {     "nextPageToken": "example"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "feedbacks": [
        {
          "feedbackId": 0,
          "createdAt": "2025-01-01T00:00:00Z",
          "needReaction": true,
          "identifiers": {
            "orderId": 0,
            "offerId": "example"
          },
          "author": "example",
          "description": {
            "advantages": "example",
            "disadvantages": "example",
            "comment": "example"
          },
          "media": {
            "photos": [
              null
            ],
            "videos": [
              null
            ]
          },
          "statistics": {
            "rating": 1,
            "commentsCount": 0,
            "recommended": true,
            "paidAmount": 0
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

## Getting comments on a review

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback/comments`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns comments to the review, except for:

- those that were deleted by users or Yandex.Market.
- comments on deleted reviews.

ID of the parent comment `parentId` It is returned only for replies to other comments, but not for responses to reviews.

Вы также можете настроить API-уведомления

Yandex.Market will send you [request](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/reference/sendNotification) when a new comment appears. And full information about it can be obtained using this method.

[How to work with notifications](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/)

The results are returned page by page.

The comments are arranged in the order of publication, so you can send a specific page ID to `pageToken` if you have received it before.

| **⚙️ Limit without subscription:** 5 000 requests per hour **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 10 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback/comments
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
| *limit* | **Type**: integer  The number of values per page.  *Default:* `25`  *Min value:* `1`  *Max value:* `50` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "feedbackId": 0,
  "commentIds": [
    0
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *commentIds* | **Type**: integer[] | null  Comment IDs.  ⚠️ Do not use this field at the same time as other filters. If you want to use them, leave the field empty.  *Min items:* `1`  *Max items:* `50`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *feedbackId* | **Type**: integer  The review ID. |

### Responses

### 200 OK

The tree of comments on the review.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "comments": [
      {
        "id": 0,
        "text": "example",
        "canModify": true,
        "parentId": 0,
        "author": {},
        "status": "PUBLISHED",
        "feedbackId": 0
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
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *comments* | **Type**: object[] |  |  | | --- | --- | | *feedbackId* | **Type**: integer  The review ID. | | *id* | **Type**: integer  ID of the review comment. | | *status* | **Type**: string  Comment status:  - `PUBLISHED` — published. - `UNMODERATED` — not verified. - `BANNED` — blocked. - `DELETED` — deleted. *Enum:* `PUBLISHED`, `UNMODERATED`, `BANNED`, `DELETED` | | *text* | **Type**: string  The text of the comment.  It must not contain the store's contacts or links to websites other than Yandex.Market.  *Min length:* `1`  *Max length:* `4096`  *Example:* `example` | | *author* | **Type**: object |  |  | | --- | --- | | *name* | **Type**: string  The name of the author or the name of the cabinet.  *Example:* `example` | | *type* | **Type**: string  Type of author:  - `USER` — user. - `BUSINESS` — office. - `BRAND` — brand. *Enum:* `USER`, `BUSINESS`, `BRAND` |  Information about the comment's author. **Example** ``` {   "type": "USER",   "name": "example" } ``` | | *canModify* | **Type**: boolean  Whether the seller can edit the comment or delete it. | | *parentId* | **Type**: integer  ID of the parent comment. |  A list of comments. **Example** ``` [   {     "id": 0,     "text": "example",     "canModify": true,     "parentId": 0,     "author": {       "type": "USER",       "name": "example"     },     "status": "PUBLISHED",     "feedbackId": 0   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  Comments on the review. **Example** ``` {   "comments": [     {       "id": 0,       "text": "example",       "canModify": true,       "parentId": 0,       "author": {         "type": "USER",         "name": "example"       },       "status": "PUBLISHED",       "feedbackId": 0     }   ],   "paging": {     "nextPageToken": "example"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "comments": [
        {
          "id": 0,
          "text": "example",
          "canModify": true,
          "parentId": 0,
          "author": {
            "type": "USER",
            "name": "example"
          },
          "status": "PUBLISHED",
          "feedbackId": 0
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

## Adding a new or changing a created comment

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback/comments/update`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management

Adds a new store comment or modifies a comment that the store left earlier.

To create a comment on a review, send only the review ID. `feedbackId`.

To add a comment to another comment, send:

- `feedbackId` — The review ID.
- `comment.parentId` — ID of the parent comment.

To edit a comment, send:

- `feedbackId`— The review ID.
- `comment.id` — id of the comment to edit.

If you transmit at the same time `comment.parentId` and `comment.id`, an existing comment will be changed.

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback/comments/update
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
  "feedbackId": 0,
  "comment": {
    "id": 0,
    "parentId": 0,
    "text": "example"
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *comment* | **Type**: object |  |  | | --- | --- | | *text* | **Type**: string  The text of the comment.  It must not contain the store's contacts or links to websites other than Yandex.Market.  *Min length:* `1`  *Max length:* `4096`  *Example:* `example` | | *id* | **Type**: integer  ID of the review comment. | | *parentId* | **Type**: integer  ID of the parent comment to respond to. |  A comment on a review or other comment. **Example** ``` {   "id": 0,   "parentId": 0,   "text": "example" } ``` |
| *feedbackId* | **Type**: integer  The review ID. |

### Responses

### 200 OK

Information about the added or changed comment.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "id": 0,
    "text": "example",
    "canModify": true,
    "parentId": 0,
    "author": {
      "type": "USER",
      "name": "example"
    },
    "status": "PUBLISHED",
    "feedbackId": 0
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
  | *result* | **Type**: object |  |  | | --- | --- | | *feedbackId* | **Type**: integer  The review ID. | | *id* | **Type**: integer  ID of the review comment. | | *status* | **Type**: string  Comment status:  - `PUBLISHED` — published. - `UNMODERATED` — not verified. - `BANNED` — blocked. - `DELETED` — deleted. *Enum:* `PUBLISHED`, `UNMODERATED`, `BANNED`, `DELETED` | | *text* | **Type**: string  The text of the comment.  It must not contain the store's contacts or links to websites other than Yandex.Market.  *Min length:* `1`  *Max length:* `4096`  *Example:* `example` | | *author* | **Type**: object |  |  | | --- | --- | | *name* | **Type**: string  The name of the author or the name of the cabinet.  *Example:* `example` | | *type* | **Type**: string  Type of author:  - `USER` — user. - `BUSINESS` — office. - `BRAND` — brand. *Enum:* `USER`, `BUSINESS`, `BRAND` |  Information about the comment's author. **Example** ``` {   "type": "USER",   "name": "example" } ``` | | *canModify* | **Type**: boolean  Whether the seller can edit the comment or delete it. | | *parentId* | **Type**: integer  ID of the parent comment. |  Comment on the review. **Example** ``` {   "id": 0,   "text": "example",   "canModify": true,   "parentId": 0,   "author": {     "type": "USER",     "name": "example"   },   "status": "PUBLISHED",   "feedbackId": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "id": 0,
      "text": "example",
      "canModify": true,
      "parentId": 0,
      "author": {
        "type": "USER",
        "name": "example"
      },
      "status": "PUBLISHED",
      "feedbackId": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Skipping reactions to reviews

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback/skip-reaction`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management

Skips the reaction to the review — parameter `needReaction` takes the value `false` in the method for getting all reviews [POST v2/businesses/{businessId}/goods-feedback](https://yandex.ru/dev/market/partner-api/doc/en/reference/goods-feedback/getGoodsFeedbacks).

| **⚙️ Limit without subscription:** 500 requests per hour **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback/skip-reaction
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
  "feedbackIds": [
    0
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *feedbackIds* | **Type**: integer[]  A list of review IDs that the store will not respond to.  *Min items:* `1`  *Max items:* `50`  *Unique items:* `true` **Example** ``` [   0 ] ``` |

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

## Deleting a review comment

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback/comments/delete`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management

Deletes the store's comment.

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/goods-feedback/comments/delete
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
  "id": 0
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *id* | **Type**: integer  ID of the review comment. |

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

## Getting questions about the seller's products

`POST https://api.partner.market.yandex.ru/v1/businesses/{businessId}/goods-questions`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns questions about the seller's products using the specified filters.

Вы также можете настроить API-уведомления

Yandex.Market will send you [request](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/reference/sendNotification) when a new question appears. And full information about it can be obtained using this method.

[How to work with notifications](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/)

The results are returned page by page, one page contains no more than 50 questions.

| **⚙️ Limit without subscription:** 1 000 requests per hour **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 5 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/businesses/{businessId}/goods-questions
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
| *limit* | **Type**: integer  The number of values per page.  *Default:* `25`  *Min value:* `1`  *Max value:* `50` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "offerId": "example",
  "categoryIds": [
    0
  ],
  "questionIds": [
    1
  ],
  "dateFrom": "2020-02-02",
  "dateTo": "2020-02-02",
  "needAnswer": false,
  "sort": "CREATED_AT_DESC"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *categoryIds* | **Type**: integer[] | null  Product category IDs.  *Min items:* `1`  *Unique items:* `true` **Example** ``` [   0 ] ``` |
| *dateFrom* | **Type**: string<date>  The start date of the issue creation period.  If the parameter is omitted, the information is returned 1 month before the date specified in `dateTo` dates.  The maximum interval is 1 month.  *Example:* `2020-02-02` |
| *dateTo* | **Type**: string<date>  The end date of the issue creation period.  If the parameter is omitted, the current date is used.  The maximum interval is 1 month.  *Example:* `2020-02-02` |
| *needAnswer* | **Type**: boolean  Do I need an answer to the question?   - `true` — only questions that are waiting to be answered. - `false` — all questions.   *Default:* `false` |
| *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:   - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before.   SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` |
| *questionIds* | **Type**: integer[] | null  Question IDs.  *Min items:* `1`  *Max items:* `50`  *Unique items:* `true` **Example** ``` [   1 ] ``` |
| *sort* | **Type**: string  The sorting order of the questions.   - `CREATED_AT_DESC` — by the issue creation date in descending order; - `CREATED_AT_ASC` — by the creation date of the question in ascending order.   *Enum:* `CREATED_AT_DESC`, `CREATED_AT_ASC` |

### Responses

### 200 OK

A list of questions.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "questions": [
      {
        "questionIdentifiers": {},
        "businessId": 1,
        "text": "example",
        "createdAt": "2025-01-01T00:00:00Z",
        "votes": {},
        "author": {}
      }
    ],
    "paging": {
      "nextPageToken": "example"
    },
    "totalCount": 0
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
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *questions* | **Type**: object[] |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *author* | **Type**: object |  |  | | --- | --- | | *name* | **Type**: string  The name of the author or the name of the cabinet.  *Example:* `example` | | *type* | **Type**: string  Type of author:  - `USER` — user. - `BUSINESS` — office. - `VENDOR` — manufacturer. - `BRAND` — brand. *Enum:* `USER`, `BUSINESS`, `VENDOR`, `BRAND` |  Information about the comment's author. **Example** ``` {   "type": "USER",   "name": "example" } ``` | | *businessId* | **Type**: integer  Cabinet ID. To find out, use the request [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns).  ℹ️ [What is a cabinet and a store on the Market?](https://yandex.ru/support/marketplace/account/introduction.html)  *Min value:* `1` | | *createdAt* | **Type**: string<date-time>  The date and time when the question was created.  *Example:* `2025-01-01T00:00:00Z` | | *questionIdentifiers* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  The issue ID.  *Min value:* `1` | | *offerId* | **Type**: string  Your SKU — the product ID in your system.  Usage rules SKU:  - For each product SKU there must be one. - Already set SKU it cannot be released and reused for another product. Each product should receive a new identifier that has never been used in your catalog before. SKU The product can be changed in the seller's account on the Market. Read about how to do this. [in the Help of the Market for sellers](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  Warning  Spaces at the beginning and end of the value are automatically deleted. For example, `" SKU123 "` and `"SKU123"` they will be treated as identical values.  [What is SKU and how to assign it](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  *Min length:* `1`  *Max length:* `255`  *Pattern:* `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`  *Example:* `example` | | *categoryId* | **Type**: integer  The category ID.  *Min value:* `0` |  Issue IDs. **Example** ``` {   "id": 1,   "categoryId": 0,   "offerId": "example" } ``` | | *text* | **Type**: string  Text content.  *Min length:* `1`  *Max length:* `5000`  *Example:* `example` | | *votes* | **Type**: object |  |  | | --- | --- | | *dislikes* | **Type**: integer  The number of dislikes. | | *likes* | **Type**: integer  The number of likes. |  The number of likes and dislikes on a question, answer, or comment. **Example** ``` {   "likes": 0,   "dislikes": 0 } ``` |  A list of questions. **Example** ``` [   {     "questionIdentifiers": {       "id": 1,       "categoryId": 0,       "offerId": "example"     },     "businessId": 1,     "text": "example",     "createdAt": "2025-01-01T00:00:00Z",     "votes": {       "likes": 0,       "dislikes": 0     },     "author": {       "type": "USER",       "name": "example"     }   } ] ``` | | *totalCount* | **Type**: integer  The total number of questions that fall under the filter. | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  A list of questions. **Example** ``` {   "questions": [     {       "questionIdentifiers": {         "id": 1,         "categoryId": 0,         "offerId": "example"       },       "businessId": 1,       "text": "example",       "createdAt": "2025-01-01T00:00:00Z",       "votes": {         "likes": 0,         "dislikes": 0       },       "author": {         "type": "USER",         "name": "example"       }     }   ],   "paging": {     "nextPageToken": "example"   },   "totalCount": 0 } ``` |

  **Example**

  ```
  {
    "result": {
      "questions": [
        {
          "questionIdentifiers": {
            "id": 1,
            "categoryId": 0,
            "offerId": "example"
          },
          "businessId": 1,
          "text": "example",
          "createdAt": "2025-01-01T00:00:00Z",
          "votes": {
            "likes": 0,
            "dislikes": 0
          },
          "author": {
            "type": "USER",
            "name": "example"
          }
        }
      ],
      "paging": {
        "nextPageToken": "example"
      },
      "totalCount": 0
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Getting answers to a question

`POST https://api.partner.market.yandex.ru/v1/businesses/{businessId}/goods-questions/answers`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns answers to a question about a product using the specified filters.

Вы также можете настроить API-уведомления

Yandex.Market will send you [request](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/reference/sendNotification) when there is a new reply or comment. And full information about them can be obtained using this method.

[How to work with notifications](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/)

The results are returned page by page, one page contains no more than 50 responses.

| **⚙️ Limit without subscription:** 1 000 requests per hour **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 5 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/businesses/{businessId}/goods-questions/answers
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
| *limit* | **Type**: integer  The number of values per page.  *Default:* `25`  *Min value:* `1`  *Max value:* `50` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "questionId": 1,
  "answerIds": [
    1
  ]
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *answerIds* | **Type**: integer[] | null  Response IDs.  *Min items:* `1`  *Max items:* `50`  *Unique items:* `true` **Example** ``` [   1 ] ``` |
| *questionId* | **Type**: integer  The issue ID.  *Min value:* `1` |

### Responses

### 200 OK

The list of answers to the question.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "answers": [
      {
        "id": 1,
        "text": "example",
        "canModify": true,
        "author": {},
        "status": "PUBLISHED",
        "questionId": 1,
        "createdAt": "2025-01-01T00:00:00Z",
        "votes": {},
        "comments": [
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *answers* | **Type**: object[] |  |  | | --- | --- | | *canModify* | **Type**: boolean  Whether the seller can edit the comment or delete it. | | *createdAt* | **Type**: string<date-time>  The date and time when the response was created.  *Example:* `2025-01-01T00:00:00Z` | | *id* | **Type**: integer  The ID of the response to the question.  *Min value:* `1` | | *questionId* | **Type**: integer  The issue ID.  *Min value:* `1` | | *status* | **Type**: string  The moderation status of the response or comment:  - `PUBLISHED` — published. - `UNMODERATED` — not verified. - `BANNED` — blocked. - `DELETED` — deleted. *Enum:* `PUBLISHED`, `UNMODERATED`, `BANNED`, `DELETED` | | *text* | **Type**: string  Text content.  *Min length:* `1`  *Max length:* `5000`  *Example:* `example` | | *votes* | **Type**: object |  |  | | --- | --- | | *dislikes* | **Type**: integer  The number of dislikes. | | *likes* | **Type**: integer  The number of likes. |  The number of likes and dislikes on a question, answer, or comment. **Example** ``` {   "likes": 0,   "dislikes": 0 } ``` | | *author* | **Type**: object |  |  | | --- | --- | | *name* | **Type**: string  The name of the author or the name of the cabinet.  *Example:* `example` | | *type* | **Type**: string  Type of author:  - `USER` — user. - `BUSINESS` — office. - `VENDOR` — manufacturer. - `BRAND` — brand. *Enum:* `USER`, `BUSINESS`, `VENDOR`, `BRAND` |  Information about the comment's author. **Example** ``` {   "type": "USER",   "name": "example" } ``` | | *comments* | **Type**: object[] |  |  | | --- | --- | | *answerId* | **Type**: integer  The ID of the response to the question.  *Min value:* `1` | | *createdAt* | **Type**: string<date-time>  The date when the comment was created.  *Example:* `2025-01-01T00:00:00Z` | | *id* | **Type**: integer  ID of the response comment.  *Min value:* `1` | | *status* | **Type**: string  The moderation status of the response or comment:  - `PUBLISHED` — published. - `UNMODERATED` — not verified. - `BANNED` — blocked. - `DELETED` — deleted. *Enum:* `PUBLISHED`, `UNMODERATED`, `BANNED`, `DELETED` | | *text* | **Type**: string  Text content.  *Min length:* `1`  *Max length:* `5000`  *Example:* `example` | | *author* | **Type**: object |  |  | | --- | --- | | *name* | **Type**: string  The name of the author or the name of the cabinet.  *Example:* `example` | | *type* | **Type**: string  Type of author:  - `USER` — user. - `BUSINESS` — office. - `VENDOR` — manufacturer. - `BRAND` — brand. *Enum:* `USER`, `BUSINESS`, `VENDOR`, `BRAND` |  Information about the comment's author. **Example** ``` {   "type": "USER",   "name": "example" } ``` | | *canModify* | **Type**: boolean  Whether the seller can edit the comment or delete it. | | *parentId* | **Type**: integer  ID of the response comment.  *Min value:* `1` | | *votes* | **Type**: object |  |  | | --- | --- | | *dislikes* | **Type**: integer  The number of dislikes. | | *likes* | **Type**: integer  The number of likes. |  The number of likes and dislikes on a question, answer, or comment. **Example** ``` {   "likes": 0,   "dislikes": 0 } ``` |  A list of comments.  *Min items:* `0`  *Max items:* `100` **Example** ``` [   {     "id": 1,     "text": "example",     "canModify": true,     "parentId": 1,     "author": {       "type": "USER",       "name": "example"     },     "status": "PUBLISHED",     "answerId": 1,     "createdAt": "2025-01-01T00:00:00Z",     "votes": {       "likes": 0,       "dislikes": 0     }   } ] ``` |  The list of responses. **Example** ``` [   {     "id": 1,     "text": "example",     "canModify": true,     "author": {       "type": "USER",       "name": "example"     },     "status": "PUBLISHED",     "questionId": 1,     "createdAt": "2025-01-01T00:00:00Z",     "votes": {       "likes": 0,       "dislikes": 0     },     "comments": [       {         "id": 1,         "text": "example",         "canModify": true,         "parentId": 1,         "author": {           "type": "USER",           "name": "example"         },         "status": "PUBLISHED",         "answerId": 1,         "createdAt": "2025-01-01T00:00:00Z",         "votes": {           "likes": 0,           "dislikes": 0         }       }     ]   } ] ``` | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  Answers to the question. **Example** ``` {   "answers": [     {       "id": 1,       "text": "example",       "canModify": true,       "author": {         "type": "USER",         "name": "example"       },       "status": "PUBLISHED",       "questionId": 1,       "createdAt": "2025-01-01T00:00:00Z",       "votes": {         "likes": 0,         "dislikes": 0       },       "comments": [         {           "id": 1,           "text": "example",           "canModify": true,           "parentId": 1,           "author": {},           "status": "PUBLISHED",           "answerId": 1,           "createdAt": "2025-01-01T00:00:00Z",           "votes": {}         }       ]     }   ],   "paging": {     "nextPageToken": "example"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "answers": [
        {
          "id": 1,
          "text": "example",
          "canModify": true,
          "author": {
            "type": "USER",
            "name": "example"
          },
          "status": "PUBLISHED",
          "questionId": 1,
          "createdAt": "2025-01-01T00:00:00Z",
          "votes": {
            "likes": 0,
            "dislikes": 0
          },
          "comments": [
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

## Creating, editing, and deleting a response or comment

`POST https://api.partner.market.yandex.ru/v1/businesses/{businessId}/goods-questions/update`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management

Create, edit, and delete a response or comment.

| **⚙️ Limit without subscription:** 500 requests per hour **⭐️ [Limit with Medium subscription](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v1/businesses/{businessId}/goods-questions/update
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
  "entityId": {
    "id": 1,
    "type": "QUESTION"
  },
  "parentEntityId": {
    "id": 1,
    "type": "QUESTION"
  },
  "text": "example",
  "operationType": "UPDATE"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *operationType* | **Type**: string  Operation on a response or comment.   - `UPDATE` — update. - `CREATE` — creature. - `DELETE` — removal.   *Enum:* `UPDATE`, `CREATE`, `DELETE` |
| *entityId* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  ID of the question, answer, or comment.  *Min value:* `1` | | *type* | **Type**: string  Type of entity:   - `QUESTION` — a question about the product. - `ANSWER` — the answer to the question. - `COMMENT` — comment on the response.   *Enum:* `QUESTION`, `ANSWER`, `COMMENT` |  ID of the question, answer, or comment. **Example** ``` {   "id": 1,   "type": "QUESTION" } ``` |
| *parentEntityId* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  ID of the question, answer, or comment.  *Min value:* `1` | | *type* | **Type**: string  Type of entity:   - `QUESTION` — a question about the product. - `ANSWER` — the answer to the question. - `COMMENT` — comment on the response.   *Enum:* `QUESTION`, `ANSWER`, `COMMENT` |  ID of the question, answer, or comment. **Example** ``` {   "id": 1,   "type": "QUESTION" } ``` |
| *text* | **Type**: string  Text content.  *Min length:* `1`  *Max length:* `5000`  *Example:* `example` |

### Responses

### 200 OK

Information about the created response or comment.

Returned only during the creation operation (`operationType` = `CREATE`). When updating and deleting, an empty response is returned.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "entity": {
      "id": 1,
      "type": "QUESTION"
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
  | *result* | **Type**: object |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | | *entity* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  ID of the question, answer, or comment.  *Min value:* `1` | | *type* | **Type**: string  Type of entity:  - `QUESTION` — a question about the product. - `ANSWER` — the answer to the question. - `COMMENT` — comment on the response. *Enum:* `QUESTION`, `ANSWER`, `COMMENT` |  ID of the question, answer, or comment. **Example** ``` {   "id": 1,   "type": "QUESTION" } ``` |  Information about the created response or comment.  Returned only for the creation request. **Example** ``` {   "entity": {     "id": 1,     "type": "QUESTION"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "entity": {
        "id": 1,
        "type": "QUESTION"
      }
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

