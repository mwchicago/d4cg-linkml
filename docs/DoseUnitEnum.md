# Enum: DoseUnitEnum 



URI: [DoseUnitEnum](DoseUnitEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Gy | ncit:C18063 | A SI derived unit of absorbed radiation dose |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [dose_unit](dose_unit.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: DoseUnitEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Gy:
    text: Gy
    description: A SI derived unit of absorbed radiation dose. One gray is equal to
      an absorbed dose of one joule per kilogram of matter, or to 100 rads.
    meaning: ncit:C18063
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.dose_unit.Gy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29012001'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: Reported as unknown by the data contributor.
    meaning: ncit:C17998
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.dose_unit.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29012888'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: Not provided or available.
    meaning: ncit:C43234
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.RadiationTherapy.dose_unit.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '29012999'
    comments:
    - ''

```
</details>
