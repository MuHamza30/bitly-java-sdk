# Groups

```java
GroupsController groupsController = client.getGroupsController();
```

## Class Name

`GroupsController`


# Retrieve Groups

Returns a list of groups in the organization.

```java
CompletableFuture<SUCCESS24> retrieveGroupsAsync(
    final String organizationGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `organizationGuid` | `String` | Query, Required | A GUID for a Bitly organization |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS24`](../../doc/models/success24.md)

## Example Usage

```java
String organizationGuid = "organization_guid0";
String accept = "application/json";

groupsController.retrieveGroupsAsync(organizationGuid, accept).thenAccept(result -> {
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
  "groups": [
    {
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "bsds": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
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
      "role": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "bsds": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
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
      "role": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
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
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYException`](../../doc/models/unprocessableentity-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

