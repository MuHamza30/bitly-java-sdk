
# SUCCESS34

## Structure

`SUCCESS34`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Units` | `int` | Required | - | int getUnits() | setUnits(int units) |
| `Facet` | `String` | Required | - | String getFacet() | setFacet(String facet) |
| `ReferrersByDomain` | [`List<ReferrersByDomain>`](../../doc/models/referrers-by-domain.md) | Required | - | List<ReferrersByDomain> getReferrersByDomain() | setReferrersByDomain(List<ReferrersByDomain> referrersByDomain) |
| `UnitReference` | `String` | Required | - | String getUnitReference() | setUnitReference(String unitReference) |
| `Unit` | `String` | Required | - | String getUnit() | setUnit(String unit) |

## Example (as JSON)

```json
{
  "units": -15937648,
  "facet": "referrers_by_domains",
  "referrers_by_domain": [
    {
      "referrers": [
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        },
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        }
      ],
      "network": "aliqua nisi Duis velit"
    },
    {
      "referrers": [
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        },
        {
          "value": "<Error: Too many levels of nesting to fake this schema>"
        }
      ],
      "network": "ut labore eiusmod"
    }
  ],
  "unit_reference": "aliquip ipsum aliqua",
  "unit": "eu culpa in in qui"
}
```

