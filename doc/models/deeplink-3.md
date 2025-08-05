
# Deeplink 3

## Structure

`Deeplink3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AppUriPath` | `String` | Required | - | String getAppUriPath() | setAppUriPath(String appUriPath) |
| `InstallType` | `String` | Required | - | String getInstallType() | setInstallType(String installType) |
| `InstallUrl` | `String` | Required | - | String getInstallUrl() | setInstallUrl(String installUrl) |
| `AppId` | `String` | Required | - | String getAppId() | setAppId(String appId) |

## Example (as JSON)

```json
{
  "app_uri_path": "/store?id=123456",
  "install_type": "promote_install",
  "install_url": "https://play.google.com/store/apps/details?id=com.bitly.app&hl=en_US",
  "app_id": "com.bitly.app"
}
```

