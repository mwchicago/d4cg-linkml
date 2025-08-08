# Enum: Diameter2AxisEnum 



URI: [Diameter2AxisEnum](Diameter2AxisEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Anteroposterior |  |  |
| Cranial-Caudal | ncit:C182395 | A measure of the craniocaudal dimension of the tumor |
| Transverse | ncit:C182199 | A measure of the transaxial dimension of the tumor |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |




## Slots

| Name | Description |
| ---  | --- |
| [diameter2_axis](diameter2_axis.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: Diameter2AxisEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Anteroposterior:
    text: Anteroposterior
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.diameter2_axis.Anteroposterior
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24020001'
    comments:
    - ''
  Cranial-Caudal:
    text: Cranial-Caudal
    description: A measure of the craniocaudal dimension of the tumor.
    meaning: ncit:C182395
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.diameter2_axis.Cranial-Caudal
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24020002'
    comments:
    - ''
  Transverse:
    text: Transverse
    description: A measure of the transaxial dimension of the tumor.
    meaning: ncit:C182199
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.diameter2_axis.Transverse
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24020003'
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
          entity: pcdc.DiseaseSiteAssessment.diameter2_axis.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24020888'
    comments:
    - ''

```
</details>
