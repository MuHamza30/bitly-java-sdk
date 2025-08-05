
# SUCCESS45

## Structure

`SUCCESS45`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Login` | `String` | Required | - | String getLogin() | setLogin(String login) |
| `IsActive` | `boolean` | Required | - | boolean getIsActive() | setIsActive(boolean isActive) |
| `Created` | `String` | Required | - | String getCreated() | setCreated(String created) |
| `Modified` | `String` | Required | - | String getModified() | setModified(String modified) |
| `Is2faEnabled` | `boolean` | Required | - | boolean getIs2faEnabled() | setIs2faEnabled(boolean is2faEnabled) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Emails` | [`List<Email>`](../../doc/models/email.md) | Required | - | List<Email> getEmails() | setEmails(List<Email> emails) |
| `IsSsoUser` | `boolean` | Required | - | boolean getIsSsoUser() | setIsSsoUser(boolean isSsoUser) |
| `DefaultGroupGuid` | `String` | Required | - | String getDefaultGroupGuid() | setDefaultGroupGuid(String defaultGroupGuid) |

## Example (as JSON)

```json
{
  "login": "proident dolore Duis",
  "is_active": true,
  "created": "veniam voluptate ea eu",
  "modified": "aliquip aute ea magna",
  "is_2fa_enabled": false,
  "name": "dolore",
  "emails": [
    {
      "is_primary": true,
      "is_verified": true,
      "email": "est deserunt ea"
    },
    {
      "is_primary": false,
      "is_verified": true,
      "email": "Ut do quis"
    }
  ],
  "is_sso_user": true,
  "default_group_guid": "officia dolore anim exercitation"
}
```

