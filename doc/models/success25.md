
# SUCCESS25

## Structure

`SUCCESS25`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Units` | `int` | Required | - | int getUnits() | setUnits(int units) |
| `UnitReference` | `String` | Required | - | String getUnitReference() | setUnitReference(String unitReference) |
| `Unit` | `String` | Required | - | String getUnit() | setUnit(String unit) |
| `LinkClicks` | [`List<LinkClick>`](../../doc/models/link-click.md) | Required | - | List<LinkClick> getLinkClicks() | setLinkClicks(List<LinkClick> linkClicks) |

## Example (as JSON)

```json
{
  "units": 29821187,
  "unit_reference": "cillum",
  "unit": "week",
  "link_clicks": [
    {
      "date": "qui eu",
      "clicks": -72409576
    },
    {
      "date": "aliqua cupidatat",
      "clicks": -78363135
    }
  ]
}
```

