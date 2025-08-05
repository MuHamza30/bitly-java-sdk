# Campaigns

```java
CampaignsController campaignsController = client.getCampaignsController();
```

## Class Name

`CampaignsController`

## Methods

* [Create Campaign](../../doc/controllers/campaigns.md#create-campaign)
* [Retrieve Campaigns](../../doc/controllers/campaigns.md#retrieve-campaigns)


# Create Campaign

Creates a new campaign.

```java
CompletableFuture<SUCCESS5> createCampaignAsync(
    final String accept,
    final CreateCampaignRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `String` | Header, Required | - |
| `body` | [`CreateCampaignRequest`](../../doc/models/create-campaign-request.md) | Body, Required | - |

## Response Type

[`SUCCESS5`](../../doc/models/success5.md)

## Example Usage

```java
String accept = "application/json";
CreateCampaignRequest body = new CreateCampaignRequest.Builder(
    "",
    Arrays.asList(
        "Ha1bc2DefGj",
        "Ha1bc2DefGk"
    ),
    "my new campaign",
    "My Campaign"
)
.build();

campaignsController.createCampaignAsync(accept, body).thenAccept(result -> {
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


# Retrieve Campaigns

Returns the campaigns for the current authenticated user.

```java
CompletableFuture<SUCCESS8> retrieveCampaignsAsync(
    final String groupGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `String` | Query, Required | A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS8`](../../doc/models/success8.md)

## Example Usage

```java
String groupGuid = "group_guid6";
String accept = "application/json";

campaignsController.retrieveCampaignsAsync(groupGuid, accept).thenAccept(result -> {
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
  "campaigns": [
    {
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created_by": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "description": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created_by": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "description": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ]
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
| 502 | Bad Gateway | [`BADGATEWAYException`](../../doc/models/badgateway-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

