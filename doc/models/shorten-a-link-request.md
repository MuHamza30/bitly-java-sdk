
# Shorten a Link Request

## Structure

`ShortenALinkRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `GroupGuid` | `String` | Required | - | String getGroupGuid() | setGroupGuid(String groupGuid) |
| `Domain` | `String` | Required | - | String getDomain() | setDomain(String domain) |
| `LongUrl` | `String` | Required | - | String getLongUrl() | setLongUrl(String longUrl) |

## Example (as JSON)

```json
{
  "group_guid": "",
  "domain": "bit.ly",
  "long_url": "https://dev.bitly.com"
}
```

