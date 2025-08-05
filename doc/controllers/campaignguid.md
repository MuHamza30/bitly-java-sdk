# Campaignguid

```java
CampaignguidController campaignguidController = client.getCampaignguidController();
```

## Class Name

`CampaignguidController`

## Methods

* [Retrieve a Campaign](../../doc/controllers/campaignguid.md#retrieve-a-campaign)
* [Update Campaign](../../doc/controllers/campaignguid.md#update-campaign)


# Retrieve a Campaign

Returns details for a campaign.

```java
CompletableFuture<SUCCESS5> retrieveACampaignAsync(
    final String campaignGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `campaignGuid` | `String` | Template, Required | (Required) A GUID for a Bitly campaign |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS5`](../../doc/models/success5.md)

## Example Usage

```java
String campaignGuid = "Ca1bcd2EFGh";
String accept = "application/json";

campaignguidController.retrieveACampaignAsync(campaignGuid, accept).thenAccept(result -> {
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
    "consequataf": "eu reprehen"
  },
  "name": "qui est consectetur",
  "created": "commodo",
  "group_guid": "ipsum labore voluptate irure",
  "modified": "quis est irure voluptate",
  "created_by": "dolore velit",
  "guid": "sit",
  "description": "esse in"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Update Campaign

Updates a campaign's details.

```java
CompletableFuture<SUCCESS5> updateCampaignAsync(
    final String campaignGuid,
    final String accept,
    final UpdateCampaignRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `campaignGuid` | `String` | Template, Required | (Required) A GUID for a Bitly campaign |
| `accept` | `String` | Header, Required | - |
| `body` | [`UpdateCampaignRequest`](../../doc/models/update-campaign-request.md) | Body, Required | - |

## Response Type

[`SUCCESS5`](../../doc/models/success5.md)

## Example Usage

```java
String campaignGuid = "Ca1bcd2EFGh";
String accept = "application/json";
UpdateCampaignRequest body = new UpdateCampaignRequest.Builder(
    "",
    Arrays.asList(
        "Ha1bc2DefGj",
        "Ha1bc2DefGk"
    ),
    "my new campaign",
    "My Campaign"
)
.build();

campaignguidController.updateCampaignAsync(campaignGuid, accept, body).thenAccept(result -> {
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
    "consequataf": "eu reprehen"
  },
  "name": "qui est consectetur",
  "created": "commodo",
  "group_guid": "ipsum labore voluptate irure",
  "modified": "quis est irure voluptate",
  "created_by": "dolore velit",
  "guid": "sit",
  "description": "esse in"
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

