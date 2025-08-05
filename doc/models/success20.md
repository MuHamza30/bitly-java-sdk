
# SUCCESS20

## Structure

`SUCCESS20`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Units` | `int` | Required | - | int getUnits() | setUnits(int units) |
| `Facet` | `String` | Required | - | String getFacet() | setFacet(String facet) |
| `UnitReference` | `String` | Required | - | String getUnitReference() | setUnitReference(String unitReference) |
| `Unit` | `String` | Required | - | String getUnit() | setUnit(String unit) |
| `Metrics` | [`List<Metric2>`](../../doc/models/metric-2.md) | Required | - | List<Metric2> getMetrics() | setMetrics(List<Metric2> metrics) |

## Example (as JSON)

```json
{
  "units": -71186860,
  "facet": "cities",
  "unit_reference": "consectetur veniam",
  "unit": "pariatur nisi",
  "metrics": [
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "device_type": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "device_type": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ]
}
```

