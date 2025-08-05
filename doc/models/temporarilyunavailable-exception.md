
# TEMPORARILYUNAVAILABLE Exception

## Structure

`TEMPORARILYUNAVAILABLEException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Message` | `String` | Required | - | String getMessageField() | setMessageField(String messageField) |
| `Errors` | [`List<Error>`](../../doc/models/error.md) | Required | - | List<Error> getErrors() | setErrors(List<Error> errors) |
| `Resource` | `String` | Required | - | String getResource() | setResource(String resource) |
| `Description` | `String` | Required | - | String getDescription() | setDescription(String description) |

## Example (as JSON)

```json
{
  "message": "Lorem eu sit et",
  "errors": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "resource": "velit",
  "description": "dolor quis sit reprehenderit Lorem"
}
```

