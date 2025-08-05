
# SUCCESS22

## Structure

`SUCCESS22`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Units` | `int` | Required | - | int getUnits() | setUnits(int units) |
| `Facet` | `String` | Required | - | String getFacet() | setFacet(String facet) |
| `UnitReference` | `String` | Required | - | String getUnitReference() | setUnitReference(String unitReference) |
| `Unit` | `String` | Required | - | String getUnit() | setUnit(String unit) |
| `Metrics` | [`List<Metric4>`](../../doc/models/metric-4.md) | Required | - | List<Metric4> getMetrics() | setMetrics(List<Metric4> metrics) |
| `OtherMetrics` | [`OtherMetrics`](../../doc/models/other-metrics.md) | Required | - | OtherMetrics getOtherMetrics() | setOtherMetrics(OtherMetrics otherMetrics) |

## Example (as JSON)

```json
{
  "units": -32365585,
  "facet": "referring_domains",
  "unit_reference": "consectetur ea ullamco mollit sed",
  "unit": "ad pariatur",
  "metrics": [
    {
      "city": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "region": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "subregion": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "country": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "city": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "region": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "subregion": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "clicks": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "country": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ],
  "other_metrics": {
    "other_city_clicks": -89916026,
    "no_city_clicks": 48588317
  }
}
```

