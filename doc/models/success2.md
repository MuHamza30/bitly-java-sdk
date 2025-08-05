
# SUCCESS2

## Structure

`SUCCESS2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `References` | [`References1`](../../doc/models/references-1.md) | Required | - | References1 getReferences() | setReferences(References1 references) |
| `OrganizationGuid` | `String` | Required | - | String getOrganizationGuid() | setOrganizationGuid(String organizationGuid) |
| `PlanLimits` | [`List<PlanLimit>`](../../doc/models/plan-limit.md) | Required | - | List<PlanLimit> getPlanLimits() | setPlanLimits(List<PlanLimit> planLimits) |

## Example (as JSON)

```json
{
  "references": {
    "ut9c": "adipis"
  },
  "organization_guid": "sed enim",
  "plan_limits": [
    {
      "count": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "limit": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "description": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "count": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "limit": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "name": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "description": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ]
}
```

