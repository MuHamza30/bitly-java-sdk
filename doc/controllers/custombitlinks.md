# Custombitlinks

```java
CustombitlinksController custombitlinksController = client.getCustombitlinksController();
```

## Class Name

`CustombitlinksController`


# Add Custom Bitlink

Add a keyword (or "custom back-half") to a Bitlink with a Custom Domain (domains must match). This endpoint can also be used for initial redirects to a link.

```java
CompletableFuture<SUCCESS40> addCustomBitlinkAsync(
    final String accept,
    final AddCustomBitlinkRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `String` | Header, Required | - |
| `body` | [`AddCustomBitlinkRequest`](../../doc/models/add-custom-bitlink-request.md) | Body, Required | - |

## Response Type

[`SUCCESS40`](../../doc/models/success40.md)

## Example Usage

```java
String accept = "application/json";
AddCustomBitlinkRequest body = new AddCustomBitlinkRequest.Builder(
    "chauncey.ly/1234abcd",
    "chauncey.ly/documentation"
)
.build();

custombitlinksController.addCustomBitlinkAsync(accept, body).thenAccept(result -> {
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
      "hash": "sit dolore commodo Ut qui",
      "uuid": "ex amet dolor",
      "keyword": "aute labore",
      "created": "sed laboris ut occaecat",
      "group_guid": "quis et sit dolor",
      "first_created": "quis dolor dolo",
      "is_active": false,
      "long_url": "ipsum ad aute ullamco",
      "deactivated": "exercitation ipsum ad aute",
      "bsd": "est proident ullamco veniam",
      "login": "cillum veniam reprehenderit Excepteur"
    },
    {
      "hash": "sit est",
      "uuid": "labore minim dolore veniam tempor",
      "keyword": "cillum ut voluptate consectetur Ut",
      "created": "Lorem exercitation sunt aliquip in",
      "group_guid": "nulla in",
      "first_created": "incididunt mollit qui",
      "is_active": true,
      "long_url": "ut mollit",
      "deactivated": "veniam laborum commodo",
      "bsd": "in proident reprehenderit labore",
      "login": "est nostrud dolore cupidatat"
    }
  ],
  "custom_bitlink": "occaecat"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BADREQUESTException`](../../doc/models/badrequest-exception.md) |
| 402 | Payment Required | [`UPGRADEREQUIREDException`](../../doc/models/upgraderequired-exception.md) |
| 403 | Forbidden | [`FORBIDDENException`](../../doc/models/forbidden-exception.md) |
| 404 | Not Found | [`NOTFOUNDException`](../../doc/models/notfound-exception.md) |
| 409 | Conflict | [`ConflictException`](../../doc/models/conflict-exception.md) |
| 422 | Unprocessable Entity (WebDAV) (RFC 4918) | [`UNPROCESSABLEENTITYException`](../../doc/models/unprocessableentity-exception.md) |
| 500 | Internal Server Error | [`INTERNALERRORException`](../../doc/models/internalerror-exception.md) |
| 503 | Service Unavailable | [`TEMPORARILYUNAVAILABLEException`](../../doc/models/temporarilyunavailable-exception.md) |

