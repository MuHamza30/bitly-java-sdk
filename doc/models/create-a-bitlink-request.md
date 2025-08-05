
# Create a Bitlink Request

## Structure

`CreateABitlinkRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Domain` | `String` | Required | - | String getDomain() | setDomain(String domain) |
| `Title` | `String` | Required | - | String getTitle() | setTitle(String title) |
| `GroupGuid` | `String` | Required | - | String getGroupGuid() | setGroupGuid(String groupGuid) |
| `Tags` | `List<String>` | Required | - | List<String> getTags() | setTags(List<String> tags) |
| `Deeplinks` | [`List<Deeplink3>`](../../doc/models/deeplink-3.md) | Required | - | List<Deeplink3> getDeeplinks() | setDeeplinks(List<Deeplink3> deeplinks) |
| `LongUrl` | `String` | Required | - | String getLongUrl() | setLongUrl(String longUrl) |

## Example (as JSON)

```json
{
  "domain": "bit.ly",
  "title": "Bitly API Documentation",
  "group_guid": "",
  "tags": [
    "bitly",
    "api"
  ],
  "deeplinks": [
    {
      "app_uri_path": "/store?id=123456",
      "install_type": "promote_install",
      "install_url": "https://play.google.com/store/apps/details?id=com.bitly.app&hl=en_US",
      "app_id": "com.bitly.app"
    }
  ],
  "long_url": "https://dev.bitly.com"
}
```

