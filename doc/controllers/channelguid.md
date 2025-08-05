# Channelguid

```java
ChannelguidController channelguidController = client.getChannelguidController();
```

## Class Name

`ChannelguidController`

## Methods

* [Get a Channel](../../doc/controllers/channelguid.md#get-a-channel)
* [Update a Channel](../../doc/controllers/channelguid.md#update-a-channel)


# Get a Channel

Returns a channel's details.

```java
CompletableFuture<SUCCESS48> getAChannelAsync(
    final String channelGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `channelGuid` | `String` | Template, Required | (Required) A GUID for a Bitly Channel |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS48`](../../doc/models/success48.md)

## Example Usage

```java
String channelGuid = "Ha1bc2DefGh";
String accept = "application/json";

channelguidController.getAChannelAsync(channelGuid, accept).thenAccept(result -> {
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
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Update a Channel

Updates an existing channel.

```java
CompletableFuture<SUCCESS48> updateAChannelAsync(
    final String channelGuid,
    final String accept,
    final UpdateAChannelRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `channelGuid` | `String` | Template, Required | (Required) A GUID for a Bitly Channel |
| `accept` | `String` | Header, Required | - |
| `body` | [`UpdateAChannelRequest`](../../doc/models/update-a-channel-request.md) | Body, Required | - |

## Response Type

[`SUCCESS48`](../../doc/models/success48.md)

## Example Usage

```java
String channelGuid = "Ha1bc2DefGh";
String accept = "application/json";
UpdateAChannelRequest body = new UpdateAChannelRequest.Builder(
    "ipsum fugiat consectetur laboris labore",
    "cupidatat",
    "aliqua",
    "sed est amet cupidatat",
    "enim commodo ipsum Ut",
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

channelguidController.updateAChannelAsync(channelGuid, accept, body).thenAccept(result -> {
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

