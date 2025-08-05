# Groupguid

```java
GroupguidController groupguidController = client.getGroupguidController();
```

## Class Name

`GroupguidController`

## Methods

* [Update a Group](../../doc/controllers/groupguid.md#update-a-group)
* [Retrieve a Group](../../doc/controllers/groupguid.md#retrieve-a-group)
* [Get Click Metrics for a Group by Referring Networks](../../doc/controllers/groupguid.md#get-click-metrics-for-a-group-by-referring-networks)
* [Retrieve Tags by Group](../../doc/controllers/groupguid.md#retrieve-tags-by-group)
* [Get Clicks by Group](../../doc/controllers/groupguid.md#get-clicks-by-group)
* [Group Overrides](../../doc/controllers/groupguid.md#group-overrides)
* [Get Click Metrics for a Group by Device Type](../../doc/controllers/groupguid.md#get-click-metrics-for-a-group-by-device-type)
* [Get Click Metrics for a Group by Country](../../doc/controllers/groupguid.md#get-click-metrics-for-a-group-by-country)
* [Get Click Metrics for a Group by City](../../doc/controllers/groupguid.md#get-click-metrics-for-a-group-by-city)
* [Retrieve Group Shorten Counts](../../doc/controllers/groupguid.md#retrieve-group-shorten-counts)


# Update a Group

Updates the details of a group.

```java
CompletableFuture<SUCCESS14> updateAGroupAsync(
    final String groupGuid,
    final String accept,
    final UpdateAGroupRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |
| `body` | [`UpdateAGroupRequest`](../../doc/models/update-a-group-request.md) | Body, Required | - |

## Response Type

[`SUCCESS14`](../../doc/models/success14.md)

## Example Usage

```java
String groupGuid = "group_guid6";
String accept = "application/json";
UpdateAGroupRequest body = new UpdateAGroupRequest.Builder(
    Arrays.asList(
        "chauncey.ly"
    ),
    "My New Group",
    ""
)
.build();

groupguidController.updateAGroupAsync(groupGuid, accept, body).thenAccept(result -> {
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
    "consectetur_70": "ven",
    "fugiat4": "nulla qui sed"
  },
  "name": "dolore ut",
  "bsds": [
    "veniam cupidatat incididunt",
    "in culpa non sint"
  ],
  "created": "ea do sit cillum",
  "is_active": true,
  "modified": "reprehenderit sit voluptate",
  "organization_guid": "eiusmod qui ullamco ipsum",
  "role": "dolor",
  "guid": "dolor nisi tempor do"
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


# Retrieve a Group

Returns details for a group.

```java
CompletableFuture<SUCCESS15> retrieveAGroupAsync(
    final String groupGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS15`](../../doc/models/success15.md)

## Example Usage

```java
String groupGuid = "group_guid6";
String accept = "application/json";

groupguidController.retrieveAGroupAsync(groupGuid, accept).thenAccept(result -> {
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
    "nulla_e56": "amet sed ut"
  },
  "name": "aliquip Duis deserunt",
  "bsds": [
    "enim venia",
    "velit officia"
  ],
  "created": "reprehenderit sunt laboris adipisicing nisi",
  "is_active": false,
  "modified": "et eu",
  "organization_guid": "in dolore",
  "role": "commodo occaecat",
  "guid": "ven"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Click Metrics for a Group by Referring Networks

Returns metrics by referring networks for the specified group's links.

```java
CompletableFuture<SUCCESS16> getClickMetricsForAGroupByReferringNetworksAsync(
    final String groupGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS16`](../../doc/models/success16.md)

## Example Usage

```java
String groupGuid = "group_guid6";
String accept = "application/json";

groupguidController.getClickMetricsForAGroupByReferringNetworksAsync(groupGuid, accept).thenAccept(result -> {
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
  "units": 29800491,
  "facet": "shorten_counts",
  "unit_reference": "et Lorem dolor",
  "unit": "eu nulla",
  "metrics": [
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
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


# Retrieve Tags by Group

Returns the tags currently used in the specified group. Maximum 1000.

```java
CompletableFuture<SUCCESS17> retrieveTagsByGroupAsync(
    final String groupGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS17`](../../doc/models/success17.md)

## Example Usage

```java
String groupGuid = "group_guid6";
String accept = "application/json";

groupguidController.retrieveTagsByGroupAsync(groupGuid, accept).thenAccept(result -> {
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
  "tags": [
    "ea commodo aute occaecat",
    "nulla commodo dolore"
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


# Get Clicks by Group

get number of clicks on bitlinks in a group

```java
CompletableFuture<SUCCESS18> getClicksByGroupAsync(
    final String unit,
    final int units,
    final String unitReference,
    final String groupGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `String` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `String` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS18`](../../doc/models/success18.md)

## Example Usage

```java
String unit = "day";
int units = 5;
String unitReference = "01/02/2006 22:04:05";
String groupGuid = "group_guid6";
String accept = "application/json";

groupguidController.getClicksByGroupAsync(unit, units, unitReference, groupGuid, accept).thenAccept(result -> {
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
  "units": 26881122,
  "data": [
    {
      "count": -43346718,
      "ts": "esse in sint"
    },
    {
      "count": -7992992,
      "ts": "enim fugiat non"
    }
  ],
  "unit_reference": "Ut consectetur",
  "unit": "sed"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Group Overrides

retrieves all account overrides matching specified group_guid and bsd query filters.

```java
CompletableFuture<SUCCESS19> groupOverridesAsync(
    final String groupGuid,
    final int createdAfter,
    final int limit,
    final int offset,
    final String bsd,
    final String groupGuidTemplate,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `String` | Query, Required | GUIDs for a Bitly group |
| `createdAfter` | `int` | Query, Required | Timestamp as an integer unix epoch |
| `limit` | `int` | Query, Required | limit the amount of results returned |
| `offset` | `int` | Query, Required | set the starting index of the result set |
| `bsd` | `String` | Query, Required | a branded short domains to filter results |
| `groupGuidTemplate` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS19`](../../doc/models/success19.md)

## Example Usage

```java
String groupGuid = "group_guid6";
int createdAfter = 1501027200;
int limit = 50;
int offset = 50;
String bsd = "consequat nisi pariatur enim";
String groupGuidTemplate = "group_guidTemplate6";
String accept = "application/json";

groupguidController.groupOverridesAsync(groupGuid, createdAfter, limit, offset, bsd, groupGuidTemplate, accept).thenAccept(result -> {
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
  "overrides": [
    {
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "rules": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "version": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "link": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "rules": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "version": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "link": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ],
  "total_count": 44902084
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


# Get Click Metrics for a Group by Device Type

Returns the device types generating click traffic to the specified group's links.

```java
CompletableFuture<SUCCESS20> getClickMetricsForAGroupByDeviceTypeAsync(
    final String unit,
    final int units,
    final int size,
    final String unitReference,
    final String groupGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `String` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `String` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS20`](../../doc/models/success20.md)

## Example Usage

```java
String unit = "day";
int units = 5;
int size = 10;
String unitReference = "01/02/2006 22:04:05";
String groupGuid = "group_guid6";
String accept = "text/csv";

groupguidController.getClickMetricsForAGroupByDeviceTypeAsync(unit, units, size, unitReference, groupGuid, accept).thenAccept(result -> {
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
  "units": -71186860,
  "facet": "cities",
  "unit_reference": "consectetur veniam",
  "unit": "pariatur nisi",
  "metrics": [
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "device_type": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "device_type": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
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


# Get Click Metrics for a Group by Country

Returns the geographic origins of click traffic by country for the specified group.

```java
CompletableFuture<SUCCESS16> getClickMetricsForAGroupByCountryAsync(
    final String unit,
    final int units,
    final int size,
    final String unitReference,
    final String groupGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `String` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `String` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS16`](../../doc/models/success16.md)

## Example Usage

```java
String unit = "day";
int units = 5;
int size = 10;
String unitReference = "01/02/2006 22:04:05";
String groupGuid = "group_guid6";
String accept = "text/csv";

groupguidController.getClickMetricsForAGroupByCountryAsync(unit, units, size, unitReference, groupGuid, accept).thenAccept(result -> {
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
  "units": 97484401,
  "facet": "cities",
  "unit_reference": "mollit",
  "unit": "elit ut adipisicing",
  "metrics": [
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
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


# Get Click Metrics for a Group by City

Returns the geographic origins of click traffic by city for the specified group.

```java
CompletableFuture<SUCCESS22> getClickMetricsForAGroupByCityAsync(
    final String unit,
    final int units,
    final int size,
    final String unitReference,
    final String groupGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `String` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `size` | `int` | Query, Required | The quantity of items to be be returned |
| `unitReference` | `String` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS22`](../../doc/models/success22.md)

## Example Usage

```java
String unit = "day";
int units = 5;
int size = 10;
String unitReference = "01/02/2006 22:04:05";
String groupGuid = "group_guid6";
String accept = "text/csv";

groupguidController.getClickMetricsForAGroupByCityAsync(unit, units, size, unitReference, groupGuid, accept).thenAccept(result -> {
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
  "units": -32365585,
  "facet": "referring_domains",
  "unit_reference": "consectetur ea ullamco mollit sed",
  "unit": "ad pariatur",
  "metrics": [
    {
      "city": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "region": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "subregion": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "country": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "city": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "region": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "subregion": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "country": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ],
  "other_metrics": {
    "other_city_clicks": -89916026,
    "no_city_clicks": 48588317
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


# Retrieve Group Shorten Counts

Returns all the shorten counts for a group.

```java
CompletableFuture<SUCCESS1> retrieveGroupShortenCountsAsync(
    final String unit,
    final int units,
    final String unitReference,
    final String groupGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `String` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `String` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `groupGuid` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS1`](../../doc/models/success1.md)

## Example Usage

```java
String unit = "day";
int units = 5;
String unitReference = "01/02/2006 22:04:05";
String groupGuid = "group_guid6";
String accept = "application/json";

groupguidController.retrieveGroupShortenCountsAsync(unit, units, unitReference, groupGuid, accept).thenAccept(result -> {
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
  "units": -29154403,
  "facet": "referring_domains",
  "unit_reference": "consequat mollit velit consectetur officia",
  "unit": "in eiusmod consectetur nostrud o",
  "metrics": [
    {
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "key": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "key": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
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

