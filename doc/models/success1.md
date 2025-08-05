
# SUCCESS1

## Structure

`SUCCESS1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Units` | `int` | Required | - | int getUnits() | setUnits(int units) |
| `Facet` | `String` | Required | - | String getFacet() | setFacet(String facet) |
| `UnitReference` | `String` | Required | - | String getUnitReference() | setUnitReference(String unitReference) |
| `Unit` | `String` | Required | - | String getUnit() | setUnit(String unit) |
| `Metrics` | [`List<Metric>`](../../doc/models/metric.md) | Required | - | List<Metric> getMetrics() | setMetrics(List<Metric> metrics) |

## Example (as JSON)

```json
{
  "units": 32237636,
  "facet": "referrers_by_domain",
  "unit_reference": "proident anim",
  "unit": "qui id incididunt",
  "metrics": [
    {
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "key": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "key": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ]
}
```

