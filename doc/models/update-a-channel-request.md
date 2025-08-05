
# Update a Channel Request

## Structure

`UpdateAChannelRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `GroupGuid` | `String` | Required | - | String getGroupGuid() | setGroupGuid(String groupGuid) |
| `Guid` | `String` | Required | - | String getGuid() | setGuid(String guid) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Modified` | `String` | Required | - | String getModified() | setModified(String modified) |
| `Created` | `String` | Required | - | String getCreated() | setCreated(String created) |
| `Bitlinks` | [`List<Bitlink3>`](../../doc/models/bitlink-3.md) | Required | - | List<Bitlink3> getBitlinks() | setBitlinks(List<Bitlink3> bitlinks) |

## Example (as JSON)

```json
{
  "group_guid": "ipsum fugiat consectetur laboris labore",
  "guid": "cupidatat",
  "name": "aliqua",
  "modified": "sed est amet cupidatat",
  "created": "enim commodo ipsum Ut",
  "bitlinks": [
    {
      "campaign_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "bitlink_id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "campaign_guid": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "bitlink_id": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ]
}
```

