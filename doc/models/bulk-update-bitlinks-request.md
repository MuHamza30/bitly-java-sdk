
# Bulk Update Bitlinks Request

## Structure

`BulkUpdateBitlinksRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Action` | `String` | Required | - | String getAction() | setAction(String action) |
| `Links` | `List<String>` | Required | - | List<String> getLinks() | setLinks(List<String> links) |
| `AddTags` | `List<String>` | Required | - | List<String> getAddTags() | setAddTags(List<String> addTags) |

## Example (as JSON)

```json
{
  "action": "edit_tags",
  "links": [
    "bit.ly/1234abcd",
    "bit.ly/5678efgh"
  ],
  "add_tags": [
    "tag1",
    "tag2"
  ]
}
```

