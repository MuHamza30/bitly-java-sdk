# Misc

```java
MiscController miscController = client.getMiscController();
```

## Class Name

`MiscController`

## Methods

* [Shorten a Link](../../doc/controllers/misc.md#shorten-a-link)
* [Expand a Bitlink](../../doc/controllers/misc.md#expand-a-bitlink)
* [Get BS Ds](../../doc/controllers/misc.md#get-bs-ds)
* [Retrieve O Auth App](../../doc/controllers/misc.md#retrieve-o-auth-app)


# Shorten a Link

Converts a long url to a Bitlink. You may see errors returned from this endpoint - "BRANDED_LINK_MONTHLY_LIMIT_EXCEEDED" occurs if you have shortened more links than your account is configured for for the month, and "DNS_CONFIGURATION_ERROR" occurs if you are attempting to shorten links against a custom domain which doesn't have DNS properly configured.

```java
CompletableFuture<SUCCESS52> shortenALinkAsync(
    final String accept,
    final ShortenALinkRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `String` | Header, Required | - |
| `body` | [`ShortenALinkRequest`](../../doc/models/shorten-a-link-request.md) | Body, Required | - |

## Response Type

[`SUCCESS52`](../../doc/models/success52.md)

## Example Usage

```java
String accept = "application/json";
ShortenALinkRequest body = new ShortenALinkRequest.Builder(
    "",
    "bit.ly",
    "https://dev.bitly.com"
)
.build();

miscController.shortenALinkAsync(accept, body).thenAccept(result -> {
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
    "sunt_131": "in"
  },
  "archived": false,
  "tags": [
    "id consequat",
    "do nisi eiusmod mollit"
  ],
  "created_at": "minim quis",
  "deeplinks": [
    {
      "bitlink": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "install_url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "app_uri_path": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "install_type": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "app_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "os": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "brand_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "bitlink": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "install_url": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "created": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "app_uri_path": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "modified": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "install_type": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "app_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "os": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "brand_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ],
  "long_url": "null",
  "custom_bitlinks": [
    "esse ut amet Excepteur",
    "irure tempor consequat officia"
  ],
  "link": "cillum laborum labore consectetur",
  "id": "dolor labore laboris commodo"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 417 | Expectation Failed | [`EXPECTATIONFAILEDException`](../../doc/models/expectationfailed-exception.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYException`](../../doc/models/unprocessableentity-exception.md) |
| 429 | Too Many Requests | [`TOOMANYREQUESTSException`](../../doc/models/toomanyrequests-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Expand a Bitlink

Returns the short link and long URL for the specified link.

```java
CompletableFuture<SUCCESS53> expandABitlinkAsync(
    final String accept,
    final ExpandABitlinkRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `String` | Header, Required | - |
| `body` | [`ExpandABitlinkRequest`](../../doc/models/expand-a-bitlink-request.md) | Body, Required | - |

## Response Type

[`SUCCESS53`](../../doc/models/success53.md)

## Example Usage

```java
String accept = "application/json";
ExpandABitlinkRequest body = new ExpandABitlinkRequest.Builder(
    "bit.ly/12a4b6c"
)
.build();

miscController.expandABitlinkAsync(accept, body).thenAccept(result -> {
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
  "long_url": "qui aliqua",
  "created_at": "deserunt nostrud aliquip cupidatat",
  "link": "elit reprehenderit exercitation",
  "id": "sed dolore"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 410 | Gone | [`GONEException`](../../doc/models/gone-exception.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYException`](../../doc/models/unprocessableentity-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Get BS Ds

Fetch all Branded Short Domains

```java
CompletableFuture<SUCCESS54> getBSDsAsync(
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS54`](../../doc/models/success54.md)

## Example Usage

```java
String accept = "application/json";

miscController.getBSDsAsync(accept).thenAccept(result -> {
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
  "bsds": [
    "commodo reprehenderit",
    "laborum in Ut anim"
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |


# Retrieve O Auth App

Retrieve the details for the provided OAuth App client ID

```java
CompletableFuture<SUCCESS55> retrieveOAuthAppAsync(
    final String clientId,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientId` | `String` | Template, Required | (Required) The client ID of an OAuth app |
| `accept` | `String` | Header, Required | - |

## Response Type

[`SUCCESS55`](../../doc/models/success55.md)

## Example Usage

```java
String clientId = "1234a56b789cd0e123456fg7h8901j123km45n6p";
String accept = "application/json";

miscController.retrieveOAuthAppAsync(clientId, accept).thenAccept(result -> {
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
  "name": "in aliqua",
  "client_id": "ex aliqua anim commodo",
  "link": "consectetur laborum proident",
  "description": "labore"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

