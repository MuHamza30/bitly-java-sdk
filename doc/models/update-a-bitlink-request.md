
# Update a Bitlink Request

## Structure

`UpdateABitlinkRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `References` | [`References7`](../../doc/models/references-7.md) | Required | - | References7 getReferences() | setReferences(References7 references) |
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
    "in_9": "occaecat non ipsum exercitation"
  },
  "archived": true,
  "is_deleted": true,
  "tags": [
    "Excepteur",
    "Lorem do"
  ],
  "created_at": "officia adipisicing ut",
  "title": "deserunt consequat",
  "deeplinks": [
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    },
    {
      "value": "<Error: Too many levels of nesting to fake this schema>"
    }
  ],
  "created_by": "proident eu",
  "long_url": "fugiat in consectetur",
  "client_id": "consectetur reprehenderit",
  "custom_bitlinks": [
    "do ea",
    "est do incididunt"
  ],
  "link": "cupidatat esse amet",
  "launchpad_ids": [
    "laborum deserunt eiusmod ut",
    "U"
  ],
  "id": "ad quis"
}
```

