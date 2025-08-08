# Enum: NodalClinicalEnum 



URI: [NodalClinicalEnum](NodalClinicalEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| N0 Stage Finding |  |  |
| N1 Stage FInding |  |  |
| NX Stage Finding |  |  |
| Unknown |  |  |
| Not Reported |  |  |




## Slots

| Name | Description |
| ---  | --- |
| [nodal_clinical](nodal_clinical.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: NodalClinicalEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  N0 Stage Finding:
    text: N0 Stage Finding
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.nodal_clinical.N0 Stage Finding
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24034001'
    comments:
    - ''
  N1 Stage FInding:
    text: N1 Stage FInding
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.nodal_clinical.N1 Stage FInding
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24034002'
    comments:
    - ''
  NX Stage Finding:
    text: NX Stage Finding
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.nodal_clinical.NX Stage Finding
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24034003'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.nodal_clinical.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24034888'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.nodal_clinical.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24034999'
    comments:
    - ''

```
</details>
