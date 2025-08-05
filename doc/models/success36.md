
# SUCCESS36

## Structure

`SUCCESS36`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `References` | [`References10`](../../doc/models/references-10.md) | Required | - | References10 getReferences() | setReferences(References10 references) |
| `Archived` | `boolean` | Required | - | boolean getArchived() | setArchived(boolean archived) |
| `IsDeleted` | `boolean` | Required | - | boolean getIsDeleted() | setIsDeleted(boolean isDeleted) |
| `Tags` | `List<String>` | Required | - | List<String> getTags() | setTags(List<String> tags) |
| `CreatedAt` | `String` | Required | - | String getCreatedAt() | setCreatedAt(String createdAt) |
| `Title` | `String` | Required | - | String getTitle() | setTitle(String title) |
| `Deeplinks` | [`List<Deeplink>`](../../doc/models/deeplink.md) | Required | - | List<Deeplink> getDeeplinks() | setDeeplinks(List<Deeplink> deeplinks) |
| `CreatedBy` | `String` | Required | - | String getCreatedBy() | setCreatedBy(String createdBy) |
| `LongUrl` | `String` | Required | - | String getLongUrl() | setLongUrl(String longUrl) |
| `ClientId` | `String` | Required | - | String getClientId() | setClientId(String clientId) |
| `CustomBitlinks` | `List<String>` | Required | - | List<String> getCustomBitlinks() | setCustomBitlinks(List<String> customBitlinks) |
| `Link` | `String` | Required | - | String getLink() | setLink(String link) |
| `LaunchpadIds` | `List<String>` | Required | - | List<String> getLaunchpadIds() | setLaunchpadIds(List<String> launchpadIds) |
| `Id` | `String` | Required | - | String getId() | setId(String id) |

## Example (as JSON)

```json
{
  "references": {
    "quis_6": "consequat"
  },
  "archived": false,
  "is_deleted": true,
  "tags": [
    "pariatur enim do Excepteur",
    "aliqua eu"
  ],
  "created_at": "officia cillum eiusmod",
  "title": "adipisicing minim",
  "deeplinks": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "created_by": "culpa aute reprehenderit qui",
  "long_url": "",
  "client_id": "exercitation",
  "custom_bitlinks": [
    "id aliqua",
    "laborum irure sun"
  ],
  "link": "pariatur elit dolore est",
  "launchpad_ids": [
    "",
    "magna"
  ],
  "id": "incididunt fugiat velit"
}
```

