
# Update Webhook Request

## Structure

`UpdateWebhookRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Guid` | `String` | Required | - | String getGuid() | setGuid(String guid) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Url` | `String` | Required | - | String getUrl() | setUrl(String url) |
| `GroupGuid` | `String` | Required | - | String getGroupGuid() | setGroupGuid(String groupGuid) |
| `IsActive` | `boolean` | Required | - | boolean getIsActive() | setIsActive(boolean isActive) |
| `OrganizationGuid` | `String` | Required | - | String getOrganizationGuid() | setOrganizationGuid(String organizationGuid) |
| `ClientId` | `String` | Required | - | String getClientId() | setClientId(String clientId) |
| `ClientSecret` | `String` | Required | - | String getClientSecret() | setClientSecret(String clientSecret) |
| `OauthUrl` | `String` | Required | - | String getOauthUrl() | setOauthUrl(String oauthUrl) |
| `Event` | `String` | Required | - | String getEvent() | setEvent(String event) |

## Example (as JSON)

```json
{
  "guid": "webhookGUID",
  "name": "My Webhook",
  "url": "your-webhook-url",
  "group_guid": "",
  "is_active": true,
  "organization_guid": "",
  "client_id": "your-oauth-id",
  "client_secret": "your-oauth-secret",
  "oauth_url": "your-oauth-url",
  "event": "decodes"
}
```

