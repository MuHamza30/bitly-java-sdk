# Bitlinks

```java
BitlinksController bitlinksController = client.getBitlinksController();
```

## Class Name

`BitlinksController`

## Methods

* [Retrieve Bitlinks by Group](../../doc/controllers/bitlinks.md#retrieve-bitlinks-by-group)
* [Bulk Update Bitlinks](../../doc/controllers/bitlinks.md#bulk-update-bitlinks)
* [Retrieve Sorted Bitlinks for Group](../../doc/controllers/bitlinks.md#retrieve-sorted-bitlinks-for-group)
* [Create a Bitlink](../../doc/controllers/bitlinks.md#create-a-bitlink)


# Retrieve Bitlinks by Group

Returns a paginated collection of Bitlinks for a group.

```java
CompletableFuture<SUCCESS11> retrieveBitlinksByGroupAsync(
    final int size,
    final int page,
    final String keyword,
    final String query,
    final int createdBefore,
    final int createdAfter,
    final int modifiedAfter,
    final String archived,
    final String deeplinks,
    final String domainDeeplinks,
    final String campaignGuid,
    final String channelGuid,
    final String customBitlink,
    final String tags,
    final String launchpadIds,
    final String encodingLogin,
    final String groupGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `page` | `int` | Query, Required | Integer specifying the numbered result at which to start |
| `keyword` | `String` | Query, Required | Custom keyword to filter on history entries |
| `query` | `String` | Query, Required | the value that you would like to search |
| `createdBefore` | `int` | Query, Required | Timestamp as an integer unix epoch |
| `createdAfter` | `int` | Query, Required | Timestamp as an integer unix epoch |
| `modifiedAfter` | `int` | Query, Required | Timestamp as an integer unix epoch |
| `archived` | `String` | Query, Required | Whether or not to include archived bitlinks |
| `deeplinks` | `String` | Query, Required | Filter to only Bitlinks that contain deeplinks |
| `domainDeeplinks` | `String` | Query, Required | Filter to only Bitlinks that contain deeplinks configured with a custom domain |
| `campaignGuid` | `String` | Query, Required | Filter to return only links for the given campaign GUID, can be provided |
| `channelGuid` | `String` | Query, Required | Filter to return only links for the given channel GUID, can be provided, overrides all other parameters |
| `customBitlink` | `String` | Query, Required | - |
| `tags` | `String` | Query, Required | filter by given tags |
| `launchpadIds` | `String` | Query, Required | filter by launchpad id |
| `encodingLogin` | `String` | Query, Required | Filter by the login of the authenticated user that created the Bitlink |
| `groupGuid` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS11`](../../doc/models/success11.md)

## Example Usage

```java
int size = 10;
int page = 1;
String keyword = "chauncey";
String query = "api";
int createdBefore = 1501027200;
int createdAfter = 1501027200;
int modifiedAfter = 1501027200;
String archived = "both";
String deeplinks = "both";
String domainDeeplinks = "both";
String campaignGuid = "Ca1bcd2EFGh";
String channelGuid = "Ha1bc2DefGh";
String customBitlink = "both";
String tags = "bitly";
String launchpadIds = "M1234567890";
String encodingLogin = "chauncey";
String groupGuid = "group_guid6";
String accept = "application/json";

bitlinksController.retrieveBitlinksByGroupAsync(size, page, keyword, query, createdBefore, createdAfter, modifiedAfter, archived, deeplinks, domainDeeplinks, campaignGuid, channelGuid, customBitlink, tags, launchpadIds, encodingLogin, groupGuid, accept).thenAccept(result -> {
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
  "pagination": {
    "total": 3530056,
    "size": 60402546,
    "prev": "est in sint ea ",
    "page": -47721514,
    "next": "dolor sit ullamco officia"
  },
  "links": [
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
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Bulk Update Bitlinks

Bulk update can add or remove tags or archive up to 100 links at a time; The response includes a list of bitlink ids that were updated.

```java
CompletableFuture<SUCCESS12> bulkUpdateBitlinksAsync(
    final String groupGuid,
    final String accept,
    final BulkUpdateBitlinksRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |
| `body` | [`BulkUpdateBitlinksRequest`](../../doc/models/bulk-update-bitlinks-request.md) | Body, Required | - |

## Response Type

[`SUCCESS12`](../../doc/models/success12.md)

## Example Usage

```java
String groupGuid = "group_guid6";
String accept = "application/json";
BulkUpdateBitlinksRequest body = new BulkUpdateBitlinksRequest.Builder(
    "edit_tags",
    Arrays.asList(
        "bit.ly/1234abcd",
        "bit.ly/5678efgh"
    ),
    Arrays.asList(
        "tag1",
        "tag2"
    )
)
.build();

bitlinksController.bulkUpdateBitlinksAsync(groupGuid, accept, body).thenAccept(result -> {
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
  "links": [
    "occaecat reprehenderit esse ut cupidatat",
    "aliquip anim qui enim sunt"
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYException`](../../doc/models/unprocessableentity-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Retrieve Sorted Bitlinks for Group

Returns a list of Bitlinks sorted by group.

```java
CompletableFuture<SUCCESS13> retrieveSortedBitlinksForGroupAsync(
    final String unit,
    final int units,
    final String unitReference,
    final int size,
    final String groupGuid,
    final String sort,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `String` | Query, Required | A unit of time |
| `units` | `int` | Query, Required | An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `String` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `groupGuid` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `sort` | `String` | Template, Required | (Required) The type of sorting that you would like to do |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS13`](../../doc/models/success13.md)

## Example Usage

```java
String unit = "day";
int units = 5;
String unitReference = "01/02/2006 22:04:05";
int size = 10;
String groupGuid = "group_guid6";
String sort = "clicks";
String accept = "application/json";

bitlinksController.retrieveSortedBitlinksForGroupAsync(unit, units, unitReference, size, groupGuid, sort, accept).thenAccept(result -> {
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
  "sorted_links": [
    {
      "clicks": -72831963,
      "id": "aute ex"
    },
    {
      "clicks": 56827849,
      "id": "velit eiusmod ex ull"
    }
  ],
  "links": [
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
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Create a Bitlink

Converts a long url to a Bitlink and sets additional parameters. You may see errors returned from this endpoint - "BRANDED_LINK_MONTHLY_LIMIT_EXCEEDED" occurs if you have shortened more links than your account is configured for for the month, and "DNS_CONFIGURATION_ERROR" occurs if you are attempting to shorten links against a custom domain which doesn't have DNS properly configured.

```java
CompletableFuture<SUCCESS36> createABitlinkAsync(
    final String accept,
    final CreateABitlinkRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `String` | Header, Required | - |
| `body` | [`CreateABitlinkRequest`](../../doc/models/create-a-bitlink-request.md) | Body, Required | - |

## Response Type

[`SUCCESS36`](../../doc/models/success36.md)

## Example Usage

```java
String accept = "application/json";
CreateABitlinkRequest body = new CreateABitlinkRequest.Builder(
    "bit.ly",
    "Bitly API Documentation",
    "",
    Arrays.asList(
        "bitly",
        "api"
    ),
    Arrays.asList(
        new Deeplink3.Builder(
            "/store?id=123456",
            "promote_install",
            "https://play.google.com/store/apps/details?id=com.bitly.app&hl=en_US",
            "com.bitly.app"
        )
        .build()
    ),
    "https://dev.bitly.com"
)
.build();

bitlinksController.createABitlinkAsync(accept, body).thenAccept(result -> {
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
    "quis_6": "consequat"
  },
  "archived": false,
  "is_deleted": true,
  "tags": [
    "pariatur enim do Excepteur",
    "aliqua eu"
  ],
  "created_at": "officia cillum eiusmod",
  "title": "adipisicing minim",
  "deeplinks": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "created_by": "culpa aute reprehenderit qui",
  "long_url": "",
  "client_id": "exercitation",
  "custom_bitlinks": [
    "id aliqua",
    "laborum irure sun"
  ],
  "link": "pariatur elit dolore est",
  "launchpad_ids": [
    "",
    "magna"
  ],
  "id": "incididunt fugiat velit"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 417 | Expectation Failed | [`EXPECTATIONFAILEDException`](../../doc/models/expectationfailed-exception.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYException`](../../doc/models/unprocessableentity-exception.md) |
| 429 | Too Many Requests | [`TOOMANYREQUESTSException`](../../doc/models/toomanyrequests-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

