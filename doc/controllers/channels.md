# Channels

```java
ChannelsController channelsController = client.getChannelsController();
```

## Class Name

`ChannelsController`

## Methods

* [Create Channel](../../doc/controllers/channels.md#create-channel)
* [Retrieve Channels](../../doc/controllers/channels.md#retrieve-channels)


# Create Channel

Creates a new channel.

```java
CompletableFuture<SUCCESS48> createChannelAsync(
    final String accept,
    final CreateChannelRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `String` | Header, Required | - |
| `body` | [`CreateChannelRequest`](../../doc/models/create-channel-request.md) | Body, Required | - |

## Response Type

[`SUCCESS48`](../../doc/models/success48.md)

## Example Usage

```java
String accept = "application/json";
CreateChannelRequest body = new CreateChannelRequest.Builder(
    "cupidatat reprehenderi",
    "in labore",
    "exercitation",
    "ea",
    "Lorem id",
    Arrays.asList(
        new Bitlink3.Builder(
            new CampaignGuid.Builder(
                "<Error: Too many levels of nesting to fake this schema>"
            )
            .build(),
            new BitlinkId.Builder(
                "<Error: Too many levels of nesting to fake this schema>"
            )
            .build()
        )
        .build(),
        new Bitlink3.Builder(
            new CampaignGuid.Builder(
                "<Error: Too many levels of nesting to fake this schema>"
            )
            .build(),
            new BitlinkId.Builder(
                "<Error: Too many levels of nesting to fake this schema>"
            )
            .build()
        )
        .build()
    )
)
.build();

channelsController.createChannelAsync(accept, body).thenAccept(result -> {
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
  "group_guid": "dolore sunt",
  "guid": "exercitation do deserunt esse commodo",
  "name": "quis aliquip in",
  "modified": "anim dolore veniam ipsum",
  "created": "dolore nostrud",
  "references": {
    "suntf6": "et dolore"
  }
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


# Retrieve Channels

Returns the channels available to a user.

```java
CompletableFuture<SUCCESS51> retrieveChannelsAsync(
    final String groupGuid,
    final String campaignGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `String` | Query, Required | A GUID for a Bitly group |
| `campaignGuid` | `String` | Query, Required | A GUID for a Bitly campaign |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS51`](../../doc/models/success51.md)

## Example Usage

```java
String groupGuid = "group_guid6";
String campaignGuid = "Ca1bcd2EFGh";
String accept = "application/json";

channelsController.retrieveChannelsAsync(groupGuid, campaignGuid, accept).thenAccept(result -> {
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
  "channels": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ]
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

