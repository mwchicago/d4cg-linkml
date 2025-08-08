# Enum: ExtentEnum 



URI: [ExtentEnum](ExtentEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Complete Resection | ncit:C175027 | Complete clearance of the tumor with histologically proved negative margins |
| Equivocal | ncit:C178921 | A laboratory test result that indicates that a specific disease, condition, o... |
| Gross Total | ncit:C131672 | Surgical removal of an entire visible lesion, with no obvious lesion detected... |
| Partial Resection | ncit:C131680 | Surgical removal of a part of a lesion; some portion of the lesion is detecta... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [extent](extent.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ExtentEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Complete Resection:
    text: Complete Resection
    description: Complete clearance of the tumor with histologically proved negative
      margins.
    meaning: ncit:C175027
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.extent.Complete Resection
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26011777'
    comments:
    - ''
  Equivocal:
    text: Equivocal
    description: A laboratory test result that indicates that a specific disease,
      condition, or attribute being assessed is not clearly present or absent.
    meaning: ncit:C178921
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.extent.Equivocal
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26011777'
    comments:
    - ''
  Gross Total:
    text: Gross Total
    description: Surgical removal of an entire visible lesion, with no obvious lesion
      detected on post-operative evaluation; microscopic residual disease may be present.
    meaning: ncit:C131672
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.extent.Gross Total
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26011777'
    comments:
    - ''
  Partial Resection:
    text: Partial Resection
    description: Surgical removal of a part of a lesion; some portion of the lesion
      is detectable on post-operative evaluation.
    meaning: ncit:C131680
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.extent.Partial Resection
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26011777'
    comments:
    - ''
  Other:
    text: Other
    description: Different than the one(s) previously specified or mentioned.
    meaning: ncit:C17649
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.extent.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26011888'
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
          entity: pcdc.BiopsyAndSurgicalProcedures.extent.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26011888'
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
          entity: pcdc.BiopsyAndSurgicalProcedures.extent.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26011999'
    comments:
    - ''

```
</details>
