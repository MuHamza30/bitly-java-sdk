
# Update a Group Request

## Structure

`UpdateAGroupRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Bsds` | `List<String>` | Required | - | List<String> getBsds() | setBsds(List<String> bsds) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `OrganizationGuid` | `String` | Required | - | String getOrganizationGuid() | setOrganizationGuid(String organizationGuid) |

## Example (as JSON)

```json
{
  "bsds": [
    "chauncey.ly"
  ],
  "name": "My New Group",
  "organization_guid": ""
}
```

