# Clicks

```java
ClicksController clicksController = client.getClicksController();
```

## Class Name

`ClicksController`

## Methods

* [Get Clicks for a Bitlink](../../doc/controllers/clicks.md#get-clicks-for-a-bitlink)
* [Get a Clicks Summary for a Bitlink](../../doc/controllers/clicks.md#get-a-clicks-summary-for-a-bitlink)


# Get Clicks for a Bitlink

Returns the click counts for the specified link in an array based on a date.

```java
CompletableFuture<SUCCESS25> getClicksForABitlinkAsync(
    final String unit,
    final int units,
    final String unitReference,
    final String bitlink,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `String` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `String` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `bitlink` | `String` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS25`](../../doc/models/success25.md)

## Example Usage

```java
String unit = "day";
int units = 5;
String unitReference = "01/02/2006 22:04:05";
String bitlink = "bit.ly/12a4b6c";
String accept = "application/json";

clicksController.getClicksForABitlinkAsync(unit, units, unitReference, bitlink, accept).thenAccept(result -> {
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
  "units": 29821187,
  "unit_reference": "cillum",
  "unit": "week",
  "link_clicks": [
    {
      "date": "qui eu",
      "clicks": -72409576
    },
    {
      "date": "aliqua cupidatat",
      "clicks": -78363135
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


# Get a Clicks Summary for a Bitlink

Returns the click counts for the specified link rolled up into a single field.

```java
CompletableFuture<SUCCESS26> getAClicksSummaryForABitlinkAsync(
    final String unit,
    final int units,
    final String unitReference,
    final String bitlink,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `String` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `String` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `bitlink` | `String` | Template, Required | (Required) A Bitlink made of the domain and hash |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS26`](../../doc/models/success26.md)

## Example Usage

```java
String unit = "day";
int units = 5;
String unitReference = "01/02/2006 22:04:05";
String bitlink = "bit.ly/12a4b6c";
String accept = "application/json";

clicksController.getAClicksSummaryForABitlinkAsync(unit, units, unitReference, bitlink, accept).thenAccept(result -> {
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
  "units": 96534090,
  "unit": "minute",
  "total_clicks": -46486521,
  "unit_reference": "laborum laboris dolor cillum"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

