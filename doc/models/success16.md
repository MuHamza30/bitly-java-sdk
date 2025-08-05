
# SUCCESS16

## Structure

`SUCCESS16`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Units` | `int` | Required | - | int getUnits() | setUnits(int units) |
| `Facet` | `String` | Required | - | String getFacet() | setFacet(String facet) |
| `UnitReference` | `String` | Required | - | String getUnitReference() | setUnitReference(String unitReference) |
| `Unit` | `String` | Required | - | String getUnit() | setUnit(String unit) |
| `Metrics` | [`List<Metric1>`](../../doc/models/metric-1.md) | Required | - | List<Metric1> getMetrics() | setMetrics(List<Metric1> metrics) |

## Example (as JSON)

```json
{
  "units": 29800491,
  "facet": "shorten_counts",
  "unit_reference": "et Lorem dolor",
  "unit": "eu nulla",
  "metrics": [
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ]
}
```

