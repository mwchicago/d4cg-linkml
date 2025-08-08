# Enum: Diameter1UnitEnum 



URI: [Diameter1UnitEnum](Diameter1UnitEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| cm | ncit:C49668 | A basic unit of length in the former CGS version of metric system, equal to o... |




## Slots

| Name | Description |
| ---  | --- |
| [diameter1_unit](diameter1_unit.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: Diameter1UnitEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  cm:
    text: cm
    description: A basic unit of length in the former CGS version of metric system,
      equal to one hundredth of a meter or approximately 0.393 700 787 inch.
    meaning: ncit:C49668
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.diameter1_unit.cm
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24016001'
    comments:
    - ''

```
</details>
