# Organizationguid

```java
OrganizationguidController organizationguidController = client.getOrganizationguidController();
```

## Class Name

`OrganizationguidController`

## Methods

* [Retrieve an Organization](../../doc/controllers/organizationguid.md#retrieve-an-organization)
* [Get Shorten Counts for an Organization](../../doc/controllers/organizationguid.md#get-shorten-counts-for-an-organization)
* [Get Plan Limits](../../doc/controllers/organizationguid.md#get-plan-limits)
* [Get Webhooks](../../doc/controllers/organizationguid.md#get-webhooks)


# Retrieve an Organization

Retrive details for the specified organization.

```java
CompletableFuture<SUCCESS> retrieveAnOrganizationAsync(
    final String organizationGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `organizationGuid` | `String` | Template, Required | (Required) A GUID for a Bitly organization |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS`](../../doc/models/success.md)

## Example Usage

```java
String organizationGuid = "organization_guid0";
String accept = "application/json";

organizationguidController.retrieveAnOrganizationAsync(organizationGuid, accept).thenAccept(result -> {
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
    "nisi52": "in consequat",
    "ameta6": "proident eu",
    "laborumab6": "ad ut aliqua"
  },
  "name": "velit ad sint dolor in",
  "bsds": [
    "sit sunt pariatur in nulla",
    "Lorem culpa a"
  ],
  "created": "pariatur incididunt dolore adipisicing ipsum",
  "is_active": true,
  "modified": "dolore in et nostrud",
  "tier_display_name": "consectetur reprehenderit",
  "tier_family": "officia dolore aute sunt",
  "tier": "ad voluptate id proident",
  "role": "Excepteur",
  "guid": "in exercitatio"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Shorten Counts for an Organization

Returns the shorten counts for a specific organization over a specified time period.

```java
CompletableFuture<SUCCESS1> getShortenCountsForAnOrganizationAsync(
    final String unit,
    final int units,
    final String unitReference,
    final String organizationGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unit` | `String` | Query, Required | (Required) A unit of time |
| `units` | `int` | Query, Required | (Required) An integer representing the time units to query data for. pass -1 to return all units of time. |
| `unitReference` | `String` | Query, Required | An ISO-8601 timestamp, indicating the most recent time for which to pull metrics. Will default to current time. Timestamp values should be url encoded (i.e. replace '+' with '%2B' and ':' with '%3A'; 2022-02-02T15:53:02+0000 becomes 2022-02-02T15%3A53%3A02%2B0000) |
| `organizationGuid` | `String` | Template, Required | (Required) A GUID for a Bitly organization |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS1`](../../doc/models/success1.md)

## Example Usage

```java
String unit = "day";
int units = 5;
String unitReference = "01/02/2006 22:04:05";
String organizationGuid = "organization_guid0";
String accept = "application/json";

organizationguidController.getShortenCountsForAnOrganizationAsync(unit, units, unitReference, organizationGuid, accept).thenAccept(result -> {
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
  "units": 32237636,
  "facet": "referrers_by_domain",
  "unit_reference": "proident anim",
  "unit": "qui id incididunt",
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


# Get Plan Limits

Returns all plan limits and counts available for an organization.

```java
CompletableFuture<SUCCESS2> getPlanLimitsAsync(
    final String organizationGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `organizationGuid` | `String` | Template, Required | (Required) A GUID for a Bitly organization |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS2`](../../doc/models/success2.md)

## Example Usage

```java
String organizationGuid = "organization_guid0";
String accept = "application/json";

organizationguidController.getPlanLimitsAsync(organizationGuid, accept).thenAccept(result -> {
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
    "ut9c": "adipis"
  },
  "organization_guid": "sed enim",
  "plan_limits": [
    {
      "count": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "limit": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "description": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "count": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "limit": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "name": {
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
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get Webhooks

Fetch all webhooks available for an Organization

```java
CompletableFuture<SUCCESS3> getWebhooksAsync(
    final String organizationGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `organizationGuid` | `String` | Template, Required | (Required) A GUID for a Bitly organization |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS3`](../../doc/models/success3.md)

## Example Usage

```java
String organizationGuid = "organization_guid0";
String accept = "application/json";

organizationguidController.getWebhooksAsync(organizationGuid, accept).thenAccept(result -> {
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
  "webhooks": [
    {
      "status": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified_by": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "deactivated": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "fetch_tags": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "is_active": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "organization_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "client_id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "client_secret": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "oauth_url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "event": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "status": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified_by": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "deactivated": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "fetch_tags": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "is_active": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "organization_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "client_id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "group_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "client_secret": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "oauth_url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "event": {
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

