# Enum: BiopsyTypeEnum 



URI: [BiopsyTypeEnum](BiopsyTypeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Core Needle Biopsy | ncit:C15680 | The removal of a tissue sample using a needle with a relatively large diamete... |
| Incisional Biopsy | ncit:C15386 | A surgical procedure in which part of a lesion is removed for microscopic exa... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |




## Slots

| Name | Description |
| ---  | --- |
| [biopsy_type](biopsy_type.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: BiopsyTypeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Core Needle Biopsy:
    text: Core Needle Biopsy
    description: The removal of a tissue sample using a needle with a relatively large
      diameter, for microscopic examination.
    meaning: ncit:C15680
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.biopsy_type.Core Needle Biopsy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26008001'
    comments:
    - ''
  Incisional Biopsy:
    text: Incisional Biopsy
    description: A surgical procedure in which part of a lesion is removed for microscopic
      examination.
    meaning: ncit:C15386
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.biopsy_type.Incisional Biopsy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26008002'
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
          entity: pcdc.BiopsyAndSurgicalProcedures.biopsy_type.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26008888'
    comments:
    - ''

```
</details>
