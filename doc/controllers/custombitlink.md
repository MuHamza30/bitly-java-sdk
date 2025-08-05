# Custombitlink

```java
CustombitlinkController custombitlinkController = client.getCustombitlinkController();
```

## Class Name

`CustombitlinkController`

## Methods

* [Update Custom Bitlink](../../doc/controllers/custombitlink.md#update-custom-bitlink)
* [Retrieve Custom Bitlink](../../doc/controllers/custombitlink.md#retrieve-custom-bitlink)
* [Get Metrics for a Custom Bitlink by Destination](../../doc/controllers/custombitlink.md#get-metrics-for-a-custom-bitlink-by-destination)
* [Get Clicks for a Custom Bitlink S Entire History](../../doc/controllers/custombitlink.md#get-clicks-for-a-custom-bitlink-s-entire-history)


# Update Custom Bitlink

Move a keyword (or custom back-half) to a different Bitlink (domains must match).

```java
CompletableFuture<SUCCESS40> updateCustomBitlinkAsync(
    final String customBitlink,
    final String accept,
    final UpdateCustomBitlinkRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customBitlink` | `String` | Template, Required | (Required) A Custom Bitlink made of the domain and keyword |
| `accept` | `String` | Header, Required | - |
| `body` | [`UpdateCustomBitlinkRequest`](../../doc/models/update-custom-bitlink-request.md) | Body, Required | - |

## Response Type

[`SUCCESS40`](../../doc/models/success40.md)

## Example Usage

```java
String customBitlink = "chauncey.ly/chauncey";
String accept = "application/json";
UpdateCustomBitlinkRequest body = new UpdateCustomBitlinkRequest.Builder(
    "chauncey.ly/1234abcd"
)
.build();

custombitlinkController.updateCustomBitlinkAsync(customBitlink, accept, body).thenAccept(result -> {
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
  "bitlink": {
    "references": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "archived": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "is_deleted": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "tags": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "created_at": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "title": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "deeplinks": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "created_by": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "long_url": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "client_id": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "custom_bitlinks": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "link": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "launchpad_ids": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "id": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  },
  "bitlink_history": [
    {
      "hash": "irure ",
      "uuid": "ut esse nisi dolor do",
      "keyword": "ut consectetur sunt",
      "created": "cillum ex esse reprehenderit voluptate",
      "group_guid": "mollit aliquip",
      "first_created": "non consectetur",
      "is_active": true,
      "long_url": "consectetur officia",
      "deactivated": "exercitation ullamco Excepteur in",
      "bsd": "",
      "login": "minim"
    },
    {
      "hash": "nisi",
      "uuid": "nulla proident exerci",
      "keyword": "enim eiusmod",
      "created": "consequat et sint",
      "group_guid": "labore dolor qui proident",
      "first_created": "commodo anim ad fugiat",
      "is_active": true,
      "long_url": "enim culpa",
      "deactivated": "in labore qui",
      "bsd": "dolore proident consect",
      "login": "aute Lorem amet"
    }
  ],
  "custom_bitlink": "deserunt"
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


# Retrieve Custom Bitlink

Returns the details and history of the specified link.

```java
CompletableFuture<SUCCESS40> retrieveCustomBitlinkAsync(
    final String customBitlink,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customBitlink` | `String` | Template, Required | (Required) A Custom Bitlink made of the domain and keyword |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS40`](../../doc/models/success40.md)

## Example Usage

```java
String customBitlink = "chauncey.ly/chauncey";
String accept = "application/json";

custombitlinkController.retrieveCustomBitlinkAsync(customBitlink, accept).thenAccept(result -> {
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
  "bitlink": {
    "references": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "archived": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "is_deleted": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "tags": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "created_at": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "title": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "deeplinks": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "created_by": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "long_url": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "client_id": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "custom_bitlinks": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "link": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "launchpad_ids": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    "id": {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  },
  "bitlink_history": [
    {
      "hash": "irure ",
      "uuid": "ut esse nisi dolor do",
      "keyword": "ut consectetur sunt",
      "created": "cillum ex esse reprehenderit voluptate",
      "group_guid": "mollit aliquip",
      "first_created": "non consectetur",
      "is_active": true,
      "long_url": "consectetur officia",
      "deactivated": "exercitation ullamco Excepteur in",
      "bsd": "",
      "login": "minim"
    },
    {
      "hash": "nisi",
      "uuid": "nulla proident exerci",
      "keyword": "enim eiusmod",
      "created": "consequat et sint",
      "group_guid": "labore dolor qui proident",
      "first_created": "commodo anim ad fugiat",
      "is_active": true,
      "long_url": "enim culpa",
      "deactivated": "in labore qui",
      "bsd": "dolore proident consect",
      "login": "aute Lorem amet"
    }
  ],
  "custom_bitlink": "deserunt"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 410 | Gone | [`GONEException`](../../doc/models/gone-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Metrics for a Custom Bitlink by Destination

Returns click metrics for the specified link by its historical destinations.

```java
CompletableFuture<SUCCESS16> getMetricsForACustomBitlinkByDestinationAsync(
    final String unit,
    final int units,
    final String unitReference,
    final String customBitlink,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `String` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `String` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `customBitlink` | `String` | Template, Required | (Required) A Custom Bitlink made of the domain and keyword |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS16`](../../doc/models/success16.md)

## Example Usage

```java
String unit = "day";
int units = 5;
String unitReference = "01/02/2006 22:04:05";
String customBitlink = "chauncey.ly/chauncey";
String accept = "application/json";

custombitlinkController.getMetricsForACustomBitlinkByDestinationAsync(unit, units, unitReference, customBitlink, accept).thenAccept(result -> {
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
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 410 | Gone | [`GONEException`](../../doc/models/gone-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Clicks for a Custom Bitlink S Entire History

Returns the click counts for the specified link. This returns an array with clicks based on a date.

```java
CompletableFuture<SUCCESS25> getClicksForACustomBitlinkSEntireHistoryAsync(
    final String unit,
    final int units,
    final String unitReference,
    final String customBitlink,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `String` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `String` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `customBitlink` | `String` | Template, Required | (Required) A Custom Bitlink made of the domain and keyword |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS25`](../../doc/models/success25.md)

## Example Usage

```java
String unit = "day";
int units = 5;
String unitReference = "01/02/2006 22:04:05";
String customBitlink = "chauncey.ly/chauncey";
String accept = "application/json";

custombitlinkController.getClicksForACustomBitlinkSEntireHistoryAsync(unit, units, unitReference, customBitlink, accept).thenAccept(result -> {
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
  "units": 64460918,
  "unit_reference": "aliqua incididunt est enim",
  "unit": "minute",
  "link_clicks": [
    {
      "date": "dolor deserunt",
      "clicks": 10580809
    },
    {
      "date": "eu fugiat exercita",
      "clicks": 73906583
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
| 410 | Gone | [`GONEException`](../../doc/models/gone-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

