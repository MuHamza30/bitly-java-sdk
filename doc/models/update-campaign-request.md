
# Update Campaign Request

## Structure

`UpdateCampaignRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `GroupGuid` | `String` | Required | - | String getGroupGuid() | setGroupGuid(String groupGuid) |
| `ChannelGuids` | `List<String>` | Required | - | List<String> getChannelGuids() | setChannelGuids(List<String> channelGuids) |
| `Description` | `String` | Required | - | String getDescription() | setDescription(String description) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |

## Example (as JSON)

```json
{
  "group_guid": "",
  "channel_guids": [
    "Ha1bc2DefGj",
    "Ha1bc2DefGk"
  ],
  "description": "my new campaign",
  "name": "My Campaign"
}
```

