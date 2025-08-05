# Preferences

```java
PreferencesController preferencesController = client.getPreferencesController();
```

## Class Name

`PreferencesController`

## Methods

* [Retrieve Group Preferences](../../doc/controllers/preferences.md#retrieve-group-preferences)
* [Update Group Preferences](../../doc/controllers/preferences.md#update-group-preferences)


# Retrieve Group Preferences

Returns preferences for the specified group.

```java
CompletableFuture<SUCCESS9> retrieveGroupPreferencesAsync(
    final String groupGuid,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS9`](../../doc/models/success9.md)

## Example Usage

```java
String groupGuid = "group_guid6";
String accept = "application/json";

preferencesController.retrieveGroupPreferencesAsync(groupGuid, accept).thenAccept(result -> {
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
  "group_guid": "reprehenderi",
  "domain_preference": "enim nisi quis mollit"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Update Group Preferences

Updates preferences for a group.

```java
CompletableFuture<SUCCESS9> updateGroupPreferencesAsync(
    final String groupGuid,
    final String accept,
    final UpdateGroupPreferencesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupGuid` | `String` | Template, Required | (Required) A GUID for a Bitly group |
| `accept` | `String` | Header, Required | - |
| `body` | [`UpdateGroupPreferencesRequest`](../../doc/models/update-group-preferences-request.md) | Body, Required | - |

## Response Type

[`SUCCESS9`](../../doc/models/success9.md)

## Example Usage

```java
String groupGuid = "group_guid6";
String accept = "application/json";
UpdateGroupPreferencesRequest body = new UpdateGroupPreferencesRequest.Builder(
    "reprehenderi",
    "enim nisi quis mollit"
)
.build();

preferencesController.updateGroupPreferencesAsync(groupGuid, accept, body).thenAccept(result -> {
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
  "group_guid": "reprehenderi",
  "domain_preference": "enim nisi quis mollit"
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

