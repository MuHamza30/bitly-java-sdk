
# Conflict Exception

## Structure

`ConflictException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Message` | `String` | Required | - | String getMessageField() | setMessageField(String messageField) |
| `Errors` | [`List<Error518>`](../../doc/models/error-518.md) | Required | - | List<Error518> getErrors() | setErrors(List<Error518> errors) |
| `Resource` | `String` | Required | - | String getResource() | setResource(String resource) |
| `Description` | `String` | Required | - | String getDescription() | setDescription(String description) |

## Example (as JSON)

```json
{
  "message": "nostrud proident officia anim",
  "errors": [
    {
      "field": "eiusmod deserunt incididunt ea",
      "message": "cillum",
      "error_code": "laborum"
    },
    {
      "field": "dolore ut magna",
      "message": "dolore ut",
      "error_code": "ipsum ullamco dolore"
    }
  ],
  "resource": "velit commodo Excepteur aute",
  "description": "amet ex nulla dolore"
}
```

