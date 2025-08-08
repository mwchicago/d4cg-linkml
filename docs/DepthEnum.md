# Enum: DepthEnum 



URI: [DepthEnum](DepthEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Superficial | ncit:C25239 | Of little substance or significance; involving only a surface |
| Deep | ncit:C25240 | Extending relatively far inward |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |




## Slots

| Name | Description |
| ---  | --- |
| [depth](depth.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: DepthEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Superficial:
    text: Superficial
    description: Of little substance or significance; involving only a surface.
    meaning: ncit:C25239
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.depth.Superficial
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24032001'
    comments:
    - ''
  Deep:
    text: Deep
    description: Extending relatively far inward.
    meaning: ncit:C25240
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.depth.Deep
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24032002'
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
          entity: pcdc.DiseaseSiteAssessment.depth.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24032888'
    comments:
    - ''

```
</details>
