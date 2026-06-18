# Chats

Yandex Market Partner API — Chats. 7 method(s).

- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/history` — Getting the chat message history
- GET `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chat` — Getting a chat by ID
- GET `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/message` — Receiving a chat message
- GET `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/message` — Receiving a chat message
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/new` — Creating a new chat with a customer
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/message` — Sending a message to a chat
- POST `https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/file/send` — Sending a file to a chat

---

## Getting the chat message history

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/history`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns the history of messages in the chat with the buyer.

| **⚙️ Limit:** 10 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/history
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
| *chatId* | **Type**: integer  The chat ID.  *Min value:* `1` |
| *limit* | **Type**: integer  The number of values per page.  *Default:* `50`  *Min value:* `1`  *Max value:* `100` |
| *pageToken* | **Type**: string  ID of the results page.  If the parameter is omitted, the first page is returned.  Pass the value of the output parameter `nextPageToken`, received during the last request.  *Example:* `` |

#### Body

application/json

```
{
  "messageIdFrom": 1
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *messageIdFrom* | **Type**: integer  The ID of the message to receive all subsequent messages from.  *Min value:* `1` |

### Responses

### 200 OK

Message history.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "orderId": 0,
    "context": {
      "type": "ORDER",
      "customer": {
        "name": "example",
        "publicId": "example"
      },
      "campaignId": 1,
      "orderId": 1,
      "returnId": 1
    },
    "messages": [
      {
        "messageId": 1,
        "createdAt": "2017-11-21T00:00:00+03:00",
        "sender": "PARTNER",
        "message": "example",
        "payload": [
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | | *context* | **Type**: object |  |  | | --- | --- | | *type* | **Type**: string  Type of context:  - `ORDER` — chat on request. [Chats about orders and refunds](https://yandex.ru/support/marketplace/ru/orders/communication/about-orders) - `RETURN` — refund chat (FBY, FBS and Express). [Chats about orders and refunds](https://yandex.ru/support/marketplace/ru/orders/communication/about-orders) - `DIRECT` — the chat that the customer started. [Messages from customers](https://yandex.ru/support/marketplace/ru/orders/communication/with-users) *Enum:* `ORDER`, `RETURN`, `DIRECT` | | *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:  - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**. ⚠️ Do not confuse it with:  - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns. *Min value:* `1` | | *customer* | **Type**: object |  |  | | --- | --- | | *name* | **Type**: string  The buyer's public name in Yandex Passport, which is displayed in Yandex services.  *Min length:* `1`  *Example:* `example` | | *publicId* | **Type**: string  The public user ID in Yandex Passport. Примеры, где используется - The market: `https://market.yandex.ru/user/{public-id}/reviews` - Zen: `https://zen.yandex.ru/user/{public-id}` - Reviews: `https://yandex.ru/user/{public-id}`  Read more about public data in [Yandex ID documentation](https://yandex.ru/support/id/ru/data/public-data).  *Min length:* `1`  *Example:* `example` |  Information about the buyer in the chat. **Example** ``` {   "name": "example",   "publicId": "example" } ``` | | *orderId* | **Type**: integer  The order ID.  It is returned for orders and refunds.  *Min value:* `1` | | *returnId* | **Type**: integer  The refund ID.  It is returned only for refunds.  *Min value:* `1` |  Information about the order or refund for which the chat was started. **Example** ``` {   "type": "ORDER",   "customer": {     "name": "example",     "publicId": "example"   },   "campaignId": 1,   "orderId": 1,   "returnId": 1 } ``` | | *messages* | **Type**: object[] |  |  | | --- | --- | | *createdAt* | **Type**: string<date-time>  The date and time when the message was created.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2017-11-21T00:00:00+03:00` | | *messageId* | **Type**: integer  The ID of the message.  *Min value:* `1` | | *sender* | **Type**: string  Who sent the message:  - `PARTNER` — shop. - `CUSTOMER` — buyer. - `MARKET` — Yandex. Market (automatic message). - `SUPPORT` — an employee of the Yandex.Market support service. *Enum:* `PARTNER`, `CUSTOMER`, `MARKET`, `SUPPORT` | | *message* | **Type**: string  The text of the message.  Optional parameter if the parameter is returned `payload`.  *Example:* `example` | | *payload* | **Type**: object[] |  |  | | --- | --- | | *name* | **Type**: string  The file name.  *Example:* `example` | | *size* | **Type**: integer  The file size in bytes. | | *url* | **Type**: string  *Min length:* `1`  *Max length:* `2000`  *Example:* `example` |  Information about the files attached to the message.  Optional parameter if the parameter is returned `message`.  *Min items:* `1` **Example** ``` [   {     "name": "example",     "url": "example",     "size": 0   } ] ``` |  Information about messages. **Example** ``` [   {     "messageId": 1,     "createdAt": "2017-11-21T00:00:00+03:00",     "sender": "PARTNER",     "message": "example",     "payload": [       {         "name": "example",         "url": "example",         "size": 0       }     ]   } ] ``` | | *orderId* | **Type**: integer  The order ID. | | *paging* | **Type**: object |  |  | | --- | --- | | *nextPageToken* | **Type**: string  ID of the next results page.  *Example:* `example` |  The ID of the next page. **Example** ``` {   "nextPageToken": "example" } ``` |  Information about messages. **Example** ``` {   "orderId": 0,   "context": {     "type": "ORDER",     "customer": {       "name": "example",       "publicId": "example"     },     "campaignId": 1,     "orderId": 1,     "returnId": 1   },   "messages": [     {       "messageId": 1,       "createdAt": "2017-11-21T00:00:00+03:00",       "sender": "PARTNER",       "message": "example",       "payload": [         {           "name": "example",           "url": "example",           "size": 0         }       ]     }   ],   "paging": {     "nextPageToken": "example"   } } ``` |

  **Example**

  ```
  {
    "result": {
      "orderId": 0,
      "context": {
        "type": "ORDER",
        "customer": {
          "name": "example",
          "publicId": "example"
        },
        "campaignId": 1,
        "orderId": 1,
        "returnId": 1
      },
      "messages": [
        {
          "messageId": 1,
          "createdAt": "2017-11-21T00:00:00+03:00",
          "sender": "PARTNER",
          "message": "example",
          "payload": [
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

## Getting a chat by ID

`GET https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chat`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns the chat by its ID.

Подключите API-уведомления

Yandex.Market will send you a request. [POST notification](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/reference/sendNotification) when a new chat or message appears.

[How to work with notifications](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/)

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chat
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
| *chatId* | **Type**: integer  The chat ID.  *Min value:* `1` |

### Responses

### 200 OK

Information about the chat.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "chatId": 1,
    "orderId": 1,
    "context": {
      "type": "ORDER",
      "customer": {
        "name": "example",
        "publicId": "example"
      },
      "campaignId": 1,
      "orderId": 1,
      "returnId": 1
    },
    "type": "CHAT",
    "status": "NEW",
    "createdAt": "2017-11-21T00:00:00+03:00",
    "updatedAt": "2017-11-21T00:00:00+03:00"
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
  | *result* | **Type**: object |  |  | | --- | --- | | *chatId* | **Type**: integer  The chat ID.  *Min value:* `1` | | *context* | **Type**: object |  |  | | --- | --- | | *type* | **Type**: string  Type of context:  - `ORDER` — chat on request. [Chats about orders and refunds](https://yandex.ru/support/marketplace/ru/orders/communication/about-orders) - `RETURN` — refund chat (FBY, FBS and Express). [Chats about orders and refunds](https://yandex.ru/support/marketplace/ru/orders/communication/about-orders) - `DIRECT` — the chat that the customer started. [Messages from customers](https://yandex.ru/support/marketplace/ru/orders/communication/with-users) *Enum:* `ORDER`, `RETURN`, `DIRECT` | | *campaignId* | **Type**: integer  The ID of the campaign (store) — The technical identifier that represents your store in the Yandex Market system when working through the API. It is uniquely linked to your store, but it is intended only for automated interaction.  You can find it using a query [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/en/reference/campaigns/getCampaigns) or find it in the seller's office on the Market. Click on your account icon → **Settings** and in the menu on the left, select **APIs and modules**:  - block **Campaign ID**; - tab **Query log** → drop-down list in the block **Show logs**. ⚠️ Do not confuse it with:  - the store's identifier, which is displayed in the merchant's personal account. - advertising campaigns. *Min value:* `1` | | *customer* | **Type**: object |  |  | | --- | --- | | *name* | **Type**: string  The buyer's public name in Yandex Passport, which is displayed in Yandex services.  *Min length:* `1`  *Example:* `example` | | *publicId* | **Type**: string  The public user ID in Yandex Passport. Примеры, где используется - The market: `https://market.yandex.ru/user/{public-id}/reviews` - Zen: `https://zen.yandex.ru/user/{public-id}` - Reviews: `https://yandex.ru/user/{public-id}`  Read more about public data in [Yandex ID documentation](https://yandex.ru/support/id/ru/data/public-data).  *Min length:* `1`  *Example:* `example` |  Information about the buyer in the chat. **Example** ``` {   "name": "example",   "publicId": "example" } ``` | | *orderId* | **Type**: integer  The order ID.  It is returned for orders and refunds.  *Min value:* `1` | | *returnId* | **Type**: integer  The refund ID.  It is returned only for refunds.  *Min value:* `1` |  Information about the order or refund for which the chat was started. **Example** ``` {   "type": "ORDER",   "customer": {     "name": "example",     "publicId": "example"   },   "campaignId": 1,   "orderId": 1,   "returnId": 1 } ``` | | *createdAt* | **Type**: string<date-time>  Date and time when the chat was created.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2017-11-21T00:00:00+03:00` | | *status* | **Type**: string  Chat status:  - `NEW` — a new chat. - `WAITING_FOR_CUSTOMER` — We need a buyer's response. - `WAITING_FOR_PARTNER` — We need the store's response. - `WAITING_FOR_ARBITER` — We need an arbitrator's response. - `WAITING_FOR_MARKET` — We need a response from Yandex. Market. - `FINISHED` — The chat is over. *Enum:* `NEW`, `WAITING_FOR_CUSTOMER`, `WAITING_FOR_PARTNER`, `WAITING_FOR_ARBITER`, `WAITING_FOR_MARKET`, `FINISHED` | | *type* | **Type**: string  Chat type:  - `CHAT` — chat with the buyer. - `ARBITRAGE` — dispute. *Enum:* `CHAT`, `ARBITRAGE` | | *updatedAt* | **Type**: string<date-time>  The date and time of the last message in the chat.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2017-11-21T00:00:00+03:00` | | *orderId* | **Type**: integer  The order ID.  *Min value:* `1` |  Information about the chat. **Example** ``` {   "chatId": 1,   "orderId": 1,   "context": {     "type": "ORDER",     "customer": {       "name": "example",       "publicId": "example"     },     "campaignId": 1,     "orderId": 1,     "returnId": 1   },   "type": "CHAT",   "status": "NEW",   "createdAt": "2017-11-21T00:00:00+03:00",   "updatedAt": "2017-11-21T00:00:00+03:00" } ``` |

  **Example**

  ```
  {
    "result": {
      "chatId": 1,
      "orderId": 1,
      "context": {
        "type": "ORDER",
        "customer": {
          "name": "example",
          "publicId": "example"
        },
        "campaignId": 1,
        "orderId": 1,
        "returnId": 1
      },
      "type": "CHAT",
      "status": "NEW",
      "createdAt": "2017-11-21T00:00:00+03:00",
      "updatedAt": "2017-11-21T00:00:00+03:00"
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Receiving a chat message

`GET https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/message`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a message by its ID.

Подключите API-уведомления

Yandex.Market will send you a request. [POST notification](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/reference/sendNotification) when a new chat or message appears.

[How to work with notifications](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/)

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/message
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
| *chatId* | **Type**: integer  The chat ID.  *Min value:* `1` |
| *messageId* | **Type**: integer  The ID of the message.  *Min value:* `1` |

### Responses

### 200 OK

The message and information about it.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "messageId": 1,
    "createdAt": "2017-11-21T00:00:00+03:00",
    "sender": "PARTNER",
    "message": "example",
    "payload": [
      {
        "name": "example",
        "url": "example",
        "size": 0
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  | | --- | --- | | *createdAt* | **Type**: string<date-time>  The date and time when the message was created.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2017-11-21T00:00:00+03:00` | | *messageId* | **Type**: integer  The ID of the message.  *Min value:* `1` | | *sender* | **Type**: string  Who sent the message:  - `PARTNER` — shop. - `CUSTOMER` — buyer. - `MARKET` — Yandex. Market (automatic message). - `SUPPORT` — an employee of the Yandex.Market support service. *Enum:* `PARTNER`, `CUSTOMER`, `MARKET`, `SUPPORT` | | *message* | **Type**: string  The text of the message.  Optional parameter if the parameter is returned `payload`.  *Example:* `example` | | *payload* | **Type**: object[] |  |  | | --- | --- | | *name* | **Type**: string  The file name.  *Example:* `example` | | *size* | **Type**: integer  The file size in bytes. | | *url* | **Type**: string  *Min length:* `1`  *Max length:* `2000`  *Example:* `example` |  Information about the files attached to the message.  Optional parameter if the parameter is returned `message`.  *Min items:* `1` **Example** ``` [   {     "name": "example",     "url": "example",     "size": 0   } ] ``` |  Information about the message. **Example** ``` {   "messageId": 1,   "createdAt": "2017-11-21T00:00:00+03:00",   "sender": "PARTNER",   "message": "example",   "payload": [     {       "name": "example",       "url": "example",       "size": 0     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "messageId": 1,
      "createdAt": "2017-11-21T00:00:00+03:00",
      "sender": "PARTNER",
      "message": "example",
      "payload": [
        {
          "name": "example",
          "url": "example",
          "size": 0
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Receiving a chat message

`GET https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/message`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management
- all-methods:read-only — View all data

Returns a message by its ID.

Подключите API-уведомления

Yandex.Market will send you a request. [POST notification](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/reference/sendNotification) when a new chat or message appears.

[How to work with notifications](https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/)

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

GET

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/message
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
| *chatId* | **Type**: integer  The chat ID.  *Min value:* `1` |
| *messageId* | **Type**: integer  The ID of the message.  *Min value:* `1` |

### Responses

### 200 OK

The message and information about it.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "messageId": 1,
    "createdAt": "2017-11-21T00:00:00+03:00",
    "sender": "PARTNER",
    "message": "example",
    "payload": [
      {
        "name": "example",
        "url": "example",
        "size": 0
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

  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | *result* | **Type**: object |  |  | | --- | --- | | *createdAt* | **Type**: string<date-time>  The date and time when the message was created.  Date format: ISO 8601 with an offset relative to UTC.  *Example:* `2017-11-21T00:00:00+03:00` | | *messageId* | **Type**: integer  The ID of the message.  *Min value:* `1` | | *sender* | **Type**: string  Who sent the message:  - `PARTNER` — shop. - `CUSTOMER` — buyer. - `MARKET` — Yandex. Market (automatic message). - `SUPPORT` — an employee of the Yandex.Market support service. *Enum:* `PARTNER`, `CUSTOMER`, `MARKET`, `SUPPORT` | | *message* | **Type**: string  The text of the message.  Optional parameter if the parameter is returned `payload`.  *Example:* `example` | | *payload* | **Type**: object[] |  |  | | --- | --- | | *name* | **Type**: string  The file name.  *Example:* `example` | | *size* | **Type**: integer  The file size in bytes. | | *url* | **Type**: string  *Min length:* `1`  *Max length:* `2000`  *Example:* `example` |  Information about the files attached to the message.  Optional parameter if the parameter is returned `message`.  *Min items:* `1` **Example** ``` [   {     "name": "example",     "url": "example",     "size": 0   } ] ``` |  Information about the message. **Example** ``` {   "messageId": 1,   "createdAt": "2017-11-21T00:00:00+03:00",   "sender": "PARTNER",   "message": "example",   "payload": [     {       "name": "example",       "url": "example",       "size": 0     }   ] } ``` |

  **Example**

  ```
  {
    "result": {
      "messageId": 1,
      "createdAt": "2017-11-21T00:00:00+03:00",
      "sender": "PARTNER",
      "message": "example",
      "payload": [
        {
          "name": "example",
          "url": "example",
          "size": 0
        }
      ]
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Creating a new chat with a customer

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/new`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management

Creates a new chat with the customer and returns information about him or the previously created one.

Types of chats that the seller can start:

- by orders;
- for refunds (available only for FBY-, FBS- and Express-stores).

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/new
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
  "orderId": 0,
  "context": {
    "type": "ORDER",
    "id": 1
  }
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *context* | **Type**: object |  |  | | --- | --- | | *id* | **Type**: integer  The ID of the order or refund.  *Min value:* `1` | | *type* | **Type**: string  Chat type:   - `ORDER` — by orders. - `RETURN` — on refunds (FBY, FBS and Express).   For more information about chats on orders and refunds, see [Yandex.Market Help for sellers](https://yandex.ru/support/marketplace/ru/orders/communication/about-orders).  *Enum:* `ORDER`, `RETURN` |  Information about the order or refund for which the chat was started. **Example** ``` {   "type": "ORDER",   "id": 1 } ``` |
| *orderId* | **Type**: integer  The order ID on the Market. |

### Responses

### 200 OK

Information about a new or previously created chat.

#### Body

application/json

```
{
  "status": "OK",
  "result": {
    "chatId": 1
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
  | *result* | **Type**: object |  |  | | --- | --- | | *chatId* | **Type**: integer  The chat ID.  *Min value:* `1` |  Information about the created chat. **Example** ``` {   "chatId": 1 } ``` |

  **Example**

  ```
  {
    "result": {
      "chatId": 1
    }
  }
  ```

**Error responses:** 400, 401, 403, 404, 420, 500 — standard `ApiErrorResponse` (see Overview).

---

## Sending a message to a chat

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/message`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management

Sends a message to the chat with the buyer.

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/message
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
| *chatId* | **Type**: integer  The chat ID.  *Min value:* `1` |

#### Body

application/json

```
{
  "message": "example"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *message* | **Type**: string  The text of the message.  *Min length:* `1`  *Max length:* `4096`  *Example:* `example` |

### Responses

### 200 OK

An empty answer. Means that the message has been sent.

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

## Sending a file to a chat

`POST https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/file/send`

**The method is available for models: [FBY, FBS, Express and DBS](https://yandex.ru/dev/market/partner-api/doc/en/overview/business).**

**If you are using an API Key token, one of the accesses in the list is required to call the method**

- communication — [Customer communication](https://yandex.ru/dev/market/partner-api/doc/en/_auto/scopes_summary/pages/communication)
- all-methods — Full account management

Sends the file to the chat with the buyer.

| **⚙️ Limit:** 1 000 requests per hour |
| --- |

### Request

POST

```
https://api.partner.market.yandex.ru/v2/businesses/{businessId}/chats/file/send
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
| *chatId* | **Type**: integer  The chat ID.  *Min value:* `1` |

#### Body

multipart/form-data

```
{
  "file": "example"
}
```

|  |  |
| --- | --- |
| **Name** | **Description** |
| *file* | **Type**: string<binary>  The contents of the file. Maximum file size — 5 MB.  *Example:* `example` |

### Responses

### 200 OK

An empty answer. Means that the file has been sent.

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

