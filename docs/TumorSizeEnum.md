# Enum: TumorSizeEnum 



URI: [TumorSizeEnum](TumorSizeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| <=5 cm |  | The size of the tumor is less than or equal to 5 centimeters |
| >5 cm |  | The size of the tumor is greater than 5 centimeters |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [tumor_size](tumor_size.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: TumorSizeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  <=5 cm:
    text: <=5 cm
    description: The size of the tumor is less than or equal to 5 centimeters.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.tumor_size.<=5 cm
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24030001'
    comments:
    - ''
  '>5 cm':
    text: '>5 cm'
    description: The size of the tumor is greater than 5 centimeters.
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.tumor_size.>5 cm
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24030002'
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
          entity: pcdc.DiseaseSiteAssessment.tumor_size.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24030888'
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
          entity: pcdc.DiseaseSiteAssessment.tumor_size.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24030999'
    comments:
    - ''

```
</details>
