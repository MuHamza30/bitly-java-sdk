# Webhookguid

```java
WebhookguidController webhookguidController = client.getWebhookguidController();
```

## Class Name

`WebhookguidController`

## Methods

* [Retrieve Webhook](../../doc/controllers/webhookguid.md#retrieve-webhook)
* [Update Webhook](../../doc/controllers/webhookguid.md#update-webhook)
* [Delete Webhook](../../doc/controllers/webhookguid.md#delete-webhook)
* [Verify Webhook](../../doc/controllers/webhookguid.md#verify-webhook)


# Retrieve Webhook

Returns a webhook.

```java
CompletableFuture<SUCCESS37> retrieveWebhookAsync(
    final String webhookGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhookGuid` | `String` | Template, Required | (Required) A GUID for a Bitly webhook |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS37`](../../doc/models/success37.md)

## Example Usage

```java
String webhookGuid = "Wa1bcDefG23";
String accept = "application/json";

webhookguidController.retrieveWebhookAsync(webhookGuid, accept).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "references": {
    "ut0": "officia est cupidatat fugiat",
    "dolore": "laborum non Duis sit",
    "aliquip_934": "minim aliquip labore"
  },
  "status": "commodo ut",
  "modified_by": "aliquip anim",
  "name": "minim",
  "created": "anim sit aute",
  "url": "mollit dolore adipisicing in",
  "deactivated": "anim Ut nisi",
  "fetch_tags": true,
  "is_active": false,
  "modified": "tempor Excepteur cupidatat officia ea",
  "organization_guid": "laboris dolor cillum",
  "client_id": "Duis",
  "group_guid": "velit",
  "client_secret": "do non fugiat amet",
  "oauth_url": "consequat qui laboris consectetur",
  "guid": "nisi dolor Excepteur nostrud commodo",
  "event": "ipsum amet adipisicing deserunt"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Update Webhook

Update a webhook

```java
CompletableFuture<SUCCESS37> updateWebhookAsync(
    final String webhookGuid,
    final String accept,
    final UpdateWebhookRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhookGuid` | `String` | Template, Required | (Required) A GUID for a Bitly webhook |
| `accept` | `String` | Header, Required | - |
| `body` | [`UpdateWebhookRequest`](../../doc/models/update-webhook-request.md) | Body, Required | - |

## Response Type

[`SUCCESS37`](../../doc/models/success37.md)

## Example Usage

```java
String webhookGuid = "Wa1bcDefG23";
String accept = "application/json";
UpdateWebhookRequest body = new UpdateWebhookRequest.Builder(
    "webhookGUID",
    "My Webhook",
    "your-webhook-url",
    "",
    true,
    "",
    "your-oauth-id",
    "your-oauth-secret",
    "your-oauth-url",
    "decodes"
)
.build();

webhookguidController.updateWebhookAsync(webhookGuid, accept, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "references": {
    "ut0": "officia est cupidatat fugiat",
    "dolore": "laborum non Duis sit",
    "aliquip_934": "minim aliquip labore"
  },
  "status": "commodo ut",
  "modified_by": "aliquip anim",
  "name": "minim",
  "created": "anim sit aute",
  "url": "mollit dolore adipisicing in",
  "deactivated": "anim Ut nisi",
  "fetch_tags": true,
  "is_active": false,
  "modified": "tempor Excepteur cupidatat officia ea",
  "organization_guid": "laboris dolor cillum",
  "client_id": "Duis",
  "group_guid": "velit",
  "client_secret": "do non fugiat amet",
  "oauth_url": "consequat qui laboris consectetur",
  "guid": "nisi dolor Excepteur nostrud commodo",
  "event": "ipsum amet adipisicing deserunt"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYException`](../../doc/models/unprocessableentity-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Delete Webhook

Deletes a webhook.

```java
CompletableFuture<DynamicResponse> deleteWebhookAsync(
    final String webhookGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhookGuid` | `String` | Template, Required | (Required) A GUID for a Bitly webhook |
| `accept` | `String` | Header, Required | - |

## Response Type

`DynamicResponse`

## Example Usage

```java
String webhookGuid = "Wa1bcDefG23";
String accept = "application/json";

webhookguidController.deleteWebhookAsync(webhookGuid, accept).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Verify Webhook

Sends ping event to test webhook configuration.

```java
CompletableFuture<SUCCESS37> verifyWebhookAsync(
    final String webhookGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhookGuid` | `String` | Template, Required | (Required) A GUID for a Bitly webhook |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS37`](../../doc/models/success37.md)

## Example Usage

```java
String webhookGuid = "Wa1bcDefG23";
String accept = "application/json";

webhookguidController.verifyWebhookAsync(webhookGuid, accept).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "references": {
    "ut0": "officia est cupidatat fugiat",
    "dolore": "laborum non Duis sit",
    "aliquip_934": "minim aliquip labore"
  },
  "status": "commodo ut",
  "modified_by": "aliquip anim",
  "name": "minim",
  "created": "anim sit aute",
  "url": "mollit dolore adipisicing in",
  "deactivated": "anim Ut nisi",
  "fetch_tags": true,
  "is_active": false,
  "modified": "tempor Excepteur cupidatat officia ea",
  "organization_guid": "laboris dolor cillum",
  "client_id": "Duis",
  "group_guid": "velit",
  "client_secret": "do non fugiat amet",
  "oauth_url": "consequat qui laboris consectetur",
  "guid": "nisi dolor Excepteur nostrud commodo",
  "event": "ipsum amet adipisicing deserunt"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

